## 리눅스 단축키

*** 
* 비밀번호 변경 : (루트로변경후) passwd id
* history -w commandex.txt // 지정된 파일에 모두 저장
* tar.gz 압축 풀기 --> tar -xvzf xxx.tar.gz / tar 압축풀기 ---> tar -xvf xxx.tar
* tar 압축 하기 --> tar -cvf xxx.tar (뒤에는 압축풀면 폴더이름)
* rm -r home; --> 디렉토리삭제
* find / -name 파일명 -type d // 디렉토리 찾기
**ex) find ./* -name *파일명*  // 현재디렉토리 다음 상위디렉토리까지 찾기
* 장고 버젼 확인 : django-admin.py --version
* 리눅스 os 버젼 확인 ---> grep . /etc/*-release (root계정 변경후)
* 내부에서 돌아가는 프로세스 확인 ----> ps -ef | grep 이름
*  :%s/foo/bar ---> foo글씨를 bar로 모두 변경 ( 옵션 /c 추가시 ---> 변경될때마다 물어본다) // %s/\<foo\>/bar ---> 정확히 foo만 변경
* shift + $ ---> 줄 끝으로 이동
* ctrl +r ---> 되돌리기
* rm -rf [디렉토리명] // 리눅스 디렉토리(하위 디렉토리, 파일 포함)를 삭제
* rm -rf * // 현재 디렉토리의 모든 것을 삭제
** ln -Tfs 변경할 루트 / 원래 파일위치 ---> 심볼릭 타겟만 변경
***
* 시간변경1 ---> date -s '2015-12-18 09:00:00'
* 시간변경2 ---> 1. python으로 먼저 들어간다.
                2. import time ---> a = time.time() ---> b=int(a) ---> b 
                3.  date -d @ 2.에서 나온 숫자
vi 설정 ---> vi ~/.vimrc
* pyflakes (systax 에러 잡아준다)
* 파일 내용 확인 ---> cat
* vimdiff 비교대상1 비교대상 2 ---> 변경된 코드 비교

> tail 명령어
* tail은 특정파일에 계속 추가되는 모든 내용을 모니터링 할수 있다.(ex /var/log/디렉토리에 많은 로그파일들이 저장된다)
* tail -f : 마지막 10라인을 실시간으로 계속해서 출력
* tail -n 20 test : 마지막 부분 20개행까지 출력 
> grep 명령어
* 파일에서 특정 패턴(문자열) 찾는 명령어. 해당 문자열이 들어있는 파일을 찾아 화면에 출력
* 옵션(대소문자 구분)
* -n : 문자열이 들어잇는 라인과 라인번호 출력
* -i : 무낮열의 대소문자 구분하지 않음
* -r : 서브 디렉토리의 파일까지 모두 출력
* -v : 문자열이 포함되어 잇지 않은 라인 출력 
* 사용예--> grep -n '이름' * / 현재 위치에서 이름과 일치하는 행의 번호 출력

***
## Tmux 관련
1. tmux session 생성 : tmux new -s "세션 이름"

2. tmux session 닫기 : Ctrl + a + d

3. bash 생성 : Ctrl + a + c

4. bash 삭제 : Ctrl + d

5. tmux session 재접속

>tmux ls (list보기) -> tmux att -t "세션 이름" (접속)

6. 분할 관련 명령어 모음

세로 : Ctrl + A + v
가로 : Ctrl + A + s
분할된 상태에서 하나로 합쳐 보이기 : Ctrl + a + z
원상태로 복구 : Ctrl + a + z
분할된 화면 닫기 : Ctrl + d
커서 분할된 화면으로 이동 : Ctrl + a (방향키)
간격 조절 (Ctrl+a) 누르고 alt + (방향키)
현재 분할된 화면을 균등 분할로 바꾸기 : Ctrl + a + <space bar>
bash쉘이 10번 이상일때 : Ctrl + a + w

7. 화면 지우기 : Ctrl + l
8. 세션 죽이기 : tmux kill-session -t mkkim
