# Dockerfile
# Dockerfile pour le service Book (tp27)
# Modifié pour le dossier tp27
FROM openjdk:17-jdk-slim
WORKDIR /app
COPY . /app
RUN ./mvnw package -DskipTests
EXPOSE 8080
CMD ["java", "-jar", "target/book-service-0.0.1-SNAPSHOT.jar"]
