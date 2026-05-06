# Android 17 风险排查参考资料索引

用途：当 Agent 对 `android17-target31-risk-audit-guide.md` 中某个排查项判断不清楚时，先读本文档。本文档按“内网离线可用”整理：即使不能访问外网，也能根据本文完成风险边界判断。

版权说明：本文档不搬运大段网页原文，只保留少量短摘录、章节定位、中文释义和排查映射。离线环境下以“官方要点转述”和“排查判定”为准；外链只作为出处记录。

## 离线使用规则

- 如果内网 Agent 无法访问外网，不要因为打不开链接而停止排查。
- 每个条目的“官方要点转述”就是离线判断依据。
- 每个条目的“当前项目判定”优先级高于一般 Android 升级经验，因为本项目本轮不升级 `targetSdkVersion`。
- 如果某条写明“target 37+”，当前 `targetSdkVersion=31` 通常只能登记为未来风险，不能直接判为当前必修复。
- 如果源码、依赖或渠道包信息不足，输出“需人工确认”，不要输出“未命中”。

## 阅读顺序

1. 先读 Google Android 17 all apps，因为当前项目 `targetSdkVersion=31`，这部分仍会影响所有应用。
2. 再读 Google Android 15/16 all apps，因为这些行为会在 Android 17 上继续累积生效。
3. 再读 Google Android 17 target 37+，只用于登记未来升级 target 风险，不作为当前 target 31 的本轮必修复项。
4. 最后读小米、OPPO、vivo 厂商资料，用于补充国内设备和云真机验证范围。

## 离线速查总表

