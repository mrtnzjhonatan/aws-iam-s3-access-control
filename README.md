# AWS IAM Implementation – Secure S3 Access Control

## Overview

This project demonstrates how to implement AWS Identity and Access Management (IAM) to securely control access to an S3 bucket.

IAM is a core AWS security service used to define who can access resources and what actions they can perform. This lab focuses on applying least privilege principles by creating users, policies, and groups to manage access to cloud resources.

---

## Objectives

- Create an S3 bucket for resource storage
- Configure IAM users for controlled access
- Create and assign IAM policies
- Implement group-based access control
- Enforce least privilege

---

## Architecture

This setup includes:

- Amazon S3 bucket
- IAM User (Web Admin)
- IAM Policy (S3 access control)
- IAM Group (permission management)

---

## Implementation Steps

### 1. Create S3 Bucket

An S3 bucket was created to store assets and serve as the protected resource.

![S3 Bucket](./bucket_create.png)

---

### 2. Create IAM User

A dedicated IAM user was created for administrative access.

![IAM User](./usercreate.png)

---

### 3. Create IAM Policy

A custom IAM policy was created to allow controlled access to the S3 bucket.

![IAM Policy](./policycreate.png)

---

### 4. Create Group and Assign Permissions

A group was created and the IAM policy was attached. The user was then added to the group.

![IAM Group](./groupcreate.png)

---

## Key Concepts Demonstrated

- Identity and Access Management (IAM)
- Principle of Least Privilege
- Role-Based Access Control (RBAC)
- Cloud Security Best Practices
- AWS S3 Security

---

## Security Impact

Improper IAM configuration can lead to:

- Unauthorized data access
- Privilege escalation
- Data exposure

This lab demonstrates how structured IAM design reduces risk.

---

## Summary

In this project we:

- Created an S3 bucket
- Configured an IAM user
- Built a custom IAM policy
- Implemented group-based access control

This setup ensures secure and controlled access to cloud resources.

---

## Documentation

Full walkthrough available here:

[View Full Lab](./Implementing-AWS-IAM.pdf)

---

## Skills Demonstrated

- AWS IAM
- AWS S3
- Cloud Security
- Access Control
- Security Policy Design
