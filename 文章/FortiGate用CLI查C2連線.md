大類：防火牆與 VPN
產品：FortiGate
標題：FortiGate 用 CLI 查日誌：找出連過可疑 IP（C2）的電腦
來源：工作紀錄

# FortiGate 用 CLI 查日誌：找出連過可疑 IP（C2）的電腦

## 適用情境

- 有電腦中了木馬，已在 FortiGate 封鎖它的 C2（木馬回報用的遠端伺服器）IP，要確認：
  - 封鎖之後還有沒有電腦在連。
  - 除了已知的那台，還有沒有其他電腦也連過。
  - 中毒電腦有沒有連到其他可疑的地方。
- 網頁介面「轉送流量」的篩選欄位找不到「目的 IP」時，改用 CLI。

## 步驟

### 1. 找出中毒電腦的 IP

- 網頁介面：FortiOS 7.4 的 DHCP 清單在「**儀表板**」→「網路」→ DHCP。
- 如果 FortiGate 沒有在發 DHCP，清單會是「暫無資料」。這時改用 ARP 表，用 MAC 查：
  ```
  get system arp | grep -i <MAC 位址>
  ```
  輸出會有 IP、Age、MAC、介面。

### 2. 確認哪些設備跟它在同一個網段

```
get system arp | grep <網段前三碼>
```

- 看 DC、NAS 等是不是在同一個介面（VLAN）。
- **同網段之間的流量是交換器直接轉送，不經過 FortiGate**，所以 FortiGate 的日誌看不到它們之間的連線。

### 3. 確認日誌存在哪裡

```
show log memory setting
show log fortianalyzer setting
show log fortiguard setting
```

- `memory`：記憶體日誌，只能反映最近一段時間。
- `fortiguard`：FortiGate Cloud。
- `fortianalyzer`：有沒有送到 FortiAnalyzer。
- 沒有內建硬碟的小型機種，CLI 查到的是記憶體日誌。

### 4. 查有沒有電腦連過 C2

```
execute log filter reset
execute log filter category 0
execute log filter field dstip <C2 IP>
execute log filter view-lines 50
execute log display
```

看每一筆的：
- `date` / `time`：最新一筆就是最後一次連線的時間。
- `action`：要是 `deny`，`policyid` 是你的封鎖政策。
- `sentbyte`：0 代表沒有資料傳出去。
- `srcip` / `srcname`：有沒有已知那台以外的電腦。
- 第一行會顯示「N logs found」、「X% of logs has been searched」。

### 5. 確認記憶體日誌有記到現在

```
execute log filter reset
execute log filter category 0
execute log display
```

最新一筆的時間接近現在，代表記憶體日誌有涵蓋到現在，「最後一筆 C2 連線之後沒有新紀錄」才有意義。

### 6. 查中毒電腦有沒有連其他相同埠的地方

```
execute log filter reset
execute log filter category 0
execute log filter field srcip <中毒電腦 IP>
execute log filter field dstport <C2 使用的埠>
execute log display
```

全部都是已知的 C2 IP → 在搜到的範圍內沒有第二個 C2。

### 7. 看中毒電腦 24 小時內連過的所有目的地（網頁介面）

「FortiView 目的地」裡沒有「來源」可以篩選時，改用：
「儀表板」→「FortiView 來源」→ 點兩下該電腦的 IP →「目的」分頁，時間選 24 小時。

看有沒有：陌生的海外 IP、少見的連接埠、一直重複的連線。

## 確認成功

- C2 的最新一筆紀錄時間早於封鎖時間，之後沒有新紀錄，而且全部是 `deny`、`sentbyte=0`。
- 記憶體日誌最新一筆接近現在。
- 中毒電腦沒有連到其他相同埠的 IP。

## 注意事項

- **CLI 只顯示最新幾十筆**：`view-lines 50` 可能只搜到一部分日誌（第一行會顯示搜了幾 %），剩下的沒看到。要看完整的日誌，到 FortiGate Cloud（或 FortiAnalyzer）篩選目的 IP。
- `execute log filter view-lines 3` 會出現 `Command fail. Return code -651`：官方 CLI 參考寫 view-lines 的範圍是 5～1000，3 低於最小值。不設定就用預設的 10 筆；要看多一點最多可設 1000。
- **日誌不一定記錄所有連線**：可能出現交換器端顯示的流量遠大於 FortiView 記錄到的流量，連系統更新的下載都看不到。可能是對外政策的日誌設定問題（未確認）。所以「日誌裡沒看到第二個 C2」只能當**部分證據**。要補的話，檢查對外政策的日誌設定（例如是否記錄所有流量）。
- FortiGate 看不到同網段的流量，所以要隔離同網段的中毒電腦，不能靠 FortiGate，要從交換器或 UniFi 處理。
