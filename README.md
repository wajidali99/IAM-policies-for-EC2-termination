# AWS IAM Policy Evaluation – EC2 Instance Termination

## 📌 Project Overview

This project demonstrates how AWS Identity and Access Management (IAM) policies control permissions for terminating Amazon EC2 instances.

The practical focuses on creating Allow and Deny IAM policies, attaching them to an IAM user (SanaLab), and testing permission behavior using the AWS IAM Policy Simulator.

The objective is to understand how AWS evaluates permissions when multiple policies are applied to the same user.

## 🎯 Objectives

- Create an IAM policy that allows EC2 instance termination.
- Create an IAM policy that explicitly denies EC2 instance termination.
- Attach policies to an IAM user.
- Test permissions using AWS IAM Policy Simulator.
- Understand Allow, Explicit Deny, and Implicit Deny.
- Learn how IAM evaluates multiple policies and resource-specific permissions.

## 🛠️ AWS Services & Tools Used

- **AWS IAM:** Identity and Access Management
- **Amazon EC2:** Elastic Compute Cloud
- **IAM Policy Simulator:** Permission testing and evaluation
- **JSON:** IAM policy definition

## 🏗️ AWS Environment

| Configuration | Details |
|---|---|
| AWS Region | ap-south-1 (Mumbai) |
| IAM User | SanaLab |
| AWS Service | EC2 |
| Action | ec2:TerminateInstances |
| Instance A | i-0172d3a742aa2283b |
| Instance B | i-04ee9ec3ee03cfe36a |

## 🔐 IAM Policies

### 1. Allow Terminate Instances

This policy grants permission to terminate the specified EC2 instances.

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "Statement1",
      "Effect": "Allow",
      "Action": "ec2:TerminateInstances",
      "Resource": [
        "arn:aws:ec2:ap-south-1:212199569712:instance/i-04ee9ec3ee03cfe36a",
        "arn:aws:ec2:ap-south-1:212199569712:instance/i-0172d3a742aa2283b"
      ]
    }
  ]
}
```

### 2. Deny Terminate Instances

This policy explicitly denies permission to terminate the specified EC2 instances.

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "Statement1",
      "Effect": "Deny",
      "Action": "ec2:TerminateInstances",
      "Resource": [
        "arn:aws:ec2:ap-south-1:212199569712:instance/i-04ee9ec3ee03cfe36a",
        "arn:aws:ec2:ap-south-1:212199569712:instance/i-0172d3a742aa2283b"
      ]
    }
  ]
}
```

## 🧪 Policy Simulation & Test Results

The AWS IAM Policy Simulator was used to test different permission scenarios without actually terminating EC2 instances.

| Test | Policies Applied | Instance | Expected Result | Simulator Result |
|---|---|---|---|---|
| Run 1 | Allow Only | A | Allowed | Allowed |
| Run 2 | Allow + Deny | A | Explicitly Denied | Explicitly Denied |
| Run 3 | Allow + Deny | B | Explicitly Denied | Explicitly Denied |

## 📚 Key Learnings

### 1. Allow
An Allow statement grants permission to perform a specified action on a specified resource.

### 2. Explicit Deny
An explicit Deny overrides any Allow permission. Even if another policy allows an action, an applicable explicit Deny prevents it.

### 3. Implicit Deny
If no applicable policy explicitly allows an action, AWS denies the request by default.

### 4. IAM Policy Evaluation
- Explicit Deny takes precedence over Allow.
- Policy statement order does not change the evaluation result.
- Resource-level permissions determine which resources an action can affect.

## 💡 Important Observation

During the practical, I learned that AWS IAM evaluates permissions based on the action, resource, and applicable policy statements rather than simply checking whether an Allow policy is attached.

This practical helped me understand how to control access to AWS resources securely.

## 👨‍💻 Author

**Wajid Ali Khan**

AWS Solutions Architect – Practical Assignment

**Instructor:** Ali Mansur

## 📌 Conclusion

This project demonstrates the fundamentals of AWS IAM permission management through EC2 termination scenarios. It provides practical experience in writing JSON policies, managing user permissions, and understanding AWS authorization behavior using the IAM Policy Simulator.

**Note:** All permission tests were performed using the IAM Policy Simulator. No EC2 instances were terminated as part of the simulation.
