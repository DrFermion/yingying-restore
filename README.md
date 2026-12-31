# 荧荧一键搬家 (yingying-restore)

在新电脑上把 **荧荧** 整个装回来的一行指令。

```powershell
powershell -ExecutionPolicy Bypass -Command "irm https://raw.githubusercontent.com/DrFermion/yingying-restore/main/restore_yingying.ps1 | iex"
```

## 它会做什么

1. 自动定位最新的加密备份（OneDrive 里的 `yingying_backups\yingying_backup_*.7z`）
2. 要你输入备份密码（7z AES-256）
3. 没装 Hermes 就自动装（官方 install.sh）
4. `hermes import` 恢复全部家当：config / .env / 记忆 / 技能 / cron / 会话
5. 恢复桌面操作台到 `C:\yingying-home`
6. 修正旧电脑用户名路径，重建开机自启 + `Hermes_Gateway` 计划任务
7. 启动 gateway 和荧荧日志窗口

## 安全说明

**本仓库不含任何秘密。** 脚本里没有密码、token 或密钥——备份密码由你手动输入，备份文件本身是 AES-256 加密的，存放在你自己的 OneDrive 里。

这里只放一个入口脚本，主人的私人仓库（`yingying-home` 等）保持私密。

## 依赖

- Windows + PowerShell
- 7-Zip（没有会自动用 winget 装）
- 能访问 OneDrive（备份文件在那儿）
