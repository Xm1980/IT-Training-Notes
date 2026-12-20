# 職訓班學習筆記

| 課程 | 學習內容 | 快速入口 |
| --- | --- | --- |
| [Rocky Linux](Rocky-Linux/) | Linux 操作、伺服器建置與服務排錯 | [課堂指令版](Rocky-Linux/rocky-linux-command-notes/) · [指令速查](Rocky-Linux/Linux_指令速查.md) |
| [Cisco 課程筆記](CiscoCurseNote/) | 區域網路實務與 Cisco 網路基礎摘要 | [區網實務精簡版](CiscoCurseNote/區域網路實務_精簡筆記.md) · [詳細版](CiscoCurseNote/區域網路實務_詳細筆記.md) |
| [CCNA 網路基礎](CCNA/ITN/) | ITN 01–12 | [子網切割](CCNA/ITN/08.md#vlsm) · [服務排錯](CCNA/ITN/12.md) |
| [CCNA 與企業網路](CCNA/) | 交換、路由、網路服務、管理及故障排除 | [IOS 入門](CCNA/chapters/01.md) · [實作複習](CCNA/practice.md) |
| [共用資源](Resources/資源索引.md) | Cisco、CCNA 與 iPAS 課程及考試連結 | [資源索引](Resources/資源索引.md) |

## 從問題開始

- **同一個 VLAN 內可以通，跨 VLAN 就失敗** → [先確認主機把封包交給誰](CCNA/ITN/07.md)，再查 [VLAN 與 trunk](CCNA/chapters/02.md) 和 [跨 VLAN 路由](CCNA/chapters/05.md)。
- **電腦沒有取得 IPv4 位址** → 比對 [Cisco DHCPv4](CCNA/chapters/12.md) 和 [Rocky Linux DHCP 服務](Rocky-Linux/2026-12-07-rocky-network-services.md) 的設定。
- **網站開不起來** → [分辨 DNS、連線與應用層問題](CCNA/ITN/12.md)，再看 [Linux 網頁服務](Rocky-Linux/2026-12-04-rocky-server-beginners.md)。

本倉庫收錄繁體中文學習摘要與實驗示例。每門課有獨立目錄，講義原檔、私人設定與試題不收錄。
