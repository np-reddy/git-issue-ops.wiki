Three popular cloud platforms to choose from

- Google Cloud
- Amazon Web Services
- Microsoft Azure 

Since my free accounts in AWS and Azure had already exhausted, I am going with GCP for creating K8 cluster and also not to forget that K8 was developed by Google. 

#### Create Free account in GCP
I have created my free account in [GCP](https://cloud.google.com/) using my gmail and a project called **My First Project** is automatically created for me.
I have renamed the default project to **npr-devops**.

#### Create K8 cluster
1. Login to [GCP Portal](https://cloud.google.com/), go to Navigation menu -> Compute -> Kubernetes Engine and click on clusters.
![image](https://user-images.githubusercontent.com/35363673/130357015-f17922ce-1ff1-4495-9778-101f8e1d4ff1.png)
2. Click on Create on the following page
![image](https://user-images.githubusercontent.com/35363673/130357176-129fc96a-2e9d-4737-b793-874586ceb98d.png)
3. Choose GKE Autopilot on the next page
![image](https://user-images.githubusercontent.com/35363673/130357231-1b2ed13a-2ff7-4497-9401-c7a6d9805f4a.png)
4. Give a meaningful name to the cluster and click on create
![image](https://user-images.githubusercontent.com/35363673/130357357-8db85aec-fe23-4f97-bf01-ca2d81ea5250.png)


**Cluster [mydevops-cluster-1](https://console.cloud.google.com/kubernetes/clusters/details/us-central1/mydevops-cluster-1/details?project=infra-inkwell-323006) has been created.**
![image](https://user-images.githubusercontent.com/35363673/130358160-f797b33e-b09d-4450-934f-1d88b7dc764d.png)

Check the cluster resources by using cloud shell
![image](https://user-images.githubusercontent.com/35363673/130358268-e9a5179d-545f-4481-bfc8-61d2c7001e5d.png)


