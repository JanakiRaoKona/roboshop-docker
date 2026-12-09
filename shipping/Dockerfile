FROM maven:3.10.2-eclipse-temurin-25
EXPOSE 8080 
WORKDIR /app 
COPY pom.xml .
COPY src ./src
RUN mvn clean package
RUN mv target/shipping.jar shipping.jar
CMD ["java", "-jar" , "shipping.jar"]