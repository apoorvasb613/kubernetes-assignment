# kubernetes-assignment

# Java Servlet Application – WAR Build to Kubernetes Deployment

steps to be covered:

1. Building the WAR file using Maven  
2. Creating a Docker image  
3. Deploying to Kubernetes  
4. Accessing the application  

---

## 1️⃣ Build the WAR File

From the project root directory, run:

```bash
mvn clean package
```
# create a dockerfile
```bash
FROM tomcat:9-jdk17

RUN rm -rf /usr/local/tomcat/webapps/*

COPY target/docker-java-sample-webapp.war /usr/local/tomcat/webapps/ROOT.war

EXPOSE 8080
```
# create docker image
```bash
docker build -t tomcat-k8s-app
```
# deploy to kubernets

```bash
apiVersion: apps/v1
kind: Deployment
metadata:
  name: tomcat-deployment
spec:
  replicas: 2
  selector:
    matchLabels:
      app: tomcat-app
  template:
    metadata:
      labels:
        app: tomcat-app
    spec:
      containers:
      - name: tomcat-container
        image: tomcat-k8s-app
        imagePullPolicy: Never
        ports:
        - containerPort: 8080
```
# create the yaml file
```bash
apiVersion: v1
kind: Service
metadata:
  name: tomcat-service
spec:
  type: NodePort
  selector:
    app: tomcat-app
  ports:
    - port: 80
      targetPort: 8080
      nodePort: 30008
```

# apply the configuration

```bash
kubectl apply -f deployment.yaml
kubectl apply -f service.yaml
```
# get the ip to access in the browser

```bash
minikube service tomcat-service
http://<minikube-ip>:30008
```
