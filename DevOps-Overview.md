## DevOps Overview

This is a High Level overview of the components that make up our DevOps Architecture.  Each component will be further explained within this wiki.   


### Technology Stack:

- Rancher Server:  https://rancher.cyleron.com
- Kubernetes
- Wercker by Oracle for CI / CD
- RDS Postgres Instance
- Autoscaling Groups for Tensorflow Training
- Docker
- nvidia-docker  

Rancher server is being used to manage our deployed applications being run on Kubernetes.  It simply provides a front end interface for Kubernetes.  So both technical and non-technical folks will be able to interact with our applications. 

Kubernetes Workloads can be configured using either the GUI interface, or via ```yaml``` files.   This will be further detailed within the **Helm** Section of this wiki.    

### Repositories:

[TF Serving](https://github.com/cyleron/tf-serving) - custom Tensorflow Serving Repository which includes our models.  

[GRPC Server](https://github.com/cyleron/grpc) - custom GRPC server

### Endpoints

GRPC Staging:  https://centry-dev.cyleron.com
TF Serving Staging:  https://tf-dev.cyleron.com

GRPC Production:  https://centry.cyleron.com
TF Serving Production:  https://tf.cyleron.com

RDS Postgres Staging:   cyleron-staging.cxwmyp0k9re7.us-east-1.rds.amazonaws.com:5432 

### Ingress Endpoints
We use a hybrid approach for distributing traffic to our workloads within Kubernetes.  We are using the nginx ingress controller which has been deployed via helm to setup loadbalancing within Kubernetes.   This package creates unique Elastic Loadbalancing resources within AWS for each layer 4 loadbalancer that we use as well as a catch all loadbalancer for all http requests.  

The AWS Elastic Loadbalancers created by our nginx ingress controller and the services they are assigned to are as follows:

- ***GRPC Staging***:  aab4592e16db211e9a6bf0eec94e85a2-139199528.us-east-1.elb.amazonaws.com

- ***Tensorflow Serving Staging***:   ac0555f4171a811e9a6bf0eec94e85a2-1698618976.us-east-1.elb.amazonaws.com

### TF Serving Deployment Workflow

To Deploy to staging, simply push your code to the staging branch of our github repository.   

1.  All model updates should first be deployed to the "Staging Branch" so they can be reviewed internally before pushing to production.  These changes will be deployed to the Staging endpoints mentioned above.   
2.  After approval, a Pull request should be submitted for a merge from staging into the master branch.   Upon merge, wercker will build out a new image from the master branch and automatically deploy to the production endpoint mentioned above.   

### Wercker CI / CD Pipeline Configuration for Tensorflow Serving

You will see a file inside our repository called "wercker.yaml" - this is the wercker pipeline configuration file which tells our pipeline how to run.   Our workflow looks like this:  

![enter image description here](https://lh3.googleusercontent.com/1Zt_cZ_ugMpZND1hRuI7j32LniPrAEMzTh1Hwm7qne_uUMDcb8j643GHEcusRaENJzCSp319phTQEw "Pipeline")

- build:  this is triggered on push to the staging branch and master branch and builds a new docker image with a unique tag and then pushes to Dockerhub
- staging: sets up the base image for our staging deployment (required by wercker)
- staging-deploy: deploys the built image to our staging kubernetes cluster in the tensorflow-serving namespace. 
 - production: sets up the base image for our staging deployment (required by wercker)
- production-deploy - deploys the built image to our staging kubernetes cluster in the tensorflow-production namespace. 

This image is tagged with the Commit Hash and is unique on every single build.   You will see the following within the wercker.yaml file which accomplishes this unique tagging system:

```tag: $WERCKER_GIT_COMMIT```

** Staging Branch Pushes trigger the same workflow except their pipelines are defined as Staging (sets up base image) and staging-deploy which will deploy the image created in the build phase to our kubernetes cluster in the namespace defined. 

We are using Kubectl to deploy our updated builds to our Kubernetes cluster. The production-deploy step is the equivelent of running the following Kubectl command:

    kubectl --token="SECRET_TOKEN" --server="https://rancher.cyleron.com/k8s/clusters/c-xzqkt" --insecure-skip-tls-verify="true" --namespace=tensorflow-production set image deployment tensorflow-production tensorflow-production=docker.io/cyleron/tf-serving:latest --record

The staging-deploy phase of our pipeline is doing the same thing, only deploying to our tensorflow-serving namespace which uses our staging endpoint:

- https://tf-dev.cyleron.com  


### Deployment Summary

To deploy to staging endpoint, simply push your changes to the staging branch and the build / deployment will be triggered automatically.  Wait about 10 minutes to see your changes live at https://tf-dev.cyleron.com 

To deploy to production, submit a PR from staging to master and merge.   Your updates will be reflected live at https://tf.cyleron.com




