# Androidの使用権限

現行ソースのAndroidManifest.xmlに宣言されている権限と用途です。

| 権限 | 用途 |
|---|---|
| FOREGROUND_SERVICE | バックグラウンドサービス |
| WAKE_LOCK | 再生中のスリープ対策 |
| FOREGROUND_SERVICE_MEDIA_PLAYBACK | 音楽再生サービス |
| POST_NOTIFICATIONS | 再生通知 |

位置情報、カメラ、マイク、連絡先、INTERNETは確認したManifestには宣言されていません。

最終配布APKの権限監査は未実施です。
