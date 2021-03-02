**Photosite ** This project store data of users like their photos and comments in SQLite database and use ruby on rails to build a project which is used to retrieve data from database and show in the webpage. It will display the list of users. If we click on any user, it will display all the photos related to the users and comments made to that photo.

Docker: To work with docker, we should install the docker locally. Then we should create a "dockerfile" in our project which contains all the commands to build the project. Then we need to build the dockerfile using the docker build command "docker build -t photosite Photosite". This will create a docker image which will be deployed in AWS instance.

![https://github.com/Aswathysasi712/PhotoSite/blob/master/docker%20tag%20creation.PNG](https://github.com/Aswathysasi712/PhotoSite/blob/master/docker%20tag%20creation.PNG)

Run the docker image and check whether the application is working properly. A screenshot of the docker desktop shows the application is working.

![https://github.com/Aswathysasi712/PhotoSite/blob/master/dockerimage_local.PNG](https://github.com/Aswathysasi712/PhotoSite/blob/master/dockerimage_local.PNG)

Deploy in AWS cloud Create an instance of server in was: Instance Created.

![https://github.com/Aswathysasi712/PhotoSite/blob/master/instance_created.PNG](https://github.com/Aswathysasi712/PhotoSite/blob/master/instance_created.PNG)

Connect to the instance using the ssh protocol.

![https://github.com/Aswathysasi712/PhotoSite/blob/master/connect%20to%20instance.PNG](https://github.com/Aswathysasi712/PhotoSite/blob/master/connect%20to%20instance.PNG)

Download the .pem file while we use it to connect to AWS local. Once the instance is up and running, connect it with local using ssh. Use this command to connect to AWS from the local machine. This shows the docker installation too.

![https://github.com/Aswathysasi712/PhotoSite/blob/master/ssh%20connection.PNG](https://github.com/Aswathysasi712/PhotoSite/blob/master/ssh%20connection.PNG)

Then, Do docker login. Pull the image from the docker hub using the docker pull command.

![https://github.com/Aswathysasi712/PhotoSite/blob/master/docker%20creation%20and%20login.PNG](https://github.com/Aswathysasi712/PhotoSite/blob/master/docker%20creation%20and%20login.PNG)

Run docker image using the docker run command.

![https://github.com/Aswathysasi712/PhotoSite/blob/master/run_docker_image.PNG](https://github.com/Aswathysasi712/PhotoSite/blob/master/run_docker_image.PNG)

PhotoBucket created to store photos.

![https://github.com/Aswathysasi712/PhotoSite/blob/master/photos_bucket_upload.PNG](https://github.com/Aswathysasi712/PhotoSite/blob/master/photos_bucket_upload.PNG)