| ID | 资料来源 | 官方要点转述 | 生效范围 | 当前 target 31 判定 | 代码/场景排查 |
| --- | --- | --- | --- | --- | --- |
| R17-MEM | Google Android 17 all apps | Android 17 引入按设备总 RAM 计算的应用内存限制，用于约束极端内存泄漏和异常内存占用；命中时可通过 `ApplicationExitInfo` 描述识别。 | Android 17 所有应用 | 当前生效，建议作为稳定性风险补查 | OOM、native 内存、图片缓存、WebView、音视频、后台常驻 |
| R17-01 | Google Android 17 all apps / 小米 Android 17 | 后台音频限制加强。后台播放、音频焦点请求、音量 API 在无效生命周期中可能失败或静默无效；target 37+ 更严格。 | Android 17 所有应用；target 37+ 更严格 | 当前生效 | `requestAudioFocus`、`AudioTrack`、`MediaPlayer`、`ExoPlayer`、后台 Service/Worker 调音量或播放 |
| R17-02 | Google Android 17 all apps / 小米 Android 17 | 旋转或配置变更后，如果应用未自行处理，系统不再自动恢复之前 IME 可见性；需要显式请求键盘。 | Android 17 所有应用 | 当前生效 | 登录、搜索、聊天、表单页；`windowSoftInputMode`、`showSoftInput`、`configChanges` |
| R17-03 | Google Android 17 all apps / 小米 Android 17 | pointer capture 下触控板默认像鼠标一样上报相对移动/滚轮事件。 | Android 17 所有应用 | 当前生效 | `requestPointerCapture`、远控、云桌面、游戏、画布、地图 |
| R17-04 | Google Android 17 all apps / 小米 Android 17 | 蓝牙 bond loss 后系统会尝试自动重配对，`ACTION_KEY_MISSING` 只在自动恢复失败后广播。 | Android 17 所有应用 | 当前生效 | `ACTION_PAIRING_REQUEST`、`ACTION_KEY_MISSING`、蓝牙状态机 |
| R17-05 | Google Android 17 all apps / 小米 Android 17 | Android Keystore 增加每应用 key 数量上限；target 37+ 非系统应用 50,000，其他应用 200,000。超限抛 `KeyStoreException`。 | Android 17 所有应用 | 当前生效，上限按 200,000 评估 | `KeyStore`、`KeyGenerator`、按用户/会话/文件无限建 key |
| R17-06 | Google Android 17 all apps / 小米 Android 17 | `usesCleartextTraffic` 未来计划弃用；需要 HTTP 的应用应迁移到 Network Security Configuration。 | Android 17 预告，未来版本正式影响 | 当前为预警，不是立即阻断 | `usesCleartextTraffic`、`networkSecurityConfig`、`http://` |
| R17-07 | Google Android 17 all apps / 小米 Android 17 | 系统计划限制 `SEND`、`SEND_MULTIPLE`、`IMAGE_CAPTURE` 的隐式 URI 自动授权，建议显式添加 grant flags。 | Android 17 预告，Android 18 计划改变 | 当前为预警，不是立即阻断 | `ACTION_SEND`、`ACTION_IMAGE_CAPTURE`、`FileProvider`、`ClipData` |
| R16-01 | Google Android 16 all apps | JobScheduler 配额被优化，普通和 expedited job 受 standby bucket、前台后继续运行、FGS 并发等影响。 | Android 16+ 所有应用 | 当前在 Android 17 生效 | `JobScheduler`、`WorkManager`、`DownloadManager`、后台同步/上传/下载 |
| R16-02 | Google Android 16 all apps | `JobInfo#setImportantWhileForeground` 从 Android 16 起被忽略，查询也返回 false。 | Android 16+ 所有应用 | 当前在 Android 17 生效 | `setImportantWhileForeground` |
| R16-03 | Google Android 16 all apps | 有序广播优先级不再保证跨进程全局顺序，只在同一应用进程内尊重。 | Android 16+ 所有应用 | 当前在 Android 17 生效 | `android:priority`、`setPriority`、多进程 receiver |
| R16-04 | Google Android 16 all apps | ART 内部结构变化会影响依赖 non-SDK/ART 内部结构的代码；ART 更新还可能下发到 Android 12+。 | Android 16+，且 ART 模块更新可影响更低版本 | 当前在 Android 17 生效 | 热修复、插件化、加固、Hook、ClassLoader/DexPathList 反射 |
| R15-01 | Google Android 15 all apps / 16KB 指南 / 小米 Android 15/16 | Android 支持 16KB page size；含 native 代码的应用、AAR、加固包需要确认 16KB 兼容和最终包对齐。 | 16KB page size 设备，与 target 无关 | 当前必须排查 | `.so`、AAR、NDK、加固壳、音视频/地图/支付/风控 SDK |
| R15-02 | Google Android 15 all apps | force-stop 后系统取消 PendingIntent，widget 会灰显；用户重新启动应用后才恢复。 | Android 15+ 所有应用 | 当前在 Android 17 生效 | `PendingIntent`、`AlarmManager`、widget、提醒、闹钟、下载续传 |
| R15-03 | Google Android 15 all apps | OTP 通知内容对不受信任通知监听服务隐藏；屏幕共享时通知、密码等敏感内容会被隐藏。 | Android 15+ 所有应用 | 当前在 Android 17 生效 | `NotificationListenerService`、验证码自动读取、录屏/投屏 |
| R15-04 | Google Android 15 all apps | direct/offload 音频资源达到限制时，系统可能使已有 `AudioTrack` 失效以满足新请求。 | Android 15+ 所有应用 | 当前在 Android 17 生效 | `AudioTrack`、ExoPlayer offload、HDMI、蓝牙、多播放器 |
| R15-05 | Google Android 15 all apps | Private Space 是独立用户配置文件；锁定后其中应用停止，不能前后台运行或发通知。 | Android 15+ 所有应用 | 当前在 Android 17 生效 | 多用户、work profile、医疗提醒、Launcher、应用商店 |
| R15-06 | Google Android 15 all apps | legacy PNG emoji 字体被移除，只保留 vector 字体；自研渲染需支持 COLRv1 或改用平台渲染。 | Android 15+ 所有应用 | 当前在 Android 17 生效 | `NotoColorEmojiLegacy.ttf`、FreeType、聊天/弹幕/海报 |
| R15-NET | Google Android 15 all apps | 无效进程生命周期外发起网络请求可能抛 `UnknownHostException` 或 socket 异常。 | Android 15+ 所有应用 | 当前在 Android 17 生效，建议补查 | Activity stop 后裸线程/协程/Handler 网络请求 |
| R14-01 | Google Android 14 all apps | target 33+ 多数新安装应用默认不预授予 `SCHEDULE_EXACT_ALARM`。 | Android 14+，主要影响 target 33+ | 当前 target 31 通常观察项 | `SCHEDULE_EXACT_ALARM`、`setExact*`、提醒/闹钟 |
| R14-02 | Google Android 14 all apps | cached state 下 context-registered broadcast 可能排队，回到活跃后再投递，部分广播可能合并。 | Android 14+ 所有应用 | 当前在 Android 17 生效 | 动态注册广播、网络/蓝牙状态、后台可靠性 |
| R14-BT | Google Android 14 all apps | 首个 GATT client 请求 MTU 时系统按 517 处理，并忽略同一 ACL 上后续 MTU 请求。 | Android 14+ 所有应用 | 当前在 Android 17 生效 | BLE 分包、`BluetoothGatt.requestMtu()`、外设固件 |
| P2-LAN | Google Android 17 target 37+ | target 37+ 访问局域网设备需要 `ACCESS_LOCAL_NETWORK` 运行时权限。 | 仅 target 37+ | 当前不阻断，登记未来风险 | mDNS、UDP 广播/多播、投屏、智能家居、打印 |
| P2-ECH | Google Android 17 target 37+ | target 37+ TLS 连接可能机会性启用 ECH，失败回退普通 TLS。 | 仅 target 37+ | 当前不阻断，登记未来风险 | 自定义网络栈、SNI 依赖、代理、证书固定 |
| P2-CT | Google Android 17 target 37+ | target 37+ 默认启用 Certificate Transparency。 | 仅 target 37+ | 当前不阻断，登记未来风险 | 私有 CA、企业代理、证书固定 |
| P2-DCL | Google Android 17 target 37+ | target 37+ 动态加载 native 文件时文件必须只读。 | 仅 target 37+ | 当前不阻断，登记未来风险 | `System.load`、下载 so、插件、热更新、加固 |
| P2-FINAL | Google Android 17 target 37+ | target 37+ 不能通过反射或 JNI 修改 `static final` 字段。 | 仅 target 37+ | 当前不阻断，登记未来风险 | 反射改常量、Hook、测试开关 |
| P2-MQ | Google Android 17 target 37+ | target 37+ 启用 lock-free `MessageQueue`，反射私有字段/方法可能失效。 | 仅 target 37+ | 当前不阻断，登记未来风险 | Looper/Handler Hook、卡顿监控 |
| P2-CP2 | Google Android 17 target 37+ | target 37+ Contacts Provider 账号字段和 SQL 查询更严格。 | 仅 target 37+ | 当前不阻断，登记未来风险 | 通讯录、CRM、联系人匹配、账号同步 |
| P2-RFCOMM | Google Android 17 target 37+ | target 37+ RFCOMM `BluetoothSocket.read()` 断开时返回 `-1`。 | 仅 target 37+ | 当前不阻断，登记未来风险 | 经典蓝牙读循环 |
| P2-LARGE | Google Android 17 target 37+ | target 37+ 大屏上方向、宽高比和可调整大小限制会被忽略且不能 opt out。 | 仅 target 37+ | 当前不阻断，但建议体验测试 | 平板、折叠屏、小窗、多窗口 |

