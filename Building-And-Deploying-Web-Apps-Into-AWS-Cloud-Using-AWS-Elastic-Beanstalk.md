<properties pageTitle="Building And Deploying Web Apps Into AWS Cloud Using AWS Elastic Beanstalk" metaKeywords="" description="Learn how to deploy an application in AWS Elastic Beanstalk" metaCanonical="" services="AWS-management" documentationCenter="Elastic Beanstalk" title="Building And Deploying Web Apps Into AWS Cloud Using AWS Elastic Beanstalk" authors="AccelFrontline" solutions="" manager="AccelFrontline" editor="" />

<tags ms.service="Elastic Beanstalk-management" ms.workload="mobile" ms.tgt_pltfrm="na" ms.devlang="na" ms.topic="article" ms.date="11/26/2014" ms.author="AccelFrontline" />

This guide shows you how to deploy and manage web apps in Amazon Web Services (AWS) cloud platform using AWS Elastic Beanstalk.
 You will learn how to:
* Create web app in AWS with AWS Elastic Beanstalk
* Deploy web apps into AWS using AWS Elastic Beanstalk
* Monitor web apps in AWS
* Auto scaling web apps in AWS

###Table of Contents
* [Introduction][]
* [What is Elastic Beanstalk][]
* [Why Elastic Beanstalk][]
* [Deploy web Apps in Elastic Beanstalk][]
* [How to Monitoring][]
* [Auto scaling][]
* [Conclusion][]

##<a name="introduction"></a>Introduction
Platform as a Service (PaaS) model in the Cloud platforms, provide the capability to quickly build apps in the Cloud, in which you can easily manage, monitor and auto scale your apps. AWS Elastic Beanstalk is the PaaS offering from AWS which allows you to deploy your web apps into the AWS Cloud, whereby you don't have to worry about setting up the virtual machines from your end. The real power of the Cloud is the operation agility provided by the Cloud platform, where customer can just focus on building apps instead of spending time for setting up IT infrastructure. The PaaS model provides the real operational agility to Cloud apps.     

##<a name="what-is-elastic-beanstalk"> </a>What is Elastic Beanstalk
AWS Elastic Beanstalk is an easy to use amazon service for deploying and scaling web applications in AWS Cloud. Elastic Beanstalk provides support for Java, .NET, PHP, Node.js, Python, Ruby and Docker and very familiar web server like  Apache, Nginx, Passenger, and IIS.<br><br>
You can simply upload your code which was developed in your favorite language like PHP, JAVA or any other language  and Elastic beanstalk automatically handles the deployment, [load balancing][] and [auto-scaling][] to application [health monitoring][]. At the same time you should have full control over your application.<br>
Elastic beanstalk is not separate technology from Amazon but it bring together the traditional component from [EC2][],[S3][],[RDS][] and [Cloudwatch][] in scalable infrastructure.<br><br>
If you are using IDE like Visual studio or Eclipse then it is great news for you. These two IDE provides integrate tool for deploy and manage your application within in these IDE. But if you are using other tools then don’t worry! Amazon provides good SDK kit for you.<br><br>

##<a name="Why-we-are-using-Elastic-Beanstalk"> </a>Why Elastic Beanstalk
In web world, there are number of option for deploying web applications. But deploying scalable application can bring some complexities. You need to solve these complexities yourself. But Elastic Beanstalk replaces these headaches with some clicks. Elastic Beanstalk provides complete scalable solutions without manual configurations.<br><br>
A scalable web application bring additional resources automatically rather than manual configuration. These scalable infrastructures include application servers, Database servers, load balancer, log aggregation, firewall, monitoring, and alerting.<br>

####Elastic Beanstalk provides number of benefits both in technical and business areas.<br>
#####(1)<a name="Elastic-Beanstalk-simple-to-use"> </a>Elastic Beanstalk simple to use
Elastic beanstalk is pretty straight forward. Amazon provides Management console, Command line interface (CLI) or IDE such as Visual studio and Eclipse to upload your application. Elastic beanstalk is the fastest and simplest way to deploy your application.
#####(2)Auto scaling facility
According to your needs, Elastic Beanstalks scale your application up and down instead of manual configuration.
#####(3)Fastest productivity
You can concentrate only to your writing code not for configuration because Elastic Beanstalk will manage all these things .So time spending for configuration will reduce.
#####(4)Full control over resources
You can easily implement Amazon provides resources and your own resources without any barrier.

##<a name="How-we-can-use-Elastic-Beanstalk"></a>Deploy web Apps in Elastic Beanstalk
Amazon provides different method to deploy your application. These are 
#####(1) [Use Amazon management console][]
#####(2) [Command Line interface][]
#####(3) [Integrated tool with Visual studio or Eclipse][]


