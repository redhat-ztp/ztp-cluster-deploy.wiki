The following document wants to summarize the different events and the tags used by the ztp-cluster-deploy playbooks  

![https://user-images.githubusercontent.com/2530861/106140369-f8005400-616e-11eb-8d10-ae8ca6ee3084.png](https://user-images.githubusercontent.com/2530861/106140369-f8005400-616e-11eb-8d10-ae8ca6ee3084.png)

# Environment preparation

* **Playbook:** ai-deploy-cluster-remoteworker  
* **Tag:** prepare-environment  
* **Actions:** host preparation. It adds all the dependencies for the process (packages, assisted installer pods, etc…)

# Control plane cluster creation  
The following steps create a control plane using Assisted Installer, and using libvirt vms as hosts.  

## Create cluster in assisted installer  
* **Playbook:** ai-deploy-cluster-remoteworker  
* **Tag:** create-cluster  
* **Actions:** adds the cluster entry into assisted installer, with the specific network configuration  

## Provision virtual machines and enroll into the cluster  
* **Playbook:** ai-deploy-cluster-remoteworker  
* **Tag:** enroll-hosts  
* **Actions:** provision 3 vms to act as masters and enrolls them into assisted installer service  

## Start OpenShift installation  
* **Playbook:** ai-deploy-cluster-remoteworker  
* **Tag:** deploy-cluster  
* **Actions:** perform the OpenShift installation of the control plane  

## Expose ports to the outer world  
[Optional]  
* **Playbook:** ai-deploy-cluster-remoteworker  
* **Tag:** expose-endpoints  
* **Actions:** exposes the ports for OpenShift api and apps to the outer world. Just needed if you need to test and you don’t have internal access  

