# How it works
FreeDSP Catamaran is a dual-mono construction. It is inconvenient if the controls are not chained. So we need to communicate between the two boards.  
The interlink cable enables 8-slot TDM communication between the two boards.  You can exchange the numbers of eight up to 24-bit AUX-ADC data or Audio samples between the two boards. 
  
## Construction
The J3 header has outputs on the odd side and Inputs on the even side.  
### J3 ODD SIDE  
|(L) Normal|(R) Reversed|Signal|
|------|--------|------|
|1|10|TDM SEND DATA OUT|
|3|8|MCLK OUT|
|5|6|DGND|
|7|4|BCLK SEND OUT|
|9|2|TDM SEND SYNC OUT|  
   
### J3 EVEN SIDE  
|(L) Normal|(R) Reversed|Signal|
|------|--------|------|
|2|9|TDM RECIEVE SYNC IN|
|4|7|RECIEVE BCLK IN|
|6|5|TDM LINK ENABLEn|
|8|3|EXTERNAL MCLK IN|
|10|1|TDM RECIEVE-DATA IN|  
  
There are two ways to complete the interlink connection.  
### 1. Using a normally connected ribbon cable.
You need to 180 degrees turn the J3 pin-socket on the Left channel board.  

### 2. Using a special flip-cross-connected ribbon cable.   
Use a reverse-order connected cable. J3 pin-socket can be mounted normally on both boards.
