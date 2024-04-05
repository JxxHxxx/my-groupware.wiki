
### logback.properties
```
log.base.dir=D:/logs/vacation-api
log.max.file-size=100MB
log.max.history=365

#debug > trace > info > warn > error > off
log.level.web=off
log.level.jdbc=off
log.level.hibernate=off
```

### logback-spring.xml
```
<?xml version="1.0" encoding="UTF-8"?>
<configuration scan="true" scanPeriod="10 seconds">
    <property resource="logback.properties"/>
    <include resource="org/springframework/boot/logging/logback/defaults.xml"/>
    <include resource="org/springframework/boot/logging/logback/console-appender.xml" />
    <root level="INFO">
        <appender-ref ref="CONSOLE" />
        <appender-ref ref="CONSOLE_FILE"/>
    </root>

    <logger name="org.springframework.web" level="${log.level.web}"/>
    <logger name="org.springframework.jdbc" level="${log.level.jdbc}"/>
    <logger name="org.hibernate" level="${log.level.hibernate}"/>

    <!-- 로그 파일 정책 -->
    <appender name="CONSOLE_FILE" class="ch.qos.logback.core.rolling.RollingFileAppender">
        <!-- 현재 로그의 위치 주의) 프로젝트 루트 기준으로 내리는게 아님 -->
        <file>${log.base.dir}/was/jxx-vacation.log</file>
        <rollingPolicy class="ch.qos.logback.core.rolling.SizeAndTimeBasedRollingPolicy">
            <!-- 아래 패턴에 따라 로그 파일이 어느 주기마다 저장될지 결정됨 -->
            <fileNamePattern>${log.base.dir}/was/jxx-vacation-%d{yyyy-MM-dd}.%i.log.gz</fileNamePattern>
            <maxHistory>${log.max.history}</maxHistory>
            <maxFileSize>${log.max.file-size}</maxFileSize>
            <cleanHistoryOnStart>true</cleanHistoryOnStart>
        </rollingPolicy>

        <encoder>
            <Pattern>%d{HH:mm:ss.SSS} [%15.15t] [%-5level] %logger{36}[line: %L] - %msg%n</Pattern>
        </encoder>
    </appender>

    <appender name="API_URI" class="ch.qos.logback.core.rolling.RollingFileAppender">
        <!-- 현재 로그의 위치 주의) 프로젝트 루트 기준으로 내리는게 아님 -->
        <file>${log.base.dir}/access/api.log</file>
        <rollingPolicy class="ch.qos.logback.core.rolling.TimeBasedRollingPolicy">
            <!-- 아래 패턴에 따라 로그 파일이 어느 주기마다 저장될지 결정됨 -->
            <fileNamePattern>${log.base.dir}/access/api-%d{yyyy-MM-dd}.log</fileNamePattern>
            <maxHistory>${log.max.history}</maxHistory>
            <maxFileSize>${log.max.file-size}</maxFileSize>
            <cleanHistoryOnStart>true</cleanHistoryOnStart>
        </rollingPolicy>
        <encoder>
            <Pattern>[%d{HH:mm:ss.SSS}]%msg%n</Pattern>
        </encoder>
    </appender>

    <!-- API 접근 로그 -->
    <logger name="com.jxx.vacation.api.common.interceptor.ApiAccessLogInterceptor" level="info" additivity="false">
        <appender-ref ref="API_URI"/>
    </logger>

</configuration>
```