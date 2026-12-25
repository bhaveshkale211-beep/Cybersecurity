# Assignment 01: Cloud Service Models and Shared Responsibility

This assignment breaks down the three core cloud service models—**IaaS**, **PaaS**, and **SaaS**—compares how security duties are split between the cloud provider and customer under the **Shared Responsibility Model**, and identifies which model fits best as a starting point for an educational institution.

## Objective

- Understand and compare Infrastructure as a Service (IaaS), Platform as a Service (PaaS), and Software as a Service (SaaS).
- Examine provider vs. customer security duties under the Shared Responsibility Model.
- Recommend the most suitable cloud model for an educational institution.

## Cloud Service Models

### 1. Infrastructure as a Service (IaaS)

IaaS delivers virtualized compute, storage, and networking over the internet. The provider handles physical data centres, servers, and the virtualization layer, while the customer manages the OS, installed apps, configurations, and data.

- Gives high control and flexibility over computing resources.
- Places OS patching, app configuration, and most security settings on the customer.
- Fits when an institution needs customized servers or tight control over its environment.

**Examples:**

Amazon EC2:

![Amazon EC2 instance dashboard](./screenshots/01-iaas-amazon-ec2.png)

Microsoft Azure Virtual Machine:

![Microsoft Azure Virtual Machine insights](./screenshots/02-iaas-azure-virtual-machine.png)

### 2. Platform as a Service (PaaS)

PaaS offers a managed environment for building, testing, and deploying apps. The provider runs the infrastructure, OS, and runtime, so the customer focuses on application code, configuration, and data.

- Cuts down the overhead of patching servers and operating systems.
- Lets developers focus on building and maintaining applications.
- Useful for developing custom student portals or learning apps.

**Examples:**

Google App Engine:

![Google App Engine dashboard](./screenshots/03-paas-google-app-engine.png)

Azure App Service:

![Azure App Service portal](./screenshots/04-paas-azure-app-service.png)

### 3. Software as a Service (SaaS)

SaaS delivers ready-to-use software over the internet, usually through a browser or mobile app. The provider manages infrastructure, platform, and application, while the customer manages users, permissions, settings, and institutional data.

- Requires minimal infrastructure management.
- Accessible from anywhere with an internet connection.
- Well-suited for email, video meetings, document collaboration, and LMS platforms.

**Examples:**

Google Workspace for Education:

![Google Workspace for Education overview](./screenshots/05-saas-google-workspace-education.png)

Microsoft 365 Education:

![Microsoft 365 Education overview](./screenshots/06-saas-microsoft-365-education.png)

## Comparison of IaaS, PaaS, and SaaS

| Feature | IaaS | PaaS | SaaS |
|---|---|---|---|
| **Infrastructure** | Provider | Provider | Provider |
| **Operating system** | Customer | Provider | Provider |
| **Runtime / platform** | Customer | Provider | Provider |
| **Applications** | Customer | Customer | Provider |
| **Data and access** | Customer | Customer | Customer responsibility remains |
| **Customer control** | High | Medium | Lower |
| **Management effort** | High | Medium | Low |

## Shared Responsibility Model

In short: the provider secures **the cloud itself**, while the customer secures **what runs and lives in the cloud**. The exact boundary shifts depending on whether the organization uses IaaS, PaaS, or SaaS.

### Cloud Provider Responsibilities
1. Physical security of data centres, buildings, and hardware facilities.
2. Maintenance and protection of physical servers, storage, and networking gear.
3. Security of the underlying cloud infrastructure and virtualization layer.
4. Platform availability, resilience, and maintenance.
5. Providing security capabilities such as encryption options, logging, and access controls.

### Customer Responsibilities
1. Managing user accounts, roles, and access permissions.
2. Protecting passwords and enabling multi-factor authentication (MFA) where available.
3. Classifying and protecting sensitive student, staff, and institutional data.
4. Configuring cloud services securely and avoiding unintended public exposure.
5. Securing OS and applications wherever those layers are customer-managed.
6. Following institutional policies and applicable data-protection requirements.

### Responsibility Comparison

| Security Area | Cloud Provider | Customer |
|---|---|---|
| **Physical data-centre security** | Responsible | Not normally responsible |
| **Physical hardware maintenance** | Responsible | Not normally responsible |
| **Cloud infrastructure** | Responsible | Uses and securely configures available services |
| **User accounts and permissions** | Provides tools | Responsible for managing users and permissions |
| **Institutional data** | Provides protection capabilities | Responsible for classification, access, and appropriate use |
| **Operating system and applications** | Depends on service model | Depends on service model |

## Most Suitable Model for an Educational Institution

**SaaS** is generally the best starting point for an educational institution because it provides ready-to-use tools with low maintenance overhead.

- **Cost-effective:** Avoids buying and maintaining on-premises servers for everyday apps.
- **Easy accessibility:** Students and faculty can reach approved services remotely.
- **Less maintenance:** Updates and underlying infrastructure are handled by the provider.
- **Collaboration:** Built for shared docs, email, video meetings, and group work.
- **Scalability:** User accounts can be added or removed as enrollment changes.

Common setups pair **Google Workspace for Education** or **Microsoft 365 Education** with a cloud-based Learning Management System (LMS). As needs grow, institutions can adopt a hybrid mix—adding **IaaS** for specialized servers or **PaaS** for custom student portals and apps.

## Takeaways

- IaaS maximizes control, PaaS streamlines app deployment, and SaaS minimizes operational overhead.
- Moving to the cloud never removes security responsibility: even on SaaS, access controls, MFA, backups, and data protection still sit with the institution.
