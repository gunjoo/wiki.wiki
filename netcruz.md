<!-- 머릿글 -->
<div id="mp_header" class="mp_outerbox" style="border:1px solid #a7d7f9; margin: 0 0 0.5em; overflow: hidden; padding: 0.5em; font-size: small; -moz-border-radius: 0.8em; -webkit-border-radius: 0.8em; border-radius:0.8em;">

안녕하세요 정건주입니다.

</div>

<div> __TOC__</div>



 *[[정리]]
 *[[일정 정리]]



=<span>잡다</span>=
<span>
 파이썬의 이벤트 주도 네트워크 엔진인 트위스티드는 전적으로 디퍼드에 기반을 둔다. 트위스티드에는 DeferredQueue라는 매우 멋지고 작은 클래스가 존재
 이를 자세히 살펴보기전에 동기적으로 작성된 큐 코드를 생각해 보자. 만약 비어있는 큐에 get을 호출하면 어떻게 될까? 
 QueueEmpty와 같은 종류의 오류를 받거나 다른 코드에서 큐에 무언가를 넣어주기 전까지 동작이 멈추는 사태가 발생한다.
 즉! 동기적 오류 또는 큐가 비어있다는 동기적 응답을 받을 것이다.
</span>

* 에이전트 table이나 login 확인
* pythno 엘리트 함수? elif callback을 계쏙해 주는것이 아니라... 순차적x 동시다발적
*10.140.1.6 ---> siem_analysis.js
*iteractor, generator
*Agile, scrub
*vmware : setting -> network Adapter -> network connect(Bridege변경)
*장고 object 관련 




*[[리눅스 관련 정리]]
*[[정규식 관련 정리]]
*[[장고 관련]]
*[[TCP/IP 관련]]
*[[Python 관련]]
*[[Ext js 관련]]
*[[PostgreSQL 관련]]
*[[트위스티드 관련]]
*[[Git 관련]]

=<span style="color: blue;">보고서 관련</span>=
 *[[보고서관련]]

=<span style="color: blue;">권한관련</span>=
 *[[권한관련]]

=<span style="color: blue;">SMTP관련</span>=
 *[[SMTP관련]]

=<span style="color: blue;">에이전트 관련</span>=
 *[[에이전트 관련]]

=<span style="color:blue;">Splunk</span>=
 *[[Splunk 쿼리]]

=<span style="color: blue;">SNMP관련</span>=
 *[[SNMP관련]]

=<span style="color: blue;">이벤트 알림을 위한 SMS 연동</span>=
 *[[이벤트 알림을 위한 SMS 연동]]


=<span style="color:blue;">웹 아아디 변경할때 참고사항</span>=

USER 테이블 중 userid 를 바꾸면 userid_hash 도 바꿔줘야함.

https로 암호화 통신 할 뿐만 아니라, 전송되는 ID/PWD 도 암호화 해서 전송하고 있어요.

from hashlib import sha512 
userid_hash = sha512('masteradmin').hexdigest()

from control.models import *
user = User.objects.get(userid='masteradmin')
user.userid_hash = userid_hash
user.save()


=<span style="color:blue;">필터관련</span>=
 *[[필터관련]]



=<span style="color:blue;">소스중에 Port가 궁금할때(어떤 데몬의 port인지)</span>=
* rpc.py를 확인
* viconf를 확인
* XMLRPC.PY 확인


=<span style="color: blue;">소스경로</span>=
* /opt/hts/netcruz/logsee(데몬소스 경로)
* /opt/hts/netcruz/webapps(웹 소스 경로)-cdweb
* /opt/hts/netcruz/webapps/솔루션명/control(python코드)
* /opt/hts/netcruz/webapps/솔루션명/static/js/솔루션명(extjs코드)
* /opt/hts/netcruz/webapps/솔루션명/template/솔루션명(html코드)
* cdweb/logsee/logsee (url 모음)


=<span style="color: blue;">쿼리문 saveas 해주면</span>=
#cd var/logsee-data/temporary/masteradmin/ 하위폴더에 저장
#들어간 log 확인 방법은---> logsee_reader '이름'
#select *from '이름';
logsee_reader ----> sqlite3 쓸수있게 해준다.

 만약에 DB가 없다고 나오면
 /netcruz/cronjobs/logsee 에 들어가 python 이름.py 날짜 (table생성)


=<span style="color:blue;">파이썬에서 디버깅 하는 방법</span>=
# open('/tmp/jgj.log', 'a').write('resp : %s' % resp+'\n')
# root변경후 ---> /etc/init.d/uwsgi restart
# tail -f jgj.log



=<span style="color: blue;">데몬 띄우는 방법</span>=
 위치 : cdbin
 ./logsee_batchd 하면 데몬이 띄어진다(데몬들은 root 계정으로 실행해야한다)
 sudo 데몬이름(실행된다)
 들어오는지 확인은 /logs/exc에 들어가
 tail -f logsee_batch.debug 
 tail -f syslog*Analyzer* : 어떤 로그로 들어오는지 다 확인 가능하다


