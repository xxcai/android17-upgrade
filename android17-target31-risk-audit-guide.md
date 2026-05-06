# Android 17 运行风险排查指南（compileSdk 34 / targetSdk 31 / 不升级 target）

适用对象：当前 Android 应用 `compileSdkVersion=34`、`targetSdkVersion=31`，本轮只排查在 Android 17（API 37）设备上的运行风险，不把 `targetSdkVersion` 升到 37。

核心结论：

- 当前必须优先排查：Android 17 “所有应用均生效”的行为变更，以及 Android 13-16 已累计的 “所有应用均生效” 变更。
- 当前通常不会生效：Android 17 文档中明确写为 “apps targeting Android 17 / API 37 or higher” 的变更，因为本项目 `targetSdkVersion=31`。
- 仍需记录但不作为本轮阻断：本地网络权限 `ACCESS_LOCAL_NETWORK`、ECH 默认开启、CT 默认开启、native DCL 只读要求、CP2 严格 SQL、MessageQueue 新实现、大屏方向/宽高比强制等 Android 17 target 37+ 项目。
- 厂商重点：小米已发布 Android 17 应用适配指南，OPPO/vivo 已开放 Android 17 开发者预览版或专项适配支持。厂商系统通常会更早放大后台、权限、包可见性、应用列表、保活、浮窗、小窗、多任务、云真机兼容性问题。

## 依据来源

- Google Android 17 all apps 行为变更：`https://developer.android.com/about/versions/17/behavior-changes-all`
- Google Android 17 target 37+ 行为变更：`https://developer.android.com/about/versions/17/behavior-changes-17`
- Google Android 16 all apps 行为变更：`https://developer.android.com/about/versions/16/behavior-changes-all`
- Google Android 15 all apps 行为变更：`https://developer.android.com/about/versions/15/behavior-changes-all`
- Google 16KB page size 指南：`https://developer.android.com/guide/practices/page-sizes`
- 小米 Android 17 应用适配指南：`https://dev.mi.com/xiaomihyperos/documentation/detail?pId=2297`
- 小米 Android 16 应用适配指南：`https://dev.mi.com/xiaomihyperos/documentation/detail?pId=2035`
- 小米 Android 15 应用适配指南：`https://dev.mi.com/xiaomihyperos/documentation/detail?pId=1826`
- OPPO Android 17 开发者预览版入口：`https://open.oppomobile.com/android17/activitys/oppoweb17/pc/index.html`
- vivo Android 17 开发者预览版公开信息：vivo 已上线 Android 17 开发者预览版，首批 X300 Pro、iQOO 15，并列出指纹、截屏、三方应用闪退、小窗/Home 键等预览版已知问题；用于提示真机预览环境稳定性风险，不作为 Android 平台行为依据。

## Agent 执行原则

1. 不要建议或实施 `targetSdkVersion` 升级；只排查 Android 17 运行风险。
2. 所有结论必须标注：`已命中 / 未命中 / 需人工确认 / 不适用`。
3. 每个命中项必须给出：证据文件、行号、调用链或 Manifest 节点、风险说明、建议验证方式。
4. 对第三方 SDK、加固壳、热修复、音视频、蓝牙、WebView、IM、推送、下载、支付、地图、投屏、局域网设备发现等能力单独列清单，因为源码不一定完整可见。
5. 不要把 Android 17 target 37+ 专属变更误判为当前必修复；但如果代码中存在明显未来风险，应放入“未来升级 target 风险”。

## 总体扫描命令

优先使用 `rg`。Windows 执行机如果没有 `rg`，可以安装 ripgrep，或使用下方 PowerShell 等价命令。

### macOS / Linux / Git Bash / WSL

