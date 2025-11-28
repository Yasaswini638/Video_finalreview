# -------- Build stage --------
FROM maven:3.9-eclipse-temurin-21 AS build
WORKDIR /app

COPY pom.xml .
RUN --mount=type=cache,target=/root/.m2 mvn -B -DskipTests dependency:go-offline

COPY src ./src
RUN --mount=type=cache,target=/root/.m2 mvn -B -DskipTests clean package

# -------- Runtime stage --------
FROM eclipse-temurin:21-jre-alpine
WORKDIR /app

# Copy the Spring Boot WAR
COPY --from=build /app/target/cineva-backend-0.0.1-SNAPSHOT.war /app/app.war

# Spring Boot default port; we’ll keep YAML at 8080 later
EXPOSE 8080

ENTRYPOINT ["java", "-jar", "/app/app.war"]
