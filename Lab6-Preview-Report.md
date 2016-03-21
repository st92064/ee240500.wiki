# Lab6 Preview Report 
### Topics
* Root file system build tools (do not limited to Linux or Yocto) 

### Root file system build tools (do not limited to Linux or Yocto) 
* **Introduction**  
 要讓一個作業系統正常運作，除了需要kernel，再來最重要的應該就為file system，裡頭存放著各種系統運作時所需的檔案及資料。而root file system就是存放著各式各樣在開機時所需要用到的最基本工具、設定檔及資料夾等，可以說是file system的最小單位。而我們要建立這些東西，就需要做一個build system的動作，也就是所謂的build automation，組建自動化，用意是避免自己花太多時間定義所需要使用的應用程序，因此使用build tools來執行上述動作將會省去很多時間，有著讓source code不被特定環境限制、加快編譯及處理、與其他版本相映照以修正問題等好處。

 以下列出幾種build tools來做介紹：


 
* **Related parts of our lab**  
 學習如何boot Nitrogen6X，並在實驗過程中學習各種Linux指令的操作，如打包壓縮檔案等，還有tftp的觀念在以後做網路傳輸相關的操作也很重要。
  
* **Questions about the topic or our lab**  
 Lab的說明中有提到kermit適用在大部分電腦及OS，那其他的相關軟體在什麼狀況下可以取代他呢？   