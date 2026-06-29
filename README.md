# java-war 🔴

Spring Boot **WAR packaging** (`<packaging>war</packaging>`, `SpringBootServletInitializer`, embedded Tomcat `provided`).

## Expected on deploy
Build `target/java-war.war` üretir. WAR normalde servlet container ister; bu WAR çalıştırılabilir (`java -jar app.war` Tomcat'i gömülü açar) ama komuta'nın auto-gen Dockerfile'ı `COPY target/*.jar` ile **jar** arıyor → war'ı bulamayabilir / başlatamayabilir. Doğrula: war runtime'ı tanınıyor mu, yoksa "jar yok" ile mi düşüyor?

## Run
```bash
mvn package
java -jar target/java-war.war   # executable war, Tomcat on :8080
```

Pinned: Spring Boot 3.4.1, Java release 21.
