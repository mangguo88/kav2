KAV2 支持 Windows / Android。sing-box、Xray、yamabiko 三个核心集成，Windows 包解压即用；tsubasa 隧道节点 Windows / Android 都能启动和测延迟。

## 更新内容

- 点击测延迟立刻转圈、点盾牌立刻转动；Windows 启动不再串行跑多次 netstat，反应更快。

- tsubasa 隧道节点 Windows / Android 同步：安卓内置 yamabiko 核心，测延迟和点盾牌启动与 Windows 一致；导入 `tsubasa://` 链接自动切换到 tsubasa 规则，点盾牌启动，不需要管理员权限；国内直连、国外进隧道。
- 新增 tsubasa 专属分流规则配置：直连 / 进隧道 / 拦截三组自定义规则，每框带模板示例，生效规则预览可查看。专属没填时默认用上一次 ka/v2 规则并在左侧显示，填了默认用 tsubasa 规则，左侧面板都能改用其他规则。
- 设置七项增加右侧感叹号说明，鼠标放上去弹出；右侧栏折叠符号始终在最右边展示。
- tsubasa 节点可复制导出链接、编辑密码与参数；测延迟为经隧道的真往返，不抢其他代理软件流量。
- 三套分流规则：v2 规则 / ka 规则 / tsubasa 规则，开关全部默认打开，使用哪套哪套变绿打勾。
- 流量显示修复：底部 proxy 流量实时跑动，不再经常显示 0。
- 界面与代码中 karing 字样改名为 kav2 / ka（来源署名与上游链接保留）。
- 节点表格 / 图表双视图，分组、订阅、策略组（自动选择）、负载均衡、链式代理。
- v2 规则与 ka 规则双分流：完美分流 / V4-绕过大陆 / V4-黑名单 / V4-全局 / 全局代理；分流模式下国内网站和软件走直连、国外走节点，开 TUN + 全局时所有流量全走节点。
- 支持 VMess / VLESS / Trojan / Shadowsocks / Hysteria2 / TUIC / WireGuard / Anytls / Naive / tsubasa 等协议。
- 本地端口 SOCKS 10818 / HTTP 10819，可与 v2rayN 同时运行不冲突；打开软件或只测延迟不抢其他代理软件流量。

## 安装说明

- Windows：下载 `KAV2-<版本号>-windows.zip`，解压到固定文件夹，运行 `KA-V2.exe`。覆盖升级解压到同一文件夹，不要删 `yamabiko.exe` 和 `wintun.dll`。
- Android：下载 `KAV2-<版本号>-android.apk` 安装。包名 `com.mangguo.kav2`，可与原版 Karing 共存；首次安装是全新应用，先导入节点确认能用，再删旧版。覆盖升级前先导出节点备份。
- tsubasa 服务端部署与使用说明见仓库 README。

## 验证状态

- Windows tsubasa 节点已真机连通（2026-12-27，YouTube 可播放）；安卓 tsubasa 与本版反应速度待真机验证。
- 核心：sing-box 1.14.0、Xray-core v26.11.9、yamabiko 312.25（tsubasa 隧道，PolyForm Noncommercial 非商业许可，与 310 服务端互通）。

## 说明

- 本项目基于 Karing 二次开发，融合 v2rayN 的节点管理与分流规则，遵循 GPL-3.0 许可证。
- 本项目仅供技术交流与学习研究使用，不得用于非法行为。
