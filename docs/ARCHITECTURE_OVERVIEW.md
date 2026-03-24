# ch5-T3L5 软件架构总览

本文描述 `tg-rcore-tutorial-ch5-T3L5` 当前代码的真实结构与运行路径。

相较于基础 chapter5 版本，本阶段在“进程语义”之外，新增了 **图形输出、输入模式切换、外部中断处理、轻量消息队列 IPC**，用于支撑用户态多进程 `pingpong`。

---

## 1. 系统定位

`ch5-T3L5` 是运行在 RISC-V S 态的 `no_std` 教学内核，具备两条能力主线：

1. **通用进程主线**：`fork/exec/wait/exit/getpid/spawn/sbrk` + stride 调度 + `mmap/munmap`。
2. **游戏运行时主线**：
   - framebuffer 查询与刷新 syscall；
   - polling / interrupt-like 输入模式 syscall；
   - 面向 PID 的内核消息队列（send/recv）syscall；
   - UART + PLIC 外部中断接入与 MMIO 映射。

---

## 2. 目录与模块职责

```text
tg-rcore-tutorial-ch5-T3L5/
├── .cargo/config.toml         # QEMU + virtio-gpu + serial runner
├── build.rs                   # 生成 linker.ld，编译并内嵌用户程序
├── docs/
│   ├── ARCHITECTURE_OVERVIEW.md
│   └── EXERCISE_IMPLEMENTATION_REPORT.md
└── src/
    ├── main.rs                # 启动、trap 主循环、syscall 分发、接口实现
    ├── process.rs             # Process（含地址空间、堆、stride、fb_mapped）
    ├── processor.rs           # ProcManager + 进程状态管理
    ├── gpu.rs                 # VirtIO GPU 初始化、framebuffer 获取与 flush
    ├── uart.rs                # NS16550a 读写与 RX 中断开关
    └── plic.rs                # PLIC claim/complete/enable/priority
```

用户态关键程序位于：

- `tg-rcore-tutorial-user-T3L3/src/bin/pingpong.rs`

---

## 3. 分层架构

```text
用户程序（initproc/user_shell/pingpong）
      │
      ▼
syscall 语义层（main.rs::impls）
  ├─ 标准 syscall: IO/Process/Scheduling/Clock/Memory
  └─ 自定义 syscall: framebuffer/input_mode/mq_send/mq_recv
      │
      ▼
进程与调度层（process.rs + processor.rs）
      │
      ▼
设备与中断层（gpu.rs + uart.rs + plic.rs）
      │
      ▼
地址空间层（tg-kernel-vm + ForeignContext + portal）
      │
      ▼
RISC-V Sv39 + QEMU virt
```

---

## 4. 核心运行路径

### 4.1 启动路径

`rust_main` 关键步骤：

1. 清 BSS、初始化 console/log、初始化堆；
2. 创建并映射 portal 页，建立内核地址空间；
3. 初始化图形与输入子系统（`init_graphics` / `init_input`）；
4. 初始化 syscall 框架；
5. 从内嵌 `APPS` 加载 `initproc`，进入调度循环。

### 4.2 Trap 路径

调度循环中每次用户执行返回后：

- `SupervisorExternal`：进入 `handle_external_interrupt`，处理 UART 中断并回写输入缓冲；
- `UserEnvCall`：
  - 先前移 `sepc`；
  - 优先拦截自定义 syscall（framebuffer / flush / input_mode / mq）；
  - 其余再走 `tg_syscall::handle`。

### 4.3 自定义 syscall 编号

- `0x1000_0001`：framebuffer_info
- `0x1000_0002`：framebuffer_flush
- `0x1000_0003`：set_input_mode
- `0x1000_0010`：mq_send
- `0x1000_0011`：mq_recv

---

## 5. 地址空间与设备映射设计

### 5.1 内核侧 MMIO 恒等映射

`kernel_space()` 中对以下设备区间做恒等映射：

- UART: `0x1000_0000..0x1000_1000`
- VirtIO MMIO: `0x1000_1000..0x1001_0000`
- PLIC: `0x0c00_0000..0x0c40_0000`

这保证内核可直接访问设备寄存器，避免外设访问页故障。

### 5.2 用户侧 framebuffer 固定映射

- 约定用户可见地址 `FB_VADDR = 0x1000_0000`；
- `framebuffer_info(process)` 首次调用时将物理 framebuffer 通过 `map_extern` 映射到该固定 VA；
- 通过 `Process.fb_mapped` 防止重复映射。

---

## 6. 输入系统架构

支持两种模式：

1. **Polling**：`read(STDIN)` 优先消费内核缓存，若无则轮询 UART；
2. **Interrupt-like**：启用 UART RX 中断，字符由外部中断路径写入缓存。

模式切换由 `set_input_mode` 完成，内部会同步配置：

- UART RX 中断开关；
- `sie.sext` 使能/关闭。

---

## 7. 内核消息队列 IPC

### 7.1 数据结构

- 全局结构：`BTreeMap<usize, VecDeque<u32>>`
- key: 目标 pid
- value: 消息队列（FIFO）

### 7.2 语义

- `mq_send(to_pid, msg)`：投递到目标队列；队列上限 1024，满时返回 `-2`；
- `mq_recv(cur_pid)`：从当前 pid 队列弹出一条，无消息返回 `None`（用户态体现为 `usize::MAX`）。

---

## 8. 用户态 PingPong 协作模型

`pingpong` 使用 **1 主进程 + 2 子进程**：

1. `input_worker`：唯一键盘读取者，按键转消息发送给主进程；
2. `ticker_worker`：周期发送 `MSG_TICK`，驱动逻辑帧；
3. `game(父进程)`：消费消息、更新物理、增量渲染、打印比分、结束回收。

该模型满足“输入单通道采集”目标，避免多进程同时读 stdin 的竞争。

---

## 9. 当前边界与约束

当前实现仍是教学最小闭环，未覆盖：

- 阻塞式 IPC、超时等待、广播语义；
- 多核并发与跨核中断路由；
- 图形层复合、字体渲染、VSync 精细控制；
- 高级公平调度统计与抗饥饿增强。

但已形成“进程 + 图形 + 输入 + IPC + 多进程协作应用”的完整可运行架构。