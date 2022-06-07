### Contents
- Dev
- Network
- Storage
- Security
- Database
- Virtualization

### DevOps
- Development (개발) 과 Operations (운영) 이 합쳐진 단어로 하나의 아이디어 (새로운 소프트웨어 기능, 개선 요청 또는 버그 수정 등) 가 사용자에게 가치를 제공할 수 있도록 운영 환경에서 개발부터 배포로 진행되는 프로세스의 속도를 높이는 접근 방식을 의미한다. 
- 현재 작업 수행 방식을 넘어서는 프로세스 변경이 필요함에 따라, 수행하는 작업도 변경될 수밖에 없다. DevOps는 기존의 동일한 모놀리식 소프트웨어의 개발을 가속화하는 것뿐 아니라 이러한 지속적인 개발 흐름에 더욱 적합한 새로운 종류의 소프트웨어를 개발하는 것과 관련이 있다. 

- 이런 이유로 DevOps 팀이 [마이크로서비스] 아키텍처를 사용하여 소프트웨어를 구축하고 [API] 로 이러한 서비스를 함께 연결하는 경우가 많다. DevOps 팀이 각각의 기능을 더 작은 단위로 구축함으로써 서비스를 보다 신속하게 제공 가능하므로 이러한 서비스와 API가 관리되는 방식에 중점을 두고 이 모두를 통합할 수 있는 애자일 통합과 같은 전략을 수립해야 한다.

### Network
#### 1. 컴퓨터 네트워크 기본 1
- network edge 에 사용자가 위치하고 network core 에 라우터가 위치. 
   + network edge: applications and hosts
   + network core: routers, network of networks
   + access networks, physical media communication links

- The network edge
   + end systems (hosts): run application programs (e.g. web, email).  
   + client/server model: client host requests, receives service from always-on server. 
     * (client) 자기가 원할 때 link 에 연결해서 서버로부터 정보를 가져오는 요소. 
     * (server) 24 시간 연결되어 있어서 client 로부터의 요청을 기다리는 요소. 
   + peer-peer model
 
- The network edge: connection-oriented service
   + goal: data transfer between end systems. 
   + TCP (Transmission Control Protocol): connection-oriented service 를 제공하는 통신 방법. 
     * client 에게 다음과 같은 내용을 제공한다. 
     * reliable, in-order byte-stream data transfer. 메시지를 빠뜨리지 않고 순서대로 도착한다. 
     * flow control: sender won't overwhelm receiver. sender 가 데이터를 보낼 때 receiver 에게 알맞은 속도로 조절하여 전달해준다. 
     * congestion control: sender slow down sending rate when network. 네트워크 상황에 맞게 전달한다. 
     * computing resource, networking resource 가 많이 소요된다. 

- The network edge: connectionless service
   + goal: data transfer between end systems. 
   + UDP (User Datagram Protocol) 
     * connectionless
     * unreliable data transfer
     * no flow control 
     * no congestion control 
     * 데이터가 안정적으로 잘 전송되는지 상관없이 보내기만 하고 싶다면 UDP 를 써도 좋다. 
     * 음성 전화는 몇 개 정도 유실되어도 사람들이 감지를 못하기 때문에 UDP 를 사용해도 된다. 
     * 대부분의 경우는 reliable 한 게 필요하므로 TCP 를 사용한다. 
   + packet: 편지 봉투처럼 메시지가 담긴 것. 

- What's a protocol? 
   + All communication in Internet coordinated by protocols. 

- The network core
   + mesh of interconnected routers
   + 출발지에서 목적지까지 데이터를 어떻게 전달을 할까?
   + the fundamental questions: how is data transferred through net?
     * circuit switching: 출발지에서 목적지까지 가는 길을 미리 예약을 해두고 특정 사용자만 사용하도록. 예전 유선 전화망이 이 방식을 사용.  
     * packet-switching: statistical multiplexing. packet 단위로 받아서 그 때 그 때 올바른 방향으로 전송하는 방식. 

