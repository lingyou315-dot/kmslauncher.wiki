# 架构设计

## 系统架构总览
mermaid

graph TB

A[Presentation Layer] --> B[Domain Layer]

B --> C[Data Layer]

C --> D[Hardware Layer]
A --> A1[Activities]
A --> A2[Fragments]
A --> A3[ViewModels]

B --> B1[Use Cases]
B --> B2[Business Logic]

C --> C1[Repositories]
C --> C2[Data Sources]

D --> D1[Media Files]
D --> D2[USB Storage]
D --> D3[Serial Port]
## 🏗️ 模块化架构

### 核心模块划分
| 模块 | 职责 | 核心类 | 状态 |
|------|------|--------|------|
| **Core Engine** | 全局调度协调 | `LauncherEngine` | ✅ |
| **Media Player** | 多媒体播放 | `PlayerManager` | ✅ |
| **File Sync** | 文件同步管理 | `FileSyncManager` | 🟡 |
| **Serial Comm** | 串口通信 | `SerialManager` | 🟡 |
| **System Guard** | 系统守护 | `Watchdog` | ✅ |
| **Update System** | 远程更新 | `UpdateManager` | 🔴 |

### 播放策略状态机
mermaid

stateDiagram-v2

[*] --> Idle

Idle --> Loading : 启动应用

Loading --> MainPlaylist : 加载主播放列表

MainPlaylist --> Playing : 开始播放

Playing --> Interrupted : 收到串口指令

Interrupted --> CommandPlaylist : 切换到临时列表

CommandPlaylist --> Playing : 播放临时内容

Playing --> MainPlaylist : 返回主列表

MainPlaylist --> [*] : 退出应用
## 🔄 数据流设计
USB插入 → 文件同步 → 播放列表更新 → 界面刷新

串口指令 → 命令解析 → 播放控制 → 状态反馈

异常发生 → 错误捕获 → 日志记录 → 自动恢复
## 🛡️ 稳定性保障
### 看门狗双保险机制
1. **内部看门狗** - 应用级异常捕获
2. **外部看门狗** - 系统级守护进程
3. **健康检查** - 定期自检和恢复

### 自启机制
kotlin

class BootReceiver : BroadcastReceiver() {

override fun onReceive(context: Context, intent: Intent) {

if (intent.action == Intent.ACTION_BOOT_COMPLETED) {

// 延迟启动，确保系统就绪

Handler(Looper.getMainLooper()).postDelayed({

startPlayerService(context)

}, 5000)

}

}

}
[[返回首页]]