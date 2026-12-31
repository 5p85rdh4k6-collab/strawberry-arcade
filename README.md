# strawberry-arcade

草莓遊戲間：21 款網頁小遊戲，純靜態網頁，不需要建置。

## 線上對戰

井字棋、五子棋、黑白棋、四子棋、台灣暗棋、跳棋可以兩個人連線玩：

1. 點「線上對戰」→「建立房間」，把邀請連結或房號傳給朋友。
2. 朋友打開連結（或輸入房號）就會加入，之後在房間裡可以隨時換遊戲。

連線用 [PeerJS](https://peerjs.com)（`vendor/peerjs.min.js`，MIT）：由 PeerJS 的免費公用伺服器配對，棋步在兩個瀏覽器之間點對點傳送。
想改用自己的 PeerServer，在 `index.html` 的主程式之前設定 `window.SB_PEER = {host, port, path, secure}`。

本機測試要用網頁伺服器開啟，例如 `python3 -m http.server`。
