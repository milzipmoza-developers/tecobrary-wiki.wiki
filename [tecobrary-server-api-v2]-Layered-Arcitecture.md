## Tecobrary Server Api V2 의 계층 구조

기본적으로 Presentation Layer, Application Layer, Domain Layer, Infrastructure Layer 로 4-tier architecture pattern 으로 구조화 되어 있습니다.

### Presentation Layer (UI Layer)

- 모든 Controller, ControllerAdivce 가 속하는 레이어 입니다.
- 

### Application Layer (Service Layer)

- 모든 Service 객체들이 속하는 레이어 입니다.


### Domain Layer (Business Logic Layer)

- 모든 도메인 애그리거트의 객체들이 속하는 레이어 입니다.
- 어떤 객체의 모든 동작은 루트 애그리거트 객체를 통해 이루어 집니다.

### Infrastructure Layer

- 외부의 API 를 이용하거나 Database, Authentication 과 관련된 레이어 입니다.
- Database 의 경우 해당 프로젝트에서는 Hibernate 를 이용하기 때문에 큰 로직이 포함되어 있지 않습니다.
- Authentication 의 경우 해당 프로젝트에서는 Jwt Token 발급, 인가 로직을 모두 구현하기 때문에 포함되어 있습니다.

## 프로젝트 계층 구조도

> 구글 프레젠테이션 [링크](https://docs.google.com/presentation/d/1LyZJxX2EErQHfmebZ-HAfbXxt_AbYjKhWvijTqOvV8o/edit?usp=sharing)에서 슬라이드로도 확인이 가능합니다.

1. User

2. LibraryBook

3. Serial

4. WishBook

5. RentHistory
