
# Kubernetes
   `Kubernetes`, also known as K8s, is an open-source system for automating deployment, scaling, and management of containerized applications.
   - Planet Scale -> Kubernetes can scale without increasing your ops team
   - Run K8s Anywhere -> on-premises, hybrid, or public cloud infrastructure

# ETCD(/etc distributed) 
   - A distributed, reliable key-value store for the most critical data of a distributed system   
# Key points of Kubernetes architecture. 
	• Cluster: Set of nodes grouped together.
	• Node: It is a  worker machine physical or virtual
	• Pod: These are the group of containers.
	• Labels: These are used to identify the pods.
	• Kubelet: They are container agents, responsible for maintaining
	  the set of pods.
	• Proxy: They are the Load balancer for pods, helping in
	  distributing tasks across the pods.
	• ETCD: A Metadata service.
	• Cadvisor: For resource usage and performance stats.
	• Replication controller: It manages pod replication.
	• Scheduler: Used for pod scheduling in
   
# containerization
  - encapsulating or packaging up software code and all its dependencies so that it can run uniformly and consistently on any infrastructure.   
    ## Benefits
		 -	Portability
		 -	Agility
		 -	Speed
		 -	Fault isolation
		 -	Efficiency
		 -	Ease of management
		 -	Security
      ## Container Management Softwares
		 - Amazon Elastic Container Service
		 - Amazon Elastic Kubernetes Service 
		 - AWS Fargate
		 - Red Hat OpenShift Container Platform
		 - Google Kubernetes Engine
		 - IBM Cloud Kubernetes Service		 
		 - Azure Kubernetes Service
		 
-->` Virtualization vs. containerization`
	
	
	
--> `Commands`	
	1. kubectl version --client
