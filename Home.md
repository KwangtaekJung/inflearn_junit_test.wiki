# [Wiki Home](https://github.com/KwangtaekJung/KwangtaekJung.github.io/wiki)
- 더 자바, 애플리케이션을 테스트하는 다양한 방법
- https://github.com/keesun/inflearn-the-java-test


## 섹션 0. 1부 JUnit 5
16강 ∙ 2시간 13분
- [강의 자료](https://www.inflearn.com/course/the-java-application-test/unit/28700)
- JUnit 5 소개
- JUnit 5 시작하기 
- JUnit 5 테스트 이름 표시하기 
- JUnit 5 Assertion 
- JUnit 5 조건에 따라 테스트 실행하기 
- JUnit 5 태깅과 필터링
  - @Tag를 통해 테스트 그룹을 만들고 원하는 테스트 그룹만 테스트를 실행할 수 있다.
    - JUnit으로 테스트 할 때
      - IntelliJ에서 Run/Configuration의 Test Kind 설정 옵션에서 원하는 tag expression을 설정하면 된다.
    - Maven으로 테스트 할 때
      - pom.xml에서 테스트 그룹에 따른 profile 을 설정하고 그 안에서 실행할 tag를 지정한다.
      - `./mvnw test` => default로 설정된 profile에서 설정한 tag를 실행한다.
      - `./mvnw test -P ci` => ci profile에서 설정한 tag를 실행한다.
    - gradle로 테스트 할 때
      -  https://javabydeveloper.com/run-tag-specific-junit-5-tests-from-gradle-command/
```
<profiles>
        <profile>
            <id>default</id>
            <activation>
                <activeByDefault>true</activeByDefault>
            </activation>
            <build>
                <plugins>
                    <plugin>
                        <artifactId>maven-surefire-plugin</artifactId>
                        <configuration>
                            <groups>fast</groups>
                        </configuration>
                    </plugin>
                </plugins>
            </build>
        </profile>
        <profile>
            <id>ci</id>
            <build>
                <plugins>
                    <plugin>
                        <artifactId>maven-surefire-plugin</artifactId>
                    </plugin>
                </plugins>
            </build>
        </profile>
    </profiles>
```

- JUnit 5 커스텀 태그 
- JUnit 5 테스트 반복하기 1부 
  - @RepeatedTest
  - @ParameterizedTest 
- JUnit 5 테스트 반복하기 2부
  - 인자 값들의 소스
    - @ValueSource
    - @NullSource, @EmptySource, @NullAndEmptySource
    - @EnumSource
    - @MethodSource
    - @CsvSource
    - @CvsFileSource
    - @ArgumentSource
  - 인자 값 타입 변환
    - 암묵적인 타입 변환
      - https://junit.org/junit5/docs/current/user-guide/#writing-tests-parameterized-tests-argument-conversion-implicit
    - 명시적인 타입 변환
      - @CvsSource
        - argument가 1개일 때
          - SimpleArgumentCoverter 상속 받은 구현체를 만든다.  
          - @ConverterWith
        - argument가 여러 개 일 때
          - ArgumentsAggregator 상속 받은 구현제를 만든다.
          - @AggregateWith
      - @MethodSource
        - Stream<Arguments>를 넘겨주는 static method를 만든다.
      - @ArgumentsSource
        - ArgumentsProvider를 구현한 클래스 안에서 Arguments를 생성한다.
- JUnit 5 테스트 인스턴스 
- JUnit 5 테스트 순서 
  - 일반적인 단위 테스트에서는 순서에 상관없이 성공해야 하지만, 시나리오 기반의 테스트를 하고자 한다면 순서를 부여할 수 있어야 한다.
  - DisplayName 기반으로 순서를 정할 수도 있다.
- JUnit 5 junit-platform.properties 
- JUnit 5 확장 모델 
  - Extention Model 등록 방법
    - 선언적인 등록 => @ExtendWith
    - 프로그래밍 등록 => @RegisterExtension
    - 자동 등록 방법 => ServiceLoader 이용 (먼저, junit-platform.properties에서 해당 설정을 true로 선언해야 한다.)
  - Extension Model 만드는 방법
    - https://junit.org/junit5/docs/current/user-guide/#extensions
- JUnit 5 마이그레이션 
- JUnit 5 연습 문제 

## 섹션 1. Mockito
8강 ∙ 1시간 4분
- Mockito 소개
- Mockito 시작하기 
- Mock 객체 만들기 
- Mock 객체 Stubbing 
  - 단순 Mock 처리한 경우
  - Mock 객체를 Stubbing
    - return 값이 있는 경우: 특정 매개변수를 받은 경우 값을 리턴하거나 예외를 던질 수 있다.
      - when().thenReturn();
      - when().thenThrow();
    - void return인 메소드: 특정 매개 변수를 받거나 호출된 경우 예외를 던질 수 있다.
      - doThrow().when().XXX();
    - 동일한 매개 변수로 여러 번 호출될 때 각기 다르게 행동하도록 조작할 수도 있다.
- Mock 객체 Stubbing 연습 문제 
- Mock 객체 확인
  - 호출 횟수: Verify
  - 호출 순서 확인: InOrder.verify
  - 특정 시점 이후 호출이 없는지 확인: VerifyNoMoreInterations
- BDD 스타일 Mockito API 
  - when -> given
  - verify -> then
- Mockito 연습 문제 

## 섹션 2. 도커와 테스트
6강 ∙ 54분
- Testcontainers 소개
- Testcontainers 설치 
- Testcontainers 기능 살펴보기
  - https://java.testcontainers.org/modules/elasticsearch/
- 컨테이너 정보를 스프링 테스트에서 참조하기 
- Testcontainers 도커 Compose 사용하기 1부
  - https://java.testcontainers.org/modules/docker_compose/
  - 참고
    - ommand line에서 docker-compose 사용하기: `docker-compose up -d`
- Testcontainers 도커 Compose 사용하기 2부 

## 섹션 3. 성능 테스트
3강 ∙ 33분
- JMeter 소개 
- JMeter 설치 
- JMeter 사용하기

## 섹션 4. 운영 이슈 테스트
4강 ∙ 27분
- Chaos Monkey 소개 
  - https://codecentric.github.io/chaos-monkey-spring-boot/
- CM4SB 설치 
- CM4SB 응답 지연 
- CM4SB 에러 발생 

## 섹션 5. 아키텍처 테스트
5강 ∙ 39분
- ArchUnit 소개 
  - https://www.archunit.org/userguide/html/000_Index.html#_junit_5
- ArchUnit 설치 
- ArchUnit 패키지 의존성 확인하기 
- ArchUnit JUnit 5 연동 
- ArchUnit 클래스 의존성 확인하기 

## 섹션 6. 정리
1강 ∙ 4분
- [마무리](https://www.inflearn.com/course/the-java-application-test/unit/28696)