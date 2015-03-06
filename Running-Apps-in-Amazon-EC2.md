Elastic Cloud computing(_**EC2**_) is a service provided by Amazon, which is offered users can rent access to virtual computer. Each virtual computer is commonly known as _**instance**_. In 25 August 2006, Amazon introduce EC2 service for public users.  
    
##Table of Contents
 * [EC2 Benefits][]
 * [Amazon Machine Images][]
 * [Advantages of EC2 over Elastic Beanstalk][]
 * [Amazon EC2 Instance Types][]
 * [Amazon EC2 Instance Families][]
 * [Creating an Instance][]
 * [Accessing an Instance][]
 * [Running an App][]
 * [Elastic Block Storage][]

###<a name="EC2-Benefits"></a>EC2 Benefits<br>
####Elastic
Amazon EC2 enables you to increase or decrease capacity within a minutes. You can launch one to many instances at a time.

####Complete controlled
Amazon EC2 assure full control over the instance which is created by you. You can easy to change all configuration of instances.

####Reliable
You can deploy varies application in Amazon EC2. The fundamental cloud feature like auto scaling and load balancing also providing with Amazon EC2. Amazon EC2 available in different zone across the world.

####Security
Amazon EC2 achieves different security level certification. It provides authentication and secure network data transactions.

####Inexpensive
If you are running small application, then you can run your application at zero cost. 

###<a name="Amazon-Machine-Images"></a>Amazon Machine Images<br>
The Amazon Machine Images(AMI) is an encrypted machine image that contains all necessary information to boot of operating system and software. <br>
An _**Instance**_ is a system that running on amazon EC2 environment based on Amazon Machine Images(AMI) configuration.   

###<a name="Advantages-of-EC2-over-Elastic-Beanstalk">Advantages of EC2 over Elastic Beanstalk</a>

* If you need full control over resources.
* If you need your application unlimited scaling.
* If you need your application unlimited customization.
* If you need to run your application on environment which is not available on Elastic Beanstalk.
* If you need to install third party components(plugins) in your application.
* If you need your application need different web servers.  

###<a name="Amazon-EC2-Instance-Types"></a>Amazon EC2 Instance Types<br>
Amazon instances types means it is the various combination of memory, CPU and network capacity.Some Amazon EC2 Instance types are shown below. 

<table border="1">

<tr><td>Instance Type</td>	<td>vCPU</td>	<td>Memory (GiB)</td>	 <td>Storage (GB)</td>	<td>Networking Performance</td><td>Physical Processor	Clock Speed (GHz)</td></tr>

<tr><td>t2.micro</td>	<td>1</td>	<td>1</td>	 <td>EBS Only</td>	<td>Low to Moderate</td><td>Intel Xeon family</td></tr>

<tr><td>t2.small</td>	<td>1</td>	<td>2</td>	 <td>EBS Only</td>	<td>Low to Moderate</td><td>Intel Xeon family</td></tr>

<tr><td>hs1.8xlarge</td>	<td>16</td>	<td>117</td>	 <td>24 x 2,000</td>	<td>10 Gigabit</td><td>Intel Xeon family</td></tr>
</table>

###<a name="Amazon-EC2-Instance-Families"></a>Amazon EC2 Instance Families<br>
Amazon Instance families is collection of Amazon instance types which satisfied common goals.There 6 types of EC2 families are available.
####General Purpose
The General Purpose instances are mainly used in development environment, code repositories and low traffic web applications.when you are using small and mid-size database the general purpose instance are suitable than other instance category. **T2** and **M3** are comes under these general purpose category instances.
####Compute optimized
The compute optimized instances are mainly used for high performance front end fleets, batch processing, distributed applications and video encoding. **C4** and **C3** type instances are comes under these category.
####Memory Optimized
When you are trying to develop large database application or larger deployment of SAP, Microsoft share point then these type of instances are more suitable for you. **R3** type instances are memory optimized instances.   
####Storage Optimized
NoSql databases like MongoDB or Cassandra, scale out transnational databases and cluster file systems are mainly used these category instances. **I2** instances are comes under Storage optimized instances.
####Micro Instance
When we need to deploy small test application then micro instances are enough to meet your requirement.
####GPU
When you are trying to build Game streaming, Video encoding  and other server side graphics work then GPU instances are suitable for your application. **G2** typea are main GPU instances.

