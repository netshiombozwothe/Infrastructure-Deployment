# Azure Infrastructure Deployment using Terraform

## 1. Project Overview

This project demonstrates the deployment of Azure infrastructure using Terraform (Infrastructure as Code).

The objective was to provision and configure an Azure environment consisting of two Windows Virtual Machines, a Virtual Network, multiple subnets, Network Interfaces, and Network Security Groups.

Terraform was used to automate the infrastructure provisioning process, reducing the need to manually create individual Azure resources through the Azure Portal.

## 2. Project Objectives

- Deploy Azure infrastructure using Terraform.
- Understand Infrastructure as Code (IaC).
- Configure Azure Virtual Networks and subnets.
- Allocate static private IP addresses to virtual machines.
- Deploy Windows Server 2022 virtual machines.
- Create and associate Network Security Groups.
- Understand Terraform resource dependencies and lifecycle management.

## 3. Technologies Used

| Technology | Purpose |
|---|---|
| Microsoft Azure | Cloud infrastructure |
| Terraform | Infrastructure provisioning |
| AzureRM Provider | Terraform integration with Azure |
| Windows Server 2022 | Virtual machine operating system |
| Azure Networking | Network infrastructure |

## 4. Infrastructure Architecture

The project deploys the following resources:

| Resource | Configuration |
|---|---|
| Resource Group | rg1 |
| Location | South Africa North |
| Virtual Network | vnet1 |
| VNet Address Space | 10.0.0.0/24 |
| Subnet 1 | 10.0.0.0/26 |
| Subnet 2 | 10.0.0.128/26 |
| Network Security Groups | nsg1, nsg2 |
| Network Interfaces | nic1, nic2 |
| Virtual Machines | vm1, vm2 |
| Operating System | Windows Server 2022 |
| Private IP - VM1 | 10.0.0.40 |
| Private IP - VM2 | 10.0.0.140 |

## 5. Deployment Process

The infrastructure was provisioned using Terraform.

The general deployment workflow:

1. Configure the AzureRM provider.
2. Define the required Azure resources.
3. Configure the virtual network and subnets.
4. Create Network Security Groups.
5. Deploy network interfaces and assign static private IP addresses.
6. Provision Windows virtual machines.
7. Associate the Network Security Groups with their respective network resources.
8. Validate the deployed infrastructure.

## 6. Key Concepts Demonstrated

- Infrastructure as Code (IaC).
- Terraform resource declarations.
- Terraform variables and sensitive values.
- Resource dependencies and references.
- Azure Virtual Networking.
- Subnet addressing and IP allocation.
- Static private IP configuration.
- Network Security Group associations.
- Terraform lifecycle management using prevent_destroy.

## 7. Project Screenshots

Screenshots demonstrating the deployed infrastructure will be included here.

Suggested evidence:
- Azure Resource Groups.
- Virtual Network and subnet configuration.
- Network Security Groups.
- Network Interface IP configurations.
- Virtual Machines and their deployment status.

## 8. Lessons Learned

This project provided practical experience in provisioning Azure infrastructure through Terraform and understanding how different Azure resources depend on one another.

It also strengthened my understanding of Azure networking, private IP allocation, subnet configuration, and Infrastructure as Code.

## 9. Future Improvements

- Implement Terraform modules.
- Introduce reusable variables and outputs.
- Improve state management using remote Terraform state.
- Configure NSG rules through Terraform.
- Implement more advanced network security configurations.
- Integrate Terraform with an automated CI/CD pipeline.

## 10. Disclaimer

This project was developed for learning and portfolio demonstration purposes. Infrastructure should be reviewed for security, availability, and cost implications before being used in production.
