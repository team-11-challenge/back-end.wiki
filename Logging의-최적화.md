### 현 프로젝트에서 logging의 최적화는 다음과 같이 진행했습니다.
  - logback 라이브러리 이용: Spring-boot에 기본 설정 되어있고, 성능이 준수함.
  - 요구사항에 따른 level 제어: 개발과 배포 단계에서 다른 level 을 제어함, 또한 알림의 영역에서는 error레벨만 필요하다고 판단. 
    - 개발(dev) 과정: info-level 이상
    - slack 통한 실시간 알림: error-level
    - 완전 배포 이후: error-level
  - 서버에 파일 저장: 적절한 파일 분리와 저장 기간의 설정.
    - 개발 단계에서는 error-log파일과 전체 log파일을 나누어 저장함.  
    - 최종 1GB까지 저장
    - 10MB마다 파일을 나눠서 저장
    - 저장 기간: 7일
  - 분산 서버 사용 시 Amazon Opensearch를 사용하여 중앙집중형 로깅 시스템 구축
    - logstash-logback encoder 라이브러리를 이용
    - kibana를 통해 조회 및 분석

### logback-spring.xml (dev)

```xml
<?xml version="1.0" encoding="UTF-8" ?>
<configuration scan="true" scanPeriod="60 seconds">
    <!-- 로그 색상 -->
    <conversionRule conversionWord="clr" converterClass="org.springframework.boot.logging.logback.ColorConverter"/>
    <!--Stack trace 와 Exception 출력 형식 설정: wex - Stack trace 와 Exception 한 줄로 출력, wEx - Stack trace 와 Exception 추가 공백과 줄 바꿈 사용 -->
    <conversionRule conversionWord="wex" converterClass="org.springframework.boot.logging.logback.WhitespaceThrowableProxyConverter"/>
    <conversionRule conversionWord="wEx" converterClass="org.springframework.boot.logging.logback.ExtendedWhitespaceThrowableProxyConverter"/>

    <!-- 콘솔로그패턴 -->
    <property name="CONSOLE_LOG_PATTERN" value="${CONSOLE_LOG_PATTERN:-%clr(%d{${LOG_DATEFORMAT_PATTERN:-yyyy-MM-dd HH:mm:ss.SSS}}){faint} %clr(${LOG_LEVEL_PATTERN:-%5p}) %clr(${PID:- }){magenta} %clr(---){faint} %clr([%15.15t]){blue} %clr(%-40.40logger{39}){cyan} %clr(:){faint} %m%n${LOG_EXCEPTION_CONVERSION_WORD:-%wEx}}"/>
    <!--콘솔로그: UTF-8-->
    <property name="CONSOLE_LOG_CHARSET" value ="${CONSOLE_LOG_CHARSET:-${file.encoding:-UTF-8}}"/>
    <!--파일 경로, 이름-->
    <property name="LOG_PATH" value="./logs"/>
    <property name="LOG_FILE_NAME" value="log"/>
    <property name="ERR_LOG_FILE_NAME" value="error_log"/>
    <!--파일 저장시 로그 형태-->
    <property name="FILE_LOG_PATTERN" value="%-5level %d{yyyy-MM-dd HH:mm:ss.SSS} ${PID:- } --- [%t] - %msg%n"/>

    <!--slack uri-->
    <property name="SLACK_WEBHOOK_URI" value="webhook uri 값 입력 필요"/>


    <!--콘솔에서 실행될 로그 설정-->
    <appender name="CONSOLE" class="ch.qos.logback.core.ConsoleAppender">
        <encoder class="ch.qos.logback.classic.encoder.PatternLayoutEncoder">
            <pattern>${CONSOLE_LOG_PATTERN}</pattern>
            <charset>${CONSOLE_LOG_CHARSET}</charset>
        </encoder>
    </appender>

    <!--모든 로그에 대한 파일 저장 설정-->
    <appender name="FILE" class="ch.qos.logback.core.rolling.RollingFileAppender">
        <file>${LOG_PATH}/${LOG_FILE_NAME}.log</file>
        <encoder class="ch.qos.logback.classic.encoder.PatternLayoutEncoder">
            <pattern>${FILE_LOG_PATTERN}</pattern>
        </encoder>
        <rollingPolicy class="ch.qos.logback.core.rolling.SizeAndTimeBasedRollingPolicy">
            <fileNamePattern>${LOG_PATH}/${LOG_FILE_NAME}.%d{yyyy-MM-dd}_%i.log</fileNamePattern>
            <maxFileSize>10MB</maxFileSize>
            <maxHistory>7</maxHistory>
            <totalSizeCap>1GB</totalSizeCap>
        </rollingPolicy>
    </appender>

    <!--에러 로그에 대한 파일 저장 설정-->
    <appender name="ERROR_FILE" class="ch.qos.logback.core.rolling.RollingFileAppender">
        <!--에러 레벨의 로그만 처리하도록 filter 설정-->
        <filter class="ch.qos.logback.classic.filter.LevelFilter">
            <level>error</level>
            <onMatch>ACCEPT</onMatch>
            <onMismatch>DENY</onMismatch>
        </filter>
        <file>${LOG_PATH}/${ERR_LOG_FILE_NAME}.log</file>
        <encoder class="ch.qos.logback.classic.encoder.PatternLayoutEncoder">
            <pattern>${FILE_LOG_PATTERN}</pattern>
        </encoder>
        <rollingPolicy class="ch.qos.logback.core.rolling.SizeAndTimeBasedRollingPolicy">
            <fileNamePattern>${LOG_PATH}/${ERR_LOG_FILE_NAME}.%d{yyyy-MM-dd}_%i.log</fileNamePattern>
            <maxFileSize>10MB</maxFileSize>
            <maxHistory>7</maxHistory>
            <totalSizeCap>1GB</totalSizeCap>
        </rollingPolicy>
    </appender>

    <!--INFO level 이상-->
    <root level="INFO">
        <appender-ref ref="CONSOLE"/>
        <appender-ref ref="FILE"/>
        <appender-ref ref="ERROR_FILE"/>
        <appender-ref ref="ASYNC_SLACK"/>
    </root>

    <!--슬랙 알림 전송 설정-->
    <springProperty name="SLACK_WEBHOOK_URI" source="logging.slack.webhook-uri"/>
    <appender name="SLACK" class="com.github.maricn.logback.SlackAppender">
        <!--전송할 URI 설정-->
        <webhookUri>${SLACK_WEBHOOK_URI}</webhookUri>
        <!--전송 로그 패턴 설정-->
        <layout class="ch.qos.logback.classic.PatternLayout">
            <pattern>%d{yyyy-MM-dd HH:mm:ss.SSS} %msg %n</pattern>
        </layout>
        <!--유저이름 설정-->
        <username>ERROR 발생</username>
        <!--이모지 설정-->
        <iconEmoji>:fire:</iconEmoji>
        <colorCoding>true</colorCoding>
    </appender>

    <appender name="ASYNC_SLACK" class="ch.qos.logback.classic.AsyncAppender">
        <appender-ref ref="SLACK"/>
        <filter class="ch.qos.logback.classic.filter.ThresholdFilter">
            <level>ERROR</level>
        </filter>
    </appender>


</configuration>
```

