# Terraform Module vs Static Code – Comparison Document

---

## Document Information

| Author | Created On | Version | Last Updated By | Reviewer L0 | Reviewer L1 | Reviewer L2 |
|--------|------------|---------|----------------|------------|------------|------------|
| Abhinav Tiwari | 20-03-2026 | v1.0 | Abhinav Tiwari | Nikita Joshi | Prashant | Piyush Upadhayay |

---

## Table of Contents

1. [Introduction](#1-introduction)
2. [What is Static Terraform Code?](#2-what-is-static-terraform-code)
3. [What is a Terraform Module?](#3-what-is-a-terraform-module)
4. [Why Use Modules Over Static Code?](#4-why-use-modules-over-static-code)
5. [Comparison](#5-comparison)
6. [Use Cases](#6-use-cases)
7. [Best Practices](#7-best-practices)
8. [Conclusion](#8-conclusion)
9. [Contact Information](#9-contact-information)
10. [References](#10-references)

---

## 1. Introduction

This document provides a detailed comparison between **Terraform Modules**
and **Static Terraform Code** as infrastructure provisioning approaches.
It covers key differences in terms of reusability, maintainability, use
cases, and best practices to guide appropriate usage in projects.

---

## 2. What is Static Terraform Code?

Static Terraform code is a **direct, hardcoded infrastructure definition**
written for a specific use case without any abstraction or reusability.

### Key Characteristics

| Feature | Description |
|---------|-------------|
| **Hardcoded Values** | Values like region, instance type directly written |
| **Single Use** | Written for one specific environment or project |
| **No Abstraction** | All resources defined directly in one place |
| **Simple Structure** | Easy to understand for small projects |

### Example
```hcl
resource "aws_instance" "web" {
  ami           = "ami-0c55b159cbfafe1f0"
  instance_type = "t2.micro"
  tags = {
    Name = "web-server"
  }
}
```

---

## 3. What is a Terraform Module?

A Terraform Module is a **reusable, self-contained package** of Terraform
configurations that can be called multiple times with different inputs.

### Key Characteristics

| Feature | Description |
|---------|-------------|
| **Reusable** | Write once, use multiple times |
| **Parameterized** | Accepts variables as inputs |
| **Encapsulated** | Logic hidden inside module |
| **Shareable** | Can be shared across teams and projects |

### Example
```hcl
module "web_server" {
  source        = "./modules/ec2"
  ami           = "ami-0c55b159cbfafe1f0"
  instance_type = "t2.micro"
  name          = "web-server"
}
```

---

## 4. Why Use Modules Over Static Code?

| Reason | Description |
|--------|-------------|
| **Reusability** | Same module used for dev, staging, production |
| **Maintainability** | Change once — reflects everywhere |
| **Consistency** | Same standard across all environments |
| **Team Collaboration** | Teams share and reuse modules |
| **Reduced Duplication** | No copy-paste of same code |

---

## 5. Comparison

| Feature | Static Code | Terraform Module |
|---------|-------------|-----------------|
| **Reusability** | ❌ Not reusable | ✅ Highly reusable |
| **Maintainability** | ❌ Change needed everywhere | ✅ Change once, applies everywhere |
| **Scalability** | ❌ Hard to scale | ✅ Easy to scale |
| **Consistency** | ❌ Prone to inconsistency | ✅ Consistent across environments |
| **Complexity** | ✅ Simple for small projects | ❌ Initial setup required |
| **Best For** | Small/one-time projects | Enterprise/multi-env projects |
| **Code Duplication** | ❌ High | ✅ Minimal |
| **Team Sharing** | ❌ Difficult | ✅ Easy |

---

## 6. Use Cases

### When to Use Static Code

| Use Case | Reason |
|----------|--------|
| **Quick POC** | Fast setup, no overhead |
| **One-time setup** | Not needed again |
| **Learning/Testing** | Simple to understand |

### When to Use Modules

| Use Case | Reason |
|----------|--------|
| **Multi-environment** | Dev, Staging, Prod — same module |
| **Enterprise projects** | Consistency across teams |
| **Repeated infrastructure** | Multiple VPCs, EC2s, S3 buckets |
| **Team collaboration** | Shared module registry |

---

## 7. Best Practices

| # | Practice | Description |
|---|----------|-------------|
| 1 | **Use modules for repeated resources** | Avoid copy-paste infrastructure |
| 2 | **Keep modules small and focused** | One module = one responsibility |
| 3 | **Use variables and outputs** | Make modules flexible and reusable |
| 4 | **Version your modules** | Pin module versions for stability |
| 5 | **Use static code for POCs** | Quick testing without overhead |
| 6 | **Document module inputs/outputs** | Clear README for each module |

---

## 8. Conclusion

Both Static Terraform Code and Terraform Modules serve different purposes
in infrastructure management. Static code is suitable for simple, one-time,
or experimental setups due to its simplicity and quick implementation.
Terraform Modules are recommended for enterprise-grade, multi-environment
projects as they provide reusability, maintainability, and consistency
across infrastructure. Following best practices such as versioning,
parameterization, and single responsibility ensures effective Terraform
usage in any project.

---

## 9. Contact Information

| Name | Email |
|------|-------|
| Abhinav Tiwari | abhinav.tiwari.snaatak@mygurukulam.co |

---

## 10. References

| Description | Link |
|------------|------|
| Terraform Official Docs | https://developer.hashicorp.com/terraform |
| Terraform Modules Guide | https://developer.hashicorp.com/terraform/language/modules |
| Terraform Best Practices | https://developer.hashicorp.com/terraform/cloud-docs/recommended-practices |
