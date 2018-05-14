# Welcome to the iHub Swipe wiki!

Here you can find how to build the software for distribution with Gradle, and how to authenticate other machines that will use the software. 


# Building and running the software
This guide is written with IntelliJ IDEA in mind. It's a pretty great IDE for Java so just use it, or figure out the Gradle stuff on your own. 

For this project, we used Gradle for managing dependencies and building distributions, after leaving Maven due to issues with compiling our external libraries. After downloading the project, you should be able to import it into IntelliJ. From there, whenever you want to run the software on your machine, select the Gradle build `swipe [run]` and when you want to build a jar with all the libraries included, ready to run on other computers select `swipe [shadowjar]` and it will make a jar that you can find in the `libs` folder of the project. 

# AWS Authentication
You just need to set the environment variables for the computer you want to run the software on to include AWS_ACCESS_KEY and AWS_SECRET_KEY. To get the credentials for those values, get into AWS and go to the IAS section, or just do some googling for 'AWS credentials setting' or something similar and you should find some semi-helpful documentation from Amazon.