```bash
rg -n "targetSdk|compileSdk|minSdk|namespace|applicationId" .
rg -n "SCHEDULE_EXACT_ALARM|USE_EXACT_ALARM|AlarmManager|setExact|setExactAndAllowWhileIdle|setAlarmClock|PendingIntent" .
rg -n "JobScheduler|JobInfo|WorkManager|DownloadManager|setImportantWhileForeground|jobFinished|getStopReason|getPendingJobReasonsHistory" .
rg -n "startForeground|ForegroundService|foregroundServiceType|startForegroundService|NotificationCompat|setOngoing|FLAG_ONGOING_EVENT" .
rg -n "AudioTrack|AudioFocus|requestAudioFocus|MediaPlayer|ExoPlayer|AudioManager|adjustVolume|setStreamVolume|offload|direct playback" .
rg -n "BluetoothSocket|BluetoothDevice|ACTION_PAIRING_REQUEST|ACTION_KEY_MISSING|read\\(|InputStream" .
rg -n "requestPointerCapture|POINTER_CAPTURE|onCapturedPointer|MotionEvent" .
rg -n "windowSoftInputMode|InputMethodManager|showSoftInput|hideSoftInput|onConfigurationChanged|configChanges" .
rg -n "usesCleartextTraffic|networkSecurityConfig|http://|cleartext" .
rg -n "NotoColorEmojiLegacy|emoji|FreeType|COLRv1" .
rg -n "mlock\\(|PAGE_SIZE|4096|getpagesize|sysconf|mmap\\(" .
rg -n "System.load|System.loadLibrary|DexClassLoader|PathClassLoader|InMemoryDexClassLoader|loadDex|hotfix|plugin" .
rg -n "ContactsContract\\.Data|ACCOUNT_NAME|ACCOUNT_TYPE|ACCOUNT_TYPE_AND_DATA_SET|READ_CONTACTS" .
rg -n "MessageQueue|Looper|mMessages|next\\(|enqueueMessage|reflection|setAccessible" .
rg -n "QUERY_ALL_PACKAGES|getInstalledPackages|getInstalledApplications|queryIntentActivities|com.android.permission.GET_INSTALLED_APPS" .
find . -name "*.so" -o -name "*.aar" -o -name "*.jar"
```

### Windows PowerShell

在项目根目录执行。以下命令会排除常见构建目录，减少噪音：

```powershell
$codeFiles = Get-ChildItem -Recurse -File -Include *.kt,*.java,*.xml,*.gradle,*.kts,*.properties,*.pro,*.c,*.cpp,*.h,*.hpp,*.cc,*.mk,*.cmake |
  Where-Object { $_.FullName -notmatch '\\(build|\.gradle|\.idea|\.git)\\' }

$patterns = @(
  'targetSdk|compileSdk|minSdk|namespace|applicationId',
  'SCHEDULE_EXACT_ALARM|USE_EXACT_ALARM|AlarmManager|setExact|setExactAndAllowWhileIdle|setAlarmClock|PendingIntent',
  'JobScheduler|JobInfo|WorkManager|DownloadManager|setImportantWhileForeground|jobFinished|getStopReason|getPendingJobReasonsHistory',
  'startForeground|ForegroundService|foregroundServiceType|startForegroundService|NotificationCompat|setOngoing|FLAG_ONGOING_EVENT',
  'AudioTrack|AudioFocus|requestAudioFocus|MediaPlayer|ExoPlayer|AudioManager|adjustVolume|setStreamVolume|offload|direct playback',
  'BluetoothSocket|BluetoothDevice|ACTION_PAIRING_REQUEST|ACTION_KEY_MISSING|read\(|InputStream',
  'requestPointerCapture|POINTER_CAPTURE|onCapturedPointer|MotionEvent',
  'windowSoftInputMode|InputMethodManager|showSoftInput|hideSoftInput|onConfigurationChanged|configChanges',
  'usesCleartextTraffic|networkSecurityConfig|http://|cleartext',
  'NotoColorEmojiLegacy|emoji|FreeType|COLRv1',
  'mlock\(|PAGE_SIZE|4096|getpagesize|sysconf|mmap\(',
  'System.load|System.loadLibrary|DexClassLoader|PathClassLoader|InMemoryDexClassLoader|loadDex|hotfix|plugin',
  'ContactsContract\.Data|ACCOUNT_NAME|ACCOUNT_TYPE|ACCOUNT_TYPE_AND_DATA_SET|READ_CONTACTS',
  'MessageQueue|Looper|mMessages|next\(|enqueueMessage|reflection|setAccessible',
  'QUERY_ALL_PACKAGES|getInstalledPackages|getInstalledApplications|queryIntentActivities|com.android.permission.GET_INSTALLED_APPS'
)

foreach ($pattern in $patterns) {
  Write-Host "`n==== $pattern ===="
  $codeFiles | Select-String -Pattern $pattern -CaseSensitive:$false |
    ForEach-Object { "$($_.Path):$($_.LineNumber): $($_.Line.Trim())" }
}

