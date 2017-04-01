![Contensive](http://www.contensive.com/img/ContensiveLogo2-385x60.png)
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
