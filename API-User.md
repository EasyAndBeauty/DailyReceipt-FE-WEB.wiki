| **Interface**   |  **User**        | | |
------|---|---|---|
| **id** | number | unique | user 테이블의 고유 인덱스. 모든 user는 한 테이블에 저장되며, 고유의 id를 가집니다. |
| **token_id** |   number   | unique | 토큰 식별자 값을 외래키로 가집니다. |
| **nickname**   | string | x | 유저가 우리 앱에서 설정한 닉네임입니다. |


---
Category: User

| **API Name**   |  **Get User Token**        |
------|---|
| **설명** | 카카오에서 받은 인가코드를 서버에 전하고 JWT와 기존 회원 여부를 반환합니다. |
| **Method** | GET      |  
| **Path**   | /auth/kakao/callback |
| **Params**  |  code(required, 프론트가 카카오 로그인시 받은 인가코드)  |
| **Request**   | none |   
| **Response**   | {accessToken:string(JWT), refreshToken:string(JWT), first:boolean} |
| **Auth**   | none |

| **API Name**   |  **re-issuance**        |
------|---|
| **설명** | 리프레쉬 토큰은 유효하나 액세스 토큰이 만료되었을 때, 액세스 토큰을 재발급합니다. |
| **Method** |    POST    |  
| **Path**   |  /api/v1/tokens/re-issuance  |
| **Params**  |  none  |
| **Request**   | none |   
| **Response**   | accessToken, refreshToken, isFirst(true일 경우 처음 회원가입한 회원) |
| **Auth**   | required |