Get-ChildItem -Recurse -File -Include *.so,*.aar,*.jar |
  Where-Object { $_.FullName -notmatch '\\(build|\.gradle|\.idea|\.git)\\' } |
  ForEach-Object { $_.FullName }
```

Windows 注意事项：

- 如果执行机装了 Git for Windows，可以在 Git Bash 中直接使用 macOS/Linux 那组命令。
- 如果装了 WSL，可以在 WSL 项目路径中直接使用 macOS/Linux 那组命令。
- PowerShell 的 `Select-String` 对大型仓库会慢于 `rg`，但足够作为离线排查兜底。
- `zipalign`、`readelf`、`apkanalyzer` 等 Android 工具在 Windows 上需要从 Android SDK 或 NDK 目录调用，例如 `%ANDROID_HOME%\build-tools\<version>\zipalign.exe`、`%ANDROID_NDK_HOME%\toolchains\llvm\prebuilt\windows-x86_64\bin\llvm-readelf.exe`。

## P0：Android 17 all-apps 必查项

### R17-01 后台音频强化

- 当前 target 31 是否生效：是，Google 标注部分限制适用于所有应用。target 37+ 会更严格。
- 依据：Android 17 all apps 文档说明，后台音频播放、音频焦点请求、音量 API 会受到生命周期限制；无效生命周期中播放和音量变更可能静默失败，音频焦点返回 `AUDIOFOCUS_REQUEST_FAILED`。小米 Android 17 文档也将该项列为所有应用风险，并说明 Android 17 从 warning 模式进入 strict 强制模式。
- 静态排查：搜索 `requestAudioFocus`、`AudioTrack.play`、`MediaPlayer.start`、`ExoPlayer.play`、`adjustVolume`、`setStreamVolume`、后台 `Service`、`BroadcastReceiver`、`Worker`、定时任务中触发播放或调音量的代码。
- 动态验证：在 Android 17 真机/模拟器上，把应用退到后台、锁屏、切到最近任务外，再触发闹钟、语音播报、来电铃声、导航播报、IM 提醒音、下载完成音、投屏音频等场景；记录是否静默、是否拿不到焦点、是否有系统日志。
- 命中风险：后台播放依赖普通后台进程、普通 Worker、普通 Service 或广播直接拉起音频。
- 修复建议：确认是否属于用户明确发起；必要时改为合规前台服务、媒体会话、通知入口或用户可见 Activity 流程。target 31 下也应减少后台直接调音量 API。

### R17-02 IME 旋转后可见性不再自动恢复

- 当前 target 31 是否生效：是。
- 依据：Android 17 all apps 文档说明，配置变更如旋转且应用未自行处理时，系统不再恢复之前的 IME 可见性；需要通过 `windowSoftInputMode=stateAlwaysVisible` 或在 `onCreate/onConfigurationChanged` 显式请求键盘。
- 静态排查：搜索输入页、登录页、搜索页、聊天页、表单页中的 `windowSoftInputMode`、`showSoftInput`、`configChanges`、Compose focus requester、Dialog/BottomSheet 输入框。
- 动态验证：在输入框聚焦且键盘打开时旋转屏幕、折叠/展开设备、分屏切换，确认键盘是否按业务预期保持显示。
- 命中风险：业务依赖旋转后键盘仍显示，但没有显式请求。
- 修复建议：在关键输入页按业务预期明确控制 IME 显示；避免用延时 hack，优先绑定生命周期和焦点状态。

### R17-03 触控板 pointer capture 默认相对事件

- 当前 target 31 是否生效：是。
- 依据：Android 17 all apps 文档说明，调用 `View.requestPointerCapture()` 后，触控板默认像鼠标一样产生相对移动/滚轮事件；需要绝对坐标时应请求 absolute 模式。
- 静态排查：搜索 `requestPointerCapture`、`onCapturedPointerEvent`、游戏/远控/云桌面/地图/绘图/视频剪辑组件。
- 动态验证：外接触控板或 Chromebook/平板键盘触控板，测试拖拽、缩放、画布定位、远程桌面鼠标同步。
- 命中风险：代码把 pointer capture 下的触控板事件当作绝对触摸坐标。
- 修复建议：如果业务需要绝对坐标，迁移到 Android 17 新模式；否则按相对移动适配。

### R17-04 Bluetooth bond loss 自动重新配对

- 当前 target 31 是否生效：是。
- 依据：Android 17 all apps 文档说明，系统会尝试在后台恢复蓝牙 bond loss；`ACTION_PAIRING_REQUEST` 增加 `EXTRA_PAIRING_CONTEXT`，`ACTION_KEY_MISSING` 仅在自动恢复失败后广播。
- 静态排查：搜索 `ACTION_PAIRING_REQUEST`、`ACTION_KEY_MISSING`、`BluetoothDevice`、蓝牙配件 SDK、BLE/RFCOMM 连接状态机。
- 动态验证：删除外设 bond 信息、系统设置中取消配对、重连外设，观察 app 是否误判断连、重复弹窗、重复清除本地设备状态。
- 命中风险：业务依赖 `ACTION_KEY_MISSING` 立即触发错误恢复；或无法识别系统自动重配对流程。
- 修复建议：调整蓝牙状态机，区分系统自动恢复、用户主动解绑、恢复失败三类状态。

### R17-05 Keystore 每应用 key 数量限制

- 当前 target 31 是否生效：是，但额度为 200,000；target 37+ 非系统应用额度为 50,000。
- 依据：Android 17 all apps 文档说明系统限制每个应用拥有的 Android Keystore key 数量；超过会抛 `KeyStoreException`。
- 静态排查：搜索 `KeyStore`、`KeyGenerator`、`KeyPairGenerator`、`MasterKey`、每用户/每会话/每文件生成密钥逻辑。
- 动态验证：检查线上 key 命名规则、是否存在无限增长、是否有清理；低风险项目也应输出“不超过数量级”的证据。
- 命中风险：按消息、文件、会话、登录次数无限制创建硬件密钥。
- 修复建议：复用 key、引入生命周期清理、限制异常重试。

### R17-06 明文网络配置迁移预警

- 当前 target 31 是否生效：当前仍是预警，但应排查。
- 依据：Android 17 all apps 文档说明未来计划弃用 `usesCleartextTraffic`，需要 HTTP 明文连接的应用应迁移到 Network Security Configuration。
- 静态排查：搜索 `usesCleartextTraffic`、`networkSecurityConfig`、`http://`、WebView 加载、下载、埋点、广告、测试环境域名。
- 动态验证：Android 17 上测试登录、配置拉取、WebView、下载、地图、支付、广告、推送回执等所有网络入口。
- 命中风险：只用全局 `usesCleartextTraffic=true`，没有按域名配置；或生产代码仍访问 HTTP。
- 修复建议：能改 HTTPS 的改 HTTPS；确需 HTTP 的域名写入 Network Security Configuration，并区分 debug/release。