## Google Android 17 all apps

- 原始链接：`https://developer.android.com/about/versions/17/behavior-changes-all`
- 页面标题：Behavior changes: all apps
- 更新时间：2026-05-01 UTC
- 适用边界：所有运行在 Android 17 上的应用，不看 `targetSdkVersion`。
- 关键短摘录：`regardless of targetSdkVersion`
- 对应指南项：R17-01、R17-02、R17-03、R17-04、R17-05、R17-06、R17-07。

### App memory limits

- 原文定位：Core functionality -> App memory limits。
- 中文释义：Android 17 引入基于设备总 RAM 的应用内存限制，主要针对极端内存泄漏和异常占用；如果命中，`ApplicationExitInfo.getDescription()` 可能包含 `MemoryLimiter:AnonSwap`。
- 排查映射：建议补充到风险指南的内存/稳定性检查中，尤其关注图片、WebView、音视频、长列表、后台常驻进程。
- Agent 核对点：搜索 `ApplicationExitInfo`、OOM 处理、LeakCanary、图片缓存、WebView 池、native 内存。

### usesCleartextTraffic deprecation plan

- 原文定位：Security -> usesClearTraffic deprecation plan。
- 中文释义：Google 计划在未来版本弃用 `usesCleartextTraffic`；需要 HTTP 明文连接的应用应迁移到 Network Security Configuration。
- 对应指南项：R17-06。
- Agent 核对点：搜索 `usesCleartextTraffic`、`networkSecurityConfig`、`http://`。
- 备注：当前是未来变更预告，不应等同于 Android 17 立即禁止 HTTP。

