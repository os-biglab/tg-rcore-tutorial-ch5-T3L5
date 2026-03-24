# ch5-T3L5 增量设计与实现报告（图形 / 输入 / IPC / 多进程 PingPong）

本文记录 `tg-rcore-tutorial-ch5-T3L5` 相对基础 chapter5 的增量实现，重点是：

- 在进程内核上接入图形与输入设备；
- 增加自定义 syscall 与轻量 IPC；
- 落地用户态多进程 `pingpong`，并修复运行期问题。

---

## 1. 增量目标与约束

本阶段目标不是替换 chapter5 的通用进程语义，而是新增可运行游戏栈：

1. 用户态可直接写 framebuffer，并显式 flush；
2. 输入支持 polling / interrupt-like 两模式；
3. 提供最小可用的进程间消息通信机制；
4. 用多进程模型实现 `pingpong`；
5. **约束：所有键盘输入只能由一个子进程采集**，避免输入竞争与丢键。

---

## 2. 内核侧增量实现

## 2.1 模块化拆分与初始化

在 `src/main.rs` 增加模块接入：

- `gpu.rs`：VirtIO GPU 初始化和 framebuffer 操作；
- `uart.rs`：UART 初始化、非阻塞读取、RX 中断开关；
- `plic.rs`：中断优先级、使能、claim/complete。

并在 `rust_main` 初始化阶段调用：

- `impls::init_graphics()`
- `impls::init_input()`

## 2.2 自定义 syscall 扩展

在 trap 的 `UserEnvCall` 分支中优先分发 5 个自定义 syscall：

- `0x1000_0001` framebuffer_info
- `0x1000_0002` framebuffer_flush
- `0x1000_0003` set_input_mode
- `0x1000_0010` mq_send
- `0x1000_0011` mq_recv

其余 syscall 继续走 `tg_syscall::handle`，因此和 chapter5 原接口兼容共存。

## 2.3 输入路径与中断路径

`impl IO for SyscallContext::read` 中实现非阻塞语义：

- 无输入时返回 `-2`；
- polling 模式：先取缓冲，再轮询 UART；
- interrupt-like 模式：只取中断写入的缓冲。

`SupervisorExternal` trap 分支新增 `handle_external_interrupt()`：

1. `plic_claim()` 取 IRQ；
2. 若是 UART IRQ，则循环读 UART 并写入内核输入缓存；
3. `plic_complete()` 完成中断。

## 2.4 framebuffer 映射策略

`Process` 新增字段：

- `fb_mapped: bool`

`framebuffer_info(process)` 在首次调用时把物理 framebuffer 映射到固定用户虚拟地址 `0x1000_0000`，后续直接复用。

该策略保证：

- 用户态地址稳定；
- 避免重复映射导致页表混乱。

## 2.5 内核消息队列 IPC

实现位置：`main.rs::impls`。

- 全局结构：`BTreeMap<pid, VecDeque<u32>>` + `Mutex`；
- `mq_send`：按目标 pid 入队，队列上限 1024；
- `mq_recv`：从当前 pid 队列弹出，无消息返回空。

这是最小 FIFO 语义，满足 `pingpong` 控制面通信。

## 2.6 MMIO 映射补全

在 `kernel_space()` 增加 UART / VirtIO / PLIC 的恒等映射，保证内核访问设备寄存器时不触发页故障。

---

## 3. 用户态 PingPong 设计与实现

实现文件：`tg-rcore-tutorial-user-T3L3/src/bin/pingpong.rs`

## 3.1 进程协作模型

父进程启动后 `fork` 两个子进程：

1. `input_worker`（唯一输入读取者）
   - `getchar_poll()` 读取按键；
   - 映射为 `MSG_P1_UP/DOWN`、`MSG_P2_UP/DOWN`、`MSG_QUIT` 发给父进程。
2. `ticker_worker`
   - `sleep(TICK_MS)` 周期发送 `MSG_TICK`。
3. 父进程
   - 循环 `mq_recv()` 消费消息；
   - 更新物理状态、渲染、输出比分；
   - 结束时发 `MSG_QUIT` 并 `waitpid` 回收子进程。

## 3.2 渲染策略

采用增量渲染：

- `RenderState` 缓存上一帧关键对象位置与状态；
- 仅重绘变化区域（球、挡板、分数、模式条、结束条）；
- 每帧完成后 `framebuffer_flush()`。

## 3.3 物理与速度成长

- 球与上下边界碰撞反弹；
- 与左右挡板 AABB 碰撞反弹；
- 每次挡板回球后调用 `boost_after_paddle_hit()` 提升速度（含上限）；
- 每次失分后 `reset_ball()` 按总比分提高发球速度，实现“越打越快”。

---

## 4. 关键问题与修复记录

## 4.1 Trap 分发借用冲突（编译错误 E0499）

问题：在 syscall 分发中同时持有 `ctx` 可变借用和 `task` 可变借用。

修复：重排读写时序，避免重叠借用；先短借用读取寄存器，再调用需要 `&mut task` 的路径。

## 4.2 输入模式无效 / 不响应

问题：早期输入链路未完整贯通 UART + PLIC + trap。

修复：

- 加入 UART 非阻塞读取；
- 完整接入 PLIC claim/complete；
- `set_input_mode` 联动配置 UART RX IRQ 和 `sie.sext`。

## 4.3 挡板碰撞异常（提前反弹/穿透）

问题：球坐标使用场内相对坐标，而挡板 X 使用屏幕绝对坐标，比较坐标系不一致。

修复：在碰撞中统一到场内相对坐标（`p1_left/right`、`p2_left/right` 基于 `field_x` 修正）。

## 4.4 图形外设访问页故障

问题：缺失 MMIO 映射时访问设备寄存器可能触发页故障。

修复：`kernel_space()` 增加 UART/VirtIO/PLIC 设备区间恒等映射。

---

## 5. 验证结果与建议用例

建议最小验证流程：

1. 在 `tg-rcore-tutorial-ch5-T3L5` 目录执行 `cargo run`；
2. shell 中输入 `pingpong`；
3. 选择输入模式（`p` 或 `i`）；
4. 使用 `w/s` 控制左挡板，`i/k` 控制右挡板，`q` 退出。

观察点：

- 比分日志持续更新；
- 两侧挡板碰撞无提前反弹和穿透；
- 速度随回球与比分逐渐上升；
- 结束时子进程可被 `waitpid` 正常回收。

---

## 6. 当前边界

本阶段 IPC 与输入系统有意保持轻量，尚未覆盖：

- 阻塞接收 / 超时接收；
- 多消息优先级与 QoS；
- 高速球“扫掠碰撞”抗隧穿（当前采用离散帧碰撞 + 速度上限）；
- 更复杂渲染层与文本 HUD。

但已满足 chapter5-T3L5 目标：在进程语义内核上稳定跑通多进程图形应用。