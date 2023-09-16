# [Wiki Home](https://github.com/KwangtaekJung/KwangtaekJung.github.io/wiki)
- 더 자바, 애플리케이션을 테스트하는 다양한 방법
- https://docs.google.com/document/d/1j6mU7Q5gng1mAJZUKUVya4Rs0Jvn5wn_bCUp3rq41nQ/edit?pli=1
- https://github.com/keesun/inflearn-the-java-test


## 섹션 0. 1부 JUnit 5
16강 ∙ 2시간 13분
- [강의 자료](https://www.inflearn.com/course/the-java-application-test/unit/28700)
- JUnit 5 소개
- JUnit 5 시작하기 09 : 56
- JUnit 5 테스트 이름 표시하기 04 : 57
- JUnit 5 Assertion 20 : 16
- JUnit 5 조건에 따라 테스트 실행하기 09 : 50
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

- JUnit 5 커스텀 태그 03 : 37
- JUnit 5 테스트 반복하기 1부 06 : 53
  - @RepeatedTest
  - @ParameterizedTest 
- JUnit 5 테스트 반복하기 2부 11 : 42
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
      - 인자가 1개일 때
        - SimpleArgumentCoverter 상속 받은 구현체를 만든다.  
        - @ConverterWith
      - 인자가 여러 개 일 때
        - ArgumentsAggregator 상속 받은 구현제를 만든다.
        - @AggregateWith
- JUnit 5 테스트 인스턴스 06 : 36
- JUnit 5 테스트 순서 07 : 08
- JUnit 5 junit-platform.properties 06 : 58
- JUnit 5 확장 모델 15 : 43
- JUnit 5 마이그레이션 10 : 52
- JUnit 5 연습 문제 06 : 32

## 섹션 1. Mockito
8강 ∙ 1시간 4분
- Mockito 소개 10 : 18
- Mockito 시작하기 02 : 49
- Mock 객체 만들기 12 : 35
- Mock 객체 Stubbing 14 : 20
- Mock 객체 Stubbing 연습 문제 04 : 32
- Mock 객체 확인 09 : 50
- BDD 스타일 Mockito API 07 : 05
- Mockito 연습 문제 03 : 30

## 섹션 2. 도커와 테스트
6강 ∙ 54분
- Testcontainers 소개 11 : 33
- Testcontainers 설치 11 : 12
- Testcontainers 기능 살펴보기 09 : 26
- 컨테이너 정보를 스프링 테스트에서 참조하기 08 : 53
- Testcontainers 도커 Compose 사용하기 1부 08 : 24
- Testcontainers 도커 Compose 사용하기 2부 05 : 01

## 섹션 3. 성능 테스트
3강 ∙ 33분
- JMeter 소개 10 : 35
- JMeter 설치 01 : 31
- JMeter 사용하기 20 : 57

## 섹션 4. 운영 이슈 테스트
4강 ∙ 27분
- Chaos Monkey 소개 06 : 00
- CM4SB 설치 03 : 35
- CM4SB 응답 지연 11 : 17
- CM4SB 에러 발생 06 : 10

## 섹션 5. 아키텍처 테스트
5강 ∙ 39분
- ArchUnit 소개 05 : 26
- ArchUnit 설치 03 : 02
- ArchUnit 패키지 의존성 확인하기 15 : 46
- ArchUnit JUnit 5 연동 04 : 50
- ArchUnit 클래스 의존성 확인하기 10 : 01

## 섹션 6. 정리
1강 ∙ 4분
- [마무리](https://www.inflearn.com/course/the-java-application-test/unit/28696)