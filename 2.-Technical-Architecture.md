![PRONOM System Workflow](https://wallscope.co.uk/images/PRONOM-System-Workflow.png)

![Components](https://wallscope.co.uk/images/System-Architecture-Components.png)
## Frontend:
* Webpack - bundler configured to output HTML
* Pug - Templating language
* SCSS - Styling preprocessor
* Babel - JS transpilation and polyfilling
## Backend:
* Gradle - Dependency Manager
* Spring Boot - Web framework
* Fuseki - RDF Library
* Txtmark - Markdown processor

User management:
* Keycloak - User Authentication

Triplestore:
* Jena Fuseki (TDB) - Triplestore

Deployment/DevOps:
* Docker - All projects are built into a Docker image before deployment
* Terraform - "Infrastructure as Code" tool  (AWS deployment manager)

## Spring


The [Spring](https://spring.io/) Framework provides a comprehensive programming and configuration model for modern Java-based enterprise applications - on any kind of deployment platform.

A key element of Spring is infrastructural support at the application level: Spring focuses on the "plumbing" of enterprise applications so that teams can focus on application-level business logic, without unnecessary ties to specific deployment environments.

## Gradle
[Gradle](https://gradle.org) is an open-source build automation tool that is designed to be flexible enough to build almost any type of software.
## Apache Jena Fuseki
[Apache Jena Fuseki](https://jena.apache.org) is a SPARQL server. It can run as a operating system service, as a Java web application (WAR file), and as a standalone server.

Fuseki comes in in two forms, a single system “webapp”, combined with a UI for admin and query, and as “main”, a server suitable to run as part of a larger deployment, including with Docker or running embedded. Both forms use the same core protocol engine and same configuration file format.
### TDB 
[TDB](https://jena.apache.org/documentation/tdb/index.html) is a component of Jena for RDF storage and query. It supports the full range of Jena APIs. TDB can be used as a high performance RDF store on a single machine.

## Docker
[Docker](https://www.docker.com/) packages applications as portable container images to run in any environment consistently, in this case to AWS. This means for the PRONOM project the front and backend can be deployed separately as development environment for PRONOM file production and as the public repository. 

## Keycloak
[Keycloak](https://www.keycloak.org/) is an open source identity and access management platform designed to add authentication to applications and secure services with minimum effort.

## Terraform
Using the AWS provider to manage AWS services with [Terraform](https://www.terraform.io/). Configure IAM policy documents, deploy serverless functions with Lambda, use application load balancers to schedule near-zero downtime releases