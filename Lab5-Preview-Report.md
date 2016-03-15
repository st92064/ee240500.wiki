# Lab5 Preview Report 
### Topics
* Accelerometers 
* Web framework like ruby on rails, django, etc. 

### Accelerometers
* **Introduction**  
 加速度計，顧名思義是用來測量加速度的器具，不過值得一提的是，他所測定的加速度不是一般人認知單純的速度變化量，而是所謂的"無重力"加速度。

 而在結構上來講，其內部簡單說就是有彈簧阻尼等裝置，藉由Feedback的概念再從中測量其加速度，現今的加速度計通常做成微小的機電系統(MEMS)，用於各種工程及電器用品，比方Wii、手機等，更多的還有被應用在地震研究上。
 
* **Related parts of our lab**  
 在本次實驗中，我們將會使用Freescale的FRDM-KL25Z，一塊承載著3軸動作感應器、觸碰感測器，及RGB LED燈的板子，進行一些動態的移動動作，並接收其上的資料顯示於主機中，當然在啟用這塊板子的過程也會再次學習cross-compile等。 
  
* **Questions about the topic or our lab**  
 Why do we boot the FRDM-KL25Z both on Windows and Ubuntu? 

### Web framework like ruby on rails, django, etc.
* **Introduction**  
 Web framework是一種電腦軟體框架，可以支援網站相關的開發。根本上來說，Web framework是一系列文件的集合，一種開源的網路應用程式框架，旨在讓使用者可以不必為了需要的功能親自撰寫密密麻麻的程式，藉由與其他開源軟體的互通性，組合出所需的方案。可能是不同種類的程式語言，在使用各式Web framework的同時，也學習其他開發者的邏輯及撰寫方法。 
 
* **Related parts of our lab**  
 本次實驗用到了httpd，一種用於www伺服器上的軟體，經過改良後為Apache，我們必須安裝其至Nitrogen6X上，因此必須學習Web framework的觀念。 
  
* **Questions about the topic or our lab**  
 Why do we use httpd in this experiment? 