### Settings for desktop application

C:\Users\%username%\AppData\Local\Programs\sysadminanywhere\resources\config.properties

**Default settings:**
```
# H2
spring.datasource.url=jdbc:h2:~/sysadminanywhere-db
spring.datasource.driverClassName=org.h2.Driver
spring.datasource.username=sa
spring.datasource.password=
spring.jpa.database-platform=org.hibernate.dialect.H2Dialect

LDAP_SERVER=localhost
LDAP_PORT=389
LDAP_USE_SSL=false
LDAP_USERNAME=username
LDAP_PASSWORD=password
LDAP_GROUPS_ALLOWED=

INVENTORY_ENABLED=false
INVENTORY_SCAN_CRON=0 0 0 * * *

MAIL_HOST=localhost
MAIL_PORT=587
MAIL_USERNAME=username
MAIL_PASSWORD=password
MAIL_PROTOCOL=smtps
spring.mail.properties.mail.smtp.auth=true
spring.mail.properties.mail.smtp.starttls.enable=true
spring.mail.properties.mail.smtp.starttls.required=true
spring.mail.properties.mail.smtp.ssl.enable=true
```