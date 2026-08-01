# Windows CMD 與 macOS Terminal 常用指令統整

| 目的 | Windows CMD | macOS Terminal |
|---|---|---|
| 查看目前位置 | `cd` | `pwd` |
| 查看檔案與資料夾 | `dir` | `ls` |
| 查看詳細檔案資訊 | `dir` | `ls -l` |
| 進入資料夾 | `cd 資料夾名稱` | `cd 資料夾名稱` |
| 回到上一層 | `cd ..` | `cd ..` |
| 回到根目錄 | `cd \` | `cd /` |
| 建立資料夾 | `mkdir 資料夾名稱` | `mkdir 資料夾名稱` |
| 複製檔案 | `copy a.txt b.txt` | `cp a.txt b.txt` |
| 複製資料夾 | `xcopy source destination /E /I` | `cp -R source destination` |
| 移動檔案 | `move test.txt Documents` | `mv test.txt Documents/` |
| 重新命名檔案 | `ren old.txt new.txt` | `mv old.txt new.txt` |
| 刪除檔案 | `del test.txt` | `rm test.txt` |
| 刪除資料夾與內容 | `rmdir /s folder` | `rm -r folder` |
| 清除終端機畫面 | `cls` | `clear` |
| 搜尋指定檔案 | `dir filename.txt /s` | `find . -name "filename.txt"` |
| 搜尋指定副檔名 | `dir *.csv /s` | `find . -name "*.csv"` |
| 查看 IP 資訊 | `ipconfig` | `ifconfig` |
| 中止正在執行的指令 | `Ctrl + C` | `Ctrl + C` |

---

# Windows CMD 與 macOS Terminal 指令示範

以下範例只使用指定的指令。檔案名稱、資料夾名稱可依實際情況替換。

---

## 1. 查看目前位置

### Windows CMD

```cmd
cd
```

示範輸出：

```text
C:\Users\user\Desktop
```

### macOS Terminal

```bash
pwd
```

示範輸出：

```text
/Users/user/Desktop
```

---

## 2. 查看檔案與資料夾

### Windows CMD

```cmd
ls
```

示範輸出：

```text
Documents
Pictures
report.txt
data.csv
```

### macOS Terminal

```bash
ls
```

示範輸出：

```text
Documents
Pictures
report.txt
data.csv
```

---

## 3. 查看詳細檔案資訊

### Windows CMD

```cmd
dir
```

可查看檔案日期、時間、大小與名稱：

```text
2026/08/01  10:30             1,024 report.txt
2026/08/01  10:35             2,560 data.csv
```

### macOS Terminal

```bash
ls -l
```

示範輸出：

```text
-rw-r--r--  1 user  staff  1024 Aug 1 10:30 report.txt
-rw-r--r--  1 user  staff  2560 Aug 1 10:35 data.csv
```

---

## 4. 進入資料夾

假設目前位置中有一個名為 `Documents` 的資料夾。

### Windows CMD

```cmd
cd Documents
```

### macOS Terminal

```bash
cd Documents
```

執行後，目前位置會切換到 `Documents` 資料夾。

---

## 5. 回到上一層

假設目前位於：

```text
Desktop\Documents
```

### Windows CMD

```cmd
cd ..
```

執行後回到：

```text
Desktop
```

### macOS Terminal

```bash
cd ..
```

執行後同樣回到上一層資料夾。

---

## 6. 回到根目錄

### Windows CMD

```cmd
cd \
```

例如目前在：

```text
C:\Users\user\Desktop
```

執行後會回到：

```text
C:\
```

### macOS Terminal

```bash
cd /
```

執行後會回到 macOS 的系統根目錄：

```text
/
```

---

## 7. 建立資料夾

建立一個名為 `project` 的資料夾。

### Windows CMD

```cmd
mkdir project
```

### macOS Terminal

```bash
mkdir project
```

執行後，目前位置中會出現：

```text
project
```

---

## 8. 複製檔案

假設目前資料夾中已經有 `a.txt`，將它複製成 `b.txt`。

### Windows CMD

```cmd
copy a.txt b.txt
```

### macOS Terminal

```bash
cp a.txt b.txt
```

執行後會同時存在：

```text
a.txt
b.txt
```

原本的 `a.txt` 不會被刪除。

---

## 9. 複製資料夾

假設目前有一個名為 `source` 的資料夾，要將它複製成 `destination`。

### Windows CMD

```cmd
xcopy source destination /E /I
```

其中：

- `source`：來源資料夾
- `destination`：複製後的資料夾
- `/E`：包含所有子資料夾
- `/I`：將目的地視為資料夾

### macOS Terminal

```bash
cp -R source destination
```

其中：

- `-R`：連同資料夾內的檔案與子資料夾一起複製

---

## 10. 移動檔案

假設目前有 `test.txt`，並且已有一個 `Documents` 資料夾。

### Windows CMD

```cmd
move test.txt Documents
```

### macOS Terminal

```bash
mv test.txt Documents/
```

執行後，`test.txt` 會從目前資料夾移動到 `Documents` 資料夾。

---

## 11. 重新命名檔案

將 `old.txt` 改名為 `new.txt`。

### Windows CMD

```cmd
ren old.txt new.txt
```

### macOS Terminal

```bash
mv old.txt new.txt
```

執行前：

```text
old.txt
```

執行後：

```text
new.txt
```

---

## 12. 刪除檔案

刪除 `test.txt`。

### Windows CMD

```cmd
del test.txt
```

### macOS Terminal

```bash
rm test.txt
```

執行後，`test.txt` 會被刪除。終端機刪除通常不會將檔案放入資源回收筒，因此執行前需要確認檔名。

---

## 13. 刪除資料夾與內容

假設 `folder` 資料夾內還有其他檔案。

### Windows CMD

```cmd
rmdir /s folder
```

系統可能會詢問：

```text
folder, Are you sure (Y/N)?
```

### macOS Terminal

```bash
rm -r folder
```

執行後，`folder` 及其中所有內容都會被刪除。

---

## 14. 清除終端機畫面

### Windows CMD

```cmd
cls
```

### macOS Terminal

```bash
clear
```

執行後，終端機目前顯示的內容會被清除。

---

## 15. 搜尋指定檔案

搜尋名稱完全為 `filename.txt` 的檔案。

### Windows CMD

```cmd
dir filename.txt /s
```

`/s` 表示搜尋目前資料夾及其所有子資料夾。

示範結果：

```text
C:\Users\user\Documents\filename.txt
```

### macOS Terminal

```bash
find . -name "filename.txt"
```

其中：

- `.`：從目前資料夾開始
- `-name`：按照檔名搜尋

示範結果：

```text
./Documents/filename.txt
```

---

## 16. 搜尋指定副檔名

搜尋所有 `.csv` 檔案。

### Windows CMD

```cmd
dir *.csv /s
```

示範結果：

```text
C:\Users\user\Desktop\data.csv
C:\Users\user\Documents\result.csv
```

### macOS Terminal

```bash
find . -name "*.csv"
```

示範結果：

```text
./data.csv
./Documents/result.csv
```

其中 `*` 表示任意檔名，因此 `*.csv` 代表所有副檔名為 `.csv` 的檔案。

---

## 17. 查看 IP 資訊

### Windows CMD

```cmd
ipconfig
```

示範輸出：

```text
Wireless LAN adapter Wi-Fi:

   IPv4 Address. . . . . . . . . . : 192.168.1.20
   Subnet Mask . . . . . . . . . . : 255.255.255.0
   Default Gateway . . . . . . . . : 192.168.1.1
```

通常可注意：

- `IPv4 Address`：電腦在區域網路中的 IP
- `Subnet Mask`：子網路遮罩
- `Default Gateway`：路由器位址

### macOS Terminal

```bash
ifconfig
```

示範輸出：

```text
en0: flags=8863<UP,BROADCAST,SMART,RUNNING>
    inet 192.168.1.20 netmask 0xffffff00
```

其中：

```text
inet 192.168.1.20
```

通常代表該網路介面的 IPv4 位址。

---

## 18. 中止正在執行的指令

當終端機中的指令持續執行，或程式沒有停止時，可以按：

```text
Ctrl + C
```

### Windows CMD

```text
Ctrl + C
```

可能顯示：

```text
^C
```

### macOS Terminal

```text
Ctrl + C
```

可能顯示：

```text
^C
```

這個操作通常代表中止目前正在執行的指令或程式。