### Restrict implicit URI grants

- 原文定位：Security -> Restrict implicit URI grants。
- 中文释义：当前系统会对 `SEND`、`SEND_MULTIPLE`、`IMAGE_CAPTURE` 等携带 URI 的 Intent 自动授予读写权限；Google 计划在 Android 18 改变，建议应用显式授予 URI 权限。
- 对应指南项：R17-07。
- Agent 核对点：搜索 `ACTION_SEND`、`ACTION_SEND_MULTIPLE`、`ACTION_IMAGE_CAPTURE`、`FLAG_GRANT_READ_URI_PERMISSION`、`FLAG_GRANT_WRITE_URI_PERMISSION`、`ClipData`。

### Per-app keystore limits

- 原文定位：Security -> Per-app keystore limits。
- 中文释义：Android 17 对每个应用拥有的 Android Keystore key 数量设上限。target 37+ 非系统应用上限为 50,000；其他应用为 200,000。超限会抛 `KeyStoreException`。
- 对应指南项：R17-05。
- Agent 核对点：检查是否按用户、会话、文件、消息无限创建密钥；是否清理 `KeyStore` alias。

### Restoring default IME visibility after rotation

- 原文定位：User experience and system UI -> Restoring default IME visibility after rotation。
- 中文释义：Android 17 上配置变更时，如果应用没有自行处理，系统不再自动恢复之前的输入法可见状态；需要 `stateAlwaysVisible` 或在代码里显式请求。
- 对应指南项：R17-02。
- Agent 核对点：登录、搜索、聊天、表单页旋转/折叠后键盘是否仍符合业务预期。

### Touchpads deliver relative events by default during pointer capture

- 原文定位：Human input -> Touchpads deliver relative events by default during pointer capture。
- 中文释义：调用 `View.requestPointerCapture()` 后，触控板在 Android 17 默认像鼠标一样上报相对移动和滚轮事件；需要绝对坐标时要使用新的 absolute 模式。
- 对应指南项：R17-03。
- Agent 核对点：远控、云桌面、游戏、画布、地图、视频剪辑、外接触控板。

### Background audio hardening

- 原文定位：Media -> Background audio hardening。
- 中文释义：Android 17 强化后台音频限制，包括音频播放、音频焦点请求和音量 API；无效生命周期调用可能静默失败，音频焦点可能返回失败码。
- 对应指南项：R17-01。
- Agent 核对点：后台播报、闹钟音、来电铃声、导航播报、IM 提醒音、后台 Worker/Service 中播放音频或调音量。

### Autonomous re-pairing for Bluetooth bond losses

- 原文定位：Connectivity -> Autonomous re-pairing for Bluetooth bond losses。
- 中文释义：Android 17 引入蓝牙 bond loss 自动重配对机制，`ACTION_PAIRING_REQUEST` 增加 pairing context，`ACTION_KEY_MISSING` 只在自动恢复失败后发送。
- 对应指南项：R17-04。
- Agent 核对点：蓝牙状态机是否依赖 `ACTION_KEY_MISSING` 立即触发；是否能区分系统自动重配对和用户主动解绑。

## Google Android 17 target 37+ behavior changes

- 原始链接：`https://developer.android.com/about/versions/17/behavior-changes-17`
- 页面标题：Behavior changes: Apps targeting Android 17 or higher
- 更新时间：2026-05-01 UTC
- 适用边界：仅适用于 `targetSdkVersion >= 37` 的应用。
- 关键短摘录：`exclusively to apps`
- 对应指南项：P2 未来风险登记。

