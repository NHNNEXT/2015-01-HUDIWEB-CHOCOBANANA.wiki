#### 개인별페이지의 todo list 가져오기
- url: GET/personal/list.do 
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
	"tid" : "1",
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