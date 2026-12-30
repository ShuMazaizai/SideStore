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

[同步任务](../../actions/workflows/sync.yml)计划在每小时第 27 分钟检查一次，可手动运行。首次失败的应用暂时跳过，此后遇到同步失败会保留上次成功的数据。实际收录以 [All.json](All.json) 为准。

## HGhubX 如何更新

1. 工作流读取 [HGhubX 官方源](https://raw.githubusercontent.com/zxsos/HGhubX/main/altstore.json)，按包名 `com.hghubx.app` 匹配应用。
2. 提取版本号、日期、文件大小和 IPA 下载地址，更新到 All.json。只有内容变化时才提交。
3. LCSign 刷新源后，选择 HGhubX 下载，客户端从作者的发布地址取得 IPA。签名和安装由用户在设备上完成。

仓库只保存订阅信息，不托管 IPA 或证书。
