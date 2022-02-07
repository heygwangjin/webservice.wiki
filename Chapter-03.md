## JPA
## 탄생 배경
* 관계형 데이터베이스는 SQL만 인식할 수 있는데, SQL만 인식이 가능하니 각 테이블마다 기본적인 CRUD SQL을 매번 생성해야 하는 상황이 발생했다.
* 객체지향 프로그래밍 언어와 관계형 데이터베이스의 패러다임이 불일치한다.
  * 관계형 데이터베이스 : **어떻게 데이터를 저장**할지에 초점
  * 객체지향 프로그래밍 언어 : 메시지를 기반으로 **기능과 속성을 한 곳에서 관리**하는 기술
* 상속, 1:N 등 다양한 객체 모델링을 데이터베이스로 구현이 불가하여, 웹앱 개발이 **데이터 베이스 모델링**에 집중
* 그래서 JPA가 나오게 되었다.

## Spring Data JPA
* 구현체 교체의 용이성 : Hibernate 외에 다른 구현체로 쉽게 교체할 수 있다. (Spring Data JPA 내부에서 구현체 매핑을 지원해 준다.)
* 저장소 교체의 용이성 : 관계형 데이터베이스 외에 다른 저장소로 쉽게 교체가 가능하다. (MongoDB로 교체하고 싶으면 Spring Data MongoDB로 의존성만 교체하면 된다.)
  * 저장소 교체가 간단한 이유는 Spring Data의 하위 프로젝트들은 기본적인 **CRUD의 인터페이스가 같기** 때문 (모두 save(), findAll(), findOne() 과 같은 메소드가 정의되어 있다.)
  
