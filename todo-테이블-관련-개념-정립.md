# todo 테이블 관련 개념 정립

(기능 정의에 대한 보완 및 오류 수정이 수시로 발생함에 따라 문서도 수시로 업데이트됩니다)
(각 작업을 수행하는 클래스와 메소드에 대한 내용은 추후 추가 예정입니다)

1. DB에 저장하는 row의 개수
 - 특정 todo와 관련해 발생한 트랜잭션의 수를 `n`이라 하자.
 - 해당 todo를 할당받은 user의 수를 `u`라 하자.
 - 이때, DB의 모든 테이블 안에 특정 todo 관련 row의 전체 개수 `r`은 다음과 같이 정의한다.
 ```
 r = n + u + 1
 ```
 - todo 테이블엔 todo 최초 생성시 1건의 insert를 수행하며 이후의 트랜잭션에 대해서는 update만 수행한다. 따라서 todo 테이블에 특정 todo와 관련된 row는 언제나 `1`개이다.
 - todo_history 테이블엔 해당 todo 관련 트랜잭션 발생시마다 새로운 row를 insert 한다. 따라서 todo_history 테이블에 존재하는 해당 todo 관련 row의 개수는 해당 todo 관련 트랜잭션의 수와 같다.
 - todo_user_relation 테이블엔 해당 todo를 할당받은 user 수만큼의 row를 insert한다.
 - 다시 말하면, 위 수식은 다음과 같이 변경해도 성립한다.
 ```
 r = todo_history테이블에 존재하는 row의 개수
    + todo_user_relation테이블에 존재하는 row의 개수
    + todo테이블에 존재하는 row의 개수
 ```
1. 최초 todo를 생성할 때의 flow
 - todo를 insert 하기 전에 todo 테이블에서 `max(tid) + 1`을 실행해 새로 생성할 todod에서 사용할 tid를 만든다.
 - todo 테이블
   - 새 tid와 화면에서 전달받은 값을 insert 한다.
 - todo_history 테이블
   - 위에서 가져온 tid를 이용해 지금 insert 한 row를 todo history 테이블로 select-insert하며, todo history 테이블에 없는 일부 정보는 추가한다.
 - todo_user_relation 테이블
    - 화면에서 전송받은 pid가 -1이라면(개인 todo라면) 현재 작업을 요청한 user의 uid와 새 tid를 이용하여 1건을 insert 한다.
    - 화면에서 전송받은 pid가 -1이 아니라면(파티 todo라면) 해당 파티에 속한 모든 user의 수만큼 insert 한다. 
 - todo(insert)
    - tid: `max(tid) + 1`로 생성해서 전달받은 값.
    - handler_id(assigner_id): 해당 todo 생성을 요청한 유저의 id
    - pid: 화면으로부터 전달받은 값(개인 todo일 땐 화면에서 -1을 전달해줘야 함)
    - title: 화면으로부터 전달받은 값
    - contents: 화면으로부터 전달받은 값
    - duedate: 화면으로부터 전달받은 값
    - status(completed): "보통(할당됨. 수정이나 삭제된적 없음)"
 - todo_history(insert)
    - hid: auto increment를 이용해 자동 생성
    - tid: `max(tid) + 1`로 생성해서 전달받은 값.
    - handler_id(editer_id): todo 테이블에 insert된 정보로 select-insert 함
    - pid: todo 테이블에 insert된 정보로 select-insert 함
    - title: todo 테이블에 insert된 정보로 select-insert 함
    - contents: todo 테이블에 insert된 정보로 select-insert 함
    - duedate: todo 테이블에 insert된 정보로 select-insert 함
    - status(completed): todo 테이블에 insert된 정보로 select-insert 함
    - edited_time: 현재시간을 입력
 - todo_user_relation(insert)
    - tid: `max(tid) + 1`로 생성해서 전달받은 값.
    - uid:
      - 개인 todo: 화면으로부터 전달받은 값
      - 파티 todo: 해당 파티에 가입된 모든 사용자의 uid
    - status: "보통(할당됨. 수정이나 삭제된적 없음)"
1. todo 소유 주체별 조회 방법
 - user의 todo를 조회
    - todo 테이블과 todo_user_relation 테이블에서 tid 칼럼을 join하여 조회함.
    - where절은 todo_user_relation 테이블의 uid 칼럼을 이용함.
 - party의 todo를 조회
    - todo 테이블만으로 조회 가능
    - where절은 todo 테이블의 pid 칼럼을 이용함.
1. todo 상태별 조회 방법
 - 진행중인 todo 조회
    - todo_user_relation 테이블에서 status가 ( !완료 && !삭제 )인 row를 조회.
    - 또는 todo_user_relation 테이블에서 status가 ( 일반 || 수정됨 )인 row를 조회.
 - 완료된 todo 조회
    - todo_user_relation 테이블에서 status가 ( 완료 )인 row를 조회.
 - 삭제된 todo 조회
    - (삭제에 대한 경우는 추후 정의함)
 - todo의 history 조회
   - history 테이블에서 해당 todo의 tid로 조회.
1. todo를 변경할 때의 flow
 - 화면해서 전달받은 tid를 이용하여 todo 테이블에서 해당 row를 update한다.
 - 다시 그 tid를 이용하여 todo 테이블에서 해당 row를 todo history 테이블로 select-insert하며, todo history 테이블에 없는 일부 정보는 추가한다.
 - todo(update)
    - tid: (변경 없음)
    - handler_id(assigner_id): 현재 수정 작업을 요청한 유저의 아이디를 화면에서 받아와 업데이트
    - pid: (변경 없음)
    - title: 화면으로부터 전달받은 값으로 업데이트
    - contents: 화면으로부터 전달받은 값으로 업데이트
    - duedate: 화면으로부터 전달받은 값으로 업데이트
    - status(completed): "수정됨"으로 업데이트
 - todo_history(insert)
    - hid: auto increment를 이용해 자동 생성
    - title: todo 테이블에 insert된 정보로 select-insert 함
    - contents: todo 테이블에 insert된 정보로 select-insert 함
    -  duedate: todo 테이블에 insert된 정보로 select-insert 함
    - status(completed): todo 테이블에 insert된 정보로 select-insert 함
    - handled_time: 현재시간을 입력
    - tid: todo 테이블에 insert된 정보로 select-insert 함
    - handler_id(editer_id): todo 테이블에 insert된 정보로 select-insert 함
 - todo_user_relation(update)
    - tid: (변경 없음)
    - uid: (변경 없음)
    - status: "수정됨"으로 업데이트.
      - todo 수정을 요청한 사용자의 정보만 update 해야 함.
1. todo를 완료할 때의 flow
 - 개인 todo: todo 테이블과 todo_user_relation 모두 status(completed)의 값을 "완료"로.
 - 파티 todo: todo_user_relation만 status(completed)의 값을 "완료"로.
1. todo를 삭제할 때의 flow
 - 삭제는 나중에 정의하자...