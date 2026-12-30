# SideStore

个人 iOS 应用订阅源，与 SideStore 官方项目无隶属关系。将下面的地址粘贴到 LCSign 的软件源页面。

```text
https://raw.githubusercontent.com/ShuMazaizai/SideStore/main/All.json
```

## 更新渠道

| 应用 | 渠道 |
| --- | --- |
| HGhubX | 作者的 AltStore 源 |
| LiveContainer | Nightly 独立版 |
| Andarium | Kernarium 官方源 |
| Swipt | Nightly |
| Twoyi | 作者的 iOS 源 |
| iPadn | 公开归档版 |
| WrapPin | Standard 正式版 |
| iReloc | 正式版 |
| GestaltX | 未接入自动同步 |
| Erosion-CN | 未接入自动同步 |
| AirBeep | 未接入自动同步 |
| ForceDuo | 未接入自动同步 |
| MLoc | 未接入自动同步 |

[SideStore Sync](https://github.com/ShuMazaizai/SideStore/actions/workflows/sync.yml) 每天按北京时间 05:43 定时检查一次更新。手动运行或修改工作流文件也会触发同步。新任务会取消同组中仍在排队或执行的旧任务，保留历史记录。首次失败的应用暂时跳过，此后遇到同步失败会保留上次成功的数据。实际收录以 [All.json](All.json) 为准。

## 合并规则

JSON 订阅源只需在 [sync.yml](.github/workflows/sync.yml) 的 `feeds` 中填写不同的来源名称和地址。程序按来源合并有效条目，不核对包名，不按包名去重。一个来源可能包含多个应用，同一应用的不同渠道也可以同时出现在 All.json 中。客户端可能自行合并显示。WrapPin 和 iReloc 继续从 Releases 获取安装包信息。

## 如何更新

1. 打开 [SideStore Sync](https://github.com/ShuMazaizai/SideStore/actions/workflows/sync.yml)，点击 **Run workflow**，选择 `main`，再点击 **Run workflow** 确认。
2. 等待任务完成，在运行摘要中查看各应用的同步结果。只有订阅内容变化时，工作流才会提交新的 [All.json](All.json)。
3. 在 LCSign 中刷新软件源，选择需要更新的应用，下载 IPA 后在设备上签名安装。

仓库只保存订阅信息，不托管 IPA 或证书。
