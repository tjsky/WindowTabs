<img src="docs/images/logo.svg" width="60" height="60" alt="WindowTabs icon" align="left"/>

# WindowTabs

<p align="center">
  <b>語言 / Language</b><br />
  <a href="README.md"><img alt="English" src="https://img.shields.io/badge/English-Switch-lightgrey?style=flat-square"></a>
  <a href="README.zh-CN.md"><img alt="简体中文" src="https://img.shields.io/badge/%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87-Switch-lightgrey?style=flat-square"></a>
  <a href="README.zh-TW.md"><img alt="繁體中文" src="https://img.shields.io/badge/%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87-Current-brightgreen?style=flat-square"></a>
  <a href="README.ja.md"><img alt="日本語" src="https://img.shields.io/badge/%E6%97%A5%E6%9C%AC%E8%AA%9E-Switch-lightgrey?style=flat-square"></a>
</p>

為桌面上的視窗加上瀏覽器式的分頁。把任何應用程式的視窗歸到同一個群組，用點擊或快速鍵在它們之間切換。

> [!NOTE]
> 本儲存庫是 [leafOfTree/WindowTabs](https://github.com/leafOfTree/WindowTabs) 的 fork，後者延續了
> [Maurice Flanagan 的原版](https://github.com/mauricef/WindowTabs)。問題回報與 PR 請提交到本儲存庫，
> 而非上游。

**預發行版預覽 · v2026.12.17-beta.1** — 試試群組範本、底部分頁列、多組獨立分割畫面、自訂群組框線與工作列復原。
見[預覽說明](CHANGELOG.md#v20261217-beta1--2026-12-17-preview)。

[![Downloads](https://img.shields.io/github/downloads/tjsky/windowtabs/total)](https://github.com/tjsky/WindowTabs/releases)
[![Build](https://github.com/tjsky/WindowTabs/actions/workflows/build.yml/badge.svg)](https://github.com/tjsky/WindowTabs/actions/workflows/build.yml)

> [!NOTE]
> **v2026.11.20 新變化**：
> 比起上一個穩定版 v2025.06.30，這是一次幅度不小的改版：重做了分頁樣式與配色、設定視窗與選單，
> 並帶來新的視窗整理與切換方式。
>
> - **彈性群組：** 依應用程式、標題、視窗類別或命令列分組，規則還能跨多個應用程式。
> - **更多切換方式：** 快速鍵、滑鼠滾輪、手勢、視窗搜尋，以及 Alt+Tab 替代方案。
> - **群組內分割畫面：** 在同一個分頁群組裡左右並排或上下排列視窗。
> - **命令面板：** 輸入名稱即可執行動作或修改設定。
> - **群組編輯：** 多選、移動、關閉分頁，並以視覺化方式整理群組。
> - **工作區：** 儲存群組與視窗位置，之後還原並啟動缺少的應用程式。
>
> [查看全部變更 →](CHANGELOG.md)

<a href="docs/images/light.png"><img src="docs/images/light-rounded.svg" width="600" alt="淺色分頁將三個檔案總管視窗歸為一群組" /></a>

<a href="docs/images/dark.png"><img src="docs/images/dark-rounded.svg" width="600" alt="深色分頁將三個檔案總管視窗歸為一群組" /></a>

## 開始使用

從 [Releases](https://github.com/tjsky/WindowTabs/releases) 下載 `WindowTabs.exe` 並執行。
它會常駐在通知區域。

- 把指標移到分頁列上會顯示 **+**，點擊即可開啟目前應用程式的新視窗。在 **設定 → 外觀 → 顯示新增分頁按鈕** 裡
  可以選 **永不**、**暫留時**（預設）或 **一律**。
- 在 **+** 上按右鍵可以依標題或應用程式名稱尋找現有視窗，並把它加進目前的群組。
- 也可以把分頁拖到另一個分頁列上以群組，或拖開以取消群組。
- **一次操作多個分頁：** Ctrl+點擊選取分頁，Shift+點擊選取一段範圍。拖曳任何已選取的分頁即可帶著整批分頁一起移動。
- **自動群組某個應用程式：** 在它的分頁上按右鍵 → **自動群組視窗**。
- **把分頁放到你喜歡的邊緣：** 在分頁上按住滑鼠右鍵，沿著視窗邊緣拖曳整排分頁，可放在頂端或沿著側邊。
  該應用程式新開的視窗會出現在那裡；分頁選單裡的 **對齊分頁** 可以把它們放回去。
- **執行任何命令或變更任何設定：** 按 **Ctrl + Alt + P** 輸入名稱
  （見[命令面板與命令列](#命令面板與命令列)）。
- **設定：** 在分頁或通知區域圖示上按右鍵。

在外觀裡開啟 **顯示群組框線**，預設會為兩個以上視窗的群組加上框線。只想為某一個群組開關框線，
在分頁上按右鍵，選擇 **群組框線**，再切換 **為此群組顯示框線**。即使全域開關關閉，這裡也能單獨開啟。
**使用全域設定** 會還原全域的顯示、外觀與行為設定。全域開啟框線時，**預設群組框線** 會顯示目前樣式，
點 **編輯** 可修改所有跟隨預設的群組。非使用中群組的不透明度為設定值的一半。
在預設框線編輯器或單一群組的框線編輯器裡的 **行為** 下，可以開啟 **隱藏而非調暗非使用中框線**。
開啟 **包含分頁列** 後，框線會跟隨外部分頁列的輪廓；分頁列收起時，框線只跟隨視窗。
釘選群組時，群組框線會暫時由釘選輪廓取代。

在分頁上按右鍵選擇 **群組框線**，可以預覽 0–24 px 的粗細、1–100% 的不透明度，以及調色盤裡的顏色或
`#2864DC` 這樣的六位十六進位色碼。**使用群組顏色** 會跟隨已儲存的群組顏色，沒有時退回應用程式強調色。
粗細為 0 時隱藏框線。

**符合視窗圓角** 會依 Windows 的圓角偏好與視窗位置估算圓角半徑。關閉 **符合視窗圓角** 後，
可以指定 0–64 px 的固定圓角。最大化的視窗使用直角，全螢幕視窗不顯示群組框線。
全域編輯器裡的 **重設** 會還原 2 px、自動圓角、完全不透明與群組顏色。
在單一群組上選擇 **使用全域設定**，可以清除它的覆寫並跟隨之後的全域變更。
拖曳標題列可以移動編輯器；切換視窗時編輯器會保持開啟。變更會自動儲存。
點 × 或按 Enter、Esc 關閉。框線樣式會隨群組版面一起儲存到工作區與還原的工作階段中。

預設情況下，同群的視窗會一起移動、一起縮放。想保留各自的大小與位置，在分頁上按右鍵 →
**視窗行為** → **保留每個視窗的大小與位置**。
視窗最大化時分頁會隱藏；把指標移到分頁邊緣即可顯示，或在 **自動隱藏分頁** 裡設為 **永不**。

## 快速鍵

| 動作 | 預設 |
| --- | --- |
| 下一個 / 上一個分頁 | Ctrl + Alt + → / ← |
| 第 1–9 個分頁 | Ctrl + 1–9 |
| 搜尋分頁 | Ctrl + Alt + T；在視窗上按 Alt + Enter 可給它一個專屬按鍵 |
| 目前應用程式的新視窗 | Ctrl + Alt + N |
| 用滑鼠切換分頁 | 在分頁列上捲動，或在視窗上按住 Shift 捲動 |
| 移動目前的分頁 | 在分頁列上按住 Ctrl 捲動 |
| 關閉分頁 | Ctrl + Alt + W，或中鍵點擊 |

主快速鍵在 **設定 → 快速鍵** 裡修改。想給任何命令設定快速鍵，在命令面板裡找到它並按 **Alt + Enter**。
**以數字切換分頁** 預設為 **Ctrl + 1–9**，可在設定裡改成 **Alt + 1–9** 或 **關閉**。
也可以在某個應用程式分頁的右鍵選單裡單獨開關這個應用程式的數字切換。

**選用、預設關閉：** 游標暫留即切換、指標停在分頁上時顯示該視窗的預覽圖、用引導鍵選分頁
（Alt + F，再按顯示出來的選擇鍵）、分頁自動配色，以及 Alt+Tab 替代方案。

把檔案拖到一個分頁上並稍作停留，即可把那個視窗移到前面。在**檔案總管**的分頁上放開，
檔案會像檔案總管自己那樣放進它的資料夾：Ctrl 複製、Shift 移動、右鍵拖曳則詢問，
在檔案總管裡按 **Ctrl + Z** 可以復原。

## 功能

- **外觀：** 淺色、深色或跟隨 Windows；水平或垂直分頁；相連、資料夾、懸浮或傳統梯形樣式；
  依分頁、依應用程式或依群組著色。
- **釘選分頁：** 在分頁上按右鍵 → **釘選分頁**，讓它留在群組的開頭，不受 **關閉其他分頁**、
  **關閉右側分頁** 和 **關閉全部** 影響，重新啟動程式後依然保留。
- **應用程式規則：** 決定哪些執行中的應用程式有分頁、哪些自動群組。在 **跨應用程式群組** 下新增群組，
  可讓不同應用程式的視窗加入同一個群組；那裡某個應用程式自己的選單只會納入標題、視窗類別或命令列相符的視窗，
  適用於執行在 pythonw.exe 或 java.exe 之下的程式。靠拖曳分頁建立的群組會被記住，
  並在下方獨立的面板中列出。兩類群組都能固定顏色：在分頁上按右鍵 → **分頁顏色** →
  **為此群組記住顏色**，群組內每個分頁都會採用它。
- **群組內分割畫面：** 把一個群組裡的兩個以上視窗並排或上下顯示，像瀏覽器或編輯器那樣。
  在分頁上按右鍵 → **群組內分割畫面** 並為每一側挑一個視窗，也可以把分頁拖到視窗邊緣。
  拖曳窗格之間的分隔列可調整大小，在它上面按右鍵可對調、平均分配、切換方向或結束分割。
  想在同一個群組裡再開一組分割，先選一個不在第一組分割裡的分頁，再把它和另一個空閒分頁分割。
  點任何成員可把它的分割帶回前面。分割兩個窗格分頁之間的按鈕可以拖曳整組分割，點擊則開啟分割選單。
  分割命令預設沒有快速鍵；在命令面板裡找到命令按 **Alt + Enter** 即可指派。
- **群組編輯器：** 命令面板裡的 **編輯群組…** 會把每個群組顯示成一行分頁，未歸群的視窗列在下方。
  可在列之間拖曳分頁、拖到視窗上以分割它、或拖到 **新增群組**；在按 **儲存** 之前不會有任何實際變更。
- **工作區：** 儲存群組與視窗位置，再還原到已開啟的視窗上；未執行的應用程式可以被啟動並還原其視窗。
  **儲存工作區** 和 **還原工作區** 預設沒有快速鍵；在命令面板裡按 **Alt + Enter** 指派。
- **滑鼠手勢：** 在 **設定 → 手勢** 裡開啟，然後按住右鍵拖曳，例如先向上再向右切換到下一個分頁。
  一個手勢可以執行 WindowTabs 命令、送出快速鍵（包括 `Win` 組合鍵與媒體鍵），或執行自訂程式或命令；
  每個應用程式還可以有自己的一套，瀏覽器與檔案總管預設了上一頁、下一頁之類。
  選擇 **新增動作 → 手繪手勢** 後一筆畫出手勢，每次繪製都會在畫布下方加入一個樣本。
  用 **測試手勢** 試試變化，點 **儲存為樣本** 保留它。每次從圖形上的同一點出發、沿同一方向繪製。
  **手繪手勢相似度門檻（%）** 預設為 **80%**，練習與桌面手勢都依它判斷。
  繪製時會有即時軌跡跟隨指標，提示會顯示還能接哪些第二筆。不拖曳的右鍵點擊仍然開啟應用程式的選單。
  在 **全域 → 新增動作 → 螢幕邊緣或角落** 裡，可以選螢幕外緣並設定滾輪上/下或中鍵點擊，也可以選觸發角。
  每個觸發器可以指定自己的動作。顯示器之間的共同接縫會被忽略。繫結會列在 **全域** 下，儲存後生效。
  刪除某一類的最後一個繫結會關閉該類觸發。設定觸發角後才會出現角落延遲選項。
- **自訂程式與命令：** 在 **設定 → 快速鍵** 裡，可以把程式、腳本或 URI 加進全域快速鍵、命令面板或手勢，
  直接從那裡啟動——既方便開啟常用程式，也能接上 Windows 剪取工具（`Win + Shift + S` 或
  `ms-screenclip:`）、PowerToys 文字擷取（`Win + Shift + T`），或 Umi-OCR（`Umi-OCR.exe --screenshot`）
  這類離線 OCR 工具。要做電源操作，把程式寫成 `shutdown.exe`：參數填 `/r /t 0` 重新啟動、`/s /t 0` 關機、
  `/l` 登出。每個動作繫結各自的快速鍵。
- **工作列：** 可以選擇把每個群組合併成一個工作列按鈕。在支援的合併按鈕上，Windows 一次只顯示一個
  原生通知徽章。應用程式請求注意時分頁仍會閃爍，標題裡的數字也會保留顯示。
- **語言：** 20 種介面語言。跟隨 Windows，或在設定裡選擇。

<a href="docs/images/settings.png"><img src="docs/images/settings.png" width="600" alt="WindowTabs 設定視窗" /></a>

## 命令面板與命令列

**Ctrl + Alt + P** 開啟命令面板：輸入命令名稱後按 Enter。每個分頁選單項目、分割畫面命令、工作區命令和設定都在裡面，
旁邊顯示它們的快速鍵。開/關型設定顯示為開關，就地切換；多選項從清單中選擇；尺寸直接輸入、邊輸入邊儲存；
顏色用取色器選擇；其餘項目會開啟設定視窗並定位到它。**還原工作區…** 會列出已儲存的工作區。
對某個動作按 Alt + Enter 可設定快速鍵，效果與 **設定 → 快速鍵** 相同；對某個設定按快速鍵會開啟命令面板，
定位到它的選項或輸入框。視窗搜尋（**Ctrl + Alt + T**）和群組搜尋（**Ctrl + Alt + G**）都是獨立的面板：
切換視窗會搜尋目前群組的分頁或所有視窗，切換群組會列出開啟中的群組（**Alt + Enter** 可為整個群組繫結全域快速鍵）。

三個面板的搜尋規則一致：

- 詞可以任意順序輸入；每個詞都可以是名稱、應用程式名或命令別名的一部分，所以 `color tab` 能找到
  **分頁顏色…**，`merge` 能找到 **將此應用程式組成群組**。
- 也可以去掉空格，或輸入各詞的首字母：`movedown` 或 `md` 能找到 **下移**。這類比對排在含完整詞的項目之後。
- 輸入以修飾鍵或功能鍵開頭的快速鍵，例如 `ctrl+alt+t` 或 `f5`，可以查到哪個命令或視窗佔用了它。
- 上次的搜尋和最近用過的動作排在前面。
- **↑ / ↓** 和 **Page Up / Page Down** 移動，**Enter** 執行，**Esc** 返回或關閉，
  **Tab** 在視窗搜尋的各個範圍之間切換，**Ctrl + U** 清除輸入，**Ctrl + Backspace** 刪除一個詞。

在 `WindowTabs.exe` 所在資料夾開啟 PowerShell，也可以用同樣這些命令：

```powershell
.\WindowTabs.exe --command next-tab
.\WindowTabs.exe --command tab-color Blue
.\WindowTabs.exe --workspace "Project A"
.\WindowTabs.exe --group "C:\Program Files\App\app.exe" notepad.exe
.\WindowTabs.exe --commands
.\WindowTabs.exe --workspaces
```

`--group` 會啟動這些應用程式並把它們開啟的視窗歸到同一個群組，`--workspace` 還原一個已儲存的工作區；
兩者在 WindowTabs 未執行時都會把它啟動起來。`--commands` 列出所有命令及其 id，
`--workspaces` 列出所有已儲存工作區的名稱。

## 設定與更新

設定會自動儲存到 `%AppData%\WindowTabs\WindowTabsSettings.json`。
如需可攜使用，把這個檔案放在 `WindowTabs.exe` 旁邊即可。
匯出、匯入與重設在 **設定 → 支援** 裡。

更新時，從通知區域結束 WindowTabs，替換 exe 即可，設定會保留。

## 疑難排解

- **視窗上沒有分頁？** 檢查 **設定 → 應用程式規則**。對話框不會獲得分頁。
- **升級後行為怪異？** 使用 **設定 → 支援 → 還原預設設定**
  （舊的設定會先備份）。
- **要以系統管理員身分執行嗎？** 不需要，也不建議。Windows 會阻擋系統管理員視窗與一般視窗之間的部分輸入，
  而且一般視窗的群組即使開啟了 **合併工作列圖示**，也仍然各佔一個工作列按鈕；
  群組的分頁選單裡會說明原因。
- **把檔案拖到分頁上沒反應？** Windows 不允許從一般應用程式拖入以系統管理員身分執行的應用程式。

還是卡住了？[提出 issue](https://github.com/tjsky/WindowTabs/issues)，附上
**設定 → 支援** 裡的疑難排解報告。報告裡不含視窗標題和路徑。

## 開發

### 建置與執行

WindowTabs 是一個執行在 .NET Framework 4.8 上的 F# WinForms 程式，另有一個小的 C# 專案做 Win32 互通。
在 Windows 10 或 11 上建置：

**1. 安裝工具**

- [.NET 10.0 SDK](https://dotnet.microsoft.com/en-us/download/dotnet/10.0)：選 Windows 版安裝程式（通常是 **x64**）。
- [.NET Framework 4.8 Developer Pack](https://dotnet.microsoft.com/en-us/download/dotnet-framework/net48)：只裝執行階段不足以建置。

**2. 下載、建置並執行**

在你打算存放原始碼的資料夾裡新開一個 **PowerShell** 視窗：

```powershell
git clone https://github.com/tjsky/WindowTabs
cd WindowTabs
dotnet build WindowTabs.sln                 # Debug：WtProgram\bin\Debug\WindowTabs.exe
dotnet build WindowTabs.sln -c Release      # Release：WtProgram\bin\Release\WindowTabs.exe（單一檔案）
```

首次建置會下載 NuGet 相依套件，需要連上網路。執行產生的 exe 會讓 WindowTabs 進入通知區域。
Debug 建置可以在程式執行時重新建置；執行新產生的 exe 即可替換執行中的副本。
要重新建置 Release，先結束執行中的 Release 副本，它會鎖住輸出檔案。
如果提示找不到 `dotnet`，安裝後重開 PowerShell。

**或者用 Visual Studio**

安裝 [Visual Studio 2026](https://visualstudio.microsoft.com/downloads/)，勾選
**.NET 桌面開發** 工作負載，保留它預設建議的元件。開啟 `WindowTabs.sln`，
把 `WtProgram` 設為起始專案，按 **F5**。

歡迎 AI 輔助的貢獻。請確保你理解並測試過自己的變更。參見 [AGENTS.md](AGENTS.md)、
[架構說明](docs/architecture.md) 和 [測試說明](docs/testing.md)。

### 改程式碼前需要知道的事

- **執行緒：** 每個分頁群組跑在自己的 UI 執行緒上，主執行緒負責設定與視窗探索。跨執行緒呼叫走
  `Shared/Services.fs` 裡的轉接層。動這部分之前請先讀[架構說明](docs/architecture.md)。
- **介面文字：** 所有可見字串都在 `Shared/Strings.fs`，含上面列出的每一種語言的翻譯。
  先機翻出草稿是可以的，母語者再潤飾。
- **設定：** 名稱、預設值和範圍只在 `Shared/SettingsCatalog.fs` 宣告一次；
  設定視窗、搜尋和重設都從那裡讀取。
- **DPI 與主題：** 用邏輯像素並透過 `Dpi.scale` 縮放；在淺色、深色和高對比模式下都檢查你的介面。

## 程式碼簽署政策

上游的發行版本經過程式碼簽署：由 [SignPath.io](https://about.signpath.io) 免費提供簽署，
憑證來自 [SignPath Foundation](https://signpath.org)，由上游維護者
[@leafOfTree](https://github.com/leafOfTree) 核准，提交者與審閱者列在上游的
[貢獻者名單](https://github.com/leafOfTree/WindowTabs/graphs/contributors)裡。

本 fork 沒有自己的 SignPath 專案，因此這裡發布的 `WindowTabs.exe` 由 GitHub Actions
建置且**未簽署**，Windows 可能會在執行前詢問。如果你需要簽署版本，請從
[上游的 releases](https://github.com/leafOfTree/WindowTabs/releases) 取得。

發行用的二進位檔由 GitHub Actions 從原始碼建置，開發過程中有 AI 編碼助理參與，
但所有變更都由人類維護者審閱並合併。

### 隱私權政策

除非使用者或安裝、使用本程式的人明確要求，本程式不會把任何資訊傳輸到其他連網系統。

## 致謝與授權

由 Maurice Flanagan 於 2009 年建立（[mauricef/WindowTabs](https://github.com/mauricef/WindowTabs)），
經 [redgis](https://github.com/redgis/WindowTabs) 和 [payaneco](https://github.com/payaneco/WindowTabs) 接續。
[本 fork](https://github.com/tjsky/WindowTabs) 取自 [leafOfTree/WindowTabs](https://github.com/leafOfTree/WindowTabs)
並繼續維護，上游致謝與著作權聲明一併保留。[MIT 授權](LICENSE)。