### R17-07 隐式 URI grant 未来收紧预警

- 当前 target 31 是否生效：Android 17 当前为预告，Android 18 计划改变。
- 依据：Android 17 all apps 文档建议不要依赖 `SEND`、`SEND_MULTIPLE`、`IMAGE_CAPTURE` 的系统自动 URI 读写授权，应显式授予相关 URI 权限。
- 静态排查：搜索 `ACTION_SEND`、`ACTION_SEND_MULTIPLE`、`ACTION_IMAGE_CAPTURE`、`FileProvider`、`FLAG_GRANT_READ_URI_PERMISSION`、`FLAG_GRANT_WRITE_URI_PERMISSION`、`ClipData`。
- 动态验证：分享图片/文件、拍照返回、调用三方编辑器、系统相册、聊天分享。
- 命中风险：Intent 带 URI 但没有显式 grant flag，或多 URI 未放入 ClipData。
- 修复建议：显式添加 grant flags；多文件场景使用 ClipData 并覆盖所有 URI。

## P0：Android 15/16 累积 all-apps 高风险

### R15-01 16KB page size / native so 兼容性

- 当前 target 31 是否生效：是。与 target 无关，取决于设备 page size 和 APK/native so 对齐。
- 依据：Google Android 15 all apps 与 16KB page size 指南说明，如果应用直接或间接使用 NDK/native SDK，需要重建以支持 16KB 设备；不重编译的应用未来在 16KB 设备上可能无法运行。小米 Android 15/16 指南也强调国内厂商最终会跟随，建议适配。
- 静态排查：检查 APK/AAB、`jniLibs`、AAR、加固壳、音视频、地图、IM、OCR、人脸、支付风控、游戏引擎、WebRTC、数据库加密等 SDK 是否带 `.so`。
- 命令：

