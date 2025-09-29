# Use OpenJDK 21
FROM eclipse-temurin:21-jdk-jammy

WORKDIR /app

COPY target/AdminService-0.0.1-SNAPSHOT.war app.war

EXPOSE 2001

ENTRYPOINT ["java","-jar","app.war"]
