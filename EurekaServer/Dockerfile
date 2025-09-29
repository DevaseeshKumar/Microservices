FROM eclipse-temurin:21-jdk-jammy

WORKDIR /app

COPY target/EurekaServer-0.0.1-SNAPSHOT.war app.war

EXPOSE 8761

ENTRYPOINT ["java","-jar","app.war"]
