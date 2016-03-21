# Lab 6 Building a Root File System 
### Topics
* Root file system build tools (do not limited to Linux or Yocto) 

### Root file system build tools (do not limited to Linux or Yocto) 
* **Introduction**  
 在第二次實驗中，我們將學習如何Booting an embedded Linux System。而本次實驗我們採取兩種方法：
 
 第一種方法：第一步會先安裝kermit---為一種檔案傳輸協定，並搭配RS232進行檔案傳輸。確認其運行成功後，離開並進行U-boot的安裝，將其安裝           在ARM板子上的快閃記憶體內，而在此過程中我們運用了imx_usb_loader，並學習到打包及壓縮檔案的技巧及指令。再來會安裝所謂的tftp，下載大型  檔案，建立U-boot的環境並boot with Ramdisk，最後確認是否boot into a rootfs。

 第二種方法：將kernel及rootfs安裝至SD card，利用U-boot boot the boards with a root在SD card的partition，因此將再次操作分割SD卡。
 
* **Related parts of our lab**  
 學習如何boot Nitrogen6X，並在實驗過程中學習各種Linux指令的操作，如打包壓縮檔案等，還有tftp的觀念在以後做網路傳輸相關的操作也很重要。
  
* **Questions about the topic or our lab**  
 Lab的說明中有提到kermit適用在大部分電腦及OS，那其他的相關軟體在什麼狀況下可以取代他呢？   