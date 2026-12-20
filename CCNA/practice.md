# 實作複習｜IOS、VLAN 與 DHCPv6

[回 CCNA 目錄](README.md)

## 快速摘要

- 遠端登入要分開查管理 IP、SSH 服務、VTY 允許的協定與身分驗證。
- 同一個 VLAN 要跨交換器，兩端都要有該 VLAN，中間 trunk 也必須轉送。
- DHCPv6 中繼接收用戶端的訊息後，轉交遠端伺服器。預設路由仍由 RA 提供。

## 詳細教學

以下依 IOS Basics 和 VLAN 的複習主題另設情境，最後依 8.5.1 實驗分階段觀察 IPv6。請在獨立實驗拓樸操作。先記下預期結果，再依檢查點找出第一個不符合的地方。

### 1．管理 IP 能 ping，卻不能用 SSH 登入

搭配 [01 IOS](chapters/01.md) 與 IOS Basics review 頁 2–4。假設管理者可以透過 console 進入交換器。

| 順序 | 指令 | 要確認的事 |
| --- | --- | --- |
| 1 | `show ip interface brief` | 管理介面 IP 正確且 up/up |
| 2 | `show ip ssh` | SSH 已啟用，版本符合實驗需求 |
| 3 | `show running-config` | 本機帳號存在，檢視所有 VTY 範圍的登入與傳輸設定 |
| 4 | `show privilege` | 登入後確認目前權限等級 |

**練習**　若 VTY 已有 `transport input ssh`，是否就會使用本機帳號？

<details><summary>展開判讀</summary>

這行只限制傳輸協定。採用本機帳號且未另設 AAA 時，還要在相應的 VTY 設定 `login local`，並預先建立本機使用者。若連 SSH 服務都未啟用，先回第 1 章檢查主機名稱、網域名及金鑰。保留 console 連線，另開一條 SSH 工作階段驗證。組態可能含敏感資訊，避免公開完整輸出。

</details>

### 2．辦公室電腦能通，語音 VLAN 卻過不了交換器

搭配 [02 VLAN](chapters/02.md) 與 VLAN review 頁 2–6。

```text
PC ── IP Phone ── S1 Fa0/1    S1 Gi0/1 ══ S2 Gi0/1 ── 語音網段
      語音 30      資料 10             trunk
```

假設兩台交換器已建立 VLAN 10、30。S1 電話埠在介面模式下使用下列設定。

```text
switchport mode access
switchport access vlan 10
switchport voice vlan 30
```

第一行固定埠模式，第二行讓 PC 的無標籤資料進入 VLAN 10，第三行指定電話使用的語音 VLAN。用 `show interfaces fa0/1 switchport` 查 Access Mode VLAN 和 Voice VLAN。

**練習**　兩端 `show interfaces trunk` 都只允許 10。如何補上 30 並保留原本的設定？

<details><summary>展開判讀</summary>

在兩端 trunk 介面模式使用 `switchport trunk allowed vlan add 30`。重新檢視允許清單、有效 VLAN 及 STP 轉送狀態。再用 `show mac address-table vlan 30` 看有無學到電話的 MAC。若已能跨交換器轉送，仍要另查電話供電、DHCP 與註冊服務。

</details>

### 3．從 SLAAC 到 DHCPv6 Relay

搭配 [13 IPv6 自動設址](chapters/13.md) 與 Configure DHCPv6 實驗頁 1–7。下例使用獨立的文件示例位址，介面名稱依機型調整。

```text
PC-A ── R1 G0/0/1     R1 G0/0/0 ── R2 G0/0/0     R2 G0/0/1 ── PC-B
      2001:db8:1::/64         2001:db8:2::/64          2001:db8:3::/64
```

1. **打通路由**　在兩台路由器啟用 `ipv6 unicast-routing`，各 LAN 介面用該段的 ::1/64。互連段 R1 用 ::1/64，R2 用 ::2/64。各介面啟用後，R1 加入 `ipv6 route 2001:db8:3::/64 2001:db8:2::2`，R2 加入 `ipv6 route 2001:db8:1::/64 2001:db8:2::1`。
2. **觀察 SLAAC**　PC-A 使用自動設定，記下位址前綴與預設閘道。用 `show ipv6 interface brief` 確認路由器介面，先驗證兩側 LAN 介面互通。
3. **補上 DNS 資訊**　沿用第 13 章的 INFO 池，將 DNS 改為實驗室實際的伺服器位址。在 R1 的 G0/0/1 保留步驟 1 設好的 2001:db8:1::1/64，依序輸入 `ipv6 nd other-config-flag` 與 `ipv6 dhcp server INFO`。檢查 PC-A 仍自行組合位址，同時取得 DNS 資訊。
4. **讓 R1 管理遠端位址池**　在 R1 全域設定模式建立服務，綁定通往 R2 的介面。

```text
ipv6 dhcp pool LAN-B
 address prefix 2001:db8:3:0:1000::/80
 exit
interface g0/0/0
 ipv6 dhcp server LAN-B
```

5. **讓 R2 轉送請求**　在 R2 全域設定模式進入面向 PC-B 的介面。第一條 IPv6 指令提示主機使用有狀態 DHCPv6，第二條指定伺服器與送出介面。

```text
interface g0/0/1
 ipv6 nd managed-config-flag
 ipv6 dhcp relay destination 2001:db8:2::1 g0/0/0
```

**驗收**　讓支援有狀態 DHCPv6 的 PC-B 重新取得設定。R1 用 `show ipv6 dhcp binding` 查配發紀錄，R2 用 `show ipv6 interface g0/0/1` 查公告。/80 是位址池取用的範圍，LAN 保持 /64。M 旗標開啟時，若前綴的 A 旗標仍開啟，主機可能同時擁有 SLAAC 位址。

**排錯**　沒有租約先看 PC-B 是否送出 Solicit，再檢查 R2 中繼介面與 R1 回程。已有租約卻無法跨網段時，另查 RA 的路由器存活時間及預設路由。部分模擬器機型缺少中繼命令，可在介面模式用 `ipv6 dhcp ?` 確認支援項目。
