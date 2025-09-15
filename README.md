# Cloud-Projects
Cloud Projects built upon AWS and Azure
# Deploy and Publish a Company Website on Azure  

## 📌 Project Overview  
This project demonstrates the deployment and configuration of a **resilient, globally accessible company website** using **Microsoft Azure Cloud**. The solution emphasizes redundancy, availability, and traffic optimization by leveraging Azure networking and load balancing capabilities.  

The website is hosted across **two Azure regions** (Canada Central and Ireland), with **multiple VMs per region** for redundancy, and includes a **remote testing client in South Africa**.  

---

## 🎯 Objectives  
- Provision and configure **Azure Infrastructure** (resource groups, VNets, subnets, VMs).  
- Deploy a **multi-region website architecture** for resilience.  
- Implement **Round Robin load balancing** in each region.  
- Configure a **global traffic manager** to route users to the closest region.  
- Gain **hands-on Azure administration experience** through portal configuration.  
- Document and present the deployment with video and screenshots.  

---

## 🏗️ Architecture  

- **Region 1 (Canada Central)**  
  - webServer1, webServer2 (IIS with modified pages showing name, region, VM name)  
  - Regional Load Balancer (Round Robin)  

- **Region 2 (Ireland – North Europe)**  
  - webServer1, webServer2 (same configuration as Region 1)  
  - Regional Load Balancer (Round Robin)  

- **Region 3 (South Africa)**  
  - Windows 10 VM (used as a remote testing client)  

- **Global Traffic Manager**  
  - Routes user traffic based on **geographical proximity**.  

---

## ⚙️ Requirements  

1. **Resource Naming Convention** (prefix with StudentID):  
   - Resource Group: `<StudentID>-W24-RG`  
   - VNets: `<StudentID>-VNet-R1`, `<StudentID>-VNet-R2`  
   - VMs:  
     - CanadaCentral-webServer1  
     - CanadaCentral-webServer2  
     - Ireland-webServer1  
     - Ireland-webServer2  
     - SouthAfrica-client  

2. **Networking**  
   - Use only the assigned **personal IP-Address space**.  
   - Remove default IP ranges.  

3. **Load Balancing**  
   - Round Robin within each region.  

4. **Traffic Redirection**  
   - Global routing based on **user location**.  

5. **Testing**  
   - Connect using the **FQDN URL**.  
   - Validate via **local machine** and the **South Africa VM**.  

---

## ✅ Deliverables  

1. **Resources Setup**  
   - Resource groups, VNets, subnets, VMs  
   - IIS installed and customized (name, region, VM name displayed)  
   - Custom FQDN configured  

2. **Networking & Load Balancing**  
   - Round Robin load balancing in both regions  
   - Global Traffic Manager configured  

3. **Testing**  
   - Demonstrate access from multiple regions  
   - Refresh same browser tab to show Round Robin distribution  


---




