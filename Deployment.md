## Deployment
The BULLHORN Starter Kit can be deployed to a variety of environments.  We'll go over how to deploy to Amazon AWS, but deployment to various other hosting providers should require essentially the same steps.  First thing to do regardless of where we want to deploy the application is to run
```cmd
  mvn clean install -P{mavenProfile}
```
which should generate a WAR file in the `target` folder.  This archive file consists of the entire application and is what needs to be deployed to a webapp container, regardless of which hosting provider we use to get that container.  For information about setting up an AWS webapp container and deploying to it, continue reading.
***
**1. Create or sign into an Amazon AWS Account**

Hosting the BULLHORN Starter Kit on Amazon AWS requires the use of the Elastic Beanstalk service.  If you do not already have an Amazon AWS account, **[create one here](http://aws.amazon.com/)**.
***
**2. Navigate to the Elastic Beanstalk Service**

In the AWS Management Console, select Elastic Beanstalk under the Compute section:

![AWS management console](media/AWSControlPanel.png)

The Elastic Beanstalk Management Console displays:

![Elastic Beanstalk management console](media/ElasticBeanstalkControlPanel.png)
***
**3. Create a new Application**

In the top-right of the console, select `Create New Application` and provide an identifying name for it.  You can also optionally provide a short description for the application.  Click `Next`.

![Elastic Beanstalk create application](media/ElasticBeanstalkCreateApplication.png)
***
The next several steps can be drastically different depending on your desired AWS application configuration.  Typically a BULLHORN Starter Kit is deployed as a Web Server, which is the configuration which we'll describe below.