
# Task 1: Run and Explore Docker — Run an NGINX container, verify with browser, and remove IT






## 1. Run Nginx Container
![Run nginx](./Screenshots/RUN%20NGINX.jpg)
The script above creates an nginx container




## 2. Access Nginx locally
![Access from browser](./Screenshots/Web%20Access.jpg)

The screenshot Above Shows How We Can Access The Container From The web Locally


## 3. Stop And Remove Container
![Remove Container](./Screenshots/Remove%20Container.jpg)

The ScreenShot Show How to Stop and Remove The Container.


# *******************************************************************************
# Task 2: Build a Custom Image — Create a Flask app, Dockerfile, build and run it on port 5000.

## 4.  Create Flask App
![create Flask app](./Screenshots/Flaskapp.jpg)

The Screenshot above creates the flask app

## 5. Create Docker File 
![Docker file](./Screenshots/Dockerfiles.jpg)

The Screenshot Above Creates Docker File.

## 6. Build Docker Image From File
![Docker build](./Screenshots/Docker%20build%20Image.jpg)
![image after](./Screenshots/Image%20after%20build.jpg)

The screenshots above builds the docker Image and also the Image after build

## 7. Create A Docker Container
![Create Container](./Screenshots/CreateContainer.jpg)
The Screenshot Above Creates A container From The Image we Have Built

## 8. Access The Container From The Browser
![Access From Browser](./Screenshots/Access%20from%20browser%20flask%20app.jpg)

The Screenshot Shows We can Access the app from the Browser on local machine.


# ****************************************************************************

# Task 3: Networking Between Containers — Create a custom network and connect MySQL and Flask containers. 
 
 ## 9. Create a network
 ![mynetwork](./Screenshots/Mynetwork.jpg)

 The Screenshot creates my network that woulkd allow communication between Containers.

 ## 10. Create flaskapp and mysql on the same network
 ![same network](./Screenshots/samenetwork.jpg)

 The above Screenshot shows that the Flask-app container and the Sql DB are on the same network.

 # *Note wont work because of dependencies for flask app


# ************************************************************************

# Task 4:  Persist Data Using Volumes — Create and attach Docker volumes to persist MySQLdata.

# Create a persistent Docker Volume
![create persistent](./Screenshots/Volume%20docker.jpg)

The Screenshot Above Creates a Persistent Docker Volume that keeps Data in case of accidental Deletion of Container.

# *****************************************************************************

# Task 5: Multi-Container Setup with Docker Compose — Create a docker-compose.yml for Flask + MySQL setup

# 11. Create a Docker Compose MultiContainer Yaml File

![Docker Compose](./Screenshots/Dockercompseyaml%20file.jpg)

The Screenshot above shows How to create Docker Compose Yaml File.

# 12. Run The Docker Compose File
![Docker Compose Up](./Screenshots/Docker%20up.jpg)