```bash
find . -name "*.so" -o -name "*.aar"
zipalign -c -P 16 -v 4 app-release.apk
readelf -l libxxx.so | grep LOAD
```

Windows PowerShell：

```powershell
Get-ChildItem -Recurse -File -Include *.so,*.aar | ForEach-Object { $_.FullName }
& "$env:ANDROID_HOME\build-tools\<version>\zipalign.exe" -c -P 16 -v 4 app-release.apk
& "$env:ANDROID_NDK_HOME\toolchains\llvm\prebuilt\windows-x86_64\bin\llvm-readelf.exe" -l libxxx.so | Select-String "LOAD"
```

- 动态验证：在 16KB page size 模拟器或支持 16KB 开发者选项的 Pixel/厂商云真机上启动冷启动、登录、音视频、支付、扫码、地图、推送、WebView、加固后包。
- 命中风险：存在 `.so` 但 AGP/NDK/预编译 SDK 不明确支持 16KB；加固后包未验证；`PAGE_SIZE`/`4096`/`mmap` 硬编码。
- 修复建议：升级到支持 16KB 的 AGP/NDK；替换不支持的三方 SDK；重新加固并验证最终分发包。

### R15-02 force-stop 后 PendingIntent 和 widget 取消

- 当前 target 31 是否生效：是。
- 依据：Android 15 all apps 文档说明应用进入 stopped state 时系统取消所有 PendingIntent；用户将应用移出 stopped state 后才发送 `ACTION_BOOT_COMPLETED` 供重新注册；widget 会灰显直到用户启动应用。小米 Android 15 文档同样强调厂商对 `ACTION_BOOT_COMPLETED` 可能有额外管控。
- 静态排查：搜索 `PendingIntent`、`AlarmManager`、`AppWidgetProvider`、定时提醒、日程、闹钟、推送兜底、下载续传、保活。
- 动态验证：设置提醒/闹钟/widget，执行 `adb shell am force-stop <pkg>`，再直接启动或通过 widget/分享间接启动，确认是否重新注册。
- 命中风险：仅在首次安装/开机广播注册提醒；force-stop 后没有恢复路径。
- 修复建议：在用户重新进入关键页面、Application 初始化或 boot completed 后幂等重建 PendingIntent。

### R16-01 JobScheduler / WorkManager 配额优化

- 当前 target 31 是否生效：是。
- 依据：Android 16 all apps 文档说明普通和 expedited job 运行配额会受 standby bucket、top state 后继续运行、与 foreground service 并发执行影响；WorkManager、JobScheduler、DownloadManager 都受影响。
- 静态排查：搜索 `WorkManager`、`JobScheduler`、`DownloadManager`、`CoroutineWorker`、长耗时同步、上传下载、日志回传、数据库迁移。
- 动态验证：设置不同 standby bucket，后台执行同步/下载/上传，记录 `WorkInfo.getStopReason()` 或 `JobParameters.getStopReason()`。
- 命中风险：把长任务拆成普通 Worker 且依赖后台持续运行；FGS 同时跑 Job 规避限制。
- 修复建议：用户明确触发的数据传输用 user-initiated data transfer job 或前台可见流程；后台任务支持断点和重试。

### R16-02 `setImportantWhileForeground` 完全失效

- 当前 target 31 是否生效：是。
- 依据：Android 16 all apps 文档说明 `JobInfo.Builder#setImportantWhileForeground(boolean)` 从 Android 16 起调用会被忽略，`isImportantWhileForeground()` 返回 false。
- 静态排查：搜索 `setImportantWhileForeground`。
- 动态验证：相关 Job 在前台启动后退后台，观察是否仍按配额停止。
- 命中风险：依赖该 API 提升后台 Job 优先级。
- 修复建议：删除依赖，改用合规任务类型或用户可见流程。

### R16-03 有序广播优先级不再跨进程全局生效

- 当前 target 31 是否生效：是。
- 依据：Android 16 all apps 文档说明 `android:priority` / `IntentFilter#setPriority()` 只保证同一应用进程内，不保证跨进程全局顺序。
- 静态排查：搜索 `android:priority`、`setPriority`、多进程 receiver、短信/推送/安装/网络变化/自定义 ordered broadcast。
- 动态验证：多进程、多应用、厂商推送环境下观察接收顺序。
- 命中风险：业务依赖高优先级 receiver 先于其他进程处理并修改结果。
- 修复建议：跨进程协调改为显式 IPC、ContentProvider、服务绑定或后端协议。

