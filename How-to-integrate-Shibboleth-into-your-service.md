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