![Contensive](http://www.contensive.com/img/ContensiveLogo2-385x60.png)
## Configurations
  * Single Server - One or more websites/applications on a single server. All resources are located on a single server. This is also a typical development environment.
  * Server Group - One or more websites/applications in a scale out configuration, using remote resources shared between the servers. 
## Resources used by Contensive
You can use an existing application's resources, or create separate resources for the Contensive library. These are the resources is uses.
  * Webrole - the computer instance that acts as a webserver. In a single server configuration, the Webrole can host all the services required. In a Server Group, the Webrole can host as little as the 
  * wwwRoot - This is the folder that contains your DotNet Aspx application. IIS is configured to use this folder as its root path
  * Content files folder - This is a location that stores static content that is available online, and may be uploaded or created by the application. Typically this folder can be considered a content delivery network (CDN) and may be an AWS S3 bucket, a folder on the save instance as the webserver and even the same folder as the wwwRoot.
  * Private files folder - This is a file storage location for files needed by the application, but not made available to the Internet. Again this can be an s3 bucket or a folder on the web server instance.
  * Sql Server Instance - One webserver instance uses a single Sql Server database. You can later create server groups that share the same 
  * Task Runner - A windows service that monitors and executes a que of tasks.
  * Task Scheduler - A windows service that maintains a schedule of tasks to be executed, adding them to the task
## Setup an Application to Use Contensive
* Create service resources needed:
  * Endpoint and credentials for a Sql Server (AWS RDS)
  * Endpoint for AWS Elasticache instance
  * If you are including a Content Delivery Network for static resources, you need an AWS S3 bucket
* Create a Webserver
  * Create an EC2 Windows Server instance
  * Install the clib Contensive Command Line application
  * Run clib -n (with options to setup site)
* Setup task scheduler and task running
  * clib -taskscheduler on
  * clib -taskrunner on
## Create a Server Group