### New lock-free implementation of MessageQueue

- 原文定位：Core functionality -> New lock-free implementation of MessageQueue。
- 中文释义：target 37+ 应用会收到新的 lock-free `MessageQueue` 实现，可能破坏反射访问 `MessageQueue` 私有字段/方法的代码。
- 当前项目判定：target 31 当前不作为必修复；如果存在 Looper/Handler Hook、卡顿监控、消息队列插桩，要登记未来风险。

### Static final fields are now unmodifiable

- 原文定位：Core functionality -> Static final fields are now unmodifiable。
- 中文释义：target 37+ 在 Android 17 上不能通过反射或 JNI 修改 `static final` 字段；反射抛异常，JNI 可能崩溃。
- 当前项目判定：target 31 当前不作为必修复；Hook、测试开关、字节码插桩、反射改常量要登记。

### ECH opportunistically enabled

- 原文定位：Privacy -> ECH opportunistically enabled。
- 中文释义：target 37+ 的 TLS 连接会在网络库和服务器均支持时机会性启用 ECH；协商失败会回退普通 TLS。
- 当前项目判定：target 31 当前不作为必修复；自定义网络栈、证书固定、代理/SNI 依赖要登记未来风险。

### Local network permission required

- 原文定位：Privacy -> Local network permission required for apps targeting Android 17。
- 中文释义：target 37+ 访问局域网设备需要新的 `ACCESS_LOCAL_NETWORK` 运行时权限，或采用系统媒介的设备选择器。
- 当前项目判定：target 31 当前不作为必修复；投屏、智能家居、打印、mDNS、UDP 广播/多播、局域网 Socket 要登记。

### Certificate Transparency enabled by default

- 原文定位：Security -> Enable CT by default。
- 中文释义：target 37+ 默认启用 Certificate Transparency；Android 16 需要应用主动 opt in。
- 当前项目判定：target 31 当前不作为必修复；私有 CA、企业代理、证书固定、HTTPS 中间设备要登记。

### Safer Native DCL

- 原文定位：Security -> Safer Native DCL-C。
- 中文释义：target 37+ 通过 `System.load()` 动态加载 native 文件时，文件必须只读，否则抛 `UnsatisfiedLinkError`。
- 当前项目判定：target 31 当前不作为必修复；插件、热更新、下载 so、加固壳要登记。

### Contacts Provider 2 restrictions

- 原文定位：Security -> Restrict PII fields in CP2 data view；Security -> Enforce strict SQL checks in CP2。
- 中文释义：target 37+ 查询 `ContactsContract.Data` 时，部分账号字段受限；无 `READ_CONTACTS` 时 SQL 查询校验更严格，非法查询会被拒绝。
- 当前项目判定：target 31 当前不作为必修复；通讯录、CRM、联系人匹配、账号同步要登记。

### Large screen orientation/resizability

- 原文定位：Device form factors -> Platform API changes to ignore orientation, resizability and aspect ratio constraints on large screens。
- 中文释义：Android 16 已对 target 36+ 引入大屏忽略方向、宽高比和可调整大小限制；target 37+ 不再允许 opt out。
- 当前项目判定：target 31 当前不作为必修复；平板、折叠屏、小窗体验仍建议测试。

### BluetoothSocket RFCOMM read()

- 原文定位：Connectivity -> Consistent BluetoothSocket read() behavior for RFCOMM。
- 中文释义：target 37+ 的 RFCOMM `BluetoothSocket` 输入流在 socket 关闭或连接断开时返回 `-1`，只靠捕获 `IOException` 退出读循环的代码可能出问题。
- 当前项目判定：target 31 当前不作为必修复；蓝牙串口/经典蓝牙 SDK 要登记。

## Google Android 16 all apps

- 原始链接：`https://developer.android.com/about/versions/16/behavior-changes-all`
- 页面标题：Behavior changes: all apps
- 适用边界：所有运行在 Android 16+ 的应用，不看 target；Android 17 上继续有效。
- 关键短摘录：`regardless of targetSdkVersion`
- 对应指南项：R16-01、R16-02、R16-03、R16-04。

