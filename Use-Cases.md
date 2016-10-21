Contensive is simple interface for database, file system, cache and other services to help develop quickly across multiple application patterns. It supports an easy to use extensibility interface to create add-ons, an applet structure.

### A single server online application

[Demonstration Video](http://www.contensive.com)

In this online application example, the front-end UI is AngularJS. Hits to the application are handled by a static web site (an Amazon S3 bucket). The application server is a Microsoft IIS site, using Contensive to provide a user administration site, as well as provide an interface for dotnet applications to Sql Server, the caching server and the local file system. The application server responds to ajax remote method calls from the Angular UI.

### A single server website

[Demonstration Video](http://www.contensive.com)

In this example, the application server renders the entire html page, using Elasticache and Sql Server and the local filesystem.

