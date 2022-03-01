# Intro and Purpose Evaluation

In this project, we will create a Ruby on Rails application that implements a Photo Sharing site only the comments section with data that is already entered into a database.

**## Creating a Docker Container:**

Docker is a tool that allows you to package an application or service together with all of its dependencies into a standardized unit known as a Docker image.

Everything the application requires to run is included in the Docker image, including the code, runtime, system libraries, and everything else you'd install on a server to make it run if you weren't using Docker.

Create a docker file once Docker is installed and running successfully on your machine.


# Build and Run a Docker image

After creating Dockerfile build a Docker image for R_AWS rail application using the commands

-Creating and running, pushing image

docker build -t raws .

docker run -dp 3000:3000 raws

docker tag raws ash1sh7/raws

docker commit c8276af1d24f ash1sh7/raws

docker push ash1sh7/raws

Docker running in Docker Desktop

After pushing into DockerHub

