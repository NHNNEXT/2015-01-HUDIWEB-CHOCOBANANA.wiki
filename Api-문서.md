#### 개인별페이지의 todo list 가져오기
- url: GET /personal/todo 
- 설명: 세션에 저장되어 있는 user id의 완료되지 않은 todo list를 json으로 보내준다.
- 서버에서 오는 데이터 예시:
```json
[
  {
	"tid" : "1",
	"assigner_id" : "1",
	"pid" : "-1",
    "pName": "개인",
	"title" : "자구알 3주차 숙제",
	"contents" : "",
	"duedate" : "2014.05.15",
    "last_editer_id" : "1"
  },
  {
	"tid" : "2",
	"assigner_id" : "1",
	"pid" : "-1",
    "pName": "개인",
	"title" : "HCI 3주차 숙제",
	"contents" : "",
	"duedate" : "2014.05.19",
    "last_editer_id" : "1"
 }
] //데이터는 duedate순으로 정렬되어 와야한다. 
```
#### 개인별페이지의 todo 완료하기
- url: GET /personal/todo/complete 
- param : 완료버튼 눌린 tid
- 설명: 프론트에서 넘어온 tid와 세션에서 uid 가져와 todo-user-relation 테이블의 completed값 1로 수정 -> 모든 과정이 잘 완료되었다면, success를 return, 오류가 있었다면 fail을 return.

- 서버에서 오는 데이터 예시:
```json
[{
	"status" : "success"
}]
```

#### 헤더의 + 버튼으로 todo 추가하기
- url: POST /todo
- 설명: parameter를 parsing하여 todoEntity를 만들고, todo 테이블에 새로운 투두를 추가한다. content_history, todo_user_relation 테이블에도 새로운 row를 추가한다. (모든과정은 트랜잭션으로 일어나야 한다.) 그리고 새롭게 추가된 투두를 json객체로 반환한다.
- 서버에서 오는 데이터 예시:
```json
[{
	"tid" : "2",
	"assigner_id" : "1",
	"pid" : "-1",
    "pName": "개인",
	"title" : "HCI 3주차 숙제",
	"contents" : "",
	"duedate" : "2014.05.19",
    "last_editer_id" : "1"
}]
```

#### 길드 검색하기
- url: GET /guild/search/{gname}
- param: null
- 설명: 키보드가 눌릴 때마다 ajax요청을 보낸다. 서버는 select gname from guild where gname like "{gname}%" 의 결과 리스트를 json 타입으로 return해준다. 
- 서버에서 오는 데이터 예시:
```json
[{ "gid" : "1",
 "gname" : "hello"},
 { "gid" : "2",
 "gname" : "helu"}]
```

#### 해당 파티의 투두 리스트 가져오기
- url: GET /party/todo/{pid}
- param: null
- 설명: 
- 서버에서 오는 데이터 예시:
```json
[{"tid":69,
"pid":1,
"title":"final project",
"contents":"디비 기말 프로젝트",
"dueDate":"2015-05-21 09:26:16.0",
"status":"todo01",
"editerId":1,
"partyName":null},
{"tid":70,"pid":1,
"title":"final report",
"contents":"디비 기말 레포트",
"dueDate":"2015-05-26 00:00:00.0",
"status":"todo01",
"editerId":1,
"partyName":null},
{"tid":71,
"pid":1,
"title":"final exam",
"contents":"디비 기말 고사",
"dueDate":"2015-05-28 00:00:00.0",
"status":"todo01",
"editerId":1,"partyName":null}]
```

#### 로그아웃
- url: GET /user/logout
- param: null
- 설명: 로그아웃을 요청하면, 세션처리를 한 뒤 아래의 데이터를 반환합니다. 프론트에서는 ajax요청을 보낸 뒤, result.status가 sccess이면, result.uri로 이동하면 됩니다.
- 서버에서 오는 데이터 예시:
```json
[{"status": "success", "uri": "/"}]
```

#### 투두 업데이트
- url: PUT /todo
- param:  "tid=" + tid + "&title_edit=" + title_edit + "&note_edit=" + note_edit + "&due_date_edit=" + due_date_edit;
- 설명: 투두 업데이트를 요청하면, 투두 테이블을 업데이트, 투두 히스토리 테이블에 레코드를 추가한 뒤, 업데이트한 투두를 json 형태로 반환한다.