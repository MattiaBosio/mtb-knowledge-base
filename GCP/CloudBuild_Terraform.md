# Managing Iac with Terraform, Cloud Build and GitOps

This guide explains how to manage infrastructure as code (IaC) with [Terraform](../IaC/Terraform.md) and Cloud Build using the popular GitOps methodology. The term GitOps refers to the concept of using a Git repository to store the desired environment state.
In this guide, we'll use Cloud Build (a GCP CI service) to automatically apply Terraform manifests to your environment. 

## Example Settings
To demonstrate how this tutorial applies GitOps practices for managing Terraform executions, consider the following architecture diagram. Note that it uses GitHub branches—dev and prod—to represent actual environments. These environments are defined by Virtual Private Cloud (VPC) networks—dev and prod, respectively—into a Google Cloud project.

![alt text](https://docs.cloud.google.com/static/docs/terraform/images/managing-infrastructure-as-code-infrastructure.svg)

The process starts when you push Terraform code to either the dev or prod branch. In this scenario, Cloud Build triggers and then applies Terraform manifests to achieve the state you want in the respective environment. On the other hand, when you push Terraform code to any other branch—for example, to a feature branch—Cloud Build runs to execute `terraform plan`, but nothing is applied to any environment.