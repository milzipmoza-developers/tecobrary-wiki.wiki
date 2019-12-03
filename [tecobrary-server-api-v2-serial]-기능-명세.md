### 필요 레포지토리

- LibraryBookRepository

### 기능 명세

1. [get] **/serials?bookId=1** book id 에 해당하는 책의 serial 의 전체 목록
    - MANAGER, KING 권한
    - res
        ```javascript
            [
                  { "id": "10", "status": "false" },
                  { "id": "11", "status": "false" },
                  { "id": "12", "status": "false" },
                  { "id": "13", "status": "false" }
            ]
        ```

2. [post] **/serials** id 에 해당하는 도서에 serial 을 추가
    - MANAGER, KING 권한
    - req
        ```javascript
            {
                "bookId": "target_book_id",
                "serial": "new_serial"
            }
        ```

    - res
        ```javascript
            {
                "message": "등록에 성공하였습니다.",
                "serial": {
                    "status": false,
                    "id": 2,
                    "bookId": 1,
                    "updatedAt": "2019-11-25T08:54:45.314Z",
                    "createdAt": "2019-11-25T08:54:45.314Z"
                }
            }
        ```

    - errors
        - NotFoundSerialTargetError
            ```javascript
                {
                    "message": "해당하는 책이 존재하지 않습니다."
                }
            ```

        - UniqueConstraintError
            ```javascript
                {
                    "message": "해당하는 일련번호가 이미 존재합니다."
                }
            ```

3. [delete] **/serials?id=1** id 에 해당하는 도서 serial 삭제
    - MANAGER, KING 권한
    - res
        ```javascript
            {
                "message": "해당 일련번호를 삭제하였습니다."
            }
        ```