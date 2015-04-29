    node -v // 노드 설치 & 버젼 확인
    npm --version
    sudo npm install -g bower grunt-cli
    bower --version
    grunt --version
    //정민이의 파일 받기 전에도 할 수 있는 건 여기까지.
 
------------------- 
    //정민이의 파일 받은 후에 해야하는 것들
    sudo bower install --allow -root
    sudo npm install //여기까지 하면 grunt명령어를 사용할 수 있다.
    grunt serve //9000번 포트로 연결되면서 실시간으로 html과 css바뀌면 볼 수 있다. 
    grunt test //테스트할 때 쓰는 명령
    grunt //배포할 때 쓰는 명령
