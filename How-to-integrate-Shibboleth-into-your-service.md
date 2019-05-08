# Using shib-in-a-box in your service

## Overview

shib-in-a-box is a container-based service that provides Shibboleth authentication for cloud based containerized services.  The following documenation describes the procedure to integrate Shibboleth for an application already deployed to the cloud via the [terraform-aws-ecs-service](https://github.com/techservicesillinois/terraform-aws-ecs-service) module.

## Pre-integration notes

The service/application that needs to be authenticated against needs to be already deployed to a VPC managed by the Cloud Migration core team, and the corresponding deployment code should exist in a forked feature branch off the as-aws-test repo named after your serivce.  If this not done already, work with the Cloud Migration team to develop an appropriate strategy to get your service into this state.

## Integrate Shibboleth with your service

### Prep the AWS Infrastructure

1. The service in question will need a Domain Name (Hostname) and a corresponding Cert attached to the public load balancer for the VPC.  This is needed in order to generate corresponding shibboleth keys in a future step.

2. Deploy a redis instance to the VPC. (NOTE: There will be a Redis Module written to do this in the future)

### Refactor service that needs to be authenticated

In order to communicate with a shib-in-a-box deployment to complete authentication, the application will need refactor its security filters to use the Elmr Shib Service API.  See the following documentation: [How to Integrate Elmr into your Service](https://github.com/techservicesillinois/elmr/wiki/How%20to%20Integrate%20elmr%20into%20Your%20Service) 

### Prep Shibboleth Keys

1. Generate Shibboleth Keys.  Please see steps 4 and 5 from this knowledge base article: https://answers.uillinois.edu/illinois/page.php?id=48459

2. Add sp-key.pem and and sp-cert.pem to the Param store in SSM using approved upon naming convention.

3. Work with Cloud Migration core team to implement specific ecsShibd role for service to retrieve keys from the SSM Param store.

### Register the service as a service provider in the [I-Trust Federation Registry](https://itrust.illinois.edu/federationregistry/)

See steps 1 and 2 in the following Wiki doc: [Setting up Shibboleth on CITES-SMG systems](https://wiki.illinois.edu/wiki/pages/viewpage.action?pageId=100208422)

### Create Terraform code to deploy shib-in-a-box

Like the service/application in question, shib-in-a-box will also be deployed utilizing the [terraform-aws-ecs-service](https://github.com/techservicesillinois/terraform-aws-ecs-service). The following files will be needed:

* terraform.tfvars (TODO: need an example)
* containers.json ((TODO: need an example)
* provider.tf