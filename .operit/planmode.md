# 实施计划：编译 → 安装 → 实机验证（MD3 改造版第二轮）

## 背景结论（已核验）
- 全部代码改造已落盘：无 emoji 残留、11 个矢量图标就位、strings/layouts 引用正确、WebServer 绑定 0.0.0.0:1145 且已接入 AlarmRinger（免 Root 响铃+振动 30s）与关常亮、LanScanner 多网段扫描、HostFragment 显示局域网 IP 可点击复制。
- 上一轮安装的仍是旧包，需重编译覆盖安装。

## Step 1 重新编译 APK
- 在 proot Ubuntu 终端执行（沿用上次成功工具链）：`cd '/storage/emulated/0/AI/MiMO/Find-you-device[Android+Web]' && /root/gradle-8.2/bin/gradle assembleDebug`，日志写 `/tmp/build6.log`。
- 若出现资源引用/编译错误（新增 drawable 或布局引用笔误），逐一修复后重编，直到 BUILD SUCCESSFUL。
- 产物确认：`app/build/outputs/apk/debug/app-debug.apk`。

## Step 2 覆盖安装
- shell（root 权限）执行：
  1. `cp -f '/sdcard/AI/MiMO/Find-you-device[Android+Web]/app/build/outputs/apk/debug/app-debug.apk' /data/local/tmp/findyou.apk`
  2. `pm install -r -t /data/local/tmp/findyou.apk`（保留应用数据：模式选择、已添加设备、密码均不丢失）
  3. `pm list packages | grep mimo` + `dumpsys package` 确认版本/安装成功。

## Step 3 启动应用并开启 Web 服务（含权限自动授权尝试）
- `am start` 启动主 Activity；因数据保留，应直接落在「主机模式」界面。
- **特殊权限自动授权（Q2 选 b）**：先尝试 shell 层自动授权路径（如 `appops set com.mimo.findyoudevice ... allow`、settings 相关命令、必要时 Shizuku/Root 直接查 `dumpsys appops` 确认 FOREGROUND_SERVICE_SPECIAL_USE 状态）；此路不通时再引导你手动到「设置 → 应用 → 特殊应用权限 → 特殊用途访问」允许一次。
- 打开「启动 Web 服务」开关：截图定位 Switch 坐标后用 `input tap`（或 Automatic_ui_base 点击）完成，避免你手动操作。
- **关键判据**：`cat /proc/net/tcp` 中应出现 `0.0.0.0:0479` 的 LISTEN 条目（0x479=1145）；若无监听 → 服务未起来，转入权限排查/降级分支，必要时查看 logcat 中 ForegroundServiceStartNotAllowedException。

## Step 4 本机级服务验证（前置自检）
- `curl -s http://127.0.0.1:1145/`：应返回新版 Material 风格首页（检查 HTML 无 emoji、含 POST /find 表单与暗色模式）。
- `curl -s http://<WiFi局域网IP>:1145/`：验证 0.0.0.0 绑定生效（能打通即说明监听面正确）。
- `curl -s http://172.19.x.x:1145/`（热点网段）抽查多网卡覆盖。

## Step 5 界面截图自查（Q3 选 a）
- 截图主界面（HostFragment/ClientFragment）：核对无 emoji、MD3 Chip 图标与配色、局域网 IP 展示行、底部按钮矢量图标。
- 截图设备操作面板（BottomSheet）：核对 ic_target/ic_edit/ic_delete 图标。
- 用另一台设备浏览器实际打开首页（或本地 curl 拿回 HTML 后对比）：确认卡片式布局、主色 #6750a4、明暗适配、状态反馈文案。
- 回报截图结论；若有残留 emoji/样式问题立即修复重编。

## Step 6 跨设备实测（Q1 选 a，需你配合）
- 你在第二台设备访问 `http://<主机WiFi IP>:1145` → 输入密码 → 提交触发 /find。
- 主机端预期：应用内 AlarmRinger 立刻响铃+振动（30s 自动停，无需 Root）；Root 指令并行执行（亮屏/常亮/播放系统闹钟）；Web 页面显示成功状态。
- 客户端侧复测：客户端模式扫描应能找到主机（多网段扫描覆盖 WiFi/热点），可触发并收到反馈。

## Step 7 收尾汇报
- 汇总：编译/安装结果、0.0.0.0:1145 监听证据、本机与跨设备 curl 结果、截图自查结论、触发响铃振动实测结果。
- 若任一环节失败：给出根因（含 logcat/dumpsys 证据）与最小修复路径，迭代下一轮。
