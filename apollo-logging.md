Consider the following configuration for STOMP logging:

```
log4j.logger.org.apache.activemq.apollo.stomp=TRACE, stomp
#
log4j.appender.stomp=org.apache.log4j.RollingFileAppender
log4j.appender.stomp.file=${apollo.base}/log/stomp.log
log4j.appender.stomp.maxFileSize=12MB
log4j.appender.stomp.maxBackupIndex=20
log4j.appender.stomp.append=true
log4j.appender.stomp.layout=org.apache.log4j.PatternLayout
log4j.appender.stomp.layout.ConversionPattern=%d %m%n
```