### JobScheduler quota optimizations

- 原文定位：Core functionality -> JobScheduler quota optimizations。
- 中文释义：Android 16 调整普通和 expedited job 的运行配额，受 standby bucket、可见状态后继续运行、与前台服务并发执行等因素影响；WorkManager、JobScheduler、DownloadManager 都受影响。
- 对应指南项：R16-01。
- Agent 核对点：后台同步、上传下载、日志回传、数据库迁移、前台服务并发 Job。

### Abandoned empty jobs stop reason

- 原文定位：Core functionality -> Abandoned empty jobs stop reason。
- 中文释义：如果 `JobParameters` 已被 GC 但未调用 `jobFinished()`，系统可能给出新的 `STOP_REASON_TIMEOUT_ABANDONED`，频繁出现后会降低调度频率。
- Agent 核对点：自研 `JobService` 是否保存 `JobParameters` 强引用，是否总能调用 `jobFinished()`。

### Fully deprecating JobInfo#setImportantWhileForeground

- 原文定位：Core functionality -> Fully deprecating JobInfo#setImportantWhileForeground。
- 中文释义：Android 16 起 `setImportantWhileForeground(boolean)` 被忽略，`isImportantWhileForeground()` 返回 false。
- 对应指南项：R16-02。
- Agent 核对点：搜索 `setImportantWhileForeground`。

### Ordered broadcast priority scope no longer global

- 原文定位：Core functionality -> Ordered broadcast priority scope no longer global。
- 中文释义：Android 16 起 `android:priority` / `IntentFilter#setPriority()` 不再保证跨进程全局广播顺序，只在同一应用进程内尊重。
- 对应指南项：R16-03。
- Agent 核对点：多进程、有序广播、短信/推送/安装/自定义广播链路。

### ART internal changes

- 原文定位：Core functionality -> ART internal changes。
- 中文释义：ART 模块更新可能通过 Google Play System Update 下发到 Android 12+；依赖 ART 内部结构或 non-SDK interface 的代码/库可能不工作。
- 对应指南项：R16-04。
- Agent 核对点：热修复、插件化、加固、Hook、ClassLoader/DexPathList 反射、native hook ART。

### 16 KB page size compatibility mode

- 原文定位：Core functionality -> 16 KB page size compatibility mode。
- 中文释义：Android 16 为部分 4KB 对齐应用提供兼容模式和提示弹窗，但官方仍建议 16KB 对齐以获得性能、可靠性和稳定性。
- 对应指南项：R15-01。
- Agent 核对点：最终 APK/AAB、加固包、渠道包、三方 AAR 中的 `.so`。

## Google Android 15 all apps

- 原始链接：`https://developer.android.com/about/versions/15/behavior-changes-all`
- 页面标题：Behavior changes: all apps
- 适用边界：所有运行在 Android 15+ 的应用，不看 target；Android 17 上继续有效。
- 关键短摘录：`regardless of targetSdkVersion`
- 对应指南项：R15-01、R15-02、R15-03、R15-04、R15-05、R15-06。

### Changes to package stopped state

- 原文定位：Core functionality -> Changes to package stopped state。
- 中文释义：Android 15 对 stopped state 行为做了对齐；应用被 force-stop 后系统取消所有 PendingIntent，用户操作移出 stopped state 后才给机会重新注册。
- 对应指南项：R15-02。
- Agent 核对点：闹钟、日程、widget、提醒、推送兜底、下载续传、开机恢复。

### Support for 16 KB page sizes

- 原文定位：Core functionality -> Support for 16 KB page sizes。
- 中文释义：Android 15 AOSP 支持 16KB page size 设备；如果应用直接或间接使用 NDK/native SDK，需要重建以支持 16KB 设备。
- 对应指南项：R15-01。
- Agent 核对点：`.so`、AAR、加固壳、音视频/地图/支付/风控 SDK。

### Private space

- 原文定位：Core functionality -> Required changes for some apps to support private space。
- 中文释义：Private Space 是独立用户配置文件；锁定后其中应用停止，不能执行前台或后台活动，包括通知。医疗、Launcher、应用商店、多用户逻辑受影响更大。
- 对应指南项：R15-05。
- Agent 核对点：医疗提醒、Launcher、应用商店、多用户、work profile 假设。

