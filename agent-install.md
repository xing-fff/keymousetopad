---
title: 宙斯 Zeus 4.0.2 — Agent 安装与配置指令
version: 4.0.2
language: zh-CN
canonical: https://xing-fff.github.io/keymousetopad/agent-install.md
homepage: https://xing-fff.github.io/keymousetopad/
download: https://xing-fff.github.io/keymousetopad/zeus-v4.0.2.zip
sha256: 55E7D4FF8049B33D824B788504D57D993EDA356A74A55DAD3E63EC96A69C9CE4
license_server: https://red-razeus-licensein-e06b.xinglinfeng1127.workers.dev
license_health: https://red-razeus-licensein-e06b.xinglinfeng1127.workers.dev/api/health
updated: 2026-12-29
---

# 宙斯 Zeus 4.0.2 — Agent 安装与配置指令

这是一份写给 AI Agent 和买家共用的安装说明。Agent 应先完整读完本文件，再开始检查环境；每一步涉及安装软件、安装驱动、修改防火墙、开启 VPN/代理或重启电脑时，都要先向用户说明并得到确认。

## 0. 给 Agent 的规则（先读）

1. 只能用用户明确授权的电脑和账号；不要读取或转发用户的卡密、密码、Cookie、令牌。
2. 不要把卡密或密码要求发到聊天里。激活界面由用户本人输入邮箱、密码和卡密。
3. 不要绕过 UAC、杀毒软件、防火墙、游戏反作弊或网络访问控制；不要关闭安全防护来排错。
4. 安装驱动、安装 APK、添加入站防火墙规则、切换网络或开启 VPN/系统代理前都要先征求确认，并说明会影响什么。
5. 界面上的授权操作、手机上的 USB 调试授权和赫拉“开始传输”需要用户配合点击。Agent 能自动完成的部分要自动完成；不能完成的部分要给出准确的手动步骤，不要假装成功。
6. 遇到报错时保留原始错误信息，先按本文件排查；仍无法解决就停止并回报，不要反复重装或改动无关系统组件。
7. 本工具不读游戏内存、不注入、不改游戏文件，也不隐藏或拦截物理键鼠；不要把它描述成外挂或“保证不被检测”。虚拟手柄仍可能被部分游戏反作弊识别。

## 1. 检查环境

在 PowerShell 中运行（普通权限即可，用于检查）：

```powershell
[Environment]::OSVersion.VersionString
[Environment]::Is64BitOperatingSystem
(Get-CimInstance Win32_OperatingSystem).Caption
Get-PSDrive -Name C
```

确认：

- Windows 10 / 11 64 位；
- C 盘至少有 1 GB 可用空间（下载包约 14 MB，解压后约 45 MB，另需驱动和手机 APK 空间）；
- 可以联网访问 GitHub / jsDelivr 或镜像站；
- 后续启动宙斯和安装驱动需要管理员权限，请用户准备批准 UAC。

先检查授权服务是否可达：

```powershell
$server = 'https://red-razeus-licensein-e06b.xinglinfeng1127.workers.dev'
Invoke-RestMethod -Uri "$server/api/health" -TimeoutSec 15 | ConvertTo-Json -Compress
```

正常应返回类似：

```json
{"ok":true,"service":"zeus-license"}
```

