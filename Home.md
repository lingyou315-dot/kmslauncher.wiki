# KMS广告机系统设计文档

## 一、架构设计
### 模块化架构
| 模块 | 职责 | 核心技术 |
|------|------|----------|
| **Core** | 全局调度引擎 | Kotlin Coroutines |
| **Media** | 视频/图片混播 | Media3 (ExoPlayer) + Glide |
| **Storage** | 素材同步管理 | FileObserver + WorkManager |
| **Communication** | 串口协议解析 | android-serialport-api |
| **Update** | 静默更新 | System API / Root |
| **Guardian** | 系统守护 | BroadcastReceiver + Service |

### 播放策略
mermaid

flowchart TD

A[启动] --> B{是否有串口指令}

B -->|是| C[加载Command_Folder]

B -->|否| D[加载Main_Folder]

C --> E[播放临时内容]

E --> F{播放完成？}

F -->|是| D

D --> G[循环播放]

G --> H{收到串口指令}

H --> C
### 稳定性设计
1. **看门狗双保险**
   - 软件层：`Thread.setDefaultUncaughtExceptionHandler`
   - 硬件层：独立守护APK（互相拉起）
2. **自启机制**
kotlin

class BootReceiver : BroadcastReceiver() {

override fun onReceive(context: Context, intent: Intent) {

if (intent.action == "android.intent.action.BOOT_COMPLETED") {

context.startService(Intent(context, PlayerService::class.java))

}

}

}
---

## 二、技术选型
### 核心技术栈
| 类别 | 技术方案 | 版本 |
|------|----------|------|
| 语言 | Kotlin | 1.9+ |
| 异步 | Coroutines + Flow | 1.7+ |
| 播放器 | Media3 (ExoPlayer) | 1.2+ |
| 图片处理 | Glide + ImageDecoder | 4.16+ |
| 串口通信 | android-serialport-api | 最新 |
| 网络通信 | Retrofit + OkHttp | 2.9+ |

### 选型理由
1. **Media3**：Google官方媒体框架，支持HDR/4K
2. **Coroutines**：避免回调地狱，简化异步操作
3. **增量同步**：MD5校验 + 差异拷贝（保护闪存）

---

## 三、文件树结构
bash

com.company.kmslauncher

├── core/               # 核心引擎

│   └── LauncherEngine.kt

├── modules/

│   ├── player/         # 播放模块

│   │   ├── PlayerManager.kt

│   │   ├── VideoPlayer.kt

│   │   └── ImagePlayer.kt

│   ├── sync/           # 同步模块

│   │   └── FileSyncManager.kt # 已实现MD5增量同步

│   └── serialport/     # 串口模块

│       └── SerialManager.kt

└── ui/

└── customview/

└── MarqueeTextView.kt # 4K优化跑马灯
### 关键类说明
1. **LauncherEngine.kt**
kotlin

class LauncherEngine {

fun handleUSBEvent(path: String) {

syncManager.syncMedia(path)

playerManager.reloadPlaylist()

}

}
### 关键类说明
2. **FileSyncManager.kt**
kotlin

fun syncMedia(usbPath: String) {

val localFiles = calculateMD5(localDir)

val usbFiles = calculateMD5(usbPath)

copyChangedFiles(usbFiles - localFiles) // 差异同步

}
---

## 四、进阶实现方案
### 1. 沉浸式体验
kotlin

// MainActivity.kt

WindowCompat.setDecorFitsSystemWindows(window, false)

WindowInsetsControllerCompat(window, window.decorView).apply {

hide(WindowInsetsCompat.Type.systemBars())

systemBarsBehavior = BEHAVIOR_SHOW_TRANSIENT_BARS_BY_SWIPE

}
### 2. 播放器状态机
mermaid

stateDiagram-v2

[*] --> Idle

Idle --> Preparing： 加载媒体

Preparing --> Ready： 准备完成

Ready --> Playing： 开始播放

Playing --> Paused： 用户暂停

Paused --> Playing： 恢复播放

Playing --> Ended： 播放结束

Ended --> Ready： 重置播放器
### 3. 看门狗实现
kotlin

object Watchdog {

init {

Thread.setDefaultUncaughtExceptionHandler { _, ex ->

LogUtils.crash(ex)

restartApp()

}

}
private fun restartApp() {
    val intent = context.packageManager.getLaunchIntentForPackage(context.packageName)
    intent!!.addFlags(Intent.FLAG_ACTIVITY_CLEAR_TOP)
    context.startActivity(intent)
    Runtime.getRuntime().exit(0)
}
## 五、开发路线图
| 阶段 | 里程碑 | 交付物 |
|------|--------|--------|
| 1.0 | 基础播放器 | 视频/图片播放 + U盘同步 |
| 1.5 | 通信模块 | 串口控制 + 播放优先级 |
| 2.0 | 企业级功能 | 远程管理 + 数据统计 |
| 3.0 | 云平台整合 | 内容云端分发 |