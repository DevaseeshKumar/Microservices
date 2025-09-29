FROM eclipse-temurin:21-jdk-jammy

WORKDIR /app

COPY target/StudentService-0.0.1-SNAPSHOT.war app.war

EXPOSE 2003

ENTRYPOINT ["java","-jar","app.war"]
