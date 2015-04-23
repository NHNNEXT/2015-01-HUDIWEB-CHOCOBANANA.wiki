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

#### 개인별페이지의 todo 추가하기
- url: POST /personal 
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