# Welcome to the kubeStolz

## Introduction
KubeStolz is a open-source multicloud hybrid kubernetes cluster fully lifecycle management framework, it has been designed in the view of following layers and can be tailored using organisation specific requirments 

* Infrastructure as a code that using terraform include file/object storage  selection of cluster creation tool kubeadm,kubespray and kops(only applicable for public cloud infrastructure)
* Application development and log management using helm chart
* Management layer that include promethus and grafana as a management dashboard
* password and security management can be also be integrated and can be stored cloud specific or on-prem secrets and certificates  

![](https://github.com/tech-inducers/kubeStolz/blob/master/images/kubestloz_Roadmap.jpg)
Fig 1 KubeStloz frmaework

## The concept
It has been designed to provide the view of multicloud or hybrid cloud environment -control-plane/controller can be fully managed by organization specific private cloud or bare-metal kubenetes installation 

![](https://github.com/tech-inducers/kubeStolz/blob/master/images/kubestloz_mulicloud-conecpt.jpg)

Fig 2 Hybrid kubernetes cluster concept

## Use case(s) that applicable for multicloud hybrid kubenetes cluster
* Organization is using cloud specific databases and application that requires access to the same - can be opt for cluster worker
* Organization is using cloud virtual machine for specific needs and application that requires access to the same - can be opt for cluster worker
* Organization is using cloud specific data-warehouse and application that requires access to the same - can be opt for cluster worker
* cost-effective solution 
* organization requires to control the multi cloud provider/single cloud provider specific virtual machine and specific service under single umbrella - with the help of kubernetes control plane/controller in private cloud/oranization controlled data center

## Road-Map

![](https://github.com/tech-inducers/kubeStolz/blob/master/images/kubestloz_roadmap_arch_update.jpg)
## Current-state

![](https://github.com/tech-inducers/kubeStolz/blob/master/images/automated-network-deployment-3-architecture.svg)

## Improvement area