### R16-04 ART 内部结构与非 SDK 依赖

- 当前 target 31 是否生效：是，且 ART 可通过 Google Play System Update 下发到 Android 12+。
- 依据：Android 16 all apps 文档说明依赖 ART 内部结构或 non-SDK interfaces 的库和代码可能在 Android 16 或 ART 模块更新后不工作。
- 静态排查：搜索 `dalvik.system`、`libart`、`Unsafe`、反射隐藏 API、热修复、插件化、加固、AOP、Hook、Xposed、字节码插桩。
- 动态验证：Android 17 上覆盖冷启动、热修复加载、插件加载、加固后启动、WebView、多进程、崩溃捕获。
- 命中风险：反射 ART 私有字段、修改 ClassLoader/DexPathList、native hook ART。
- 修复建议：升级热修复/加固/插件框架；替换为公开 API；要求 SDK 厂商给出 Android 17 兼容证明。

## P1：Android 14/15 其他累积风险

### R14-01 exact alarm 权限默认拒绝

- 当前 target 31 是否生效：部分生效。Android 14 起新安装且 target 33+ 多数应用不再预授予；当前 target 31 通常不触发该规则，但设备迁移、厂商策略和未来 target 升级仍需检查。
- 依据：Android 14 all apps 文档说明 `SCHEDULE_EXACT_ALARM` 对多数新安装 target 33+ 应用默认 denied。
- 静态排查：`AlarmManager.setExact*`、`canScheduleExactAlarms`、`ACTION_REQUEST_SCHEDULE_EXACT_ALARM`。
- 动态验证：Android 17 新安装和覆盖安装后，检查精确提醒、闹钟、日程。
- 输出要求：当前 target 31 标为“观察项”，除非业务已实际失败。

### R14-02 cached app 后台工作被强约束

- 当前 target 31 是否生效：是。
- 依据：Android 14 all apps 文档说明 app 进入 cached state 后，`Activity.onStop()` 返回后的后台工作不可靠，系统会阻止后台工作直到有活跃组件。
- 静态排查：`Activity.onStop/onPause` 后启动线程、协程、Handler、网络、数据库写入、上传埋点。
- 动态验证：退后台后立刻执行长任务，观察是否中断或延迟。
- 命中风险：把保存草稿、上传、支付轮询、埋点刷新放在 Activity stop 后裸线程执行。
- 修复建议：关键任务移入生命周期明确的 WorkManager/Service/前台可见流程。

### R14-03 前台服务 ongoing 通知可被用户移除

- 当前 target 31 是否生效：是。
- 依据：Android 14 all apps 文档说明用户可移除多数 `setOngoing(true)` 前台服务通知，锁屏、清除全部、CallStyle、媒体等场景例外。
- 静态排查：`setOngoing(true)`、`FLAG_ONGOING_EVENT`、前台服务通知入口。
- 动态验证：运行导航、下载、录音、连接设备、投屏等 FGS，用户滑掉通知后业务是否仍可恢复或提示。
- 修复建议：不要把通知不可移除作为唯一控制入口；提供应用内状态入口。

### R14-04 字体缩放 200%

- 当前 target 31 是否生效：是。
- 依据：Android 14 all apps 文档说明系统支持非线性字体缩放到 200%。
- 静态排查：固定高度文本、按钮、Dialog、Toast、自定义 View、单位 `dp` 写文字大小、`singleLine`。
- 动态验证：系统字体 200%、显示大小最大、横竖屏、折叠屏、多语言。
- 修复建议：使用 `sp`、约束布局、自适应高度，避免文字截断和按钮溢出。

### R15-03 OTP 通知和屏幕共享保护

- 当前 target 31 是否生效：是。
- 依据：Android 15 all apps 文档说明不受信任的 NotificationListenerService 不能读取 OTP 原文；屏幕共享时通知内容和敏感内容会被隐藏。
- 静态排查：`NotificationListenerService`、验证码自动读取、短信/通知验证码、`setPublicVersion`、录屏/投屏。
- 动态验证：验证码通知、录屏/投屏/会议共享时的登录、支付、验证码、密码输入。
- 命中风险：依赖通知监听读取 OTP；录屏共享时业务展示被系统隐藏导致流程异常。
- 修复建议：使用官方 SMS Retriever/User Consent、输入法/短信合规能力；为通知设置 public version。

