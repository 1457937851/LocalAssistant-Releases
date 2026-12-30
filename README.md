# LocalAssistant-Releases

飞行雪绒（LocalAssistant）的**自动更新发布仓**。

- 这里只放发布用的更新安装包 exe、`version.json` 和 `SHA256SUMS.txt`
- 不含源码、模型、语音模型、曲库、账号或 API Key
- 客户端（隧者）会读取最新 Release 的 `version.json`，自动下载并校验 SHA256，询问用户后才安装

## 更新包说明

- 单个 Release 资产 `version.json` 格式：
  `{"version":"x.y.z","tag":"vx.y.z","asset":"LocalAssistant_Update_vx.y.z.exe","sha256":"...","size":123,"notes":"...","min_version":"0.0.0"}`
- 更新包安装到 `D:\LocalAssistant`，不会覆盖云端 Key、网易云账号与个人人设
