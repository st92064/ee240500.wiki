# Lab3 Preview Report 
### Topics
* Cross-compiler tool chains 
* CMake 

### Cross-compiler tool chains
* **Introduction**  
 Cross-compiler tool chains其實可以分開來看，分成Cross-compiler及tool chains兩部分。

 要知道Cross-compiler是什麼，就必須先了解三個概念——build、host和target，分別是編譯gcc的平台，運行gcc的平台，和gcc編譯產生程式運行的平台。當build=host，但target不同，就是Cross-compiler了，就好比要開發一個能在手機上運行的程式，使用的編譯器能在PC及MAC上運行但卻無法在手機上作用；而tool chains就是一套能讓你編譯、連結、除錯程式的軟體，包含ld(loader)、as(assembler)、gcc(C compiler)等。

 因此Cross-compiler tool chains簡單來說就是跨平台可以正常使用的軟體，最常用的應該就屬編譯器了。當想編譯kernel或是bootloader等就必須使用上述工具，基本上可以從GNU的FTP上下載，但從載下來到能順利使用中間必須經過一段龐大複雜的編譯過程，不過幸運的是許多網站也提供許多別人編譯好的工具包，諸如ARM等的常用平台的tool chains都找得到。
 
* **Related parts of our lab**  
 在本次實驗中，我們將會安裝ARM上的GCC，也就是the cross compiler for ARM，它也將會被用來編譯許多程式，kernel、application、libraries等。
  
* **Questions about the topic or our lab**  
 Why do we compile the cross compiler for ARM by ourselves?   

### CMake
* **Introduction**  
 CMake為「cross platform make」的縮寫，是開源跨平台的自動化建置系統。CMake並不直接建構出最終的軟體，而是依照平台、編譯器產生標準的建構檔（如 Unix Makefile 或 Microsoft Visual Studio 的 projects/workspaces），然後再依一般的建置方式使用。

 總言之，CMake是個開源且跨平台的編譯及測試程式。
 
* **Related parts of our lab**  
 In lab3,we use CMake to set auto cross-compile for OpenCV,and then Cross-compile an OpenCV.  

* **Questions about the topic or our lab**  
 Can we also use CMake in Windows?    