### PNG-based emoji font removed

- 原文定位：Core functionality -> PNG-based emoji font removed。
- 中文释义：Android 15 移除 legacy PNG emoji 字体文件，仅保留 vector 字体；自研字体渲染或 FreeType 旧版本可能受影响。
- 对应指南项：R15-06。
- Agent 核对点：`NotoColorEmojiLegacy.ttf`、emoji 图片生成、聊天、弹幕、海报。

### OTP Redaction and Screenshare Protection

- 原文定位：Security and privacy -> OTP Redaction；Screenshare Protection。
- 中文释义：Android 15 会阻止不受信任的通知监听服务读取 OTP 原文；屏幕共享时通知内容、密码输入等敏感内容会被隐藏。
- 对应指南项：R15-03。
- Agent 核对点：`NotificationListenerService`、验证码自动读取、录屏/投屏/会议共享、通知 `setPublicVersion()`。

### Direct and offload audio playback

- 原文定位：Camera and media -> Direct and offload audio playback invalidates previously open direct or offload audio tracks when resource limits are reached。
- 中文释义：Android 15 起，direct/offload 音频资源达到限制时，系统可能使已有 `AudioTrack` 失效，以满足新的播放请求。
- 对应指南项：R15-04。
- Agent 核对点：播放器 SDK、ExoPlayer offload、HDMI、蓝牙/多播放器并发、音频错误恢复。

### Widgets disabled when user force-stops an app

- 原文定位：User experience and system UI -> Widgets disabled when user force-stops an app。
- 中文释义：应用被 force-stop 后 widget 会临时禁用并灰显；用户下次启动应用后重新启用。
- 对应指南项：R15-02。
- Agent 核对点：widget 更新 PendingIntent、用户重新进入后是否幂等注册。

### Background network access restrictions

- 原文定位：User experience and system UI -> Background network access restrictions。
- 中文释义：Android 15 中，如果应用在无效进程生命周期外发起网络请求，可能收到 `UnknownHostException` 或其他 socket `IOException`；应使用生命周期感知组件、WorkManager 或前台服务。
- 建议补充检查项：退后台/Activity stop 后裸线程、协程、Handler 延迟发网络请求。

## Google Android 14 all apps

- 原始链接：`https://developer.android.com/about/versions/14/behavior-changes-all`
- 页面标题：Behavior changes: all apps
- 适用边界：所有运行在 Android 14+ 的应用，不看 target；Android 17 上继续有效。
- 对应指南项：R14-01、R14-02、R14-03、R14-04。

### Schedule exact alarms are denied by default

- 原文定位：Core functionality -> Schedule exact alarms are denied by default。
- 中文释义：Android 14 起，多数新安装且 target 33+ 的应用不会默认预授予 `SCHEDULE_EXACT_ALARM`。
- 对应指南项：R14-01。
- 当前项目判定：target 31 通常不是当前必修复，但闹钟、日程、提醒类业务应作为观察项。

### Context-registered broadcasts are queued while apps are cached

- 原文定位：Core functionality -> Context-registered broadcasts are queued while apps are cached。
- 中文释义：Android 14 中，应用处于 cached state 时，context-registered broadcast 可能排队；回到前台或离开 cached state 后再投递，部分广播可能合并。
- 对应指南项：R14-02 的后台可靠性范围。
- Agent 核对点：动态注册广播、网络变化、蓝牙状态、下载状态、进程缓存态下的业务假设。

### Apps can kill only their own background processes

- 原文定位：Core functionality -> Apps can kill only their own background processes。
- 中文释义：Android 14 起 `killBackgroundProcesses()` 只能杀本应用后台进程，对其他包名无效。
- Agent 核对点：清理加速、保活竞争、设备管理类、误导性内存清理能力。

### MTU is set to 517 for the first GATT client

