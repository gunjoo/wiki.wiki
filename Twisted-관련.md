 <div> __TOC__</div>


 '''트위스티드는 이벤트 기반 프로그래밍이다.(외부 이벤트에 의해서 결정)'''
* I/O 작업을 수행하거나 다른 비용이 많이 드는 연산을 수행할 때, 콜백을 이벤트 루프에 등록하고 I/O가 완료되는 동안 다른 작업들을 계속 수행한다.
* 추가적인 스레드 사용없이 프로그램을 계속 진행이 가능하다.
* 이벤트 루프는 이벤트들이 완료되었는지 묻는 폴링(polling), 이벤트가 도착될때 해당 이벤트를 기다리는 콜백으로 전송


==<span>'''참고사항</span>==
Twisted를 이용한 네트워크 서버 개발 :https://www.ibm.com/developerworks/community/blogs/9e635b49-09e9-4c23-8999-a4d461aeace2/entry/192?lang=en

==<span>'''리액터(reactor)'''</span>==
 한마디로 이벤트 도착을 알려준다.
*from twisted.internet import reactor
트위스티드의 핵심은 리액터 이벤트 루프이다

리액터가 애플리케이션에게 이벤트 도착을 알리는 방법

리액터는 네트워크, 파일시스템, 타이머 이벤트를 구별할수 있다.

리액터는 이벤트를 기다리고 역다중화(여러개 채널들의 정보들을 추출가능)하여 , 그 이벤트를 기다리는 이벤트 처리자에게 보낸다.

콜백이 등록된 이후, reactor.run 메서드를 통하여 리액터의 이벤트 루프를 시작한다.

실행후, 리액터는 영원히, 혹은 reactor.stop 메서드가 호출 될때까지 이벤트를 폴링(pooling)하고 디스패치(dispatch)

reactor.listenTCP(서버) 와 reactor.connectTCP(클라이언트)의 리액터에 콜백을 등록하는 함수들

<span>
 리액터는 일종의 메인 이벤트 루프(main event loop)다. 기본적으로 I/O 멀티플렉싱, 타이머 등의 처리를 담당한다. 메인 이벤트 루프이기 때문에 리액터가 종료되면 서버가 종료한다. 따라서 Twisted에서는 서버를 종료시키려면 
 sys.exit()가 아닌   reactor.stop()을 호출하는 것이 좋다.
</span>


==<span>'''트랜스 포트'''</span>==
 UDP, TCP 인지..네트워크로 통신하는 두 종점 사이의 연결
*메소드
** .write : 논블로킹 방법(시스템 함수 호출후 멈출필요가 없다. 읽을데이터가 있으면 읽고, 없으면 넘어간다) 물리적인 연결에 데이터를 쓴다.
** .writeSequece : 물리적 연결에 문자열 리스트를 쓴다.(행 지향적 protocol에서 사용)
** .loseconnection : 연결 닫기


==<span>'''프로토콜'''</span>==
 네트워크 이벤트가 어떻게 비동기적으로 처리될수 있을지 기술한다. (HTTP, 텟넷, DNS,IMAP 등등 구현체가 존재)
*메소드
** .makeConnection : 트랜스포트를 가로지르는 두 종감간 연결을 생성된다.
** .connectionMade : 또 다른 종점으로 연결이 만들어졌을때 호출된다.
** .dataReceived : 트랜스포트를 가로질러 데이터를 받았을 때 호출된다.
** .connectionLost : 연결이 작동 중단되었을 때 호출된다.

<span>
 Twisted는 프로토콜(Protocols) 클래스를 상속하여 서버에서 클라이언트와의 통신 규약을 처리하도록 하고 있다. 이 클래스에서는 순수하게 프로토콜만을 담당한다. 프로토콜은 기본적으로 connectionMade, connectionLost 그리고 dataRecieved 메서드를 오버라이드(override)하여 작성하도록 되어 있다. 작성하려는 프로토콜이 메아리(echo) 프로토콜이라면 다음과 같다.

 from twisted.internet.protocol import Protocol
 class EchoProtocol (Protocol):
    def connectionMade (self):
        self.transport.write("Hello\r\n") 
    def dataReceived (self, data):
        self.transport.write(data)

 위 예제에서는 connectionMade 함수를 오버라이드 하였는데, 이 함수는 클라이언트가 접속하였을 때 호출된다. 이 경우 클라이언트 접속시 “Hello\r\n”을 전송하고 있다. 
 이처럼 프로토콜 서브 클래스 내에서 클라이언트에 어떤 패킷을 전송하고자 한다면  self.transport로 접근 가능한 Transport 객체를 이용하여 보내야 한다.

 마찬가지로 클라이언트와 접속이 끊긴 경우 connectionLost가 호출되는데, 굳이 오버라이드 하지 않아도 상관없다. Twisted가 알아서 메모리에서 FooProtocol의 인스턴스를 제거해주기 때문이다.

 클라이언트로부터 패킷을 전송 받게 되면 dataReceived가 호출된다. 받은 패킷이 data 인자로 넘어오게 되며, 이미 Twisted에 의해 데이터를 받은 후이므로 Transport 객체를 이용하여 별도의 읽는 작업을 하지 않아도 된다. 
 만약 문자열 라인 단위로 주고받는 프로토콜을 구현해야 한다면 LineReceiver 프로토콜을 상속하면 편하다. 
 라인을 보낼 때는 LineReceiver의 sendLine 메서드를 이용하면 자동으로 CR-LF를 붙여 클라이언트에 전송한다. 물론 LineReceiver도 Protocol의 서브 클래스이고, 
 많은 인터넷 프로토콜들이 라인 단위로 통신하기 때문에 Twisted에서는 기본 프로토콜 클래스로 제공된다. 다음은 LineReceiver를 이용한 메아리 프로토콜이다. 

 from twisted.protocols.basic import LineReceiver
 class QuotedEchoProtocol (LineReceiver):
    def lineReceived(self, line):
        self.sendLine(‘”’+line+’”’)  # hello라고 입력 받으면 “hello”로 돌려 준다.
</span>


==<span>'''프로토콜 팩토리'''</span>==
 프로토콜의 인스턴스의 영속적인 설정 정보를 유지
매 연결마다 새로운 Echo 프로토콜 클래스의 인스턴스를 생성되며, 연결이 종료될때 사라진다.

이것은 영속적인 설정 정보들이 저장되지 않는다는 것을 의미

대신 영속적인 설정 정보는 EchoFactory 클래스에서 유지된다.

이 클래스 서버에서는 protocol.Factory 상속하고, 클라이언트에서는 protocol.ClientFactory를 상속한다.

팩토리의 buildProtocol 메서드는 매 연결마다 프로토콜을 생성한다.

이 프로토콜은 콜백들을 등록하기 위하여 리액터에 전달
<span>
 Twisted는 프로토콜(Protocols) 클래스를 상속하여 서버에서 클라이언트와의 통신 규약을 처리하도록 하고 있다. 이 클래스에서는 순수하게 프로토콜만을 담당한다. 
 프로토콜은 기본적으로 connectionMade, connectionLost 그리고 dataRecieved 메서드를 오    버라이드(override)하여 작성하도록 되어 있다. 작성하려는 프로토콜이 메아리(echo) 프로토콜이라면 다음과 같다.
 from twisted.internet.protocol import Protocol
 class EchoProtocol (Protocol):
    def connectionMade (self):
        self.transport.write("Hello\r\n") 
    def dataReceived (self, data):
        self.transport.write(data)

 위 예제에서는 connectionMade 함수를 오버라이드 하였는데, 이 함수는 클라이언트가 접속하였을 때 호출된다. 이 경우 클라이언트 접속시 “Hello\r\n”을 전송하고 있다. 
 이처럼 프로토콜 서브 클래스 내에서 클라이언트에 어떤 패킷을 전송하고자 한다면  self.transport로 접근 가능한 Transport 객체를 이용하여 보내야 한다.
 마찬가지로 클라이언트와 접속이 끊긴 경우 connectionLost가 호출되는데, 굳이 오버라이드 하지 않아도 상관없다. Twisted가 알아서 메모리에서 FooProtocol의 인스턴스를 제거해주기 때문이다.
 클라이언트로부터 패킷을 전송 받게 되면 dataReceived가 호출된다. 받은 패킷이 data 인자로 넘어오게 되며, 이미 Twisted에 의해 데이터를 받은 후이므로 Transport 객체를 이용하여 별도의 읽는 작업을 하지 않아도 된다. 
 만약 문자열 라인 단위로 주고  받는 프로토콜을 구현해야 한다면 LineReceiver 프로토콜을 상속하면 편하다. 라인을 보낼 때는 LineReceiver의 sendLine 메서드를 이용하면 자동으로 CR-LF를 붙여 클라이언트에 전송한다. 
 물론 LineReceiver도 Protocol의 서브 클래스이고, 많은 인터넷 프로토콜들이 라인 단위로 통신하기 때문에 Twisted에서는 기본 프로토콜 클래스로 제공된다. 다음은 LineReceiver를 이용한 메아리 프로토콜이다. 

 from twisted.protocols.basic import LineReceiver
 class QuotedEchoProtocol (LineReceiver):
    def lineReceived(self, line):
        self.sendLine(‘”’+line+’”’)  # hello라고 입력 받으면 “hello”로 돌려 준다.
</span>


==트랜스포트와 프로토콜 분리==
 많은 프로토콜이 같은 형태의 트랜스포트 재사용이 쉽다.(트위스티드 주요한 디자인적인 결정)


==<span>대충 트위스티 시나리오</span>==
*Protocol 클래스를 정의
**임의적인 데이터(twisted.internet.protocol.Protocol)
**행 지향적은(twisted.protocols.basic.LineReceiver)
*팩토리 클래스를 정의
**서버 (twisted.internet.protocol.Factroy)
**클라이언트 (twisted.internet.protocol.clientFactory)
*클라이언트는 서버로 접속하기 위해서 reactor.connectTCP 메서드 사용


==<span>'''디퍼드(상태관리)'''</span>==
 콜백들을 관리
*from twisted.internet import defer
디퍼드는 비동기식 코드 작성에 도움이 된다. 디퍼드는 한쌍의 콜백체인을 가진다 (성공처리를 위한 체인, 오류체인)
 
적당한 콜백을 작성하지 않는다. 이벤트 처리중에 블로킹 될수 있다.

===<span>디퍼드 객체</span>===
 디퍼드는 callback과 errback 쌍을 가지고 있다.
addcallback이나 adderrback을 하게 되면 디퍼드 객체 내부에 콜백들을 등록하게 된다.

점화되는순간(callback)하는 순간부터 처음에 등록된 콜백들을 순차적으로 돌게된다.

*콜백들의 종류
** .addcallbacks() : 콜백을 콜백체인에, 에러백을 에러백 체인에 '''같은수준''' ex) .addcallbacks(callback, errback)
** .addcallback() : 콜백은 콜백체인에, 같은수준의 에러백 체인에는 단순히 통과하는 에러백
** .adderrback() : addcallback()과 반대..
''' addcallbacks() 이 콜백에서 발생한 예외는 함께 등록한 에러백에서 처리할수가 없다!!!!!!!''''

''' 즉! N수준에서 발생된 예외는 N+1 에러백에서 처리해야한다'''

<span>
 말 그대로 연기된 객체다. 이것이 Twisted가 제시하는 프레임워크의 핵심이라고 할 수 있다. 
 대부분의 인터넷에서 사용하는 프로토콜들은 비록 동기식으로 보일지라도 네트워크 상에서 패킷을 주고 받는 행위 자체가 비동기식으로 이루어지기 때문에 비동기적인(asynchronous) 프레임워크로 처리해야 한다. 
 비동기적인 I/O 핸들링의 중심에는 앞서 언급한 리액터가 있다.

 하지만 I/O 핸들링이 비동기식이라고 할지라도 데이터를 처리하는 쪽에서 기다리는 시간이 길어진다면 전혀 비동기적이지 않을 것이다. 
 앞서 예를 들었던 QuotedEchoProtocol의 lineReceived 함수에서 데이터를 처리하는 시간이 오래 걸려 5초나 걸려야지 lineReceived 함수가 끝난다면, 
 리액터도 5초 동안 블록(block)이 걸린 것이나 마찬가지가 될 것이다. 블로킹 현상은 서버에 있어 매우 치명적이다. 이것에 대한 해답이 non-blocking call 모델이다. 
 Twisted에서는 디퍼드(Deferred) 객체가 그것이다. 만약 바로 응답을 줄 수 없는 경우라면, Deferred 객체를 리턴하고 리액터에 의해 메인 이벤트 루프를 계속 진행하게 하면 된다. 
 즉 Deferred에 의해 응답을 잠시 미루고 리액터로 하여금 또 다른 클라이언트의 프로토콜을 처리하도록 한다. 뒷일은 Deferred 객체의 콜백과 에러백으로 책임진다. 
 Deferred 객체가 응답을 할 준비가 되었다면 등록된 콜백 함수를 호출하고 콜백 함수에 의해 응답을 처리한다. 만약 오류가 발생했다면 에러백 함수를 호출하면 된다
</span>


==<span>'''트위스티드 애플리케이션 하부구조'''</span>==
애플리케이션 하부구조는 서비스, 애플리케이션, TAC파일, 플러그인, 트위스티드 명령행 유틸리티 총 5가지의 주요한 구성 요소로 이루어져있다.

===<span>TAC파일 </span>===
트위스티드는 애플리케이션 하부구조 아래에서, 프로토콜 구현체는 하나의 모듈로 존재한다.

이러한 프로토콜을 이용한 서비스는 트위스티드 애플리케이션 설정(TAC)파일에 등록되고, 리액터와 설정은 외부 유틸에 의해 관리

TAC파일 내부에서는 twisted.apllication.service.Application 인스턴스를 생성한다.

프로토콜 팩토리를 리액터에 등록하는 대신, 서비스에 팩토리를 등록한다. 그리고 서비스 애플리케이션에 등록한다.

 간편하나, 덜 확장적이며, 로깅과 데몬화와 같이 트위스티드 내장된 기능들의 장점을 누릴수있다.
