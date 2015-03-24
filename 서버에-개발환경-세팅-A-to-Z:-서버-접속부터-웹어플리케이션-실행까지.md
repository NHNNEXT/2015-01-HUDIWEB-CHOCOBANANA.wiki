###서버 접속
 - 터미널을 열고 `ssh <user name>@<server ip>`를 입력.
 - 암호를 묻는 프롬프트가 나타나면 user의 비밀번호를 입력한다.

###우분투 버전 확인
`$ lsb_release -a`
No LSB modules are available.
Distributor ID:	Ubuntu
Description:	Ubuntu 12.04.1 LTS
Release:	12.04
Codename:	precise

`$ cat /etc/*release`
DISTRIB_ID=Ubuntu
DISTRIB_RELEASE=12.04
DISTRIB_CODENAME=precise
DISTRIB_DESCRIPTION="Ubuntu 12.04.1 LTS"
NAME="Ubuntu"
VERSION="12.04.1 LTS, Precise Pangolin"
ID=ubuntu
ID_LIKE=debian
PRETTY_NAME="Ubuntu precise (12.04.1 LTS)"
VERSION_ID="12.04"

###root 유저의 비밀번호 변경
 - `$passwd 사용자계정 [Enter]`

###우분투에 계정 생성
 - `useradd` : 순수 계정만 생성해주고, 기본 셸인 sh가 할당된다. (홈 디렉토리 / 패스워드 등을 따로 설정 해 주어야함.)
 - `adduser` : 계정생성 및 비밀번호 와 사용자 정보를 입력받아 계정을 생성하고, 사용자가 설정한 기본 셸을 사용자의 셸로 지정해 주고 홈 디렉토리를 만들어 준다.
    - 우리 서버엔 `adduser`로 생성

###그룹 생성하고 그 그룹에 루트 권한 준 뒤 사용자를 그 그룹에 넣기
 - `$ addgroup we` we라는 이름으로 그룹을 생성함
 - `$ usermod -a -G we mark` mark를 we에 넣음
 - we 그룹에 sudo 권한 주기
    - `$ visudo -f /etc/sudoers` 명령어로 sudoers 파일을 연다.
    - `%we     ALL=(ALL:ALL )ALL` 를 적절한 위치에 추가하고 저장한다. (저장: CTRL+O 종료: CTRL+X)
    - 시스템을 리부트한다.

###JDK 설치
 - apt-cache search jdk 
 - apt-get install openjdk-7-jdk 
 - /usr/lib/jvm 으로 이동해서 ls 를 실행하면 어떤 폴더에 설치됐는지 알 수 있다.
    - /usr/lib/jvm/java-7-openjdk-amd64/

###maven 설치
 - `$ apt-cache search maven`
 - `$ sudo apt-get install maven`
 - `$ mvn -version`
Apache Maven 3.0.4
Maven home: /usr/share/maven
Java version: 1.7.0_75, vendor: Oracle Corporation
Java home: /usr/lib/jvm/java-7-openjdk-amd64/jre
Default locale: en_US, platform encoding: UTF-8
OS name: "linux", version: "3.2.0-35-generic", arch: "amd64", family: "unix"

###git 설치
 - `$ apt-get install git`
 - `$ git version`
git version 1.7.9.5

###tomcat 설치
 - apt-get을 쓰려면
    - `$ apt-cache tomcat`
    - `$ sudo apt-get install tomcat7`
    - 톰캣 홈 디렉토리: /var/lib/tomcat7/webapps/ROOT
    - CATALINA HOME 디렉토리: /usr/share/tomcat7
    - CATALINA BASE 디렉토리: /var/lib/tomcat7
 - 혹은
    - `$ wget http://mirror.apache-kr.org/tomcat/tomcat-7/v7.0.59/bin/apache-tomcat-7.0.59.tar.gz` 로 압축파일을 다운받아서
    - `tar -xvzf apache-tomcat-7.0.59.tar.gz` 로 압축을 풀어서 사용.
 - 현 프로젝트엔 후자로 했음.

###프로젝트 클론
 - `git clone https://github.com/NHNNEXT/2015-01-HUDIWEB-CHOCOBANANA.git`

###클론한 소스를 프로젝트화 시키기
 - pom.xml 이 있는 폴더에서 `mvn eclipse:eclipse`

