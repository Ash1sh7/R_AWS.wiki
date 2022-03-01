# Intro and Purpose Evaluation

In this project, we will create a Ruby on Rails application that implements a Photo Sharing site only the comments section with data that is already entered into a database.

[YouTube URL ](https://youtu.be/0_00wttJA04)

** Creating a Docker Container:**

Docker is a tool that allows you to package an application or service together with all of its dependencies into a standardized unit known as a Docker image.

Everything the application requires to run is included in the Docker image, including the code, runtime, system libraries, and everything else you'd install on a server to make it run if you weren't using Docker.

Create a docker file once Docker is installed and running successfully on your machine.

![dockerfile](https://github.com/Ash1sh7/R_AWS/blob/main/wiki_images/dockerfileinruby.png)


# Build and Run a Docker image

After creating Dockerfile build a Docker image for R_AWS rail application using the commands

-Creating and running, pushing image

docker build -t raws .

![](https://github.com/Ash1sh7/R_AWS/blob/main/wiki_images/dockerbuild.png)

docker run -dp 3000:3000 raws

![docker run](https://github.com/Ash1sh7/R_AWS/blob/main/wiki_images/dockerrun.png)

docker tag raws ash1sh7/raws

docker commit c8276af1d24f ash1sh7/raws

docker push ash1sh7/raws

![push](https://github.com/Ash1sh7/R_AWS/blob/main/wiki_images/dockerpush.png)

Docker running in Docker Desktop

![](https://github.com/Ash1sh7/R_AWS/blob/main/wiki_images/dockerdesktop.png)

After pushing into DockerHub

![](https://github.com/Ash1sh7/R_AWS/blob/main/wiki_images/dockerhubprofile.png)
