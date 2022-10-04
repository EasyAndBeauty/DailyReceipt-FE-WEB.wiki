| **Interface**   |  **Todo**        | |
|------|---|---|
| **id** | number | todo 테이블의 고유 인덱스. 모든 Todo는 한 테이블에 저장되며, 고유의 id를 가집니다. |
| **task** |   string   | 유저가 입력한 Todo 내용입니다. |
| **timer**   |  number | 유저가 해당 항목에서 타이머를 재생시킨 시간입니다. <br> 단위는 분입니다. | 
| **date**  |   string    | 유저가 프론트 상에서 어느 날짜 페이지에 해당 항목을 작성했는지 가리키는 인덱스입니다. <br> 유저의 실제 해당 항목 작성 시간과 일치하지 않을 수 있습니다. <br> 형식은 "YYYY-MM-DD"입니다. | 
| **isDone**   | boolean | 유저의 해당 항목에 대한 완료 상태를 나타냅니다. |   
| **createdAt**   | date | todo 항목이 만들어진 실제 시간입니다.  |   
| **updatedAt**   | date | todo 항목이 최근에 수정된 시간입니다. |   


---
Category: Todo

| **API Name**   |  **Get Todo**        |
|------|---|
| **설명** | 요청을 보낸 유저의 모든 todo list를 가져옵니다. <br> 날짜가 지정되면 해당 날짜의 todolist만 가져옵니다. |
| **Method** | GET      |  
| **Path**   | /api/v1/todo |
| **Params**  |   date(optional, string("YYYY-MM-DD"))     |
| **Request**   | none |   
| **Response**   | Todo[] |
| **Auth**   | required |


---

| **API Name**   |  **Update Todo**        |
|------|---|
| **설명** | 해당 Todo를 수정합니다. |
| **Method** | PUT      |  
| **Path**   | /api/v1/todo/{todo-id} |
| **Params**  |  none | 
| **Request**   | Todo |   
| **Response**   | 수정된 Todo |
| **Auth**   | required |

---

| **API Name**   |  **Create Todo**        |
|------|---|
| **설명** | Todo 항목을 신규 등록합니다. | 
| **Method** |   POST    |  
| **Path**   | /api/v1/todo |
| **Params**  |  none | 
| **Request**   | Todo |   
| **Response**   | {id: number;}  `todo의 등록을 완료하고 테이블에서 생성된 todo의 id를 돌려줍니다.` |
| **Auth**   | required |

---

| **API Name**   |  **Delete Todo**        |
|------|---|
| **설명** | 해당 Todo를 삭제합니다. |
| **Method** |  DELETE    |  
| **Path**   | /api/v1/todo/{todo-id} |
| **Params**  |  none | 
| **Request**   | none |   
| **Response**   | none |
| **Auth**   | required |

---

| **API Name**   |  **Get Todo Length**  |
|------|---|
| **설명** | Todo가 저장된 인덱스 날짜들의 갯수를 돌려줍니다. |
| **Method** |  GET   |  
| **Path**   | /api/v1/todo/registeredDate |
| **Params**  |  none | 
| **Request**   | none |   
| **Response**   | none |
| **Auth**   | required |

