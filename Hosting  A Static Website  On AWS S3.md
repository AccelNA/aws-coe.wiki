This tutorial walk you through the process of hosting a static website with Amazon S3 service.
###Table of Contents
* [Introduction to Amazon S3][]
* [Static website hosting architecture][]
* [Configuration of buckets for website][]
* [Deploy your website][]
* [Conclusion][]

##<a name="Introduction-to-Amazon-S3"></a>Introduction to Amazon S3
Amazon S3(Simple storage service) is a online file storage service offered by Amazon. In 2006, the first version of amazon S3 released. Amazon S3 can use alone or with other AWS services like [EC2][], [EBS][] and  and [Amazon Glacier][]. Amazon S3 follow object storage mechanism to store the files.
#### Why Amazon S3

* **Durable**

Amazon provides high durable architecture for data and all data should be store across on multiple facilities and multiple devices.

* **Low Cost**

Amazon S3 allow you to store data with very low cost. Some free tier storage offers are available in Amazon S3.You can pay fee what you use. 

* **Secure**

Amazon S3 have high level security by providing access control over the object.

* **Scalable**

You can store very high amount of data without required any configuration change. Scale up and down are possible as your needs.

* **High Performance**

Amazon S3 can integrate with Amazon Cloudfront, a content delivery web service that distributes content to end users with low latency, high data transfer speeds, and no minimum usage commitments.

##<a name="Static-website-hosting-architecture"></a>Static website hosting architecture

You can host a static website by following steps:

* First we need to store static files, which contains HTML, CSS and JavaScript. For this purpose we need to create a location that is called _**S3 Buckets**_.

* Storage location is ready for use,Then we need to upload files into this bucket.

* Next we need to change files are publicly accessible. 

* The final step is configure bucket act as a website. 

Your website is ready for use. You can access the website with A URL
>http://example.com.s3-website-us-east-1.amazonaws.com or http://wwwexample.com.s3-website-us-east-1.amazonaws.com

![Management console](https://github.com/AccelNA/aws-coe/blob/master/contents/images/AWS_StaticWebsiteHosting_Architecture_2d.png)


##<a name="Configuration-of-buckets-for-website"></a>Configuration of buckets for website
##<a name="Deploy-your-website"></a>Deploy your website
##<a name="Conclusion"></a>Conclusion

[Introduction to Amazon S3]:#Introduction-to-Amazon-S3
[Static website hosting architecture]:#Static-website-hosting-architecture
[Configuration of buckets for website]:#Configuration-of-buckets-for-website
[Deploy your website]:#Deploy-your-website
[Conclusion]:#Conclusion
[EC2]:http://aws.amazon.com/ec2/
[EBS]:http://aws.amazon.com/ebs/
[Amazon Glacier]:http://aws.amazon.com/glacier/