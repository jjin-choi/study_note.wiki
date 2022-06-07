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
#### 1. 컴퓨터 네트워크 기본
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
   + a human protocol and a computer network protocol: All communication in Internet coordinated by protocols. 
   + 