- Packet switching versus circuit switching
   + router 에서 나타는 데이터의 bandwidth 가 1 Mbps 라고 하면 (초당 1Mbits) 
     * 각 user 은 internet 을 사용할 때 100 Kbps 데이터를 보낸다고 가정. 
     * 이를 circuit switching 을 사용하면 최대 10 명까지 user 만 지원해 줄 수 있다. 
     * packet switching 은 최대 사용자는 제한이 없음. 

- How do loss and delay occur?
   + packets queue in router buffers. 
   + packet 을 받고 다음 packet 을 받기 까지 얼마 만큼의 delay 가 생길까? 

- Delay in packet-switched networks
   + 1. nodal processing: 목적지를 확인하고 output link 를 결정
   + 2. queueing: 만약 user requests 가 bandwidth 보다 클 경우에는 임시 저장 buffer 혹은 queue 라 불리우는 저장 장소가 존재한다. 따라서 outgoing edge 에서 기다리는 시간이 존재할 수 있다. 
     * 사람들이 인터넷을 사용하는 pattern 에 따라 delay 가 달라질 수 있다. 
   + 3. transmission delay: 첫번째 bit 가 전송된 시점부터 마지막 bit 가 전송 완료된 시점까지 걸린 시간. 
     * R: link bandwidth (bps) 
     * L: packet length (bits) 
     * time to send bits into link = L/R
     * router bandwidth 가 pipe 이고 packet 이 양동이라고 하면 양동이에 담긴 물을 pipe 로 넣어 보낼 때 pipe 가 좁으면 시간이 오래 걸리고 pipe 가 넓으면 시간이 조금 걸린다. 
     * router bandwidth 을 높이기 위해 케이블을 넓은 것으로 교체하는 방법. 
   + 4. propagation delay: 마지막 bit 가 link 에 올라와서 다음 router 에 도달할 때까지 걸린 시간. 단순히 전자기파 속도. 빛의 속도. link 길이를 빛의 속도로 나눈 것. 길면 delay 가 길고 link 가 짧으면 delay 가 짧아진다. 
     * d: length of physical link
     * s: propagation speed in medium
     * propagation delay = d/s
   + s and R are very different quantities !!!
   + ![packet-switch-delay](https://blog.kakaocdn.net/dn/VAnM2/btrko7yYLrK/ubuHZaPAvOF9TW3i20Kwek/img.png)

- network 상에서는 queue 보다 더 많이 packet 이 들어오면 데이터가 loss 되는데 TCP 에서는 어떻게 reliable 할 수 있을 것인가?
   + 유실이 있기 마련이므로 재전송을 해주어야 한다. 
   + 그럼 누가 재전송을 할 것인가? 직전 router 가 재전송 해주는 방법이 있을 것이고 다시 처음부터 재전송해주는 방법이 있을 수 있다. 
   + TCP 는 가장 처음 위치에 있는 router 가 재전송을 담당한다. 
     * 가장 처음 router 에 모든 client edge 정보를 가지고 있고 나머지는 전달만 한다. 
     * 중간에 있는 router 은 빨리 전송하는 것만을 목적으로 한다. 
     * 현재 internet 디자인은 모든 기능적인 메커니즘을 edge 에서 하고 dump core 에서는 단순 전송만 담당하도록.

#### 2. 컴퓨터 네트워크 기본 2
- Four sources of packet delay: packet 이 중간에 여러 router 을 거쳐서 전송되는데 이 때 router 가 packet 을 받아서 알맞은 방향으로 전달하는 과정에서 delay 가 발생한다. 
   + delay 분류
     * nodal processing delay: packet 을 검사하는데 걸리는 시간 (최종 목적지는 어디인지, 다음 router 는 무엇일지) 
     * queueing delay
     * transmission delay
     * propagation delay
   + 한 번에 동시에 많은 사용자가 router 에 packet 을 보낼 경우에 문제가 발생할 수 있으며 일부는 queue 에 packet 이 쌓이겠지만, queue 보다 더 많은 packet 이 들어오게 되면 packet loss 가 일어난다. 
