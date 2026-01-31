### :one: MCQ 

## MCQ-1

You pull an image from Docker Hub and create a container. After stopping thecontainer, you start it again and notice the data inside the container is stillavailable.
## answers:-  
 **B. The container was restarted, not recreated**



## MCQ 2

You run a container in detached mode and map a port, but the application is notaccessible in the browser.
Which is the most likely reason?

 ## answers:-
**B. The application inside the container is listening on a different port**


## MCQ 3

You delete a container, but the image used to create it still exists locally.
Why does this happen?


 ## answers:-
**B. Images and containers are separate entities**


## MCQ 4

You modify a file inside a running container. After creating a new container fromthe same image, the changes are missing.
What is the correct explanation?

 ## answers:-

**c. Image was not rebuilt**


## MCQ 5

You want to monitor CPU and memory usage of running containers.
Which Docker feature should you use?
 ## answers:-

**c.Docker stats**

## MCQ 6

You try to delete a Docker image but get an error stating it is in use.
What does this mean?

 ## answers:-

**B. The image is used by a running or stopped container**

## MCQ 7

Multiple containers are created from the same image. You update one container.
What happens to the other containers?

 ## answers:-

**C. Other containers remain unchanged**

## MCQ 8

You commit a running container into a new image.
What will the new image contain?

 ## answers:-

**C. All filesystem changes made inside the container**

## MCQ 9

You push an image to Docker Hub but cannot see it publicly.
What is the most likely reason?

 ## answers:-

**B. Repository is private**

## MCQ 10

After restarting the Docker service, all containers are stopped but still exist.
Why does this happen?

 ## answers:-

**B. Containers persist unless explicitly removed**

---

### :two: Scenario based

**Scenario 1: Modify an Existing Image and Publish It**

### **Problem Statement**

You are provided with an image available on Docker Hub. Your task is tocustomize this image and publish your own version.

## Tasks to Perform
- Select and pull any official image from Docker Hub.
- Create a container from the image and run it.
- Verify the container is running.
- Access the running container.
- Inside the container:
1. Create a directory.
2. Create a file inside that directory.
- Add custom data to the file.
- Verify the file content.
- Exit the container without removing it.
- Create a new image from this container.
- Tag the image using your Docker Hub username.
- Log in to Docker Hub via terminal.
- Push the image to Docker Hub.
- Remove the local container.
- Pull the pushed image again.
- Create a new container from it.
- Verify that the custom file and data exist.

Answer - 

![](/img/scenario-Que-1-img-1.png)

![](/img/scenario-Que-1-img-2.png)

![](/img/scenario-Que-1-img-3.png)

![](/img/scenario-Que-1-img-3.png)


### Scenario 2: Create an Image From Scratch Using Dockerfile
Problem Statement
You must build a Docker image completely using a Dockerfile.
## Tasks to Perform
1. Create a new project directory.
2. Create a Dockerfile inside the directory
3. In the Dockerfile:
 - Use a base OS image.
 - Install one application or service.
 - Create a directory.
 - Create a file with custom content.
4. Build the image.
5. Verify the image creation.
6. Create and run a container from the image.
7. Access the container and verify:
 -  Application is installed.
 -  File and directory exist.
8. Exit the container.
9. Tag the image properly.
10. Push the image to Docker Hub.
11. Pull the image again and verify functionality.

## **Answer -**

 ### **Create a Dockerfile inside the directory**

![](/img/scenario-Que-2-img-2.png)

```bash
 docker build -t nginx-ubuntu .
```

![](/img/scenario-Que-2-img-3.png)


![](/img/scenario-Que-2-img-4.png)


![](/img/scenario-Que-2-img-5.png)

![](/img/scenario-Que-2-img-6.png)

 
 # Scenario 3: Container Management Using Docker Compose

Problem Statement
 You need to manage containers using Docker Compose.

## Tasks to Perform
1. Create a project directory.
2. Create a docker-compose.yml file.
3. Define at least one service.
4. Use either:
   -  An official image, or
   - Your custom image from Scenario 1 or 2.
5. Configure:
    - Container name
    - Port mapping
6. Start services using Docker Compose.
7. Verify containers are running.
8. Stop the services using Docker Compose.
9. Remove all containers created by Docker Compose.
10. Verify no containers are running

## **Answer -** 

###   **Create a docker-compose.yml file**

![](/img/scenario-Que-3-img-1.png)

### **Run the docker-compose file using below command**

```bash  
docker-compose up -d 
```
### **Stop the docker-compose file using below command**

```bash  
docker-compose dow
```
![](/img/scenario-Que-3-img-2.png)


![](/img/scenario-Que-3-img-3.png)