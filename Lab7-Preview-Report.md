# Lab7 Preview Report 
### Topics
* Source code debugger 
* System emulator 

### Source code debugger
* **Introduction**  
 Linux最常用的debug程式，稱為GNU Debuger---GDB，不如Dos或windows底下的SoftIce那麼好，但也有諸多用途。GDB將程式分成一個個frame，每個frame都對應到一個程式的subroutine。如需用GDB除錯，必須在編譯時附帶-g，使gcc多些除錯資訊到程式裡。而其除了在本機除錯外，也可以透過網路對target端的程式進行。
 
* **Related parts of our lab**  
 這次lab裡，會先利用helloworld.c進行GDB，並接著於Nitrogen6X板子上使用GDB、GDBserver。
  
* **Questions about the topic or our lab**  
 No question.   

### System emulator
* **Introduction**  
 System emulator提供一個可以執行完整作業系統的平台，具有模擬處理器且原理類似於一個實際的嵌入式主板，e.g.Nitrogen6X。如QEMU，經由kqemu加速器，甚至能使其速度模擬至接近真實電腦。
 
* **Related parts of our lab**  
 在這次lab中，會使用QEMU並執行gdbserver。經連線到host後就能在ubuntu上運作。
  
* **Questions about the topic or our lab**  
 No question. 