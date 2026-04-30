b2
pipeline {
    agent any

    stages {
        stage('Build') {
            steps {
                echo 'Hello Jenkins'
            }
        }
    }
}

<!DOCTYPE html>
<html>
<head>
    <title>My Website</title>
</head>
<body>
    <h1>Hello from Docker Web App</h1>
</body>
</html>
FROM openjdk:17
WORKDIR /app
COPY . .
RUN javac Hello.java
CMD ["java","Hello"]

FROM nginx:latest
COPY . /usr/share/nginx/html
