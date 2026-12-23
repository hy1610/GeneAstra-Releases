# GeneAstra 桌面版

这里是 GeneAstra 的 Windows x64 下载与版本记录仓库。应用源码不在本仓库中。

[查看版本与下载文件](https://github.com/hy1610/GeneAstra-Releases/releases) · [管理授权和设备](https://license.arcnu.com/)

## 下载与核对

1. 在 Releases 中选择目标版本，展开 Assets，下载对应的 Windows x64 安装程序和同一版本的 `SHA256SUMS.txt`。若没有列出安装程序，说明该版本尚未开放下载。
2. 在资源管理器中打开安装程序的属性，检查数字签名是否有效，并核对版本说明列出的签名主体。使用 PowerShell 的 `Get-FileHash -Algorithm SHA256` 核对安装程序摘要。
3. 签名无效、主体不符或摘要不一致时，请停止安装。GitHub 自动生成的 Source code 压缩包只包含该下载仓库的文件，不能用于安装软件。

## 升级与回退

操作前请保存修改，备份项目、个人库和实验记录。回退前请核对目标版本的兼容性说明，先用副本确认旧版本能读取文件。

## 支持

如需协助，请联系 geneastra@arcnu.com，并说明软件版本、Windows 版本和出现问题的步骤。请勿发送验证码、密码、授权凭证或原始项目数据。