[JPA, Hibernate, Spring Data JPA의 차이점](https://suhwan.dev/2019/02/24/jpa-vs-hibernate-vs-spring-data-jpa/) 다시 궁금하면 참고. 자세히 설명 되어 있음.

## JPA의 장점
* CRUD 쿼리를 직접 작성할 필요가 없다.
  * Entity 레포지토리 인터페이스에 JpaRepository 인터페이스를 상속하면 기본적인 CRUD는 모두 JPA가 생성해 준다.
* 부모-자식 관계 표현, 1:N 관계 표현, 상태와 행위를 한 곳에서 관리하는 등 OOP를 쉽게할 수 있다.

## 도메인이란?
* 도메인은 게시글, 댓글, 회원, 정산, 결제 등 소프트웨어에 대한 요구사항 혹은 문제영역이다.
* domain 패키지에 **도메인별로 패키지를 생성해서 생성한 패키지에 도메인 클래스와 레포지토리를 생성해서 관리**하면 된다.
* 도메인 레이어는 비지니스 처리를 담당하는 곳이다. (Service의 일이 아니다 -> 서비스에서 비즈니스 처리하는 것을 트랜잭션 스크립트라고 한다.)
* 도메인을 자세히 공부하고 싶으면 최범균님이 집필하신 [DDD Start](http://www.yes24.com/Product/Goods/27750871) 라는 책을 참고하자.

## Entity 클래스
* 도메인 클래스를 엔티티 클래스라고도 부른다.
* **엔티티 클래스는 실제 DB의 테이블과 매칭될 클래스**이다.
* JPA를 사용하면 DB 데이터에 작업할 경우 실제 쿼리를 날리기보다, 엔티티 클래스의 수정을 통해 작업한다.
* **엔티티 클래스에서는 절대 Setter 메소드를 만들지 않는다.**
  * 대신 해당 필드의 값 변경이 필요하면 명확히 그 목적과 의도를 나타낼 수 있는 메소드를 추가해야만 한다.
  * ```java
    public class Order {
        public void cancelOrder() { // 명확한 목적과 의도를 나타내는 메소드
            this.status = false;
        }
    }
    ```
* 기본적인 구조는 **생성자**를 통해 최종 값을 채운 후 DB에 삽입하나, 값 변경이 필요한 경우 DB에 삽입하기 위해서는 **해당 이벤트에 맞는 public 메소드를 호출**하여 변경하는 것을 전제로 한다.
  * ```
    public void 주문서비스의_취소이벤트() {
       order.cancelOrder();
    }
    ```
> 웬만하면 Entity의 PK는 Long타입의 Auto_increment를 추천한다.(MySQL기준 bigint)

## @Builder
* 빌더 클래스는 생성자의 기능과 동일하나, 차이점은 **지금 채워야할 필드가 무엇인지 명확히 지정**이 가능하다.
* 그렇기 때문에 코드를 실행하기 전에 문제를 찾을 수 있다.
```java
Posts.builder()
        .title(title)
        .content(content)
        .build()
```

## JpaRepository
* Entity 클래스로 DB를 접근하게 해준다.
* ibatis나 MyBatis 등에서 Dao라고 불리는 DB Layer 접근자이다.
* JPA에선 Repository라고 부르며 **인터페이스**로 생성한다.
* 단순히, 인터페이스를 생성 후, **JpaRepository<Entity 클래스, PK 타입>를 상속**하면 기본적인 CRUD 메소드가 자동으로 생성된다.
* **Entity 클래스와 기본 Entity Repository는 함께 위치해야 한다.**

## application.properties
```
spring.jpa.show_sql=true // 쿼리 로그 출력
spring.jpa.properties.hibernate.dialect=org.hibernate.dialect.MySQL57Dialect  // 쿼리 로그 MySQL 버전으로 변경
spring.jpa.properties.hibernate.dialect.storage_engine=innodb
spring.datasource.hikari.jdbc-url=jdbc:h2:mem:testdb;MODE=MYSQL
spring.datasource.hikari.username=sa
```

## API 만들기
* API를 만들기 위해서는 총 3개의 클래스가 필요하다.
  1. Request 데이터를 받을 Dto
  2. API 요청을 받을 Controller
  3. 트랜잭션, 도메인 기능 간의 순서를 보장하는 Service
* Service는 트랜잭션, 도메인 간 순서 보장의 역할만 한다.

## Spring에서 Bean을 주입 받는 방식
* Spring에서 권장하는 Bean 주입 방식은 **생성자 주입**방식이다.
* @RequiredArgsConstructor 어노테이션을 사용하면 **final이 선언된 모든 필드**를 인자값으로 하는 생성자를 생성해 준다.
* 롬복 어노테이션을 사용하면 해당 클래스의 의존성 관계가 변경될 때마다 생성자 코드를 계속해서 수정하는 번거로움을 해결할 수 있다.

## Dto 클래스란?
* Dto(Data transfer object)는 **데이터 전달용 객체**이다. 주로, **Controller와 Service 클래스에서 데이터를 주고 받을 때 사용**된다.
* **Entity 클래스를 Request/Response 클래스로 사용하면 안되기 때문에** 반드시 Dto 클래스를 생성하자.
  * 왜냐하면 **Entity 클래스는 DB와 맞닿은 핵심 클래스**이기 때문이다.
  * 수많은 **서비스 클래스나 비즈니스 로직들이 Entity 클래스를 기준으로 동작**한다.
  * View Layer와 DB Layer의 역할 분리는 철저히 해야한다.

## JPA 영속성 컨텍스트
* 영속성 컨텍스트란 **엔티티를 영구 저장하는 환경**을 말한다.
* JPA의 핵심 내용은 **엔티티가 영속성 컨텍스트에 포함되어 있냐 아니냐**로 갈린다.
* JPA의 엔티티 매니저가 활성화된 상태로 **트랜잭션 안에서 데이터베이스에서 데이터를 가져오면** 가져와진 데이터는 영속성 컨텍스트가 유지된 상태이다.
* 영속성 컨텍스트 유지된 상태에서 해당 데이터의 값을 변경하면 **트랜잭션이 끝나는 시점에 해당 테이블에 변경분을 반영**한다.
* 즉, Entity 객체의 값만 변경하면 별도로 **Update 쿼리를 날릴 필요가 없다**.
  * 이 책의 예제에서 실제로 Posts 클래스의 update() 메소드를 보면 title과 content의 값만 변경해 준다.

## JPA Auditing
* 보통 엔티티에는 해당 데이터의 생성시간과 수정시간을 포함한다.
* 이 **생성, 수정시간을 자동화** 하는 것이 JPA Auditing이다.
* domain 패키지에 BaseTimeEntity라는 클래스를 생성하여 **모든 Entity의 상위 클래스로 지정**해 주면 된다. (즉, 모든 엔티티 클래스는 BaseTimeEntity 클래스를 상속 받는다.)
* Application (프로젝트의 최상위 클래스)클래스에 **@EnableJpaAuditing** 이라는 JPA Auditing 활성화 어노테이션을 등록해 주면 된다.