###<a name="Creating-an-Instance">Creating an Instance</a>
**Step 1:** Login your Amazon account. Click EC2 service link on AWS management console. 
![Management console](https://github.com/AccelNA/aws-coe/blob/master/contents/images/EC2%20link.png)

**Step 2:** Click _**Launch Instance**_ Button.

**Step 3:** Choose any Amazon Machine Images(AMI). Here I am choosing _**Ubuntu**_ for demo purpose.
![Management console](https://github.com/AccelNA/aws-coe/blob/master/contents/images/AMI.png)

**Step 4:** Follow _**Configure instance**_ and Add _**Storage pages**_. Fifth page is _**Tag instance**_.Specify Key-value in tag instance page.
![Management console](https://github.com/AccelNA/aws-coe/blob/master/contents/images/TagInstance.png)

**Step 5:** Configure security group page contains that controls the traffic of your instance. If you need to internet traffic the you should add _**HTTP**_ and _**HTTPS**_ ports.The images as shown below.
![Management console](https://github.com/AccelNA/aws-coe/blob/master/contents/images/configPort.png)

**Step 6:** The final step is Review and Launch the Instance.For this purpose you just click _**Launch**_ Button. When you click on Launch button a popup window will appear on the screen. In this popup window you need to specify key pair.Here i choose _**create a new key pair**_. 

This key pai is very important for future operation. Give a good key pair name.Then click _**Download Key pair**_.

After download operation you can click _**Launch**_ Button. The image are shown below.

![Management console](https://github.com/AccelNA/aws-coe/blob/master/contents/images/finalEc2.png)   

The final window of EC2 instance as follows
![Management console](https://github.com/AccelNA/aws-coe/blob/master/contents/images/FinaloutEC2.png) 


###<a name="Accessing-an-Instance">Accessing an Instance<a/>
You can access all the instance and customize our needs. For this purpose, first download any SSH tools. Here I used [MobaXterm](http://mobaxterm.mobatek.net/). Download and install this tool in your windows desktop. After successful installation you can launch mobaxterm software just double click on desktop icon.

Next operation is make remote connection to newly installed instance.    

Launch mobaxterm software.

Click _**Session**_ Icon then click on _**SSH**_ Icon.
 
Specify **Remote Host**. The Remote Host is the **Public IP** of newly launched instance.

Enter User name for your instance. Here we launched ubuntu instance so we can use username _**ubuntu**_. Different operating system using different name.

Upload your private key that was downloaded when new instance created. The private key is _**.pem**_ file.

Final step is click _**OK**_ .Now you can access the remote instance from your desktop.

![Management console](https://github.com/AccelNA/aws-coe/blob/master/contents/images/SSHconnectionNN.png)  

###<a name="Running-an-App">Running an App</a>
Here small demo application is building in PHP on Apache. Database is Mysql. So you need to install the nessesory packages in to new EC2 instance. Following step by step is shows to build an application.

Step 1: Hope you connected to remote server through Mobaxterm.

Step 2: Enter a ubuntu command for updating all packages. All the necessary packages will update.  

`sudo apt-get update`

Step 3:The next step is to install PHP, APACHE and MYSQL. The following command is using for this purpose.

`sudo aptitude install apache2 php5-mysql libapache2-mod-php5 mysql-server ` 

When this command is running you will get a page for configure MySQL password. Enter Mysql password for root user.The images as shown below. You need to enter password twice and continue the installation process.

![Management console](https://github.com/AccelNA/aws-coe/blob/master/contents/images/MysqlPassword.png)  

Step 3: After all installation completed, then restart web server Apache2 by following command.
`sudo service apache2 restart`

Step 4: Now you need to check the PHP application installed successfully. First copy **public DNS** or **public IP** from AWS EC2 management console page, then paste as new URL hit enter key. The final page shuold as follows. 

![Management console](https://github.com/AccelNA/aws-coe/blob/master/contents/images/FinalPHPPage.png)  

Step 5: You need to edit or add new php pages in this instance then navigate to _**/var/www/html/**_ then delete current index.html page and add you php pages here.

###<a name="Elastic-Block-Storage">Elastic Block Storage</a>
Amazon Elastic Block Storage(EBS) offers persistence block level storage for use with Amazon EC2. EBS assure secure and durable storage. It can easily scale up and scale down according to your needs.

A automatic EBS volume will create with EC2. But when you are terminate the instance that EBS volume will delete. So you will lost entire data. The database data is very crucial in all application, you cannot lost these data at any cost. For avoiding these issue you need to store these data as backup. In this practical scenario you can use EBS volume.

_**Step by step procedure showing how to create additional EBS vloume for current instance and also demonstrate how this volume connect to another instance**_. 
  
**Step 1:** First create a new EBS volume from AWS management console. Here you need special attention because the newly creating EBS volume and EC2 instance should be in same region. 

![Management console](https://github.com/AccelNA/aws-coe/blob/master/contents/images/EBSFirst.png)  
   
**Step 2:** For your application purpose, I consider previous EC2 instance. Then create MySql Database as follows.

![Management console](https://github.com/AccelNA/aws-coe/blob/master/contents/images/MysqlDatabase.png)

**Step 3:** Next attach New EBS volume attach with previously created EC2.Image as follows. 

![Management console](https://github.com/AccelNA/aws-coe/blob/master/contents/images/EBSattachment.png)

**Step 4:** Create a DATABSE as shown on _**Step2**_

**Step 5:** Run following ubuntu command.

`sudo mkfs -t ext3 /dev/xvdf`

Create new folder 

`sudo mkdir /ebs1`

Mount that folder to newly attached EBS volume 

`sudo mount /dev/xvdf /ebs1`

Move MySQl to EBS Volume by following command

`sudo service mysql stop`<br>
`sudo mkdir /ebs1/etc /ebs1/lib /ebs1/log`<br>
`sudo mv /etc/mysql /ebs1/etc`<br>
`sudo mv /var/lib/mysql /ebs1/lib`<br>
`sudo mv /var/log/mysql /ebs1/log`<br>
`sudo mkdir /etc/mysql /var/lib/mysql /var/log/mysql`<br>
`echo "/ebs1/etc/mysql /etc/mysql none bind" | sudo tee -a /etc/fstab`<br>
`sudo mount /etc/mysql`<br>
`echo "/ebs1/lib/mysql /var/lib/mysql none bind" | sudo tee -a /etc/fstab`<br>
`sudo mount /var/lib/mysql`<br>
`echo "/ebs1/log/mysql /var/log/mysql none bind" | sudo tee -a /etc/fstab`<br>
`sudo mount /var/log/mysql`<br>
`sudo service mysql start`<br>

After running all the above command all MySQL database mount in ebs1.

**Step 6:** Detach this EBS from EC2 instance. The yu can terminate the current EC2 Instance.After terminate the instance, You need to create new instance.That instance should be in same region. 
 
![Management console](https://github.com/AccelNA/aws-coe/blob/master/contents/images/detachEBs.png)

**Step 7:** Create another instance. For create operation follow same operation as followed before.

**Step 8:** Attach this instance with your old EBS volume.

**Step 10:** Access this new instance through your SSH client tool. Here MobaXterm, steps already described as above.

**Step 11:** Run following command in your new instance terminal

` sudo mkdir -m 000 /vol`

 `sudo mount /dev/xvdf /vol`

Then you can access all your database which is created through previous instance. 

![Management console](https://github.com/AccelNA/aws-coe/blob/master/contents/images/finalEBSAccess.png)

  
[EC2 Benefits]: #EC2-Benefits
[Amazon Machine Images]: #Amazon-Machine-Images
[Amazon EC2 Instance Types]: #Amazon-EC2-Instance-Types
[Amazon EC2 Instance Families]: #Amazon-EC2-Instance-Families
[Creating an Instance]: #Creating-an-Instance
[Accessing an Instance]: #Accessing-an-Instance
[Running an App]: #Running-an-App
[Elastic Block Storage]: #Elastic-Block-Storage
[Advantages of EC2 over Elastic Beanstalk]: #Advantages-of-EC2-over-Elastic-Beanstalk