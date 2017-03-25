<properties pageTitle="Building A Simple Web App On AWS With DynamoDB and S3" metaKeywords="S3,DynamoDB" description="Building A Simple Web App On AWS With DynamoDB and S3" metaCanonical="" services="AWS-management" documentationCenter="DynamoDB and S3" title="Building A Simple Web App On AWS With DynamoDB and S3" authors="AccelFrontline" solutions="" manager="AccelFrontline" editor="" />

<tags ms.service="Building A Simple Web App On AWS With DynamoDB and S3" ms.workload="mobile" ms.tgt_pltfrm="na" ms.devlang="na" ms.topic="article" ms.date="12/02/2014" ms.author="AccelFrontline" />

In this tutorial we will build a user registration and login page with Amazon DynamoDB and Amazon S3.
### Goals 
The goal of the application are simple:<br>
* [Allow any user to register][]
* [Allow all registered users to signIn][]
* [Allow logged user to logout][]
* [Basic concept of DynamoDb][]
* [Basic concept of S3][]

<br>
**At the end of this tutorial series the application should look like these:**
![Management console](https://github.com/AccelNA/aws-coe/blob/master/contents/images/Final%20page.JPG)
<br><br>
## Requirements<br>
We assume that you are familiar with PHP code, to know how to setup PHP SDK and familiar with windows terminal. For more detail to setup Amazon PHP SDK [visit here][]. Here all the data are stored in DynamoDB and images are uploaded in S3 buckets. The basic concept of [DynamoDB][] and [S3][] bucket explained here.
## Folder Structure<br>
The diagram below shows the folder structure of the application. 
![Management console](https://github.com/AccelNA/aws-coe/blob/master/contents/images/folder%20stracture.JPG)<br><br>
You can download the source code of this application from [here](https://github.com/AccelNA/aws-coe/tree/master/demos/user-registration). Just put all these code into your PHP SDK installed directory. Normally it is **/www/your application folder name/**. You need some more configuration for running this application.<br>
Create a file _**config.php**_. This file should be placed in root directory which is _**/www/your application folder name/**_. The content of **_config.php_** file as shown below.<br>

		<?php
                     require 'vendor\autoload.php';
                     use Aws\Common\Enum\Region;
                     use Aws\DynamoDb\Enum\Type;
		     
                     $bucket='userprofilebucket';  #Replace with your Bucket name 
                     $tableName = "usr_reg"; #Replace with your Database table name
                     $config = array(
                                     'key'    => 'Your Amazon Key',
                                     'secret' => 'Your Amazon secret Key',
                                     'profile' => 'default',
                                     'region' => Region::US_EAST_1 #replace with your desired region     
                                   );
                  ?>
<br>
Now your files and folder are ready to run. But we need to create some more items like S3 bucket and Database.
 So let's move to create a S3 bucket. The purpose of this bucket is to store the uploaded images for future purpose.

#### How to create a S3 bucket.<br>
**Step 1: After login amazon account,select S3 service from amazon services**.<br>
**Step 2: Click _Create Button_,It will generate a popup window and fill bucket name and region.**<br>
Now your bucket is ready to use.<br>
 
#### How to create database in DynamoDb.<br>
Assume you logged in to amazon account. <br>
**Step 1: Select Amazon service DynamoDb and make sure about your region.**<br>
**Step 2: Click _Create Table_ button.**<br>
![Management console](https://github.com/AccelNA/aws-coe/blob/master/contents/images/dynamodb.PNG)
**Step 3: Specify your table name, hash key and range key. If you need to know more about Hash and Range keys. [jump here][]**<br>
![Management console](https://github.com/AccelNA/aws-coe/blob/master/contents/images/create%20table.PNG)<br>
**Step 4: Make sure table read and write throuhput**.<br>
![Management console](https://github.com/AccelNA/aws-coe/blob/master/contents/images/table%20%20throughput.PNG)<br>
**Step 5: Next step is optional. This step is used for setting alarm.**<br> 
**Step 6: Now your table is just one click away. Just click _Create_ button. Table Created.**<br>
<br>
Now you can run your application. But you should understand the code in detail.

## <a name="It-should-allow-any-user-to-register"></a>Allow any user to register
In this page user can register their details. **index.php** is used for this pupose. You will get [entire code from here][]. We are trying to explain small part of this code.

         <?php

                  require 'vendor/autoload.php';
                  require 'config.php';
                  include('image_check.php');
           
                  use Aws\DynamoDb\DynamoDbClient;
                  use Aws\Common\Enum\Region;
                  use Aws\DynamoDb\Enum\Type;
                  use Aws\DynamoDb\Enum\AttributeAction;
                  use Aws\DynamoDb\Enum\ReturnValue;
                  use Aws\DynamoDb\Enum\KeyType;
                  use Aws\S3\S3Client;

                  $client = DynamoDbClient::factory($config);
                  

              $response = $client->putItem(array(
                                   "TableName" => $tableName,
                                         "Item" => $client->formatAttributes(array(
                                         "Id" =>  $profileId,
                                         "name" => $userName,
                                         "useremail" => $userEmail,
                                         "password" => md5($password),
                                         "profileImagename" => $actual_image_name,
                                         "createddate" => date('D-M-Y h:i:s')
                                                 )),
              "ReturnConsumedCapacity" => 'TOTAL'
              ));
              ?>
 
Some essential files are included. For creating new item in table DynamoDb using _$client->putItem()_ method. _$client_ is DynamoDb object. Parameter inside these function is table name and key-value pair for items that are insert into these. After successful registration the page will redirect to login page. 
![Management console](https://github.com/AccelNA/aws-coe/blob/master/contents/images/DyanamoDb%20data.JPG)<br>
User registration interface is:
![Management console](https://github.com/AccelNA/aws-coe/blob/master/contents/images/user%20registration.PNG)<br>

## <a name="It-should-allow-registered-user-can-signIn"></a>Allow registered user can signIn
Email address and password is used for login purpose. The user interface of login page as follows.
![Management console](https://github.com/AccelNA/aws-coe/blob/master/contents/images/user%20login.PNG)<br>
The use login page also have some PHP code for handling DynamoDb operation.<br><br>

          <?php
               $response = $client->getItem(array(
                          "TableName" =>"usr_reg",
                                         "Key" => array(
                                                 "useremail" => array( Type::STRING => $usrId),
                                                 "password"  => array( Type::STRING => $password)
                                                )
                                            ));
          ?>

In the above code $client->getItem() is used to fetch user details from database. Here key values are **useremail** and **password**. Both are set as Hash and Range key, When we are creating table. The entire code can check from [login.php][] file. After successful login,the user can see their details with profile image!    

##<a name="It-should-allow-logged-user-can-logout"></a>Allow logged user to logout
The logout.php file is used for user sign out page. This file contains simple php session clear code.

## <a name="It-provides-basic-concept-of-DynamoDb"></a>Basic concept of DynamoDB
DynamoDB is the first non relational database which is developed at Amazon. Amazon DynamoDB data are stored in solid state drivers(SSD) and replicate it synchronously across multiple availability zones. DynamoDB is fully managed NOSQL database with high performance and scalability. Amazon DynamoDB offeres high availability,reliability, and incremental scalability, with no limits on dataset. <br>
#### Features of DynamoDB
* DynamoDB is accessible via simple web service APIs.<br>
* Serve any level of traffic.<br>
* Store and retrieve any amount of data.<br>
* Pay for what you use.<br>

#### Data Model

##### Table,Items and Attributes

* Table is collection of items.
* Items is collection of attributes(name-value pairs).
* Primary Key(Hash Key) required.
![Management console](https://github.com/AccelNA/aws-coe/blob/master/contents/images/NOSQL%20Table.png)<br>.
  
##### Data Types
* Scalar Data types:<br>
String, Binary and Number.<br>
* Multi Values Data types:<br>
String set, Binary set and Number set.<br>

##### Primary Key
* Hash Key
* Hash + Range Key

![Management console](https://github.com/AccelNA/aws-coe/blob/master/contents/images/DynamoDb%20where%20and%20not.png)<br>.
## <a name="It-provides-basic-concept-of-S3"></a>Basic concept of S3
Managing, distributing and storing data is very big challenge. We should need more storage space in every day. Building and maintaining more server need high cost and man power. What is the solution all these headaches? answer is amazon S3( Simple Storage Service).<br>S3 allow unlimited storage of objects or files. All data are kept unauthorized access through authentication mechanism. All the objects are stored in buckets. Buckets are simply a container for files or objects. A key is avalibale for each object in bucket. A bucket and key together uniquely identify an object in S3.  

## <a name="Conclusion"></a>Conclusion
So, in this way we can create a simple user registration and login page. This article also covered creation of S3 bucket and DynamoDB. 

[Allow any user to register]: #It-should-allow-any-user-to-register
[Allow all registered users to signIn]: #It-should-allow-registered-user-can-signIn
[Allow logged user to logout]: #It-should-allow-logged-user-can-logout
[Basic concept of DynamoDb]: #It-provides-basic-concept-of-DynamoDb
[DynamoDB]: #It-provides-basic-concept-of-DynamoDb
[jump here]: #It-provides-basic-concept-of-DynamoDb
[Basic concept of S3]: #It-provides-basic-concept-of-S3
[S3]: #It-provides-basic-concept-of-S3
[Conclusion]: #conclusion
[visit here]:http://docs.aws.amazon.com/aws-sdk-php/guide/latest/installation.html
[You can download from here]:https://github.com/AccelNA/aws-coe
[entire code from here]:https://github.com/AccelNA/aws-coe/blob/master/demos/user-registration/index.php
[login.php]:https://github.com/AccelNA/aws-coe/blob/master/demos/user-registration/login.php