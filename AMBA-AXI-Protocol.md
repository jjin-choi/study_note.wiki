§ A1.3 AXI Architecture 
=======================

A1.3.1. Channel definition__
-----------------------------

 - 독립적인 channel 들은 **VALID** 와 **READY** 신호의 set 으로 구성된다. 
   * two way handshake mechanism 
   * VALID ? 그 channel 에서 유효한 주소, 데이터나 제어 신호가 사용 가능할 때 
   * READY ? destination 이 정보를 accept 할 수 있을 때 READY 신호를 사용한다.
   * LAST ? read data channel 과 write data channel 은 둘다 LAST 신호를 포함하는데, 이는 transaction 의 마지막 data 의 transfer을 가리킨다. 

__READ and write address channels__