### logback-spring.xml (배포 환경)

```xml
<?xml version="1.0" encoding="UTF-8" ?>
<configuration scan="true" scanPeriod="60 seconds">
    
    <!--파일 경로, 이름-->
    <property name="LOG_PATH" value="./logs"/>
    <property name="LOG_FILE_NAME" value="log"/>
    <property name="ERR_LOG_FILE_NAME" value="error_log"/>
    <!--파일 저장시 로그 형태-->
    <property name="FILE_LOG_PATTERN" value="%-5level %d{yyyy-MM-dd HH:mm:ss.SSS} ${PID:- } --- [%t] - %msg%n"/>

    <!--모든 로그에 대한 파일 저장 설정-->
    <appender name="FILE" class="ch.qos.logback.core.rolling.RollingFileAppender">
        <file>${LOG_PATH}/${LOG_FILE_NAME}.log</file>
        <encoder class="ch.qos.logback.classic.encoder.PatternLayoutEncoder">
            <pattern>${FILE_LOG_PATTERN}</pattern>
        </encoder>
        <rollingPolicy class="ch.qos.logback.core.rolling.SizeAndTimeBasedRollingPolicy">
            <fileNamePattern>${LOG_PATH}/${LOG_FILE_NAME}.%d{yyyy-MM-dd}_%i.log</fileNamePattern>
            <maxFileSize>10MB</maxFileSize>
            <maxHistory>7</maxHistory>
            <totalSizeCap>1GB</totalSizeCap>
        </rollingPolicy>
    </appender>

    <!--에러 로그에 대한 파일 저장 설정-->
    <appender name="ERROR_FILE" class="ch.qos.logback.core.rolling.RollingFileAppender">
        <!--에러 레벨의 로그만 처리하도록 filter 설정-->
        <filter class="ch.qos.logback.classic.filter.LevelFilter">
            <level>error</level>
            <onMatch>ACCEPT</onMatch>
            <onMismatch>DENY</onMismatch>
        </filter>
        <file>${LOG_PATH}/${ERR_LOG_FILE_NAME}.log</file>
        <encoder class="ch.qos.logback.classic.encoder.PatternLayoutEncoder">
            <pattern>${FILE_LOG_PATTERN}</pattern>
        </encoder>
        <rollingPolicy class="ch.qos.logback.core.rolling.SizeAndTimeBasedRollingPolicy">
            <fileNamePattern>${LOG_PATH}/${ERR_LOG_FILE_NAME}.%d{yyyy-MM-dd}_%i.log</fileNamePattern>
            <maxFileSize>10MB</maxFileSize>
            <maxHistory>7</maxHistory>
            <totalSizeCap>1GB</totalSizeCap>
        </rollingPolicy>
    </appender>


    <!--에러 레벨 이상 제어-->
    <root level="ERROR">
        <appender-ref ref="FILE"/>
        <appender-ref ref="ERROR_FILE"/>
    </root>

</configuration>


```