###메이븐으로 빌드
 - 어플리케이션의 pom.xml이 있는 위치에서 `mvn clean package` 로 빌드하면 된다.
 - 빌드가 성공하면
    - 프로젝트디렉토리/target 경로에 (프로젝트이름_버전).war 파일이 생성된다.
    - 프로젝트디렉토리/target 경로에 (프로젝트이름_버전) 폴더가 생성되며 그 하위에 서블릿 표준 폴더 구조가 생성되어 프로젝트의 모든 리소스들이 복사되어야 한다.
 - 패키징된 어플리케이션은 톰캣 서버 위에서 구동될 것이므로 톰캣 관련 jar들은 war에 포함될 필요가 없다.
    - pom.xml에서 관련 의존성을 추가한 부분에 `<scope>provided</scope>` 를 덧붙이면 war를 패키징할 때 해당 jar는 빼놓고 패키징 한다.
 - 마찬가지로 junit 관련 jar도 서버에 포함해서 배포할 필요는 없다.
    - 테스트 관련한 jar 파일들은 `<scope>test</scope>` 를 덧붙여서 war를 패키징할 때 해당 jar가 제외되도록 하자.

###배포
 - 톰캣폴더/webapps/ 메이븐으로 빌드하여 생긴 war파일을 복사해 놓고 톰캣폴더/bin 아래에 있는 `startup.sh`를 실행하면 톰캣이 war 파일의 압축을 풀어 어플리케이션의 폴더를 생성해준다.
 - 서버가 정상적으로 구동되면 `<서버IP>:<포트번호>/<프로젝트 이름>`으로 접속 가능하다.
 -  페이지가 뜨면 성공.

끝.


### 우리 프로젝트를 root폴더로 바꾸기
- 참고: http://youtu.be/MkMyNEaCDeY

1) 번거롭지만 간단한 방법
* `톰캣폴더/webapps/ROOT` 디렉토리의 이름을 바꾼다 or 지운다.
* 압축이 풀린 프로젝트 디렉토리의 이름을 ROOT로 바꾼다.
* 그리고 우리가 배포했던 war파일을 지운다.
* 문제점: 새롭게 빌드하여 압축을 풀면, 그 때의 이름은 ROOT가 아니기 때문에, 매번 압축이 풀린 폴더의 이름을 바꿔주거나 메이븐 빌드시 final name을 ROOT로 해주어야 한다.(참고. war파일 이름 바꾸기. build아래에 <fileName>추가) 후자의 경우 프로젝트 네임이 ROOT가 되므로 프로젝트 정체성을 잃을 수 있다.

2) 한번 설정해두면 편한 방법 
* `톰캣폴더/conf/server.xml`을 열어보자.(검색: tomcat context 설정)
* server.xml 아래에 <Context path="" docBase="프로젝트 디렉토리 상대주소" reloadable="false"></Context> 추가
* 주의할 점: 톰캣이 바라보는 디렉토리가 메이븐에서 실제 빌드하는 디렉토리면 재빌드할 때 서비스가 중단될 수 있다. 이전에 빌드해놓은 것을 복사해서 톰캣이 바라보도록 해야 한다. webapps아래에 복사해두는 게 맘 편한듯! :) 

### 배포 자동화
- 참고: http://youtu.be/X6UgSdjvrBU

1) 처음으로 git clone한 뒤 해야하는 작업들
- `git clone 우리_github_주소`
- `cd 2015-01-HUDIWEB-CHOCOBANANA`
- `mvn clean package`
- `톰캣폴더/bin/./shutdown.sh`
- `rsync -avr 프로젝트폴더/target/ubuntudo 톰캣폴더/webapps` (rsync 명령어 검색해보는 걸 추천!)
- `톰캣폴더/bin/./startup.sh`

2) 그 이후 github에 변동사항 올라왔을 때 해야하는 작업들
- `cd 2015-01-HUDIWEB-CHOCOBANANA`
- `git pull`
- `mvn clean package`
- `톰캣폴더/bin/./shutdown.sh`
- `rsync -avr 프로젝트폴더/target/ubuntudo 톰캣폴더/webapps` (rsync 명령어 검색해보는 걸 추천!)
- `톰캣폴더/bin/./startup.sh`

3) 2의 과정이 매번 github에 변동사항이 있을 때마다 반복되는 작업이므로 shell 스크립팅 해서 저장해둔다!
- 참고: http://youtu.be/X6UgSdjvrBU
- 우리 서버의 우리 프로젝트 폴더/deploy.sh 내용을 cat명령어로 살펴보면, 2의 명령어를 그대로 다시 써둔 것이다.(여기엔 프로젝트 구조가 다 드러나면 찜찜하여 쓰지 않을 테니 각자 서버에 접속하여 살펴보기 바랍니다.)
- deploy.sh 파일을 만들고 실행할 수 있도록 `chmod 755 deploy.sh` 로 명령하면 파일을 실행할 수 있도록 파일모드가 바뀐다.
- 이제 github에 변동사항이 있을 때마다 deploy.sh를 실행하면 된다!