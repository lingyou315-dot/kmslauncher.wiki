# 开发指南

## 🛠️ 开发环境搭建

### 环境要求
bash

基础环境

Android Studio 2023.1+

Java 17+

Kotlin 1.9+

Gradle 8.0+

开发工具

Git 2.30+

Android SDK 34+
模拟器或真机调试
### 项目初始化
bash

1. 克隆仓库

git clone https://github.com/lingyou315-dot/kmslauncher.git

2. 导入Android Studio

File → Open → 选择项目根目录

3. 同步Gradle

等待Gradle同步完成，安装缺失依赖
## 📱 模块开发指南

### 播放器模块开发
kotlin

class PlayerManager(context: Context) {

private val exoPlayer = ExoPlayer.Builder(context).build()
fun playMedia(mediaItem: MediaItem) {
    exoPlayer.setMediaItem(mediaItem)
    exoPlayer.prepare()
    exoPlayer.play()
}
### 文件同步模块
kotlin

class FileSyncManager(context: Context) {

suspend fun syncFromUSB(usbPath: String): SyncResult {

return withContext(Dispatchers.IO) {

// 增量同步逻辑

val result = performIncrementalSync(usbPath)

result

}

}

}
## 🧪 测试指南

### 单元测试
kotlin

@Test

fun test media item playback() {

// Given

val mediaItem = MediaItem("test.mp4", MediaType.VIDEO)
// When
playerManager.playMedia(mediaItem)

// Then
assertTrue(playerManager.isPlaying)
}
### 集成测试
kotlin

@RunWith(AndroidJUnit4::class)

class PlayerIntegrationTest {

@Test

fun testFullPlaybackFlow() {

// 测试完整播放流程

}

}
## 📦 构建和发布

### 调试版本
bash

./gradlew assembleRelease
### 生成APK路径
app/build/outputs/apk/

├── debug/app-debug.apk

└── release/app-release.apk
## 🔍 调试技巧

### 日志调试
kotlin

class DebugUtils {

companion object {

const val DEBUG_TAG = "KMS_Player"
fun logDebug(message: String) {
    if (BuildConfig.DEBUG) {
        Log.d(DEBUG_TAG, message)
    }
}
}
}
### 性能分析
使用Android Studio的Profiler工具监控：
- 内存使用情况
- CPU性能
- 网络请求
- 电池消耗

[[返回首页]]