# Lab5 Preview Report 
### Topics
* Accelerometers 
* Web framework like ruby on rails, django, etc. 

### Accelerometers
* **Introduction**  
 NFS，Network file systems的縮寫，最常使用在Unix系統上的分散式file system，旨在想讓不同的機器、不同的作業系統可以彼此分享個別的檔案，是由Sun這間公司所發展出來的。而在其他平台如Microsoft，我們常用SMB，也是一種網路檔案共用通訊協定，亦或是MAC上的AFP等。

 而在分享檔案的這項服務上，概念就是透過網路連接，利用NFS的伺服器將遠端伺服器中的檔案直接掛載到自己的PC中，只要將權限調整好，就可以照平常一樣在本機中下指令進資料夾開檔案，非常方便。

 不過在使用這項服務的過程中，相信絕對是會用到大量的檔案存取及程式使用，在用到不同的功能時意味著會用許多port number傳輸資料，此時就需要遠端程序呼叫(RPC)的功能來幫忙。
 
* **Related parts of our lab**  
 在本次實驗中，我們將會安裝NFS的伺服器，連接PC及Nitrogen6X，學習建立掛載點將主機裡的檔案路徑掛載進板子裡。結束以上動作後先進行簡單的helloworld的程式運行，再將NFS掛載的檔案路徑當作板子的rfs使用並boot Nitrogen6X。
  
* **Questions about the topic or our lab**  
 Are there any other network file systems used on Unix?  

### Web framework like ruby on rails, django, etc.
* **Introduction**  
 NFS，Network file systems的縮寫，最常使用在Unix系統上的分散式file system，旨在想讓不同的機器、不同的作業系統可以彼此分享個別的檔案，是由Sun這間公司所發展出來的。而在其他平台如Microsoft，我們常用SMB，也是一種網路檔案共用通訊協定，亦或是MAC上的AFP等。

 而在分享檔案的這項服務上，概念就是透過網路連接，利用NFS的伺服器將遠端伺服器中的檔案直接掛載到自己的PC中，只要將權限調整好，就可以照平常一樣在本機中下指令進資料夾開檔案，非常方便。

 不過在使用這項服務的過程中，相信絕對是會用到大量的檔案存取及程式使用，在用到不同的功能時意味著會用許多port number傳輸資料，此時就需要遠端程序呼叫(RPC)的功能來幫忙。
 
* **Related parts of our lab**  
 在本次實驗中，我們將會安裝NFS的伺服器，連接PC及Nitrogen6X，學習建立掛載點將主機裡的檔案路徑掛載進板子裡。結束以上動作後先進行簡單的helloworld的程式運行，再將NFS掛載的檔案路徑當作板子的rfs使用並boot Nitrogen6X。
  
* **Questions about the topic or our lab**  
 Are there any other network file systems used on Unix?  