可以，你可以設定成 **SFTP 只允許上傳&#x20;**`.txt`**&#x20;檔案，其他副檔名一律拒絕**。

OpenSSH 本身沒有直接限制檔案副檔名的設定，但 Windows Server 2016 內建 **FSRM（檔案伺服器資源管理員）**，可以在檔案寫入時直接阻擋，不需要另外撰寫程式。

[image](https://www.google.com/s2/favicons?domain=https://learn.microsoft.com\&sz=32)

Microsoft Learn+1



| 檔案名稱       | 預期結果 |
| ---------- | ---- |
| `bank.txt` | 允許   |
| `BANK.TXT` | 允許   |
| `bank.pdf` | 拒絕   |
| `bank.csv` | 拒絕   |
| `bank.exe` | 拒絕   |
| `bank.zip` | 拒絕   |
| 無副檔名       | 拒絕   |

你原本的金鑰、防火牆及 Chroot 設定都不需要修改。

## **1. 安裝 FSRM**

回到 Windows Server 2016，使用系統管理員 PowerShell 執行：

```
Install-WindowsFeature FS-Resource-Manager -IncludeManagementTools
```

確認安裝成功：

```
Get-WindowsFeature FS-Resource-Manager
```

## **2. 建立副檔名限制規則**

```
Import-Module FileServerResourceManager
```

```
New-FsrmFileGroup -Name "Block-Non-TXT" -IncludePattern "*" -ExcludePattern "*.txt"
```

這條指令代表封鎖所有檔案，但排除 `.txt`。

## **3. 套用到 SFTP 收檔目錄**

```
New-FsrmFileScreen -Path "D:\upload\incoming" -IncludeGroup "Block-Non-TXT" -Active
```

`-Active` 代表直接拒絕不符合規則的檔案寫入，而不只是記錄事件。

[image](https://www.google.com/s2/favicons?domain=https://learn.microsoft.com\&sz=32)

Microsoft Learn+1



## **4. 確認設定**

```
Get-FsrmFileGroup -Name "Block-Non-TXT"
```

```
Get-FsrmFileScreen -Path "D:\upload\incoming"
```

確認 `Active` 為 `True`。

## **5. 使用另一台電腦測試**

在 PowerShell 建立測試檔案：

```
Set-Content "$env:USERPROFILE\Desktop\test.txt" "SFTP TEST"
```

登入 SFTP 後執行：

```
cd /incoming
put test.txt
```

應該可以成功上傳。

再上傳剛才的 PDF，應該會被拒絕並顯示寫入錯誤。

## **6. 未來如果要取消限制**

```
Remove-FsrmFileScreen -Path "D:\upload\incoming"
```

```
Remove-FsrmFileGroup -Name "Block-Non-TXT"
```

## **注意事項**

- 不需要重新啟動 SSH 服務。
- 原本已經上傳的 PDF 不會自動刪除。
- 規則也會限制 Server 本機程式寫入該資料夾。
- 如果銀行使用 `.tmp` 或 `.filepart` 暫存檔傳輸，再改名為 `.txt`，這個規則可能會導致傳輸失敗，需要確認銀行的傳檔方式。
- FSRM 僅檢查檔名，不會檢查真正的檔案內容。

**銀行正式介接時，建議再於你的收檔程式檢查 TXT 的編碼、欄位格式、檔名規範及資料內容。** 這樣即使有人把 EXE 改名成 TXT，也不會被你的後端當成合法銀行資料處理。
