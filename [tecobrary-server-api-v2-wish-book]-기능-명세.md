### 필요 레포지토리

- UserRepository
- LibraryRepository
- WishBookRepository

### 기능 명세

1. [get] **/wishes?page=1&number=10** 해당 page 에 해당하는 number 개의 wishbook 리스트
2. [patch] **/wishes** wishbook 에 등록된 id 에 해당하는 가져오고 책을 제거하고 librarybook 에 등록
    * req
        ```javascript
        {
            "id": "target_wishbook_id"
        }
        ```
3. [post] **/wishes** wishbook 에 책 정보를 등록
    * req
        ```javascript
        {
            wishbook: {
                "image": "wish_book_image",
                "title": "wish_book_title",
                "author": "wish_book_author",
                "publisher": "wish_book_publisher",
                "isbn": "wish_book_isbn",
                "description": "wish_book_description"
            },
            userId: "who_request_wishbook"
        }
        ```
    
4. [delete] **/wishes?id=1** 아이디1 에 해당하는 해당하는 wish book 삭제