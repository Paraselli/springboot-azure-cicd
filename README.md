# Spring Boot Azure CI/CD Project

## Steps:
1. Build JAR: mvn clean package
2. Build Docker: docker build -t mr.paraselli/springboot-azure-cicd .
3. Push Docker: docker push mr.paraselli/springboot-azure-cicd
4. Deploy: kubectl apply -f k8s/

Access API:
http://<NodeIP>:30007/api/hello
