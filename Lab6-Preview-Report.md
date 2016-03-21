# Lab6 Preview Report 
### Topics
* Root file system build tools (do not limited to Linux or Yocto) 

### Root file system build tools (do not limited to Linux or Yocto) 
* **Introduction**  
 要讓一個作業系統正常運作，除了需要kernel，再來最重要的應該就為file system，裡頭存放著各種系統運作時所需的檔案及資料。而root file system就是存放著各式各樣在開機時所需要用到的最基本工具、設定檔及資料夾等，可以說是file system的最小單位。而我們要建立這些東西，就需要做一個build system的動作，也就是所謂的build automation，組建自動化，用意是避免自己花太多時間定義所需要使用的應用程序，因此使用build tools來執行上述動作將會省去很多時間，有著讓source code不被特定環境限制、加快編譯及處理、與其他版本相映照以修正問題等好處。

 以下列出幾種build tools來做介紹：
* BusyBox 

 BusyBox是一個遵循GPL協議、以自由軟體形式發行的應用程式，常為嵌入式系統使用。主要功能是提供了各種常用的指令來操作系統，並且將所有指令包成一個執行檔，因為各項指令經過改寫，編譯出來的執行檔大小會較一般 Linux 上使用的指令來得小，很適合在嵌入式系統這種資源有限的情況下使用。

* Apache Ant 

 Apache Ant，是將軟件編譯、測試、部署等步驟連結在一起後進行自動化的一個工具，大多用於JAVA環境中的軟件開發，由Apache軟件基金會所提供。一般情況下，XML檔案名為build.xml。

* Buildroot  

 Buildroot由community所開發，主要用於簡單系统或嵌入式系统的編譯，支持多種CPU的架構，例如x86、ARM等。

* Yocto Project 

 是一個用來協助建立Linux嵌入系統的專案，Yocto專案包含建立客製Linux發行版本的各種工具，可以讓對Linux嵌入系統不熟的人也可透過這個工具來建立自已的Linux發行版本。
 
* **Related parts of our lab**  
 通常在build system時都會先將原始碼編譯，因此本實驗一開始也先執行取得原始碼的步驟，並呼叫bitbake開始安裝build system，可以用-g指令觀看目前的dependency tree。再來會取得Yocto-built的images，再加入一些套件看能否使用，比方用ssh登入板子等。
  
* **Questions about the topic or our lab**  
 Windows也有build system嗎？   