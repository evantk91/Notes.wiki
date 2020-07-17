## Big Picture
* orchestrator for microservice applications
* microservices interact to accomplish a larger service
* k8s cluster is made up of one or more **masters** and a bunch of **nodes**
   * masters make up **cluster control plane**
   * nodes do the work
* application is containerized and sent to k8s cluster
* application is defined in an object called a **deployment**
   * write it up in a manifest .yaml file
   * tells k8s what the app should look like
## Masters
* runs on a single server (unless multi-master HA)
* free of user workloads
* kube-apiserver
   * front-end to the control plane
   * exposes a restful API
   * consumes JSON
* Cluster store
   * persistant storage
   * cluster state and configuration
   * uses etcd - open source distributed key value store
      * "source of truth" for the cluster
* Controller manager
   * controller of controllers
   * several controllers watching for changes
   * helps maintain desired state
* kube-scheduler
   * watches apiserver for new pods
   * assigns work for nodes
* no other master components expose an API endpoint but the apiserver
## Nodes
* three parts
* kubelet
   * main agent
   * registers node with cluster
   * watches apiserver
   * instantiates pods
   * reports back to master
   * exposes endpoint for inspection
* container engine
   * container management - pulling images, starting/stopping containers
   * container runtime is usually docker. Talks to container runtime
* kube-proxy
   * network brains
   * pod IP addresses - all containers in a pod share a single IP
   * load balancing
## Declarative Model and Desired State
* give apiserver manifest file that describes how we want the cluster to look and feel (YAML or JSON)
* manifest file constitute **desired state**
* manifest file is a record of intent
* kubernetes rectifies situation till actual state _matches_ desired state
## Pods
* containers always run inside of pods
* pods can have multiple containers (tight coupling)
* sandbox, environment where containers run
* all containers in a pod share the environment
* unit of scaling in k8s is number of pods
* pod is atomic, it is either up or down
* pod is mortal - born, running, then dies
* replication controller
   * takes pods and adds features around them
   * deploys multiple replicas of a single pod definitions
## Services
* every new pod gets a new IP - we cant rely on the IP
* **service** - k8s object provides a stable IP for communication between front and backend
* service load balances
* service updates itself, keeps the same IP and DNS when pods are changed
* labels
   * tie the pods to a service
   * pods and services are tied together with matching labels
   * labels can be used to control with pods are tied to which service
   * for example, if the version is updated, a service can use only updated pods
## Deployments
* declarative
* self documenting, versioned, spec once deploy many
* rolling updates and rollbacks
* add features to replication controllers
* deployed via the apiserver



 