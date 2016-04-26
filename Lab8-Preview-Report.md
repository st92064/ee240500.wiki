# Lab8 Preview Report 
### Topics
* Linux device driver 
* GPIO and I2C 

### Linux device driver 
* **Introduction**  
 Device Driver，(通常稱driver)，用來控制連接於電腦的特定硬體裝置，是一種電腦中的溝通硬體及軟體的程式，有了裝置驅動程式，通常就不需要知道太多硬體的細節就能直接使用。
 
 而在Linux中，有三種基本類型：字元裝置，塊裝置和網路介面。字元裝置(Character Device)較為簡易，常見有鍵盤、滑鼠、印表機等，雖然稱字元裝置但實際並非一定為字元，只要可使用串流型式即可，因此又稱為串流裝置(Stream Device)。塊裝置是形成file system的基礎，除了基本的檔案操作，還有區塊性的操作(block device operations)。網路介面有網路定址等相關特性，舉例而言，其通常支援TCP/IP，以形成網路子系統，像是必須支援封包傳送機制、網路位址的ARP等，通常網路介面的驅動程式最為複雜。

* **Related parts of our lab**  
 這次lab裡，會利用scull driver來驅動一塊記憶區，並展示之。
  
* **Questions about the topic or our lab**  
 No question.   

### GPIO and I2C 
* **Introduction**  
 GPIO(General purpose input/output)主要的用途為供使用者藉由程式自由控制之，也被稱為User-Programmable General-Purpose I/O，也就是能依照需求，將GPIO當成Input，Output或是共同雙向使用。

 I2C則是Philips為了讓主機板、嵌入式系統或手機用以連接低速週邊裝置而發展，一種串行數據通信協議，僅使用兩根信號線：SerialClock（簡稱SCL）和SerialData（簡稱SDA），正確讀法為"I-squared-C"。
 
* **Related parts of our lab**  
 這次lab將會在Nitrogen6X的GPIO使用上操作，並熟悉各個pin腳的腳位編號。
  
* **Questions about the topic or our lab**  
 No question. 