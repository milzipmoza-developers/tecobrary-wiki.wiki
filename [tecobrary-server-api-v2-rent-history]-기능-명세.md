### 필요 레포지토리

- UserRepository
- LibraryBookRepository
- SerialRepository
- RentHistoryRepository

### 기능 명세

1. [get] **/rents/:userId** 해당 유저의 전체 도서 대여 목록을 반환한다.

    * res
    ```javascript
    [
      {
        id: 50,
        serial: 100,
        title: '그림으로 배우는 HTTP & Network Basic (재미있게 배워보는 웹과 네트워크 입문)',
        userId: 12,
        rentDate: 2019-11-22T09:13:09.000Z
      },
      {
        id: 51,
        serial: 82,
        title: '소프트웨어 장인 (프로페셔널리즘, 실용주의, 자부심)',
        userId: 12,
        rentDate: 2019-11-22T09:13:13.000Z
      }
    ]
    ```

2. [get] **/rents/all?page=1&number=10** 모든 유저 전체의 도서 대여 목록을 반환한다.
3. [post] **/rents**  serial과 userId 를 받아 도서 대여를 처리한다.

        {
            serial: target_serial,
            userId: rent_request_user_id
        }

4. [delete] **/rents**  serial 을 받아 도서 반납을 처리한다.

        {
            serial: target_serial
        }