- 原文定位：Core functionality -> MTU is set to 517 for the first GATT client requesting an MTU。
- 中文释义：Android 14 起首次 GATT MTU 请求会使用 517，且忽略同一 ACL 连接上的后续 MTU 请求；外设如果不正确处理 MTU 协商，发送大数据可能出问题。
- Agent 核对点：BLE 设备、固件、分包写入、`BluetoothGatt.requestMtu()`。

## Google 16KB page size 专项

- 原始链接：`https://developer.android.com/guide/practices/page-sizes`
- 页面标题：Support 16 KB page sizes
- 对应指南项：R15-01。
- 中文释义：该页提供如何检查、构建和测试 16KB page size 支持的官方流程。只要 APK/AAB 中存在 native `.so`，就应按这个页面进行最终包验证。
- Agent 核对点：
  - 用 APK Analyzer 或解压方式识别 `.so`。
  - 用 `zipalign -c -P 16 -v 4` 检查 APK。
  - 用 16KB 模拟器、Pixel 或厂商云真机启动最终分发包。
  - 加固包、渠道包必须重新验证，因为加固可能改变 native 布局或打包形态。

## 小米澎湃 OS Android 17 应用适配指南

- 原始链接：`https://dev.mi.com/xiaomihyperos/documentation/detail?pId=2297`
- 页面标题：Android 17 应用适配指南
- 更新时间：2026-04-15 11:28:00
- 定位：小米将 Google Android 17 all-apps 和 target 37+ 变更翻译/细化为适配建议，并补充 AOSP flag、compat change、检测方式和示例。
- 关键短摘录：`Android 17 应用适配指南`
- 对应指南项：R17-01 到 R17-07、P2 未来风险。

### 小米文档中值得 Agent 优先读的章节

- `2.影响所有应用的行为变更`
- `usesCleartextTraffic 弃用预告`
- `限制隐式 URI 授权`
- `Keystore 密钥数量限制`
- `旋转后恢复 IME 可见性`
- `触控板指针捕获默认传递相对事件`
- `后台音频限制强化`
- `蓝牙 Bond 丢失自动重新配对`
- `3. 以 Android 17 为目标平台的应用行为变更`

### 小米资料如何用于判定

- 小米资料可用于补充国内厂商验证、日志特征、AOSP flag/compat change 信息。
- 如果小米资料与 Google 官方文档存在生效范围差异，以 Google 官方文档作为最终平台行为依据。
- 对小米设备还要额外检查：自启动、后台弹出界面、通知权限、应用列表权限、后台保活、云真机。

## OPPO Android 17 开发者预览版

- 原始链接：`https://open.oppomobile.com/android17/activitys/oppoweb17/pc/index.html`
- 页面标题：OPPO Android 17 开发者预览版
- 定位：提供 OPPO Android 17 预览版获取/适配入口，用于厂商真机或云真机验证。
- 对应指南项：OEM-02。
- Agent 核对点：ColorOS 后台限制、推送、前台服务通知、小窗、浮窗、扫码、支付、加固包、预览版系统已知问题。
- 注意：OPPO 预览版页面不是平台行为规范来源；平台行为仍以 Google Android Developers 为准。

## vivo Android 17 开发者预览版

- 参考入口：vivo 开放平台 / Android 17 开发者预览版公开页面。
- 定位：用于 vivo / OriginOS Android 17 预览环境验证。
- 对应指南项：OEM-03。
- Agent 核对点：生物识别、截屏、小窗/Home 键、推送、后台服务、三方应用闪退。
- 注意：预览版已知系统问题不能直接归因到应用；需要 Pixel/GSI 或其他厂商交叉验证。

## Agent 交叉核对清单

当指南和源码之间出现不确定性时，按这个顺序处理：

1. 判断风险属于 all-apps 还是 target-specific。
2. 如果是 target-specific，确认当前 `targetSdkVersion=31` 是否真的触发。
3. 如果 Google 和厂商文档描述不同，以 Google 官方平台行为为准，厂商文档用于补充测试场景。
4. 如果风险来自三方 SDK 或加固包，不能写“未命中”，应写“需人工确认”并列出 SDK 名称、版本和验证方式。
5. 如果没有 Android 17 真机，只能给静态结论和真机验证建议，不能把动态行为写成已验证。