Let’s move detail view in each deploying method.
####<a name="Use-Amazon-management-console"></a>Use Amazon management console
Before doing anything in amazon you need amazon account. If you already have amazon account skip this link.[ Sign up here](https://www.amazon.com/ap/register?openid.pape.max_auth_age=0&openid.ns=http%3A%2F%2Fspecs.openid.net%2Fauth%2F2.0&openid.ns.pape=http%3A%2F%2Fspecs.openid.net%2Fextensions%2Fpape%2F1.0&prevRID=07ZVRA23C57NEPK8VEK9&pageId=usflex&openid.identity=http%3A%2F%2Fspecs.openid.net%2Fauth%2F2.0%2Fidentifier_select&openid.claimed_id=http%3A%2F%2Fspecs.openid.net%2Fauth%2F2.0%2Fidentifier_select&openid.mode=checkid_setup&openid.assoc_handle=usflex&openid.return_to=https%3A%2F%2Fwww.amazon.com%2Fgp%2Fyourstore%2Fhome%3Fie%3DUTF8%26ref_%3Dnav_ya_signin)<br><br>
Now we have amazon account .Let’s move to management console page.<br><br>
**Step 1:** This is the entry point of your Elastic Beanstalk. Here the list showing different services provided by amazon. Click the Elastic beanstalk from the below list.

![Management console](https://github.com/AccelNA/aws-coe/blob/master/contents/images/eb1.png)
<br>
Then it will redirect to next page as showing on step2.<br><br>
**Step 2:** In this section you need to deploy a sample application. First ensure where you are standing either in United States, Singapore, Tokyo or Ireland. Region can easily find out from top right corner of management console page. Select any region as shown below.<br>
![Region ](https://github.com/AccelNA/aws-coe/blob/master/contents/images/eb2.png)
<br>
If any AWS Elastic Beanstalk applications already exist in the region in which you want to create and deploy an application, then jump to [here][]. Else you can follow these steps.<br><br>
If your application code is in PHP, then choose PHP platform or whatever you wish according to you application code. The screenshot is as follows.<br>![Environment configuring](https://github.com/AccelNA/aws-coe/blob/master/contents/images/eb3.png)
If we are selecting our platform as PHP then the default running environment will be displayed under the dropdown box .Then we can easily change this environment by clicking the default link. When we click on the default link two more dropdown box will be displayed with version and loading balancing or single instance technology. Image is as shown below.<br>
![Environment setup](https://github.com/AccelNA/aws-coe/blob/master/contents/images/eb4.png)<br><br>
Now ready to click on **Launch Now** button. But before click on this button you need some idea about two parameter **Select version** and **Environment Type**<br>.<br>
The **Select version** drop down box contains the version of your programming language and which platform you need.<br>
Depending on your application you can choose single instance or Load balancing-auto scaling instance. If your application is small and there is no traffic then single instance is enough .Otherwise depending on your application you can choose Load balancing. Single instance is low cost rather than load balancing.<br><br>
Then click on **Launch Now** button.<br><br>
After several minute environment will ready for use. Here some important action will going on after click on **Launch Now** button. The actions are:<br>
* Creating AWS Beanstalk application named **My First Elastic Beanstalk Application**.<br>
* Creating new **Sample Application** in this environment.<br>
* Launching new environment named **Default-environment**.<br>
* The above **sample application** automatically deploy into **Default-environment**.<br>

Then we will get a window as shown below <br>![Launching first application](https://github.com/AccelNA/aws-coe/blob/master/contents/images/eb5.png)<br><br>

In Left side screen, show some menu list.<br><br>
The **configuration** provides all setting like **Scaling, Instances, Notifications, Software Configuration, Updates and Deployments and Network tier** etc. We can change all these configuration according to your needs. <br>
The **Log** provides all information about instance as log file. We can down last 100 line log information.<br>
The **Monitoring** provides the details about CPU utilization network usage etc. We create Alarm according to that usage.<br>
The **Alarms** is cloud watch alarm. If we set any alarm in **monitoring** page then it will display on this page.<br>
The **Events** page shows all information and about this environment. We can easily filter these information. <br>
The **Tags** page shows all meta data like Key-Value pair assigned to environment.<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Eg : **Key** is **Name** .Then **Value** is **Default-Environment**.<br>
<br>
The above Image have marked with label **ONE(1)**.Just click on that link new sample page will show on new tab. The new sample page as follows:<br>![Success page](https://github.com/AccelNA/aws-coe/blob/master/contents/images/eb6.png)<br><br>
**Step 3:** If you need to deploy your own application.<br>
For this purpose, you need click on Upload and Deploy button as shown below:<br>
![Deploy Application](https://github.com/AccelNA/aws-coe/blob/master/contents/images/eb7.png)<br><br>
It generate a popup window:<br>
![Versioning](https://github.com/AccelNA/aws-coe/blob/master/contents/images/eb8.png)<br><br>
First click on **Application Version** link and check your label name is unique or not. Then upload your entire **ZIP** file which contains your application as normal file upload then click **Deploy button**.<br>That’s it.<br>It may take several minutes. Then URL is ready for use. Just click on that URL.
####<a name="Beanstalk-application-already-exists"></a>If any AWS Elastic Beanstalk applications already exist in the region in which you want to create and deploy an application
**Step 1:** Click **Create New Environment**. Then a generated screen as follows:<br>
![Environment type](https://github.com/AccelNA/aws-coe/blob/master/contents/images/eb9.png)<br>
In the above image,
* The first drop down box showing Environment tier. The first value is web server, which is used for handling web request. The second value worker tier, which is used for background job.<br>
* The second drop down is used for select your platform.<br>
* The third drop down specify single or load balancing instance.<br><br>
After you select these entire values click **next** button<br>
**Step 2:Choose Application version**
![Application versioning](https://github.com/AccelNA/aws-coe/blob/master/contents/images/eb10.png)<br>
In this page specify your application file and S3 URL.You have option to choose existing application or new application file upload. Then click **Next** button.<br>
**Step 3: In this page specify environment name, URL and any descriptions.<br>
Here you have an option for availability of URL. Then click Next button**.<br>
![Environment Info](https://github.com/AccelNA/aws-coe/blob/master/contents/images/eb11.png)<br><br>
**Step 4: Additional resources**
If you need additional resources like **relational database** or **Virtual private cloud** etc. then choose that parameter also.<br>
**Step 5: Configuration details**
![Configuring](https://github.com/AccelNA/aws-coe/blob/master/contents/images/eb12.png)<br>
Specify instance type, notification email address etc. Then click Next button.<br>
**Step 6: Here you can add up to 7 unique key values**.<br>
**Step 7: It is a review page before launching the application and you application is now one click away**.<br>
**Step 8: Click Launch**<br>
Your application is now ready to use.<br><br>


####<a name="Command-Line-interface"></a>Command Line interface(CLI)
Amazon provides another method to deploy your application. You can choose this method if you are uncomforted with management console .But this method should have its own advantage. If you need to change single file from your application instead of entire zip folder then CLI method is more suitable than management console.<br>
<br>
**Let's begin journey through CLI**<br>
Before starting CLI method we should need some configuration. Here explained configuration for Windows operating system.<br>
**Step 1:** First download and install GIT.<br>
**Step 2:** After successful installation of GIT, we need some more configuration based on AWS-CLI tool.<br>
**Step 3:** Download and unzip Command Line Tool. Here the link for download.<br>
[http://aws.amazon.com/code/6752709412171743]<br>
**Step 4:** You should setup environment variable in windows. First locate your CLI Tool folder after downloaded. Then setup you environment variable.
![Configuring](https://github.com/AccelNA/aws-coe/blob/master/contents/images/eb13.png)<br>
**Step 5:** Take your command prompt .Then redirect to your application page by using DOS command  <br>
    **cd c:\your application folder path** <br>
**Step 6:** Initialize GIT by **git init** command.<br>
**Step 7:** Add files and folder to Git by **git add filename**. If you need to add entire folder then use **git add .** [Note: ‘.’ Is important]. <br>
**Step 8:** Commit the current files or folders .use the command **git commit -m "comments"**. The comment specify any comment related to commit.<br>
**Step 9:** For initializing Elastic Beanstalk you can type command **eb start**.<br>
**Step 10:** Then proceed with following information like<br>
* AWS access key ID.
* AWS secret access key.
* Service Region.
* Elastic Beanstalk Application name.
* Elastic Beanstalk environment name.
* Environment Tier (worker or Webserver).
* Available solution stack.
* Available environment type.
* If you need relational database instance.<br>

Then it will check with some permission. You can proceed these step without attaching instance profile. An application is created and it should be displayed on your dashboard.

![Configuring](https://github.com/AccelNA/aws-coe/blob/master/contents/images/eb14.png)<br>

**Step 11:** Now we can start Elastic Beanstalk by **eb start** command.<br>
**Step 12:** Then Deploy latest GIT commit on your environment.<br>
**Step 13:**  Push all files **git aws.push** command.<br>
That’s it! Your application is ready for use. The second method for deploy an application is over.<br>


####<a name="Integrated-tool-with-Visual-studio-or-Eclipse"></a>Integrated tool with Visual studio and Eclipse
Visual studio provides integrated tool for deploy an application through Elastic Beanstalk. Amazon provides excellent guideline through their document. [For more details visit here][].<br><br>
The Eclipse also provide integrated tool for deploy your application. [For more detail study visit here][].  

##<a name="How-to-Monitoring"></a>How to Monitoring
In your web application, It is very important to know your application is currently running stage and responding to every request. Manual monitoring all these things is very complex task and it should be need more infrastructures. For replacing these entire barrier AWS introduce more useful technology along with Elastic Beanstalk called Health Monitoring.<br>
After the health check of particular web application respond as one of four colors. The four colors are:
* Green<br>
Your application respond to application health check URL within last minute.<br>
* Yellow<br>
Your application not respond to application health check URL within last five minutes<br>
* Gray<br>
Your application's health status is unknown because status is reported when the application is not in the ready state.<br>
* Red<br>
Your application hasn't responded to the application health check URL for more than five minutes.<br>
**Health check URL**<br>
To check the health of your application, Elastic load balancing send request every one or two minutes to health check URL. If you specify you application path like **/app/mydemo.php** then health check URL is **http:80//app/mydemo.php**.Elastic load balancing use TCP:80 for non-legacy and HTTP:80 for legacy(legacy applications and data are those that have been inherited from languages, platforms, and techniques earlier than current technology)configurations.

##<a name="Auto-scaling"></a>Auto scaling
Auto scaling is a mechanism in which increase or decrease the number of EC2 instance within your application's architecture. scaling offers maximum benefit of AWS cloud. Here some significant features, these are:<br>
* [More fault tolerance][]<br>
* [More highly available][]<br>
* Auto scaling offers your network scale dynamically.<br>

####How Auto Scaling Works
![Configuring](https://github.com/AccelNA/aws-coe/blob/master/contents/images/auto%20scaling.jpg)<br>
1. We have auto scaling group with capacity two instances.<br>
2. When a scale out event occurred. That means some additional task occurred.<br>
3. Auto scaling launches and configure new instance.<br>
4. The new instance is added to instance group.<br>
5. When scale out event occurred. That means additional task removed.<br>
6. Instance will remove from instance group.<br>
7. The removed instance will terminate.<br>

####Auto Scaling Instance States
The Auto Scaling instance should have four state:<br>
1. Pending State - Installing software to pending instances.<br>
2. InService - Updating and modifying instances in auto scaling group.<br>
3. Terminating - Analyzing an instance before terminating. <br>
4. Terminated - Instance terminated. <br>
 

##<a name="conclusion"></a>Conclusion
In this article, we showed you how easy it is to deploy a application on Elastic Beanstalk. In the process, we introduced basic concept and detail study to deploy application in elastic Beanstalk.

[Conclusion]: #conclusion
[Introduction]: #introduction
[What is Elastic Beanstalk]: #what-is-elastic-beanstalk
[Why Elastic Beanstalk]: #Why-we-are-using-Elastic-Beanstalk
[Deploy web Apps in Elastic Beanstalk]: #How-we-can-use-Elastic-Beanstalk
[load balancing]:http://en.wikipedia.org/wiki/Load_balancing_%28computing%29
[auto-scaling]:http://aws.amazon.com/autoscaling/  
[health monitoring]:http://docs.aws.amazon.com/elasticbeanstalk/latest/dg/using-features.healthstatus.html
[EC2]:http://aws.amazon.com/ec2/
[S3]:http://aws.amazon.com/s3/
[RDS]:http://aws.amazon.com/rds/
[Cloudwatch]:http://aws.amazon.com/cloudwatch/
[Elastic Beanstalk simple to use]:#Elastic-Beanstalk-simple-to-use
[Use Amazon management console]:#Use-Amazon-management-console
[Command Line interface]:#Command-Line-interface
[Integrated tool with Visual studio or Eclipse]:#Integrated-tool-with-Visual-studio-or-Eclipse
[here]:#Beanstalk-application-already-exists
[How to Monitoring]:#How-to-Monitoring
[Auto scaling]:#Auto-scaling
[click here]:#monitor-health
[More fault tolerance]:http://media.amazonwebservices.com/architecturecenter/AWS_ac_ra_ftha_04.pdf
[More highly available]:http://media.amazonwebservices.com/architecturecenter/AWS_ac_ra_ftha_04.pdf
[For more details visit here]:http://docs.aws.amazon.com/elasticbeanstalk/latest/dg/create_deploy_NET.sdlc.html
[For more detail study visit here]:http://docs.aws.amazon.com/AWSToolkitEclipse/latest/GettingStartedGuide/deploy_using_elastic_beanstalk.html