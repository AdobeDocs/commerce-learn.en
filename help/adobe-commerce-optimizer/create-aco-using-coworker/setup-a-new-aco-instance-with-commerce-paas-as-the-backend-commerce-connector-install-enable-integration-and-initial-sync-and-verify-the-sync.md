---
title: Install the Commerce Optimizer connector and verify sync
description: Use Adobe CX Enterprise Coworker to install the Commerce Optimizer connector on Commerce PaaS, enable the integration, and verify the initial catalog sync.
feature:
  - Paas
  - Install
  - Integration
  - Catalog Management
topic: Commerce
role: Admin, User
level: Intermediate
doc-type: Technical Video
duration: 328
last-substantial-update: 2026-12-14
jira: KT-23401
product_v2:
  - id: cdf0c6dd-1717-4e20-9530-a24eee57088b
    internal-label: Commerce on Cloud
  - id: d0a3eab4-7b10-4d96-a71e-6c0f8e7b7c87
    internal-label: CX Enterprise
  - id: eadea719-cf89-469b-a6fd-a236a7138047
    internal-label: Commerce
  - id: ef0c45ae-6bee-4821-a65e-e1e118e8a01c
    internal-label: Commerce Optimizer
  - id: fdae8433-07cd-42e7-acce-738afe63f6bb
    internal-label: Coworker
feature_v2:
  - id: 00451af3-7b97-5414-9992-3a6c269e413f
    internal-label: Paas
  - id: 5a951749-fac9-5bc7-9a98-ebe4ff066437
    internal-label: Cloud
  - id: 6388cf7b-8a81-5248-a1e4-7bb57bbe250f
    internal-label: Install
  - id: bcd8874c-7b93-5596-bdaa-22660e84df14
    internal-label: Deploy
  - id: c18ed297-2187-4aec-affb-9d9654eca6fc
    internal-label: Catalog management
  - id: cc04bd17-78d5-5120-8c3d-1b8a57e49280
    internal-label: Integration
topic_v2:
  - id: b5ce8718-c3af-4fdb-a1a9-fca32f83a87c
    internal-label: Implementation
TQID: https://experienceleague.adobe.com/nryhlpvV5S1RIrVY2wpG7i0vNmt0EMwCsN0IFEX6sC4
---
# Install the Commerce Optimizer connector and verify sync

Learn how Adobe CX Enterprise Coworker guides you through installing the Adobe Commerce Optimizer connector on Adobe Commerce on cloud infrastructure (PaaS), enabling the integration, and verifying the initial catalog sync. This session continues the series after gathering the connection details and API credentials.

## Who is this video for?

* Adobe Commerce administrators
* Users setting up a Coworker-assisted Commerce Optimizer integration with a Commerce backend

## Video content

* Use Coworker's Composer command and Copilot in VS Code to install the connector, validate the local changes, and deploy them to the Commerce Cloud environment.
* Enable the integration with `bin/magento aco:config:init`, using the organization ID, tenant ID, client ID, and client secret gathered for the connection. The tenant ID is the Commerce Optimizer Instance ID.
* Verify the initial sync in **System > Data Transfer > Data Feed Sync Status** in the Commerce Admin and **Data Sync** in Commerce Optimizer.

Keep API credentials private, especially the client secret. This connector walkthrough applies to Adobe Commerce cloud or self-hosted Commerce backends; skip it if you use a different commerce backend.

With the connector installed and catalog sync verified, return to Coworker for the next step in the implementation.

>[!VIDEO](https://video.tv.adobe.com/v/3510539?learn=on)
