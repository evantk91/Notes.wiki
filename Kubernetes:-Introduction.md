## Introduction
* greek for captain of the ship
* started as borg by google
* container orchestrator
   * deploys containerized microservices
   * large scale usage
   * self healing features
   * robust, open source project
## Demo
* Node.js, Docker, Google Kubernetes Engine (GKE)
* Steps:
   1. Build an app
   2. Turn the app into a Docker image
   3. Push the image to a registry
   4. Create a K8s cluster in GKE
   5. Deploy the app to a cluster
   6. Expose the app to the internet
   7. Add some cool k8s stuff
-------------------------------------------
* Go to google cloud console => create new project
* create a docker file => run to produce docker image
   * what environment am I going to use 
   * what is the working directory
   * where am I going to expose this application 
   * what command can I use start application
* create a cluster on Google Cloud Platform => takes a bit of time to spin up
* containers are put into pods => smallest k8s unit
   * pods get killed and restarted
   * service sits infront, stable IP => acts as a load balancer, sending traffic to different pods
* expose app to the internet after putting application in pod
--------------------------------------------
* horizontal pod autoscaler
   * minimum 1 pod running
   * maximum 30 pods running
   * creates pods based on traffic
* Case Studies
   * Pokemon GO - were not sure how popular the game was going to be
   * new york times - gradually moving to k8s
    