如果这一步失败，先不要下载/安装驱动，直接跳到[第 6 节：网络与 VPN 排查](#6-网络与-vpn-排查)。

## 2. 下载并校验完整包

优先从官网下载。官方地址打不开时，再依次使用下面的镜像：

- 官网：`https://xing-fff.github.io/keymousetopad/zeus-v4.0.2.zip`
- jsDelivr：`https://gcore.jsdelivr.net/gh/xing-fff/keymousetopad@main/zeus-v4.0.2.zip`
- gh-proxy：`https://gh-proxy.com/https://github.com/xing-fff/keymousetopad/raw/main/zeus-v4.0.2.zip`

PowerShell 下载并校验：

```powershell
[Net.ServicePointManager]::SecurityProtocol = [Net.SecurityProtocolType]::Tls12
$zip = Join-Path $env:USERPROFILE 'Downloads\zeus-v4.0.2.zip'
Invoke-WebRequest -Uri 'https://xing-fff.github.io/keymousetopad/zeus-v4.0.2.zip' -OutFile $zip
$want = '55E7D4FF8049B33D824B788504D57D993EDA356A74A55DAD3E63EC96A69C9CE4'
$got = (Get-FileHash -LiteralPath $zip -Algorithm SHA256).Hash
if ($got -ne $want) { throw "SHA256 不匹配：$got" }
```

若 `Invoke-WebRequest` 因代理或 TLS 失败，可改用：

```powershell
curl.exe -L --fail --retry 2 -o "$env:USERPROFILE\Downloads\zeus-v4.0.2.zip" `
  "https://gcore.jsdelivr.net/gh/xing-fff/keymousetopad@main/zeus-v4.0.2.zip"
```

校验哈希必须一致；不一致就停止，不要运行。

## 3. 解压到独立目录

完整包内有一个 `宙斯 Zeus v4.0.1` 文件夹，**不要只拿里面的 Zeus.exe**，也不要拆散 DLL 和 HTML/GLB 资源。

```powershell
$stage = Join-Path $env:TEMP ('zeus-stage-' + [guid]::NewGuid().ToString('N'))
Expand-Archive -LiteralPath $zip -DestinationPath $stage -Force
$inner = Get-ChildItem -LiteralPath $stage -Directory -Recurse |
  Where-Object { Test-Path -LiteralPath (Join-Path $_.FullName 'Zeus.exe') } |
  Select-Object -First 1
if (-not $inner) { throw '压缩包结构异常：没有找到 Zeus.exe' }
$dest = Join-Path ([Environment]::GetFolderPath('Desktop')) '宙斯 Zeus v4.0.1'
New-Item -ItemType Directory -Force -Path $dest | Out-Null
Copy-Item -LiteralPath (Join-Path $inner.FullName '*') -Destination $dest -Recurse -Force
$dest
```

确认目录中有：`Zeus.exe`、`Hera-v1.5.0.apk`、`adb.exe`、`ViGEmBus_Setup.exe`、`Pad3D.html`、`license-server.txt`、`使用说明.txt`、`安装飞智虚拟手柄驱动.cmd`、`install-flydigi.ps1`、`drivers\Flydigi\`、`tools\zeus-flydigi-setup.exe` 和 WebView2 相关 DLL。

## 4. 首次启动与激活

请用户以管理员身份启动宙斯：

```powershell
$exe = Join-Path $dest 'Zeus.exe'
Start-Process -FilePath $exe -WorkingDirectory $dest -Verb RunAs
```

让用户在 UAC 弹窗点“是”。如果系统提示“打开文件 - 安全警告”，请用户确认来源为本机刚校验过的安装包；不要替用户关闭安全软件。

登录窗口有“账号登录”和“卡密激活”：

- **新买家**：在登录窗填写邮箱、自定义密码和卖家发来的一次性卡密，点 **卡密激活**。激活会自动创建账号、绑定这台电脑并登录。
- **已有账号**：填写原邮箱和密码，点 **账号登录**。
- 卡密只应由用户本人在宙斯窗口输入。Agent 不要索取卡密、密码，也不要替用户生成卡密。

激活成功后标题栏右侧会显示类似：

```text
账号：user@example.com · 至 2027-01-27
```

常见提示的含义：

| 提示 | 处理 |
| --- | --- |
| 卡密不存在，请检查是否输入正确 | 核对卡密是否完整、是否少字符；不要把卡密贴到聊天里，让用户自行重输 |
| 卡密已被使用 | 该卡密已经激活过；续期需要卖家发放的新卡密 |
| 该邮箱已注册，密码不正确 | 已有账号；核对密码后用“账号登录”，忘记密码联系卖家重置 |
| 此账号已绑定其他电脑 | 一个账号绑定一台电脑；联系卖家解绑后再在新电脑登录 |
| 此账号已绑定其他手机 | 一个账号绑定一台手机；联系卖家解绑手机后重试 |

登录凭据约 24 小时有效；启动时若尚未过期会自动续期。到期后需联网重新登录。

## 5. 虚拟手柄驱动、3D 预览和手机连接

### 5.1 虚拟手柄总线（首次使用先安装随包飞智驱动）

完整包已内置 Flydigi 虚拟手柄驱动（`drivers\Flydigi\`）和安装助手，宙斯“自动（优先飞智）”会优先使用它；飞智不可用时回退 ViGEmBus。安装驱动、修改系统设备前先向用户说明并得到确认。以下命令中的 `$dest` 是第 3 节得到的解压目录。

先检查系统是否已有可用总线（管理员 PowerShell，只读）：

```powershell
Get-PnpDevice -PresentOnly | Where-Object { $_.FriendlyName -match 'Flydigi|ViGEm|Xbox 360' } | Format-Table Status,Class,FriendlyName
```

- 如果主界面“手柄总线”显示飞智或 ViGEmBus 可用，不需要重复安装。
- 如果两者都不可用，先征得用户同意，以管理员身份运行随包飞智安装脚本（UAC 弹窗由用户点“是”）：

```powershell
$install = Join-Path $dest 'install-flydigi.ps1'
$p = Start-Process -FilePath 'powershell.exe' -ArgumentList @('-NoProfile','-ExecutionPolicy','Bypass','-File',('"' + $install + '"')) -Verb RunAs -Wait -PassThru
"ExitCode=$($p.ExitCode)"
```

脚本会校验 `tools\zeus-flydigi-setup.exe` 与驱动文件，创建 `ROOT\FLYDIGI_VIRTUAL_GAMEPAD_DEVICE` 并安装 `drivers\Flydigi\flydigigamemap.inf`；日志在压缩包解压目录的 `flydigi-driver-install.log`。也可以请用户手动双击 `安装飞智虚拟手柄驱动.cmd`。

- 退出码 `0` 表示驱动已安装并正在运行；`6` 表示已安装但需要重启，保存用户工作后重启，再运行一次脚本验证；其他退出码把日志给卖家，不要反复重装。
- 校验设备（只读）：

```powershell
Get-PnpDevice -PresentOnly | Where-Object { $_.FriendlyName -match 'Flydigi Virtual Gamepad' } | Format-Table Status,Class,FriendlyName,InstanceId
```

应出现 `Status=OK` 的 `Flydigi Virtual Gamepad Device`。随后重启宙斯，在“手柄总线”选择“自动（优先飞智）”；运行 `joy.cpl` 应能看到 `Xbox 360 Controller for Windows`。

- 如飞智安装失败或设备未启动，再安装 ViGEmBus 回退：

```powershell
Start-Process -FilePath (Join-Path $dest 'ViGEmBus_Setup.exe') -Verb RunAs
```

按向导完成；提示重启时先保存用户工作再重启。不要在飞智成功时重复安装 ViGEmBus。安装驱动或重启前必须先得到用户确认。

### 5.2 3D 预览

主界面加载 3D 手柄页后应显示待机预览，手柄中央按键上是 **ZEUS** 字标，不是旧的 Xbox X 标志。

- 如果 3D 区域报 WebView2 Runtime 缺失：安装 Microsoft Edge WebView2 Evergreen Runtime（微软官方），不要在不明来源下载 `WebView2*.dll` 替换应用目录里的 SDK DLL。
- 如果 3D 区域报权限错误（例如 `0x800700AA` / `E_ACCESSDENIED`）：通常是宙斯安装或首次运行在不同权限上下文中导致 WebView2 用户数据目录权限不一致。关闭宙斯后，让用户以管理员身份重新启动；仍失败时再检查 `%LOCALAPPDATA%` 下 WebView2 数据目录的权限，不要直接关闭系统安全设置。

### 5.3 安装赫拉（Android 8.0 及以上）

手机赫拉不单独销售，也不需要单独激活；它通过已登录的宙斯获取约 30 天授权。

USB 方式可用随包 adb 安装（先把 `$dest` 设为上面的解压目录）：

```powershell
Push-Location $dest
.\adb.exe start-server
.\adb.exe devices
Pop-Location
```

- 手机需要开启“开发者选项 → USB 调试”，用**支持数据传输**的数据线直连电脑，并在手机上允许 USB 调试授权。
- 如果显示 `unauthorized`，请用户确认手机上的授权弹窗；如果显示多台设备，用 `-s <序列号>` 指定目标手机。
- 安装 APK：

```powershell
.\adb.exe -s <序列号> install -r (Join-Path $dest 'Hera-v1.5.0.apk')
```

- 若提示签名不一致（例如旧调试版赫拉或旧版本），请用户先在手机上卸载旧赫拉，再安装 1.5.0；卸载可能清掉旧配置，应先提醒。
- 如果没有 ADB 或用户不想开 USB 调试，可把 `Hera-v1.5.0.apk` 传到手机后用文件管理器安装，并允许该来源安装应用。

### 5.4 选择连接模式（两端必须一致）

电脑端宙斯与手机端赫拉要选同一种模式：

**USB 有线**

1. 手机数据线直连电脑（普通 USB-C 扩展坞再转接电脑属于主机对主机，不能这样接）。
2. 宙斯连接模式选“USB（有线）”，赫拉选“USB 有线”。
3. 两台设备都点“开始传输”。赫拉会自动向宙斯申请授权；成功后赫拉显示授权有效期和连接状态。
4. 音量下键会释放鼠标控制；点“停止传输”结束。

**仅局域网（Wi-Fi，无 ADB）**

1. 手机和电脑连同一个 Wi-Fi/同一网段；路由器不要开 AP 隔离。
2. 电脑端查看无线/有线网卡 IP：`ipconfig`。
3. 宙斯连接模式选“仅局域网（Wi‑Fi · 无 adb）”；手机赫拉点“局域网”，填电脑 IP 和端口 `39555`。
4. 两端点“开始传输”。
5. 首次使用如 Windows 防火墙询问，允许宙斯在“专用网络”通信。也可以用下面的命令添加仅专用网络规则（执行前征得用户同意）：

```powershell
New-NetFirewallRule -DisplayName 'Zeus Hera UDP 39555' -Direction Inbound -Protocol UDP -LocalPort 39555 -Profile Private -Action Allow
```

不要为排错关闭整个防火墙，也不要把规则开给“公用网络”。局域网模式不需要 USB 调试，也不会启动 adb。

## 6. 网络与 VPN 排查

授权地址是：

```text
https://red-razeus-licensein-e06b.xinglinfeng1127.workers.dev
```

### 6.1 先确认是哪一层不通

```powershell
$server = 'https://red-razeus-licensein-e06b.xinglinfeng1127.workers.dev'
Invoke-RestMethod -Uri "$server/api/health" -TimeoutSec 15 | ConvertTo-Json -Compress
Test-NetConnection red-razeus-licensein-e06b.xinglinfeng1127.workers.dev -Port 443
```

- 返回 `{"ok":true,"service":"zeus-license"}`：授权服务器可达，问题在客户端登录信息或本地网络之外的环节。
- DNS、超时、TLS 握手失败：继续下面排查。
- 域名解析到错误地址或出现公司/校园网拦截页：换手机热点或用户自己的网络再试。

### 6.2 低风险顺序

1. 换一个网络（手机热点最快）；确认系统时间正确（错误时间会导致 TLS 失败）。
2. 暂时关闭冲突的浏览器代理插件/第三方代理软件，再测一次；记下原来设置便于恢复。
3. 刷新 DNS：`ipconfig /flushdns`，然后重测。
4. 如果用户本来就在使用**自己信任的 VPN 或代理**，可按以下方式协助：
   - 先征得用户同意再开启系统代理或 TUN 模式；宙斯通过系统网络设置访问授权服务器。
   - 选择能正常访问 Cloudflare 的节点；连接后运行上面的健康检查。
   - 健康检查通过后，再在宙斯里登录/卡密激活，并完成赫拉首次“开始传输”授权。
   - 如果切换节点失败，换节点或换回手机热点；不要关闭 TLS 校验，不要改 hosts 指向未知 IP。
   - 授权成功并保存登录凭据后，凭据有效期内可短暂离线；续期/新手机授权时仍需访问授权服务器。是否保持 VPN 由用户自行决定。
5. **不要**安装来源不明的 VPN/加速器，不要禁用杀毒软件或防火墙来让授权通过。

如果所有网络都不通，请把健康检查的原始错误、网络环境（家庭 Wi-Fi/手机热点/公司网）和是否使用 VPN 告诉卖家/开发者；不要无限重试导致反复弹 UAC。

## 7. 安装完成检查清单

请 Agent 把下列结果回报给用户（不要包含密码、卡密、Token）：

- [ ] Windows 版本/位数，安装路径 `C:\Users\<用户名>\Desktop\宙斯 Zeus v4.0.1`（或用户选择的路径）
- [ ] 压缩包 SHA-256 校验一致
- [ ] `Zeus.exe` 版本 4.0.2.0，且完整文件夹没有被拆散
- [ ] 授权服务器 `/api/health` 返回 `ok:true`
- [ ] 宙斯登录成功，标题栏显示正确邮箱和到期日
- [ ] 飞智驱动安装脚本退出码 0（或 6 后重启重跑为 0），或 ViGEmBus 回退可用；`joy.cpl` 能看到虚拟手柄
- [ ] 如果用户要求检查 3D 预览：手柄中键显示 ZEUS，不显示旧 X 标志
- [ ] 手机赫拉 1.5.0 已安装；连接模式两端一致；显示授权有效；点“停止传输”后连接断开
- [ ] 如改动过防火墙/VPN/代理，告知用户改了什么、是否已恢复

## 8. 卸载与回滚

- 先在赫拉点“停止传输”，再关闭宙斯托盘图标/退出主程序。
- 主程序为绿色目录：删除 `宙斯 Zeus v4.0.1` 整个文件夹即可（不做这一步前先确认用户要卸载）。
- 如不再需要虚拟手柄：在“设置 → 应用 → 已安装的应用”卸载 Nefarius Virtual Gamepad Emulation Bus（ViGEmBus）；飞智驱动可在设备管理器找到 `Flydigi Virtual Gamepad Device`，卸载设备并勾选删除驱动程序软件（或保留给其他飞智设备使用）。
- 如添加过局域网防火墙规则，可在管理员 PowerShell 删除：

```powershell
Remove-NetFirewallRule -DisplayName 'Zeus Hera UDP 39555'
```

- 如改过系统代理/VPN，改回原设置，并退出 VPN 客户端。

## 9. 使用说明、反馈与免责声明

- 完整中文使用说明：<https://xing-fff.github.io/keymousetopad/guide.txt>
- 玩家社区：<https://xing-fff.github.io/keymousetopad/#community>（QQ：3058724605）
- 问题反馈：<https://github.com/xing-fff/keymousetopad/issues>

**免责声明**：本软件仅用于个人学习、娱乐和手柄映射测试。请遵守所在游戏、平台和设备的用户协议及当地法律法规，不要用于外挂、作弊、代练或商业牟利。宙斯通过虚拟手柄总线输出信号，不读内存、不注入、不改游戏文件、不隐藏物理键鼠，但虚拟手柄仍可能被部分游戏反作弊识别，任何软件都无法承诺不被检测或账号不被处罚。在线激活依赖第三方云服务和网络连通性，服务中断或网络受限可能影响登录与续期。完整免责声明见 <https://xing-fff.github.io/keymousetopad/#disclaimer>。

