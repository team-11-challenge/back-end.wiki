### 현 프로젝트에서 쿼리 최적화는 다음과 같이 진행하였습니다.

쿼리 최적화 전 비교할 수 있는 측정 기준이 있어야 합니다.

일반적으로 쿼리 성능을 측정하기 위해서는 다음과 같은 기준을 사용할 수 있습니다.

- 실행 시간: 쿼리 실행에 소요되는 시간
- I/O: 쿼리 실행에 필요한 데이터베이스 I/O
- 메모리 사용량: 쿼리 실행에 필요한 메모리 사용량

이 중 실행 시간을 측정하여 성능 비교를 하였습니다.

시간표 조회와 강의 조회(구분으로 조회, 학과명으로 조회, 과목 코드로 조회, 대학으로 조회, 전공명으로 조회)에서 모두 N+1 문제가 발생하는 것을 확인할 수 있었습니다.

N+1 문제는 연관관계가 설정된 엔티티를 조회할 때 조회된 엔티티 개수(N)만큼 연관된 엔티티를 조회하기 위해 추가적인 쿼리가 발생하는 문제를 의미합니다.

N+1 문제를 해결하기 위해서 Fetch Join을 적용하였습니다.

QueryDSL을 사용하면 쿼리의 가독성과 재사용성을 높일 수 있고 JPA보다 더 효율적인 쿼리를 생성할 수 있기 때문에 QueryDSL을 사용하여 Fetch Join을 하였습니다. 

QueryDSL을 설정하는 방법은 다음과 같습니다.

다음을 build.gradle에 추가합니다. 
```java
dependencies {
...
// Querydsl 추가
    implementation 'com.querydsl:querydsl-jpa:5.0.0:jakarta'
    annotationProcessor "com.querydsl:querydsl-apt:${dependencyManagement.importedProperties['querydsl.version']}:jakarta"
    annotationProcessor "jakarta.annotation:jakarta.annotation-api"
    annotationProcessor "jakarta.persistence:jakarta.persistence-api"
}
def querydslSrcDir = 'src/main/generated'
clean {
    delete file(querydslSrcDir)
}
tasks.withType(JavaCompile) {
    options.generatedSourceOutputDirectory = file(querydslSrcDir)
    options.compilerArgs += '-Aquerydsl.apt.generate=true'
    options.compilerArgs += '-Aquerydsl.apt.packages=com.example.courseregistrationbackend'
}
tasks.named('test') {
    useJUnitPlatform()
}
```
JPAConfig를 작성해줍니다.
```java
package com.example.courseregistratioonbackend.global.config;

import com.querydsl.jpa.impl.JPAQueryFactory;
import jakarta.persistence.EntityManager;
import jakarta.persistence.PersistenceContext;
import org.springframework.context.annotation.Bean;
import org.springframework.context.annotation.Configuration;

@Configuration
public class JPAConfig {
    @PersistenceContext
    private EntityManager entityManager;

    @Bean
    public JPAQueryFactory queryFactory(){
        return new JPAQueryFactory(entityManager);
    }
}
```
쿼리를 작성할 때는 다음 예시와 같이 사용합니다.
```java
//기존 JPA
List<TimetableResponseDto> timetableResponseDtoList =  registrationList.stream()
                .map(registration -> {
                    String courseNM = registration.getCourse().getSubject().getSubjectNM();
                    String[] timetableStrList = registration.getCourse().getTimetable().split(",");
                    List<String[]> timetable = new ArrayList<>();
                    for (String str : timetableStrList) {
                        timetable.add(str.split(" "));
                    }
                    return new TimetableResponseDto(courseNM, timetable);
                })
                .collect(Collectors.toList());
//QueryDSL
QRegistration qRegistration = QRegistration.registration;
        QCourse qCourse = QCourse.course;
        QSubject qSubject = QSubject.subject;
        List<Registration> registrationList = queryFactory
                .select(qRegistration)
                .from(qRegistration)
                .join(qRegistration.course, qCourse).fetchJoin()
                .join(qCourse.subject, qSubject).fetchJoin()
                .where(qRegistration.student.eq(student))
                .fetch();

        List<TimetableResponseDto> timetableResponseDtoList =  registrationList.stream()
                .map(registration -> {
                    String courseNM = registration.getCourse().getSubject().getSubjectNM();
                    String[] timetableStrList = registration.getCourse().getTimetable().split(",");
                    List<String[]> timetable = new ArrayList<>();
                    for (String str : timetableStrList) {
                        timetable.add(str.split(" "));
                    }
                    return new TimetableResponseDto(courseNM, timetable);
                })
                .collect(Collectors.toList());
```

JPA로 작성된 로직과 QueryDSL로 작성한 로직의 실행 시간을 측정하는 테스트를 각각 10회 반복하였습니다.

결과를 보면 시간표 조회는 시간이 줄어들지는 않았지만 N+1 문제를 해결하여 Select문의 개수를 줄여 성능을 최적화시켰습니다. 또한 강의 조회를 보면 N+1 문제를 해결하여 Select문의 개수를 줄인 것뿐만 아니라 시간도 많이 줄어들어 성능을 최적화시켰습니다.