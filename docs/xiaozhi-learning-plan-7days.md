# xiaozhi-esp32 一周学习与上手计划（7天 × 每天5小时）

## 1. 学习背景与目标

### 1.1 你的当前背景
- 你有 STM32 开发经验。
- ESP-IDF 只有基础经验，ESP 芯片家族不熟。
- C++ 基础薄弱。
- 音频/语音栈未接触。
- FreeRTOS 有简单了解。
- MQTT 接触较少。

### 1.2 一周目标（可验收）
1. 能独立完成一次：编译、烧录、接入官方服务、查看核心日志。
2. 能讲清楚项目主链路：启动 -> 联网 -> 唤醒/监听 -> 上行音频 -> 下行TTS -> MCP工具调用。
3. 能做一个小改动并验证（建议：新增一个 MCP 工具）。
4. 形成两类交付：
   - 学习笔记（按天）
   - 模块图（系统结构 + 协议对比）

---

## 2. 学习策略（按你的情况定制）

1. 不走“大而全”，只学“看懂并能改这个项目”的最小知识集。
2. 先跑通，再拆模块，再改代码，最后复盘。
3. 固定一个主板先学（不要每天切板），减少环境变量。
4. 每天都要有“产物”，避免只看不练。

---

## 3. 学前准备（Day1 开始前）

### 3.1 环境
- 安装 ESP-IDF（建议使用项目依赖版本，`idf >= 5.5.2`）。
- VSCode/Cursor + ESP-IDF 插件。
- 串口驱动与烧录链路验证。

### 3.2 设备与服务
- 选 1 块主板作为本周主线板卡（其余板卡只做对比，不作为主战场）。
- 确认设备接入官方服务 `xiaozhi.me`。

### 3.3 本周输出目录（建议先建好）
- `study-notes/day1.md` ... `study-notes/day7.md`
- `study-notes/module-map.md`
- `study-notes/protocol-compare.md`

---

## 4. 7天详细计划（每天5小时）

## Day1：跑通工程与首个闭环

### 时间分配（5h）
1. 1.0h：通读项目说明与结构。
2. 2.0h：编译、烧录、串口日志观察。
3. 1.0h：接入官方服务并完成一次交互闭环。
4. 1.0h：记录启动链路与问题清单。

### 重点文件
- `README_zh.md`
- `main/main.cc`
- `CMakeLists.txt`
- `main/idf_component.yml`

### 验收标准
1. 能稳定编译并烧录。
2. 设备连网后能连服务并收发一次对话。
3. 你能解释 `app_main -> Application::Initialize -> Application::Run` 主线。

---

## Day2：补齐 C++ 最小知识并读主流程

### 时间分配（5h）
1. 1.5h：C++ 最小知识（只学本项目用到的）。
2. 2.0h：按调用关系阅读 `Application` 主流程。
3. 1.5h：画“状态 + 事件”草图并写当天笔记。

### 当天只学这些 C++ 点
1. 类/对象、继承、虚函数。
2. `std::unique_ptr` 和生命周期。
3. lambda 回调与 `std::function`。
4. RAII（构造/析构负责资源管理）。

### 重点文件
- `main/application.h`
- `main/application.cc`
- `main/device_state.h`
- `main/device_state_machine.h`

### 验收标准
1. 能说清每个主要事件位（event bits）在干什么。
2. 能说清为什么要 `Schedule(...)` 把某些动作丢回主线程。

---

## Day3：板级抽象、Kconfig 与工程裁剪

### 时间分配（5h）
1. 2.0h：理解 `Board` 抽象层与板型实现差异。
2. 1.5h：理解 Kconfig 与编译时选择。
3. 1.5h：尝试切换 1~2 个板型编译（不要求都烧录）。

### 重点文件
- `main/boards/common/board.h`
- `main/boards/common/wifi_board.cc`
- `main/boards/common/ml307_board.cc`
- `main/Kconfig.projbuild`
- `main/CMakeLists.txt`

### 验收标准
1. 能说清“同一业务逻辑如何适配多板卡”。
2. 能解释“板型选择如何影响源文件/配置/依赖”。

---

## Day4：音频与语音主链路（重点）

### 时间分配（5h）
1. 2.0h：音频 pipeline（采集/编码/发送、接收/解码/播放）。
2. 1.5h：唤醒词、VAD、AEC 配置项理解。
3. 1.5h：术语表 + 数据流图整理。

### 重点文件
- `main/audio/audio_service.h`
- `main/audio/audio_service.cc`
- `main/Kconfig.projbuild`（唤醒词/AEC相关）
- `main/idf_component.yml`（esp-sr/opus相关依赖）

