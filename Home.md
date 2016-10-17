初次使用 Git
首先是關於版本控制系統的說明. Git 屬於分散式版本控制系統, 各用戶可以在沒有網路連線與伺服器支援的情況下作業, 等工作告一段落, 再設法連上網路, 將近端的版本提交推送到遠端伺服器.

Git 是利用紀錄檔案快照的方式來保存版本, 而非儲存版本間的差異, 因此大部份的操作都可以在近端執行, 細節請參考 Git 基礎要點說明.

在 KMOL 相關課程中, Git 工具已經內建在可攜程式系統中, 只要啟動 start.bat, 就可以在對應的命令列中執行 Git 指令. 其中可攜 Git 工具下載自 https://git-scm.com/download/win.

課程的進行, Git 倉儲都是在 github.com 中建立, 然後再 git clone 到近端進行改版, 但是也可以直接在近端起始 Git 倉儲, 相關說明請參考 如何起始倉儲.

當使用者初次在 CADLAB 電腦輔助設計室使用可攜系統, 必須設定用戶的識別資料:

git config --global user.name "s學號"

git config --global user.email s學號@gm.nfu.edu.tw

設定後, .gitconfig 檔案會存放在 y:\home\ 目錄中, 使用者可以將完成設定的 .gitconfig 檔案存在自己的 USB 隨身碟或網路上, 以便備用.

另外, 若希望 Git 指令也使用系上的代理主機, 則可利用下列指令設定:

git config --global http.proxy http://proxy.mde.tw:3128

git config --global https.proxy http://proxy.mde.tw:3128

完成設定後, 代理主機資料也會存入 y:\home\.gitconfig 檔案中.