### R15-04 direct/offload AudioTrack 资源竞争

- 当前 target 31 是否生效：是。
- 依据：Android 15 all apps 文档说明 direct/offload 播放资源达到限制时，系统可能使已有 direct/offload `AudioTrack` 失效。
- 静态排查：`AudioTrack`、ExoPlayer offload、HDMI、压缩音频直通、播放器 SDK。
- 动态验证：多个播放器/蓝牙/HDMI/后台音频并发，观察播放中断和恢复。
- 修复建议：监听 AudioTrack/播放器错误，自动降级到普通播放或提示重试。

### R15-05 Private Space 可见性和锁定

- 当前 target 31 是否生效：是。
- 依据：Android 15 all apps 文档说明 Private Space 是独立用户配置文件，锁定后其中应用停止且不能执行前后台活动；launcher/app store/医疗类应用有额外影响。
- 静态排查：多用户、工作资料、launcher、应用商店、健康医疗、推送提醒、账号多开。
- 动态验证：把应用安装/克隆到 Private Space，锁定后测试提醒、通知、账号状态、跨 profile 逻辑。
- 修复建议：不要假设非主用户都等于 work profile；关键医疗提醒需在用户教育和产品层规避。

### R15-06 PNG emoji legacy 字体移除

- 当前 target 31 是否生效：是。
- 依据：Android 15 all apps 文档说明 `NotoColorEmojiLegacy.ttf` 被移除，只保留 vector 字体。
- 静态排查：`NotoColorEmojiLegacy.ttf`、自研文本渲染、FreeType、弹幕/图片生成/聊天表情渲染。
- 动态验证：emoji 渲染、图片合成、分享海报、聊天列表。
- 修复建议：使用平台文本渲染或支持 COLRv1 的 FreeType。

## P1：厂商系统专项排查

### OEM-01 小米/澎湃 OS

- 依据：小米 Android 17 指南同步 Google Android 17 all-apps 和 target 37+ 项；小米 Android 15/16 指南强调 16KB page size、force-stop PendingIntent、云测设备和厂商对 `ACTION_BOOT_COMPLETED` 的管控。
- 排查项：
  - force-stop 后 `BOOT_COMPLETED` 是否能收到，是否被自启动/后台策略拦截。
  - 后台音频、后台下载、推送到达、闹钟、widget 恢复。
  - 应用列表权限：MIUI/澎湃系统对获取应用列表可能要求 `com.android.permission.GET_INSTALLED_APPS`，不需要时可声明 `do_not_need_get_installed_apps=true`。
  - 浮窗、小窗、悬浮球、无障碍、通知权限、自启动、后台弹出界面。
- 静态排查：`QUERY_ALL_PACKAGES`、`getInstalledPackages`、`GET_INSTALLED_APPS`、自启动引导、后台弹窗、悬浮窗权限。

### OEM-02 OPPO / ColorOS

- 依据：OPPO 已开放 Android 17 开发者预览版入口；历史 Android 15 适配公告要求开发者使用适配文档、云真机和预览包进行兼容性验证。
- 排查项：
  - ColorOS 后台保活、前台服务通知、后台启动 Activity、浮窗/小窗、通知权限、应用自启动。
  - Android 17 预览版/正式版上三方 SDK、加固包、支付、扫码、相机、蓝牙、推送通道。
  - 厂商云真机和预览版不稳定时，不把单次系统崩溃直接归因到应用；需要交叉 Pixel/GSI/其他厂商验证。

### OEM-03 vivo / OriginOS

- 依据：vivo 已上线 Android 17 开发者预览版并开启适配支持；公开信息显示预览版存在指纹不可用、截屏不可用、部分三方应用闪退、部分小窗/Home 键异常等已知问题。
- 排查项：
  - 生物识别、截屏分享、小窗/多任务、推送、后台服务、权限弹窗。
  - 如果在 vivo Android 17 预览版复现崩溃，要同时在 Pixel/GSI 或其他正式程度更高的系统验证，区分系统预览版已知问题和应用问题。

## P2：Android 17 target 37+ 未来风险登记

这些项当前 `targetSdk=31` 通常不应阻断，但代码命中时要登记。

