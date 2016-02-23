# Lab2 Preview Report 
### Topics
* Booting process of an embedded system board 
* OS kernel and file system

### Booting process of an embedded system board
* **Introduction**  
 在第二次實驗中，我們將學習如何Booting an embedded Linux System。而本次實驗我們採取兩種方法：
 
 第一種方法：第一步會先安裝kermit---為一種檔案傳輸協定，並搭配RS232進行檔案傳輸。確認其運行成功後，離開並進行U-boot的安裝，將其安裝           在ARM板子上的快閃記憶體內，而在此過程中我們運用了imx_usb_loader，並學習到打包及壓縮檔案的技巧及指令。再來會安裝所謂的tftp，下載大型  檔案，建立U-boot的環境並boot with Ramdisk，最後確認是否boot into a rootfs。

 第二種方法：將kernel及rootfs安裝至SD card，利用U-boot boot the boards with a root在SD card的partition，因此將再次操作分割SD卡。
 
* **Related parts of our lab**  
 學習如何boot Nitrogen6X，並在實驗過程中學習各種Linux指令的操作，如打包壓縮檔案等，還有tftp的觀念在以後做網路傳輸相關的操作也很重要。
  
* **Questions about the topic or our lab**  
 Lab的說明中有提到kermit適用在大部分電腦及OS，那其他的相關軟體在什麼狀況下可以取代他呢？   

### OS kernel and file system
* **Introduction**  
 kernel是一種系統的核心，由C語言及組合語言寫成，由GNU訂定的條款中釋出。提供硬體、磁碟甚至檔案的基本操作控制的系統軟體。而file system顧名思義就是一種檔案的系統，使用樹形圖分支的概念，讓檔案循著路徑存取而非磁碟硬體的區塊存取觀念。
 
* **Related parts of our lab**  
 實驗中我們會安裝kernel及rootfs至SD card中，完成boot the ARM的動作於SD的各部分，在boot with Ramdisk時，Ramdisk即為一種文件系統，不過是動態記憶體因此直接關掉板子電源就會全數消失。
  
* **Questions about the topic or our lab**  
 kernel在boot the board時究竟處理了那些事情？    