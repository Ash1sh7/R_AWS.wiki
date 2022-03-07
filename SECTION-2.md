# **Demonstration of Application working**

## Click on the link to view my application **[My R_AWS Application](http://13.52.97.251:3000/user/index)**

Login into your AWS console and search for EC2 in the search bar.

We create a instance by clicking on Launch instance. Then select Ubuntu Server 20.04 LTS (HVM), SSD Volume Type, review and launch instance, and create a key and then convert the pem file into ppk using PuTTYgen. After creating the instance select the instance and click connect. Go to SSH client and copy the host name.

![](https://github.com/Ash1sh7/R_AWS/blob/main/wiki_images/connectinstance.png)

Open PuTTY and paste the host name. Then select SSH dropdown and then go to Authentication and browse the ppk file(key) and click on open.

![](https://github.com/Ash1sh7/R_AWS/blob/main/wiki_images/putty.png)

A session is created.

![](https://github.com/Ash1sh7/R_AWS/blob/main/wiki_images/EC2instanceterminal.png)

By giving sudo snap install docker, sudo docker login commands in terminal we can connect the PuTTY with docker.

Then use docker pull command to pull the image from the docker Hub.

![](https://github.com/Ash1sh7/R_AWS/blob/main/wiki_images/dockerpull.png)

sudo docker images command can be used to view the images.

sudo docker run -dp 3000:3000 ash1sh7/raws command is used to run the docker. 

![](https://github.com/Ash1sh7/R_AWS/blob/main/wiki_images/dockerruninec2.png)

Click on the Instance Id to view the public DNS.

![](https://github.com/Ash1sh7/R_AWS/blob/main/wiki_images/insideInstance.png)

Click on open address in the public IPv4 address to view the application.

![](https://github.com/Ash1sh7/R_AWS/blob/main/wiki_images/rails1.png)

![](https://github.com/Ash1sh7/R_AWS/blob/main/wiki_images/rails2.png)

click on the user name to view photos of the user. 

![](https://github.com/Ash1sh7/R_AWS/blob/main/wiki_images/rails3.png)

click on the commented user to view their photos.

![](https://github.com/Ash1sh7/R_AWS/blob/main/wiki_images/rails4.png)