### 验收标准
1. 能画出音频双向流图。
2. 能说明 OPUS 帧、采样率、队列和任务分工。
3. 能解释设备侧 AEC 与服务端 AEC 的区别。

---

## Day5：协议层（WebSocket vs MQTT+UDP）

### 时间分配（5h）
1. 2.0h：WebSocket 协议路径阅读。
2. 2.0h：MQTT+UDP 协议路径阅读。
3. 1.0h：输出对比文档（延迟、复杂度、可靠性、适用场景）。

### 重点文件
- `main/protocols/protocol.h`
- `main/protocols/protocol.cc`
- `main/protocols/websocket_protocol.cc`
- `main/protocols/mqtt_protocol.cc`
- `docs/websocket.md`
- `docs/mqtt-udp.md`

### 验收标准
1. 能讲清为何 MQTT 控制 + UDP 音频是可行方案。
2. 能说明会话、hello、listen、tts、mcp 关键消息的作用。
3. 完成 `study-notes/protocol-compare.md`。

---

## Day6：MCP 机制与改代码实战

### 时间分配（5h）
1. 1.5h：理解 MCP 消息结构与工具注册机制。
2. 2.5h：新增一个简单工具并编译验证。
3. 1.0h：整理变更说明与测试记录。

### 改造建议（从易到难）
1. 新增只读工具：`self.get_uptime`
2. 新增只读工具：`self.get_heap_stats`
3. 新增简单控制工具：`self.screen.toggle_theme`

### 重点文件
- `main/mcp_server.cc`
- `docs/mcp-protocol.md`
- `main/application.cc`（消息分发路径）

### 验收标准
1. 新工具能被 `tools/list` 发现。
2. `tools/call` 能返回预期结果。
3. 你能解释“工具执行在设备侧的完整路径”。

---

## Day7：复盘、模块图与最终文档

### 时间分配（5h）
1. 2.0h：完成模块图（系统图+关键数据流）。
2. 2.0h：整理一周学习笔记为最终版。
3. 1.0h：做口头讲解演练（对自己讲一遍）。

### 验收标准
1. 完成 `study-notes/module-map.md`。
2. 完成 7 天笔记并能定位关键源码。
3. 能独立讲解项目架构（不看文档也可讲清）。

---

## 5. 推荐阅读顺序（按理解成本）

1. `README_zh.md`
2. `main/main.cc`
3. `main/application.h`
4. `main/application.cc`
5. `main/boards/common/board.h`
6. `main/audio/audio_service.h`
7. `main/audio/audio_service.cc`
8. `main/protocols/protocol.h`
9. `main/protocols/websocket_protocol.cc`
10. `main/protocols/mqtt_protocol.cc`
11. `main/mcp_server.cc`
12. `docs/mcp-protocol.md`

---

## 6. 每日笔记模板（建议直接复用）

```markdown
# DayX 学习记录

## 今日目标

## 今日完成
1.
2.
3.

## 关键源码定位
- 文件：
- 函数：
- 配置项：

## 我搞懂了什么
1.
2.

## 未解决问题
1.
2.

## 明日计划
1.
2.
```

---

## 7. 模块图模板（Mermaid）

```mermaid
flowchart LR
A["Board/HW Abstraction"] --> B["Application State Machine"]
B --> C["AudioService (WakeWord/VAD/Opus)"]
B --> D["Protocol Layer"]
D --> E["WebSocket"]
D --> F["MQTT + UDP(AES-CTR)"]
B --> G["MCP Server(JSON-RPC)"]
G --> H["Device Tools (screen/audio/system/camera)"]
B --> I["Display/LVGL"]
B --> J["OTA + Settings(NVS)"]
```

---

## 8. 风险与应对

1. 风险：一开始就切太多板卡，问题定位困难。  
   应对：全周固定 1 块主板，最后一天再做跨板差异验证。
2. 风险：C++ 知识焦虑。  
   应对：只学项目涉及语法，不做泛化。
3. 风险：音频链路概念多、抽象高。  
   应对：先画数据流，再对照代码补细节。
4. 风险：协议细节陷入报文字段，忽略主流程。  
   应对：先讲清控制面/数据面分离，再看字段。

---

## 9. 本周最终交付清单

1. `study-notes/day1.md` ... `study-notes/day7.md`
2. `study-notes/module-map.md`
3. `study-notes/protocol-compare.md`
4. 一个可编译通过的小改动（建议 MCP 工具）

