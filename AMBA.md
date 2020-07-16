§ AMBA 
======

AMBA Overview
-------------

> <img width="1000" src="https://developer.arm.com/-/media/Arm%20Developer%20Community/Images/Block%20Diagrams/AMBA-Overview-Diagram.png?revision=f04576d8-e26c-4597-ba0a-b4ddd6f06a01&h=387&w=800&la=en&hash=92D39D5E6176DCED8E66956F04DFBE21855D1FB0" alt="AMBA-Overview-Diagram" title="AMBA-Overview-Diagram"><br/>
> Link: [AMBA-Overview-Diagram](https://developer.arm.com/-/media/Arm%20Developer%20Community/Images/Block%20Diagrams/AMBA-Overview-Diagram.png?revision=f04576d8-e26c-4597-ba0a-b4ddd6f06a01&h=387&w=800&la=en&hash=92D39D5E6176DCED8E66956F04DFBE21855D1FB0, "AMBA-Overview-Diagram") 

 - AHB : 
 - AXI : 다중 채널 버스, 읽기/쓰기에 최적화. __AHB와 가장 다른 점은 채널의 도입__


§ A1.3 AXI Architecture 
=======================

A1.3.1. Channel definition
--------------------------

 - 독립적인 5개의 channel 들은 **VALID** 와 **READY** 신호의 set 으로 구성된다. 
   * two way handshake mechanism 
   * VALID ? 그 channel 에서 유효한 주소, 데이터나 제어 신호가 사용 가능할 때
   * READY ? destination 이 정보를 accept 할 수 있을 때 READY 신호를 사용한다.
   * LAST ? read data channel 과 write data channel 은 둘다 LAST 신호를 포함하는데, 이는 transaction 의 마지막 data 의 transfer을 가리킨다. 
   * BRESP ? transaction 이 정상적으로 완료 되었다.

 - READ / WRITE address channels 
   * READ / WRITE transaction 은 각자 address channel 을 가지고 있고, 그 channel 이 transaction 에 필요한 address, control 정보를 가지고 있음. 

 - READ / WRITE data channels
   * READ data channel
      + read data / read response info __from slave to master__ 를 모두 가지고 있음. 
      + read transaction 상태에 대한 response 
   * WRITE data channel
      + write data info __from master to slave__  
      + read transaction 상태에 대한 response 
 - WRITE response channel 
   * slave 가 WRTIE reponse 를 보내는데 사용. transaction 이 모두 끝날때만 사용.

> <img width="500" src="https://lh3.googleusercontent.com/proxy/VDzuLKmLjJDf55D5Sok7knFw2vc5LGUSsVCQlq4ZLBgGUYLGFGeBvaoUGAc7Q9JCHbptnTNrsgDxFHzRKZ3F_dLQl65aFyRVah31Prjx4XPb-qNc9QHf9frJtB_ONQpquF9L9EPsk-cUg7Dt" alt="AXI-READ-channels" title="AXI-READ-channels"><br/>
> Link: [AXI-READ-channels](https://lh3.googleusercontent.com/proxy/VDzuLKmLjJDf55D5Sok7knFw2vc5LGUSsVCQlq4ZLBgGUYLGFGeBvaoUGAc7Q9JCHbptnTNrsgDxFHzRKZ3F_dLQl65aFyRVah31Prjx4XPb-qNc9QHf9frJtB_ONQpquF9L9EPsk-cUg7Dt, "AXI-READ-channels") 

> <img width="500" src="https://lh3.googleusercontent.com/proxy/xiP3jUKUkCLopGsZQnW30WHk2u8TWgnwzNixp-lbuWmI0fDvyubHLt_d-pJSbBJNVuzbP_lIuwnIqQ8iKOHE5n65qDEuAX3m4meJG0KhYv2ZhYLVeoVPpcJJ5Xn5uGzVXGWUNKprhBf1Vg-LkVc" alt="AXI-WRITE-channels" title="AXI-WRITE-channels"><br/>
> Link: [AXI-WRITE-channels](https://lh3.googleusercontent.com/proxy/xiP3jUKUkCLopGsZQnW30WHk2u8TWgnwzNixp-lbuWmI0fDvyubHLt_d-pJSbBJNVuzbP_lIuwnIqQ8iKOHE5n65qDEuAX3m4meJG0KhYv2ZhYLVeoVPpcJJ5Xn5uGzVXGWUNKprhBf1Vg-LkVc, "AXI-WRITE-channels") 


A1.3.3. Register slices
-----------------------

 -  



A3.2.1. Handshake process
-------------------------

 - VALID / READY : address, data, and control 에 대한 정보를 transfer 하는 과정에서의 handshake process
   * VALID ? __source__ 가 만드는 신호. address, data, and control 정보가 available 할 때를 가리킨다.
   * READY ? __destination__ 이 만드는 신호. information 을 accept 할 수 있다는 것을 의미
   * VALID & READY 가 모두 HIGH 일 때 transfer 이 일어난다. 

> <img width="700" src="https://image.slidesharecdn.com/ambaaxi2932015-150331211630-conversion-gate01/95/amba-axi-29-32015-27-638.jpg?cb=1427854678" alt="VALID-READY handshake" title="VALID-READY handshake"><br/>
> Link: [VALID-READY handshake](https://image.slidesharecdn.com/ambaaxi2932015-150331211630-conversion-gate01/95/amba-axi-29-32015-27-638.jpg?cb=1427854678, "VALID-READY handshake") 


