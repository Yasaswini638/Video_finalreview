FROM eclipse-temurin:21-jre-alpine
WORKDIR /app

# Copy the built WAR from local target folder into the image
COPY target/cineva-backend-0.0.1-SNAPSHOT.war /app/app.war

EXPOSE 8080

ENTRYPOINT ["java", "-jar", "/app/app.war"]
