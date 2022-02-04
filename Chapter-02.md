## TDD vs Unit Test
TDD : 테스트가 주도하는 개발을 의미하며, **테스트 코드를 먼저 작성**하는 것부터 시작한다.

Unit Test : TDD의 첫 번째 단계인 **기능 단위의 테스트 코드를 작성**하는 것을 의미하며, 순수하게 테스트 코드만 작성하는 것이다.

## 테스트 코드를 작성해야 하는 이유
1. 테스트 코드를 작성하면 손으로 직접 톰캣을 올렸다 내렸다 할 필요가 없다.
2. **자동검증이 가능**하다.
3. 개발자가 만든 **기능을 안전하게 보호**해 준다. (새로운 기능이 추가될 때, **기존 기능이 잘 작동되는 것을 보장**해 준다.)
4. Spring boot, Gradle의 버전이 변경되었 때, **테스트 코드를 실행할 때 생기는 에러들만 고쳐주면 되어서 정말 편리**하다.

## 테스트 코드 작성을 도와주는 프레임워크 (xUnit)
xUnit : 개발환경(x)에 따라 Unit 테스트를 도와주는 도구

대표적인 xUnit 프레임워크
- JUnit (Java)
- DBUnit (DB)
- CppUnit (C++)

## SpringApplication.run
- 내장 WAS(Tomcat) 실행
- 내장 WAS란 별도로 외부에 WAS를 두지 않고 애플리케이션을 실행할 때 내부에서 WAS를 실행하는 것
- 서버에 톰캣을 설치할 필요가 없다. (스프링부트가 내장 WAS를 실행하기 때문)
- 스프링 부트로 만들어진 Jar 파일로 실행하면 된다.

장점 : **언제 어디서나 같은 환경에서 스프링 부트를 배포**

## MockMvc
- 웹 API를 테스트할 때 사용한다.
- 스프링 MVC 테스트의 시작점이다.
- 이 클래스를 통해 HTTP GET, POST 등에 대한 API 테스트를 할 수 있다.

## 롬복 (Lombok)
롬복은 자바 개발할 때 자주 사용하는 코드 **Getter, Setter, 기본생성자, toString 등을 어노테이션으로 자동 생성**해 준다.

**lombok 사용 시 1,2는 프로젝트마다 진행해 주어야 한다.**

1. **build.gradle의 dependencies에 롬복 implementation**
2. **Enable annotation processing**
3. lombok plugin 설치

### 롬복 Annotation 정리
@Getter
- 선언된 모든 필드의 get 메소드를 생성

@RequiredArgsConstructor
- 선언된 모든 **final** 필드가 포함된 생성자를 생성해 준다.
- final이 없는 필드는 생성자에 포함되지 않는다.

### API 만드는 과정
1. Dto 클래스를 작성한다.
2. Controller에 기능에 알맞은 HTTP Method 어노테이션과 URL을 작성한 후, Dto 객체를 생성하여 반환한다.
3. Test 코드를 작성하여 기능 검증을 한다. (given, when, then)