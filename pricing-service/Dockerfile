# Dockerfile
# Dockerfile pour le service Pricing (tp27)
# Modifié pour le dossier tp27
FROM openjdk:17-jdk-slim
WORKDIR /app
COPY . /app
RUN ./mvnw package -DskipTests
EXPOSE 8081
CMD ["java", "-jar", "target/pricing-service-0.0.1-SNAPSHOT.jar"]
