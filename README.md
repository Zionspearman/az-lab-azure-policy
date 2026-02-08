# Manage Governance via Azure Policy

This repository supports my video tutorial on implementing governance in Azure using Azure Policy and resource locks.  
📺 [Watch the lab video on YouTube](https://youtu.be/uuoln-7hNxw)

---

## 🔍 Lab Overview

In this lab, you’ll learn how to:
- Apply and enforce resource tags using Azure Policy
- Remediate non-compliant resources with policy assignments
- Use resource locks to protect critical resources from modification or deletion

These steps help enforce consistency, compliance, and control in growing Azure environments.

---

## 🧪 Lab Scenario

Your organization needs better visibility and control of its Azure resources. You’ve been tasked with:
- Enforcing tags (like Cost Center) to support audits and reporting
- Ensuring new and existing resources comply with tagging policy
- Preventing accidental deletions with resource locks

---

## 🛠️ Key Tasks

### ✅ Task 1: Assign Tags via the Azure Portal
- Create a resource group (`az104-rg2`)
- Add a tag: `Cost Center = 000`

### ✅ Task 2: Enforce Tagging Using Azure Policy
- Assign the built-in policy: **Require a tag and its value on resources**
- Scope the policy to the resource group
- Verify enforcement by trying to create a resource without the tag

### ✅ Task 3: Remediate Tagging with Policy
- Use **Inherit a tag from the resource group if missing** policy
- Enable a remediation task to update existing resources
- Confirm that new resources inherit the tag automatically

### ✅ Task 4: Configure and Test Resource Locks
- Apply a **Delete lock** on the resource group
- Attempt to delete the resource group and confirm failure
- Understand how locks override RBAC permissions

---

## 📁 Suggested Files
- `azure-policy-require-tag.json`: Example custom policy definition (optional)
- `lab-guide.md`: Full lab steps for offline use
- `screenshots/`: Portal visuals showing tagging, lock behavior, and policy error

---

## 🔗 Learn More
- [Azure Policy Documentation](https://learn.microsoft.com/en-us/azure/governance/policy/overview)
- [Resource Tagging](https://learn.microsoft.com/en-us/azure/azure-resource-manager/management/tag-resources)
- [Azure Resource Locks](https://learn.microsoft.com/en-us/azure/azure-resource-manager/management/lock-resources)
- [Difference between Azure RBAC and Policy](https://learn.microsoft.com/en-us/azure/role-based-access-control/overview)

---

## 🧵 Tags
`#Azure` `#Governance` `#AzurePolicy` `#ResourceLocks` `#CloudCompliance` `#AzureLabs`

---

**Created by:** [Zion Spearman]  
Use this repository to follow along with the lab video and apply governance best practices in your own Azure environment.