=<span style="color: blue;">슈터 보내기</span>=
 10.120.1.16 접속후 /home/shooter
 python Shooter1_test.py 

 확인은 : /logs/exc 에 들어가
 tail -f syslogAnalyzer_0.debug


=<span style="color: blue;">웹 재구동 방법 and 엔진 재구동</span>=
*웹 재구동
 1. root 접속
 2. 웹 재구동
 /etc/init.d/uwsgi restart 해도 되고 
 service uwsgi restart 해도된다
*엔진 재구동
 service nginx restart
*만약 서버 꺼졌다 켜지면
 crontab -e 에 들어간다. (crontab은  예약작업)
 opt/hts/netcruz/cronjobs/logsee/ vi check_LogSee.py 이거 떠 있나 확인해본다.

*네트워크 재시작
 service network restart
*방화벽 확인
 service iptables status


=<span style="color: blue;">데몬(엔진) 요약</span>=
*Agent : logsee 수집서버에 로그들을 전송해준다(receiver)
*수집서버 : (수집+인덱싱)=에널라이져 + 검색(search,mgmt)    //수집서버 내부에 수집데몬이 존재
*분석서버 : 조율자 + worker(Coordinate) + Batch(이벤트처리)
*Rt영역 : 최근 1시간 이내 Log
*Base 영역 : 그외 시간
*XMLRPC : UI와 통신
*Generator : 특정한 log 이름 / Source : 일반적인 log
*Coorddinate가 워커들에게 역할을 준다.
*Filter(정형화하기 때문에 ) / event(단위,검색이벤트)
*Query / RPC(호출규약)
*에이젼트도 엔진의 하나, 모든 os에서 다 돌아가야 한다(목적 : 서버에 있는 정보를 Log로 받기 위해서)
*최근 1시간 : 각 수집데몬 Analyzer에서 rt파일 DB에서 가져온다
*1시간 이전 : 각 서버 mgmt 데몬에서 gz파일 DB에서 가져오기


=<span style="color: blue;">Logsee V3.0시연 시나리오</span>=
# Shooter에 접속하여 전송할 log와 전송할 ip를 설정
# Shooter로 로그 전송되면 설정-로그시스템 들어가 secui-mf2 필터 설정해준다.
# 대쉬보드쪽 설명
# 검색-로그검색 ---> 쿼리를 이용한 검색 log데이터를 사용자 정의 대시보드 설정부분
# saveas 쿼리를 이용하여 log데이터 저장
## 현황-이력조회-요약검색 지정한 폴더안에 Logdata 확인
# 이벤트/이벤트 설정 tab 
##실시간 이벤트 (활성,알림 설정) : 조건탐지
##검색 이벤트(쿼리입력,활성,알림) : 검색탐지
#현황-이력조회-검색스크립트
## 설정-고급-검색 스크립트에 등록,다운로드 후 결과 확인
# 현황-이력조회-감사로그 : 간단하게
# 현황-보고서-검색보고서 : 대쉬보드/사용자정의 에서 보여준 logdata를 Chart,표등을 이용해 보고서 형태 확인및 출력


=<span style="color:blue;">수집 데몬 Process</span>=

<span>
  총 3가지의 log를 수집한다.
  1. /home/hts/logsee-data/mmap   : Syslog데몬(앞 4칸 log의 길이를 저장)-자료저장소
  2. /dev/shm/logsee              : analizer (파일db생성) -sqlite 확인가능
  3. /opt/hts/logs/logsee              : 실제 파일 DB가 저장 -실제로 많이 본다
         1--->2 Filter파싱, 실시간 // 2--->3 압축
</span>
<span>
 데몬
 -----
 엔진종류
 uswgi
 nginx
 pstgres
</span>
* 엔진이 부모인 Syslog에게 전달해주고 부모Process는 여러 자식 Process(SyslogAnalizer)에게 전달
/netcruz/cronjobs/logsee/check_LogSeeWeb.py (웹관련 데몬)
* "LogSee Coordinator Daemon : 전체 데몬들에게 work 시켜주는 핵심 데몬
* "Logsee Batch Daemon : 여러가지 이벤트 등등 처리하는 데몬
* "LogSee Mailer Deamon : 메일 전송 데몬
* "Web Control Daemon" : 웹에서 팝업창 관련 데몬


/netcruz/cronjobs/logsee/check_LogSee.py(LogSee 데몬)
* "LogSee Management Daemon" : DB관련 데몬
* "LogSee fileObserver Daemon" : 에이젼트 데몬이나 할수 없을때 내 로컬에서 스스로 log 발생해주는 데몬
* "LosSee syslog Daemon" : Syslog데몬들(0~4)
* "LogSee SNMP Daemon" : 네트워크 관련 데몬
