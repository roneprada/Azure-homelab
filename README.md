# Azure Home Lab — Terraform IaC Project

## Overview
Personal cloud home lab built with Terraform and Microsoft Azure. 
This project documents my journey building real cloud infrastructure 
using Infrastructure as Code (IaC) principles.

## What I Built
- Deployed an Azure Resource Group (homelab-rg) in East US
- Configured HCP Terraform for remote state management
- Created a Service Principal for secure Terraform authentication
- Established CI/CD-ready IaC workflow using Terraform CLI

## Tools & Technologies
- Terraform v1.14.7
- Azure CLI v2.84.0
- HCP Terraform (remote backend)
- Microsoft Azure (Pay-As-You-Go)
- Entra ID — Service Principal authentication

## Project Structure
azure-homelab/
├── main.tf          # Main Terraform configuration
└── .terraform.lock.hcl  # Provider dependency lock file

## What's Coming Next
- Azure Virtual Network and Subnet
- Network Security Groups
- Azure VM deployment
- Entra ID configuration
- Full segmented lab network

## Purpose
Building toward AZ-500 (Azure Security Engineer) certification 
and cloud security roles. All infrastructure is deployed and 
destroyed per session to practice real IaC workflows.
