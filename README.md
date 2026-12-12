# 下载社交工作台

### [打开四平台下载页面 →](https://blake316026-byte.github.io/social-workspace-releases/)

- **[Mac 下载](https://github.com/blake316026-byte/social-workspace-releases/releases/download/v0.7.5/SocialWorkspace-0.7.5-macOS-universal.dmg)** — v0.7.5，macOS 14+，Apple 芯片 / Intel 通用
- **[Windows 下载](https://github.com/blake316026-byte/social-workspace-releases/releases/download/v0.7.5/SocialWorkspace-0.7.5-Windows-x64-Setup.exe)** — v0.7.5，Windows 10 / 11，64 位
- **[安卓客户端下载](https://github.com/blake316026-byte/social-workspace-releases/releases/download/v0.7.5/SocialWorkspace-0.7.5-Android.apk)** — v0.7.5，Android 8.0+，可覆盖安装
- **[iPhone 网页版 / PWA](https://samatayo.cyou/mobile/)** — v0.7.5，Safari 打开 → 分享 → 添加到主屏幕

v0.7.5 增加 WhatsApp 桌面语音的自动转写和翻译。打开旧会话，可补译桌面端仍能读取原音的语音。修复 Instagram 语音译文未显示的问题。安卓与 iPhone PWA 可显示电脑端已处理的同一条 WhatsApp 语音的转写和译文。

v0.7.4 支持参考同一聊天的最近一两句话及重译。

v0.7.3：电脑和手机在回复输入停顿约 400 毫秒后，开始用 Codex 预翻译。同一份草稿点击预览或发送时复用译文。安卓和 iPhone 客户端已更新页面。

Windows v0.7.2：修复点击「添加账号」后平台选项被聊天网页遮住的问题。现在可在顶部工具栏直接选择 WhatsApp 或 Instagram。

v0.7.1：修复断网、超时或后台短暂不可用时误退出登录的问题。保留当前账号与未发送草稿，恢复网络后自动重连；凭据真正过期、撤销或账号停用仍需重新登录。手机网页已同步更新，现有安卓安装包无需重装，点击页面“更新”即可。

v0.7.0：WhatsApp、Instagram 图片与语音同步；语音自动转写为原文并生成中文译文，已完成转写可加入会话总结。图片在手机页面内放大查看，顶部“更新”可重新加载新版。

使用管理员分配的账号和密码登录。电脑点击“添加”，选择 WhatsApp 或 Instagram，进入对应登录页。标签显示 WS / IG 和账号名，支持切换、消息提醒、排序、独立窗口及移除。手机普通版 WhatsApp 可继续使用。

打开具体聊天后，账号红标立即更新；点击账号或聊天列表不会清除其他未读消息。Android 保留键盘与输入区修复，允许截图；直接覆盖安装。iPhone 请用 Safari 打开新地址并重新添加到主屏幕。手机版首次打开新域名需要重新登录工作台，原有账号和已同步聊天保留。

[v0.7.5 更新记录与校验文件](https://github.com/blake316026-byte/social-workspace-releases/releases/tag/v0.7.5) · [v0.7.4 更新记录与校验文件](https://github.com/blake316026-byte/social-workspace-releases/releases/tag/v0.7.4) · [v0.7.3 更新记录与校验文件](https://github.com/blake316026-byte/social-workspace-releases/releases/tag/v0.7.3) · [Windows v0.7.2 更新记录与校验文件](https://github.com/blake316026-byte/social-workspace-releases/releases/tag/v0.7.2) · [查看 v0.7.1 更新记录与校验文件](https://github.com/blake316026-byte/social-workspace-releases/releases/tag/v0.7.1)

<details>
<summary>使用范围与验证说明</summary>

- 手机 Instagram 自动发现同一工作台用户已登录的电脑账号，聊天同步和发送需要对应电脑客户端保持运行。手机 WhatsApp 与桌面网页可能需要分别关联。
- 支持已同步文字聊天、自动翻译、可编辑回复预览、翻译并发送、中文总结及历史查询。图片和语音可同步，单条媒体上限12MB、语音最长3分钟；视频、通话与阅后即焚媒体请使用原平台；历史范围取决于已加载或同步的消息。
- 移除电脑标签需确认，只移除当前客户端的该账号入口；不会删除平台账号或已归档聊天。
- 社交语料按同事、账号和来源统计已归档文字，不代表完整平台历史；当前未启动训练。
- v0.7.0 已验证 Mac 上 WhatsApp、Instagram 的图片、语音原文与中文译文、语音会话总结；完整退出并重开后，登录、历史、译文和已生成总结可查询。同一最终版本重开未再次要求钥匙串授权。
- 用户已在手机实机确认图片可放大、WhatsApp 7 秒和 Instagram 13 秒语音可完整播放；手机网页重载后的历史与已保存中文总结已复核。iPhone 独立实机及本次安卓 APK 覆盖安装尚未另行验证。
- Windows 最终安装包通过构建、启动、登录门槛与服务连接检查；Windows 实机社交账号登录及媒体播放尚未核实。
- “已提交、等待送达”表示尚无可靠送达证据，不代表对方已经收到。
- 账号、语言和调用记录由管理后台统一管理。后台、聊天数据和 Codex 翻译由服务器运行；手机 Instagram 仍依赖对应电脑客户端保持运行。
- 安装包公开，源码私有；安装包不含管理员密码、Codex 凭据或社交账号登录资料。
- Mac / Windows 暂无商业签名/公证，可能出现系统来源提示。仅从本仓库下载并核对 SHA256 校验文件；不要关闭系统安全防护。
- 本项目与 Meta / WhatsApp / Instagram 无隶属关系。平台网页或协议更新可能影响连接及翻译适配。

</details>
