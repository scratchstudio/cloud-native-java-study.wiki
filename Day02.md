# Cloud Native Java Workshop - 2.Making a Spring Boot application Production Ready

# Spring Boot Actuator [[doc](https://docs.spring.io/spring-boot/docs/current-SNAPSHOT/reference/htmlsingle/#production-ready)]

> 제조업 용어. 액츄에이터(actuator. 작동기, 작동장치, 흔히 액추에이터로 오기)는 시스템을 움직이거나 제어하는 데 쓰이는 기계 장치이다. 다시 말해 전기나 유압, 압축 공기 등을 이용하는 원동 구동장치를 두루 일컫는 용어이다. 일반적으로 전류, 작동유압, 기력압 형태로 된 에너지원으로 작동하며 이 에너지를 어떠한 종류의 움직임으로 변환한다. - [위키백과](https://www.wikiwand.com/ko/%EC%95%A1%EC%B6%94%EC%97%90%EC%9D%B4%ED%84%B0)

HTTP 엔드 포인트, JMX 또는 원격 쉘(SSH 또는 텔넷)을 통해 애플리케이션을 관리하고 관찰.

```xml
<dependency>
  <groupId>org.springframework.boot</groupId>
  <artifactId>spring-boot-starter-actuator</artifactId>
</dependency>
```

## Endpoints [[doc](http://docs.spring.io/spring-boot/docs/current/reference/htmlsingle/#production-ready-endpoints)]

액추에이터 의존성 추가시 기본적으로 제공되는 엔드포인트

| 경로              | 설명                                       |
| --------------- | ---------------------------------------- |
| autoconfig      | 어떤 자동 구성 조건이 통과하고 실패하는지 나타내는 자동 구성 보고서   |
| beans           | 컨텍스트에 있는 모든 빈과 빈 사이의 관계                  |
| configprops     | 기본 값을 비롯하여 구성 프로퍼티에 빈이 어떻게 주입되었는지 나타냄    |
| dump            | 스레드 활동의 스냅샵 덤프 조회                        |
| env             | 모든 환경 프로퍼티 조회 (사용자이름, JRE, )             |
| health          | HealthIndicator 구현체가 제공하는 헬스 메트릭 (Status, DiskCpace, DB 등) |
| info            | info로 시작하는 사용자 정의 된 애플리케이션 정보 (git 최종 커밋 아이디,시간, 브랜치 정보) |
| mappings        | 모든 URI 경로와 해당 경로를 포함한 컨트롤러 매핑 (액추에이터 엔드포인트 포함) |
| metrics         | 메모리 사용량과 HTTP 요청 카운터 등 여러 애플맄에시녀 매트릭     |
| trace           | HTTP 요청의 timestamp, headers 등 기본 트레이스 정보 |
| shutdown (POST) | 애플리케이션을 종료 (not default)                 |
| +               | 등등                                       |

## Custom HealthIndicators

임의로 추가한 헬스인디케이터는 `/health` 에서 확인할 수 있다.

```java
@Bean
HealthIndicator healthIndicator() {
  int errorCode = check();
  if (errorCode != 0) {
    return () -> Health.down().withDetail("Error Code", ERROR_CODE).build();
  }

  return () -> Health.up().build();
}
```



### git-commit-id-plugin [[Github Repository](https://github.com/ktoso/maven-git-commit-id-plugin)]

해당 플러그인을 pom.xml 에 추가하면 `actuator`의 info 엔드포인트에서 Git 커밋 정보를 확인할 수 있다.

```xml
<build>
	<plugins>
		<plugin>
			<groupId>pl.project13.maven</groupId>
			<artifactId>git-commit-id-plugin</artifactId>
		</plugin>
            <!-- .git 디렉토리가 다른 경로에 있을 경우 아래와 같은 설정을 추가한다. -->
            <configuration>
			<dotGitDirectory>../.git</dotGitDirectory>
	        </configuration>
	</plugins>
</build>
```

## Remote Shell

원격 쉘로도 모니터링 가능.

```xml
<dependency>
	<groupId>org.springframework.boot</groupId>
	<artifactId>spring-boot-starter-remote-shell</artifactId>
</dependency>
```

```shell
$ ssh user@localhost -p 2000
# autoconfig / beans / metrics
```

## HAL Browser

```xml
<dependency>
	<groupId>org.springframework.data</groupId>
	<artifactId>spring-data-rest-hal-browser</artifactId>
</dependency>
```

hal+json 미디어 타입 응답을 조회할 수 있는 API 브라우저. 

- 루트 URI를 방문할 때 HAL 브라우저 페이지로 리다이렉트.



## Metrics [[doc](http://docs.spring.io/spring-boot/docs/current/reference/htmlsingle/#production-ready-metrics)]

Actuator 안에 포함 된 서비스. 애플리케이션의 메모리 상태의 다양한 게이지(단일 값), 카운터(증감) 을 제공.

이런 정보들을 [Redis](https://redis.io/), [OpenTSDB](http://opentsdb.net/),  [Statsd](https://github.com/etsy/statsd), [JMX](http://www.oracle.com/technetwork/articles/java/javamanagement-140525.html) 등으로 내보낼 수도 있음.

| 카테고리   | 접두어                                      |
| ------ | ---------------------------------------- |
| 가비지컬렉터 | gc.*                                     |
| 메모리    | mem.*                                    |
| 힙      | heap.*                                   |
| 클래스로더  | classes.*                                |
| 시스템    | processors / uptime / instance / systemload |
| 스레드풀   | threads.*                                |
| 데이터소스  | datasource.*                             |
| 톰캣세션   | httpsessions.*                           |
| HTTP   | gauge.response.* / counter.status.*      |



## Cloud Foundry [Pivotal Web Service [Site](http://run.pivotal.io/)]

- PaaS (Platform as a Service). 
  - 서비스를 개발 할 수 있는 안정적인 환경(Platform)과 그 환경을 이용하는 응용 프로그램을 개발 할 수 있는 API까지 제공하는 형태.
- Cloud Foundry 를 사용하기 위해 Pivotal Web Service에 가입.

```shell
# PWS 인증
$ cf login -a https://api.run.pivotal.io

# 빌드 후 cf 배포
$ mvn -DskipTests=true clean install
$ cd target
$ du -hs res*jar
# $ java -jar reservation-service.jar 
$ cf push -p reservation-service.jar my-app
```



## Graphite [[site](https://graphiteapp.org)]

Graphite는 기본적으로 **특정한 네임스페이스에 시간과 데이터를 계속해서 쌓아가는 특수한 데이터 저장소**입니다. 이것만으로는 그래프까지 그려주는 rrdtool에 비해서 그다지 메리트가 없어보입니다만, Graphite는 프로젝트 중에는 **Graphite-Web이라는 모듈이 있어 API 형태로 그래프 파일을 제공하거나, 수치 데이터를 제공**해줍니다. 기본적인 그래프 생성기가 그렇게 훌륭하진 않습니다만, **수치 데이터를 받을 수 잇는 API를 기반으로 다양한 대시보드 어플리케이션**들이 만들어져 있습니다. 물론 오픈소스로. 사용자는 먼저 Graphite에 데이터를 쌓아놓기만 하면, 자신의 취향에 맞는 대시보드를 골라서 자신만의 대시보드를 만들어나가면 됩니다. - [nacyot의 프로그래밍 이야기](http://blog.nacyot.com/articles/2014-07-17-graphite-with-dokcer/)

```shell
$ eval $(docker-machine default)
$ ./bin/graphite.sh
```

- Josh Long의 [cloud-native-workshop](https://github.com/joshlong/cloud-native-workshop) 저장소의  `/bin/graphite.sh` 스크립트를 실행하면 Graphite 도커 컨테이너 생성.



### RepositoryEventHandler [[doc](http://docs.spring.io/spring-data/rest/docs/2.0.x/reference/html/events-chapter.html)]

```java
@Component
@RepositoryEventHandler
public class ReservationEventHandler {

    @Autowired
    CounterService service;

    @HandleAfterCreate
    public void create(Reservation reservation) {
        count("reservations.create", reservation);
    }

    @HandleAfterSave
    public void save(Reservation reservation) {
        count("reservations.save", reservation);
        count("reservations." + reservation.getId() + ".save", reservation);
    }

    @HandleAfterDelete
    public void delete(Reservation reservation) {
        count("reservations.delete", reservation);
    }

    protected void count(String event, Reservation reservation) {
        this.service.increment(event);
        this.service.increment("meter." + event);
    }
}
```

- `RepositoryEventHandler` spring-data
- `CounterService`  auctuator.metrics