FROM eclipse-temurin:21-jdk-jammy

WORKDIR /app

COPY target/FacultyService-0.0.1-SNAPSHOT.war app.war

EXPOSE 2002

ENTRYPOINT ["java","-jar","app.war"]
