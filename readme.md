# Reference

This Setup is based on [AWS EKS Workshop](https://www.eksworkshop.com/)

## Setup Terraform

```sh
terraform plan

terraform apply
```

### Introduction

```sh
 kubectl apply -k manifests/base-application/
```

### Fundamentals

This section covers fundamental tasks in working with EKS including:

- Expose the sample application so we can access it over the public Internet
- Configure the worker nodes within the managed node group that power the EKS cluster
- Enable and re-deploy an application using Fargate
- Configure EBS, EFS and FSxN for stateful applications
