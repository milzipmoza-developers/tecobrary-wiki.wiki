### 필요 레포지토리

- UserRepository
- LibraryBookRepository
- SerialRepository
- RentHistoryRepository

### 기능 명세

1. [get] **/rents/:userId** 해당 유저의 전체 도서 대여 목록을 반환한다.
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