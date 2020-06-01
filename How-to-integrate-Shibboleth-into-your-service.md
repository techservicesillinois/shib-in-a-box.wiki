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

Create shibd-sealer-data secret:    
[terraform-aws-shibd-data-sealer](https://github.com/techservicesillinois/terraform-aws-shibd-data-sealer)

Create ecs-shibd-sealer-data-role and add that role as the value to SECRET_ID for the cron container.
[terraform-aws-ecs-shibd-data-sealer-role](https://github.com/techservicesillinois/terraform-aws-ecs-shibd-data-sealer-role)


Like the service/application in question, shib-in-a-box will also be deployed utilizing the [terraform-aws-ecs-service](https://github.com/techservicesillinois/terraform-aws-ecs-service). The following files will be needed:

* terraform.tfvars
* containers.json
* provider.tf

**terraform.tfvars example**

```hcl
#   This ECS service runs in awsvpc mode on Fargate cluster.
#   This is established via default variables, which are equivalent to:
#       launch_type  = "FARGATE"
#       network_mode = "awsvpc"

#   Test:
#
#   $ curl courses.as-test.techservices.illinois.edu/service2/
#
#   Note the trailing "/". Expect a "404 Not Found" error because URL
#   doesn't exist in container.


include {
  path = "${find_in_parent_folders()}"
}

terraform {
  source = "git@github.com:techservicesillinois/terraform-aws-ecs-service?ref=v3.0.4"
}

inputs = {
  #   Service name.
  name = "cis-shib-service"

  #   ECS configuration.
  cluster = "cis"

  #   Load balancer configuration.
  load_balancer = {
    # load balancer name and incoming listener port
    name               = "public2"
    port               = "443"

    # container name and port should match containers.json
    container_name     = "httpd"
    container_port     = "8080"

    # uri used to forward traffic from the load balancer to the container
    host_header        = "host.illinois.edu"
    path_pattern       = "/auth/*"
    priority           = "5"
  }

  #   Network configuration. (awsvpc mode only)
  network_configuration = {
    # private network is unusable with Fargate because the container 
    # can not be downloaded. Only use the public or nat tier.
    vpc              = "techservicesastest2-vpc"
    tier             = "public"

    # When we use the public tier with FARGATE, we must set the
    # assign_public_ip to true. If you don't set it to true, the container
    # will fail on load because it has no access to the internet.
    assign_public_ip = "true"
  }

  task_definition = {
    task_role_arn = "ecsShibdExampleRole"
  }

  health_check = {
    path = "/auth/Shibboleth.sso/Metadata"
  }
}
```

**containers.json example**

```json
[
  {
    "name": "httpd",
    "image": "techservicesillinois/httpd",
    "logConfiguration": {
      "logDriver": "awslogs",
      "options": {
        "awslogs-group": "multi-service",
        "awslogs-region": "us-east-2",
        "awslogs-stream-prefix": "auth"
      }
    },
    "portMappings": [
      {
        "containerPort": 8080
      }
    ],
    "environment": [
      {
        "name": "ELMR_HOSTNAME",
        "value": "127.0.0.1"
      },
      {
        "name": "ENABLE_ELMR_CONFIG",
        "value": "True"
      },
      {
        "name": "ENABLE_ENVIRONMENT_PAGE",
        "value": "True"
      },
      {
        "name": "JK_LOG_LEVEL",
        "value": "info"
      },
      {
        "name": "LB_HOSTNAME",
        "value": "10.224.242.0/24"
      }
    ],
    "volumesFrom": [
      {
        "SourceContainer": "config",
        "ReadOnly": true
      }
    ],
    "healthcheck": {
      "command": [
        "CMD-SHELL", 
        "/healthcheck -c 200 http://localhost:8080/auth/Shibboleth.sso/Metadata -c 200 http://localhost:8080/auth/Shibboleth.sso/Status -c 204 http://localhost:8080/auth/elmr/status"
      ],
      "interval": 30,
      "retries": 3,
      "timeout": 5
    }
  },
  {
    "name": "shibd",
    "readonlyRootFilesystem": true,
    "image": "techservicesillinois/shibd",
    "logConfiguration": {
      "logDriver": "awslogs",
      "options": {
        "awslogs-group": "multi-service",
        "awslogs-region": "us-east-2",
        "awslogs-stream-prefix": "auth"
      }
    },
    "environment": [
      {
        "name": "AWS_REGION",
        "value": "us-east-2"
      }
    ],
    "volumesFrom": [
      {
        "sourceContainer": "config",
        "readOnly": true
      },
      {
        "sourceContainer": "cron",
        "readOnly": true
      }
    ]
  },
  {
    "name": "config",
    "image": "techservicesillinois/shibd-config",
    "essential": false,
    "logConfiguration": {
      "logDriver": "awslogs",
      "options": {
        "awslogs-group": "multi-service",
        "awslogs-region": "us-east-2",
        "awslogs-stream-prefix": "auth"
      }
    },
    "environment": [
      {
        "name": "AWS_REGION",
        "value": "us-east-2"
      },
      {
        "name": "ENTITY_ID",
        "value": "https://host.example.com/shibboleth"
      }
    ],
    "secrets" : [
      {
        "name": "SHIBD_SP_KEY",
        "valueFrom": "/path/to/spkey.key"
      },
      {
        "name": "SHIBD_SP_CERT",
        "valueFrom": "/path/to/spcert.key"
      }
    ]
  },
  {
    "name": "cron",
    "image": "techservicesillinois/shibd-cron",
    "readonlyRootFilesystem": true,
    "logConfiguration": {
      "logDriver": "awslogs",
      "options": {
        "awslogs-group": "multi-service",
        "awslogs-region": "us-east-2",
        "awslogs-stream-prefix": "auth"
      }
    },
    "environment": [
      {
        "name": "SCHEDULE",
        "value": "* * * * *"
      },
      {
        "name": "SECRET_ID",
        "value": "ecs-shibd-data-sealer-role value"
      }
    ],
    "healthcheck": {
      "command": [
        "CMD", "/healthcheck"
      ],
      "interval": 30,
      "retries": 3,
      "timeout": 5
    }
  },
  {
    "name": "elmr",
    "image": "techservicesillinois/elmr",
    "readonlyRootFilesystem": true,
    "logConfiguration": {
      "logDriver": "awslogs",
      "options": {
        "awslogs-group": "multi-service",
        "awslogs-region": "us-east-2",
        "awslogs-stream-prefix": "auth"
      }
    },
    "environment": [
      {
        "name": "DISABLE_SECURE_COOKIES",
        "value": "true"
      },
      {
        "name": "REDIS_HOSTNAME",
        "value": "host of redis cluster"
      }
    ],
    "healthcheck": { 
      "command": [
        "CMD-SHELL", "/bin/healthcheck -c 200 http://127.0.0.1:8009/auth/elmr/config -c 302 http://127.0.0.1:8009/auth/elmr/attributes"
      ],
      "interval": 30,
      "retries": 3,
      "timeout": 5
    }
  }
]
```
