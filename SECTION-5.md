 # Special ISSUE 1 : what happens when an instance stops running

To prevent re-setup for our environment and data. We can create our own AMI.

Right click on your running EC2 instance, and click "Image", "Create Image".

![issue1](https://github.com/Ash1sh7/R_AWS/blob/main/wiki_images/issue1.png)

 Notice that, your EC2 instance is going to be shut down during the image creation process.

After a few minutes, your AMI is prepared to place it into use. Click on “Image” => “AMIs”

You can see your just created AMI is there.

![issue2](https://github.com/Ash1sh7/R_AWS/blob/main/wiki_images/issu2.png)

Click on "Launch" to launch a new instance with the AMI. This instance can be added to the existing security group. Now we can access this instance through the ssh terminal after a few minutes setting up the instance. 

![issue3](https://github.com/Ash1sh7/R_AWS/blob/main/wiki_images/issue3.png)

you can check image using docker images command

![issue4](https://github.com/Ash1sh7/R_AWS/blob/main/wiki_images/issue4.png)

Then use docker run -dp 3000:3000 ash1sh7/r_aws command to run 

![issue5](https://github.com/Ash1sh7/R_AWS/blob/main/wiki_images/issue5.png)

![issue6](https://github.com/Ash1sh7/R_AWS/blob/main/wiki_images/issue6.png)

![issue7](https://github.com/Ash1sh7/R_AWS/blob/main/wiki_images/issue7.png)


