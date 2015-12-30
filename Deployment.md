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
**4. Create a new Environment**

The next several steps can be drastically different depending on your desired AWS application configuration.  Typically a BULLHORN Starter Kit is deployed as a Web Server, which is the configuration which we'll describe.

On the next page you should have two options `Create web server` and `Create worker`.  We want to choose `Create web server`.  The next page presents us with two dropdowns.  For `Predefined configuration`, we want to choose `Preconfigured > Tomcat`, and for `Evnrionment type`, we want `Single instance`.  Click `Next`.

![Elastic Beanstalk create environment](media/ElasticBeanstalkCreateEnvironment.png)

![Elastic Beanstalk choose environment type](media/ElasticBeanstalkEnvironmentType.png)

Next we see the Application Version page.  Best practice is to start the environment with the Sample Application, then deploy your own WAR after the environment successfully boots up.  Thus we leave everything as is on the Application Version page and click `Next`.

![Elastic Beanstalk application version](media/ElasticBeanstalkApplicationVersion.png)

Next we give the environment a name and assign it an elasticbeanstalk URL.  Typically best practice is to just remove the suffix `-env` from the default value for both the environment name and URL, but we can name our app whatever we'd like if we have a reason to do something otherwise.  Keep in mind the Environment URL is the URL at which we'll be able to access our app, and thus (if we use a DNS) what we'll point to from our DNS provider.  You can also provide an optional Description here for the environment.

![Elastic Beanstalk environment name](media/ElasticBeanstalkEnvironmentName.png)

On the next page we're presented with options for Additional Resources.  Best practice here is to create the environment within a VPC, although it is possible to configure the application without one.  We'll continue as if we are going to use one, so we check `Create this environment inside a VPC` and click `Next`.

![Elastic Beanstalk additional  resources](media/ElasticBeanstalkAdditionalResources.png)

The next page gives us options for various different aspects of the application/environment configuration.  Most fields are optional, and the only ones that definitely need to be addressed are `Instance type` and `EC2 key pair` (the other options typically offer additional functionality, and default to sensible values).  For `Instance type`, we're selecting what kind of hardware our application will run on.  Options and explanations of the different sizes can be found [here](http://docs.aws.amazon.com/AWSEC2/latest/UserGuide/instance-types.html).  For a typical starter-kit application running a handful of standard customizations, `t2.micro` is a solid starting place (a smaller general-purpose machine).  In the `EC2 key pair` dropdown, we want to select a key pair we've created that will gives us remote access to our machine.  [This page](http://docs.aws.amazon.com/AWSEC2/latest/UserGuide/ec2-key-pairs.html) gives an overview of EC2 key pairs and describes how to create one.

![Elastic Beanstalk configuration details](media/ElasticBeanstalkConfigurationDetails.png)

Clicking `Next` brings us to the `Environment Tags` page which allows us to set up key-value pairs for our Environment.  We don't need any by default, so click `Next`.  

![Elastic Beanstalk environment tags](media/ElasticBeanstalkEnvironmentTags.png)

We are presented with the `VPC configuration` page, where we choose what VPC, Subnet, and VPC Security Group we want to configure our application with.  You can find more information about setting up these AWS objects [here](http://docs.aws.amazon.com/AmazonVPC/latest/GettingStartedGuide/GetStarted.html).  Once we've chosen an appropriate VPC, Subnet, and the correct Security group, we just want to make sure that `Associate Public IP Address` is checked next to the VPC dropdown.

![Elastic Beanstalk environment tags](media/ElasticBeanstalkVPC.png)

After we click `Next` yet again, we finally are nearing the end of the configuration and we see the `Permissions` page.  Here we have to select an `Instance profile`, which is an AWS IAM role for use with Elastic Beanstalk.  We also select a `Service role`, which again is an AWS role used for monitoring.  Check out [this page](http://docs.aws.amazon.com/AWSEC2/latest/UserGuide/ec2-key-pairs.html) for more information on AWS EC2 roles.

![Elastic Beanstalk permissions](media/ElasticBeanstalkPermissions.png)

After clicking `Next`, we can review all of the configuration items we just chose.  After confirming everything looks good, click `Launch`.

![Elastic Beanstalk application review](media/ElasticBeanstalkReview.png)

You should see the environment overview dashboard, which will start going through the steps necessary to spin up the instance.  As steps are completed you'll see notifications appear and the Health of the application change.  Once the Health is green and says `Ok` (and looks roughly like the below screen shot), we can deploy our actual application WAR.

![Elastic Beanstalk application health](media/ElasticBeanstalkHealth.png)

In order to do that, we click the `Upload and Deploy` button dead center in the screen.  We then get a dialog where we can upload the actual WAR file as well as choose a `Version label` for this deploy.  The `Version label` has to be unique accross all deploys, i.e. every deploy for application X has to have a unique label.  Best practice is to use the name of the Maven profile along with the revision number of the commit being deployed, separated by a dash (e.g. `staging-23212`).

![Elastic Beanstalk application health](media/ElasticBeanstalkDeploy.png)

After the console finished updating the status of your environment and you see the green `Ok` again, you should be ready to start accessing your application via the Environment URL we provided in an earlier step.  You can configure a DNS to point to that Environment URL as well for a custom domain.