# Research - Message-oriented middleware (MOM)

### Middleware
<img src=https://user-images.githubusercontent.com/61186671/191001916-47fc732a-151d-447c-a920-7f8ab47e420a.png width=350px/>

***

### Middleware의 종류 
- **Synchronous messaging models**
  - Remote procedure call(RPC) based middleware
  - Object request broker(ORB) based middleware
- **Asynchronous messaging models**
  - Message-oriented middleware or MOM-based middleware

모든 종류의 Middleware는 어떤 소프트웨어 컴포넌트가 다른 네트워크에 존재하는 소프트웨어 컴포넌트에 영향을 끼치는 것을 가능하게 한다. RPC-based middleware와 ORB-based middleware는 컴포넌트가 서로 강하게 결합되어 있는 시스템을 이루는 반면, MOM-based middleware는 컴포넌트간의 결합이 느슨하다. RPC, ORB 기반의 시스템에서는 하나의 프로시저가 다른 프로시저를 호출했을 때, 호출된 프로시저가 응답할 때까지 기다려야만 다른 작업을 수행할 수 있기 때문이다.

***

### Message-oriented Middleware

<img src=https://user-images.githubusercontent.com/61186671/191002107-aba5a822-00f2-4f0a-bebd-1b211e0f226b.png width=500px/>

***

- 분산 시스템간의 메시지 송수신을 지원하기 위한 소프트웨어 또는 하드웨어 인프라를 말한다.
- Middleware의 한 종류로써, 분산 시스템에 배포된 애플리케이션이 각자의 기능 및 역할에 집중할 수 있도록 도와준다.
- 이를 이용하면 다양한 애플리케이션을 이기종 플랫폼에 분산시킬 수 있으며 여러 운영체제 및 네트워크 프로토콜에 관계없이 개발할 수 있으므로 개발의 복잡성을 감소시킨다.
- 다양한 운영체제, 네트워크 인터페이스의 세부사항과 애플리케이션들 사이에 하나의 통신 계층을 생성하며 이 통신 계층을 통해 독립적으로 개발되고 서로 다른 네트워크 플랫폼에서 실행되는 애플리케이션들을 느슨하게 결합(loose coupling)하여 상호작용할 수 있게 도와준다.
- 일반적으로 Client와 Server사이의 비동기적 통신을 지원한다.
- MOM 기반의 시스템은 Client, Message, Provider로 구성된다.
    - Message provider는 Client로 부터 요청된 메시징 작업을 중재한다.
    - Client는 메시지를 전송하기 위해 Provider에 의해 관리되는 목적지로 API를 호출한다.
    - API가 호출되면, Provider 서비스는 메시지를 라우팅하고 목적지에 전달한다.
    - 이처럼 Provider를 통해 메시지 전송이 중재되는 메시징 모델에서는 컴포넌트간의 결합이 느슨해지게 된다.

***

### 장점
메시지 기반의 통신 프로토콜을 이용하는 핵심적인 이유는 메시지를 전달하는 동안 메시지를 저장할 수 있고(Buffering), 라우팅 가능하며, 변환할 수 있기 때문이다.

- Asynchronous
    - 메시징을 Provider가 중재함으로써 비동기적으로 메시지 전송이 가능하다. 이에 따라, Sender는 메시지 전송이 완료되기 전에 다른 작업을 수행할 수 있다.
- Store (Buffering)
    - 비동기 시스템에서 Message Queue는 Receiver Application이 메시지를 수신할 수 없을 때 메시지를 임시로 저장하는 역할을 한다.
    - 또한, 대부분의 비동기 MOM 시스템은 Message Queue를 백업하기 위한 영구 저장소를 제공한다.
    - 따라서, Sender와 Receiver가 동시에 네트워크에 접속해 있어야 할 필요가 없으며 Sender와 Receiver의 결합도가 낮아진다.
- Routing
    - Messaging Layer 자체에서 직접 메시지 라우팅이 가능하다. 
    - 이를 이용하면 하나의 메시지를 모든 Receiver에게 전송하거나, 특정 Receiver에게 전송하는 형태도 가능하다.(Broadcast & Multicast)
- Transformation
    - Sender로부터 전송된 메시지는 수신자에 따라 MOM 시스템 내에서 자체적으로 변환되어 전송될 수 있다.

***

### 단점