1. `ACCESS_LOCAL_NETWORK`：target 37+ 访问 LAN 需要运行时权限；target <37 通过 split permission 兼容。排查 mDNS/DNS-SD、UDP 广播、多播、局域网 Socket、投屏、智能家居、打印机。
2. ECH opportunistic：target 37+ TLS 可能启用 ECH；排查自定义网络栈、证书固定、代理、网关、SNI 依赖。
3. Certificate Transparency 默认开启：target 37+ 默认 CT；排查私有 CA、企业代理、证书固定。
4. Native DCL 只读：target 37+ `System.load()` 动态加载 native 文件必须只读；排查下载 so、插件、热更新。
5. `static final` 反射/JNI 修改禁止：target 37+ 修改会异常或崩溃；排查反射改常量、测试开关、Hook。
6. MessageQueue lock-free：target 37+ 反射 `MessageQueue` 私有字段/方法可能失效；排查 Looper/Handler Hook、卡顿监控、消息队列插桩。
7. Contacts Provider 2：target 37+ `ContactsContract.Data` 部分账号字段被限制，且无 `READ_CONTACTS` 时 SQL 更严格。
8. BluetoothSocket RFCOMM `read()`：target 37+ 断开时返回 `-1`；排查只靠 IOException 退出循环的蓝牙读线程。
9. 大屏方向/宽高比限制忽略：target 37+ 大屏 `sw>=600dp` 更强制；当前 target 31 作为折叠屏/平板体验风险登记。

## 动态验证矩阵

至少覆盖：

- Pixel 或 GSI Android 17：用于验证 AOSP/Google 平台行为。
- 小米/澎湃 OS Android 17 或云真机：验证厂商后台、权限、BOOT_COMPLETED、应用列表、16KB。
- OPPO/ColorOS Android 17 预览/云真机：验证小窗、后台、推送、加固、支付。
- vivo/OriginOS Android 17 预览/云真机：验证生物识别、小窗、截屏、三方闪退。
- 16KB page size 环境：只要 APK 内存在 native so 或加固壳，必须跑。

核心场景：

1. 冷启动、热启动、覆盖安装、卸载重装。
2. 登录、支付、扫码、相机、相册、文件分享、WebView。
3. 推送到达、通知点击、前台服务、后台任务、下载上传。
4. force-stop 后重新进入、开机后恢复、widget/闹钟/日程恢复。
5. 后台音频、音频焦点、音量控制、蓝牙音频。
6. 蓝牙配对、断连、重配对、RFCOMM/BLE 数据传输。
7. 横竖屏、分屏、小窗、折叠屏、平板、外接键盘/触控板。
8. 字体 200%、深色模式、系统语言切换、权限拒绝/二次拒绝。

## 另一个 Agent 的输出模板

请按以下格式输出排查结果：

```markdown
# Android 17 风险排查结果

## 项目基线

- compileSdkVersion:
- targetSdkVersion:
- minSdkVersion:
- AGP / Gradle / Kotlin / NDK:
- 是否有 native so:
- 是否加固:
- 主要第三方 SDK:

## 命中风险汇总

| ID | 优先级 | 状态 | 证据位置 | 影响场景 | 建议 |
| --- | --- | --- | --- | --- | --- |

## 详细风险

### Rxx-xx 标题

- 状态：已命中 / 未命中 / 需人工确认 / 不适用
- 证据：
- 依据：
- 影响：
- 验证方式：
- 建议修复：
- 是否当前 target 31 生效：

## 需要人工确认的问题

1.

## 需要真机验证的问题

1.

## 当前不阻断但未来 target 升级风险

1.
```

## 判定优先级

- P0：Android 17/15/16 all-apps 已生效且可能导致崩溃、静默失败、功能不可用、安装失败、核心业务中断。
- P1：已生效但通常影响特定场景、体验或后台可靠性。
- P2：当前 target 31 不生效，或属于未来 Android/target 升级预警。

## 注意事项

- 不要只检查源码 debug 包；最终上架/分发包、加固包、渠道包必须单独验证。
- 厂商预览版存在系统已知问题时，要用 Pixel/GSI 或另一家厂商交叉验证，避免误报。
- 所有“未命中”必须有搜索命令或文件范围作为证据。
- 所有“需人工确认”必须说明缺少什么信息，例如三方 SDK 版本、加固厂商兼容声明、云真机权限、目标设备清单。
