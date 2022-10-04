## API 간이 명세서
현재 확정된 API

| **Interface**   |  **Recipt**        |    |
|------|---|---|
| **id** | number | Recipt 테이블의 고유 인덱스. 이 테이블의 영수증들은 모든 영수증이 아니라 한번이라도 핀 된 영수증을 모아두는 테이블입니다. |
| **pinned** |   bool   | 현재 핀의 상태를 표시합니다.  |
| **famous_saying**   |  string | 영수증과 함께 만들어진 명언입니다. | 
| **receipt_name**  |   string    | 유저가 영수증을 핀했을 당시의 유저 닉네임입니다. 이 항목에 저장된 유저 닉네임과 현재 유저 닉네임이 다를 수 있습니다. | 
| **createdAt**   | date | 이 영수증 항목이 만들어진 실제 시간입니다.  |   
| **updatedAt**   | date | 이 영수증 항목이 최근에 수정된 시간입니다. |   




---
Category: Receipt

| **API Name**   |  **Get Pinned Receipt**        |
|------|---|
| **설명** | 해당 유저의 핀 된 영수증 목록을 돌려줍니다.  <br> `pinned`가 `true`인 항목만 돌려줍니다. |
| **Method** |   GET    |  
| **Path**   | /api/v1/receipt/pinned |
| **Params**  |  none |
| **Request**   | none |   
| **Response**   | Receipt[] |
| **Auth**   | required |

| **API Name**   |  **POST Pinned Receipt**        |
|------|---|
| **설명** | 영수증을 등록합니다. |
| **Method** |   POST    |  
| **Path**   | /api/v1/receipt/pinned |
| **Params**  |  none |
| **Request**   | body: Receipt |   
| **Response**   | none(status만 return) |
| **Auth**   | required |

| **API Name**   |  **PUT Pinned Receipt**        |
|------|---|
| **설명** | 영수증을 수정합니다. |
| **Method** |   PUT    |  
| **Path**   | /api/v1/receipt/pinned |
| **Params**  |  none |
| **Request**   | body: Receipt `수정할 항목만 보내도 OK. 예) {pinned : false}` |   
| **Response**   | Receipt |
| **Auth**   | required |

