## 8.1 EC2에 프로젝트 Clone 받기
1. EC2에 git 설치
2. 프로젝트 저장할 디렉토리 생성
3. git clone 명령을 통해서 프로젝트 복제
4. ./gradlew test -> 테스트 코드로 검증

## 8.2 배포 스크립트 만들기
배포 : **작성한 코드를 실제 서버에 반영하는 것**

배포의 과정
1. git clone 혹은 git pull을 통해 새 버전의 프로젝트 받음
2. Gradle이나 Maven을 통해 프로젝트 테스트와 빌드
3. EC2 서버에서 해당 프로젝트 실행 및 재실행

쉘 스크립트 : .sh라는 파일 확장자를 가진 파일으로써, 리눅스에서 기본적으로 사용할 수 있는 스크립트 파일의 한 종류

### 쉘 스크립트 관련 내용
- 쉘에서는 **타입 없이** 변수를 선언하여 저장한다.
- 쉘에서는 $변수명으로 변수를 사용할 수 있다.
- pgrep은 process id만 추출하는 리눅스 명령어이다.
- nohup 명령어는 **애플리케이션 실행자가 터미널을 종료해도 애플리케이션은 계속 구동**될 수 있게해 준다.

nohup.out 파일은 실행되는 애플리케이션에서 출력되는 모든 내용을 갖고 있다.

## 8.3 외부 Security 파일 등록하기
- ClientRegistrationRepository를 생성하려면 clientId와 clientSecret이 필요하다.
- 위의 두 요소는 로컬 PC에서는 application-oauth.properties에 정보가 있지만 .gitignore에 명시가 되어 있어 깃허브에 해당 내용이 없다. 따라서 **ec2 서버에 해당 정보들을 저장해 줘야 한다.**
- app 디렉토리에 properties 파일 생성
- deploy.sh에서 생성한 application-oauth.properties를 사용하도록 수정

1. -Dspring.config.location 이란?
- 스프링 설정 파일 위치를 지정
- classpath가 붙으면 jar 안에 있는 resources 디렉토리를 기준으로 경로가 생성

## 8.4 스프링 부트 프로젝트로 RDS 접근하기
MariaDB에서 스프링부트 프로젝트를 실행하기 위해 필요한 작업 3가지
1. 테이블 생성 : MariaDB에선 직접 쿼리를 이용해 생성
2. 프로젝트 설정 : 자바 프로젝트가 MariaDB에 접근하려면 데이터베이스 드라이버가 필요. MariaDB에서 사용 가능한 드라이버를 프로젝트에 추가
3. EC2(리눅스 서버)설정 : 보안상의 이유로 EC2 서버 내부에서 접속 정보를 관리하도록 설정

### RDS 테이블 생성
1. JPA가 사용될 엔티티 테이블 : **테스트 코드 수행 시 로그로 생성되는 쿼리를 사용**하면 된다.
2. 스프링 세션이 사용될 테이블 : schema-mysql.sql 파일에서 확인