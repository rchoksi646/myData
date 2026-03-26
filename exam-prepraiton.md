🧭 1. Cloud Concepts (24%)

###### What is Cloud Computing?

**Cloud** Computing is the delivery of computing services—like **servers, storage, databases, networking, software, analytics**, and intelligence—over the internet (“the cloud”) to offer faster innovation, flexible resources, and economies of scale.





🌥️ **Key Characteristics of Cloud Computing**

On-Demand Self-Service, Broad Network Access, Resource Pooling, Rapid Elasticity, Measured Service



###### AWS (Amazon Web Services) leading cloud provider.

Infrastructure as a Service (**IaaS**): EC2, S3, VPC

Platform as a Service (**PaaS**): Elastic Beanstalk

Software as a Service (**SaaS**): AWS Managed Services





to manage Applications and Data - use Paas

AWS Regions are composed of? - three or more availability zone

=========================================



###### Benefits of Cloud



Cost Efficiency - **Pay-as-you-go pricing**: You only pay for what you use.

 Cloud computing eliminates the need for large upfront investments in hardware and infrastructure. You pay only for what you use. - **Amazon S3**



Agility - Cloud platforms allow you to quickly develop, test, and deploy applications, enabling faster innovation. - **AWS Lambda**



Elasticity - automatically scale up or down based on demand - Auto Scaling in AWS adjusts the number of **EC2** instances based on traffic.

Global Reach - AWS have data centers around the world, -  **Amazon CloudFront**

Security **-** security features and compliance certifications to protect data and applications.- **AWS IAM**

Reliability- Data backup and disaster recovery options. **- Amazon RDS**



===============================

Cloud Deployment Models: Public, Private, Hybrid

-Public Cloud

A cloud infrastructure that is owned and operated by a third-party cloud service provider (like AWS), and resources are shared among multiple tenants.

Scalable, Cost-effective, No infrastructure management, Accessible over the internet

Amazon EC2, S3, Lambda — all are public cloud services.



-Private Cloud

A cloud infrastructure dedicated to a single organization. It can be hosted on-premises or by a third-party provider.

AWS Outposts — brings AWS services to your on-premises data center.



-Hybrid Cloud

A combination of public and private clouds, allowing data and applications to be shared between them.



===================================

AWS Global Infrastructure: Regions, Availability Zones, Edge Locations



**Region**: A geographic area with multiple data centers (Availability Zones).

**Availability Zone (AZ):** Isolated data center within a region for high availability.

**Edge Location:** Content delivery point for low-latency access via CloudFront.

**Local Zone:** Extension of a region for ultra-low latency near users.

**Wavelength Zone:** AWS infrastructure inside telecom networks for 5G apps.

**Outposts:** AWS hardware deployed on-premises for hybrid cloud setups.



===================================

Cloud Economics: CapEx vs OpEx, scalability, elasticity

 Cloud Economics concepts, especially focusing on

CapEx (Capital Expenditure - Buying servers, data centers, networking equipment) vs OpEx(Operational Expenditure -  EC2, S3, Lambda),

scalability (ability to increase or decrease resources to meet demand),

elasticity (automatically adjust resources to match workload demands)



==============================================================



🔐 2. Security and Compliance (30%)

**AWS Shared Responsibility Model**

The AWS Shared Responsibility Model is a framework that defines how **security and compliance responsibilities are divided between AWS and you** (the customer) when using cloud services.

**AWS Responsibility**

Physical servers, networking, storage, data centers

AWS services like EC2, S3, RDS

Protecting infrastructure from unauthorized access

AWS IAM infrastructure

For managed services only (e.g., RDS)



**Customer (Security in the Cloud)**

Configuration of those services

Encrypting and managing your data

Creating IAM users, roles, policies

For EC2 and other IaaS services, you manage OS and apps



=================================================



Identity and Access Management (IAM) - free service



AWS Identity and Access Management (IAM) is a service that enables you to:



**Manage users and their permissions**

**Control access to AWS services and resources**

**Secure your AWS environment**



**🔒 Security Features**

**Multi-Factor Authentication (MFA):** Adds an extra layer of security.

**Password Policies:** Enforce complexity and rotation.

**Access Analyzer:** Identifies resources shared with external entities.

**Least Privilege Principle:** Grant only the permissions needed.



IAM is a **global service**—it does not depend on regions.



way of accessing AWS IAM

AWS management console, AWS CLI (to automate process CLI is usefull), AWS SDK \& APIS, coludshell

 

Never share access key for CLI/SDK

================================================

AWS Security Services: Shield, WAF, GuardDuty, CloudTrail

**AWS Shield**

Protects against **DDoS (Distributed Denial of Service) attacks**.

Shield Standard: Automatically included at no extra cost; protects against common DDoS attacks.

Shield Advanced: Offers enhanced protection, real-time metrics, and 24/7 access to the AWS DDoS Response Team (DRT).

Use Case: Ideal for public-facing applications like websites or APIs hosted on services like Amazon CloudFront, Elastic Load Balancing, or Route 53.



**AWS WAF (Web Application Firewall)**

Protects web applications from **common web exploits** (e.g., SQL injection, XSS).

Features:

**Customizable rules** to allow/block traffic based on IP, headers, URI strings, etc.

**Managed rule groups** for quick setup.

Integration with CloudFront, ALB, API Gateway, and App Runner.

Use Case: Helps prevent malicious traffic from reaching your application layer.



**Amazon Guard Duty**

Provides **intelligent threat detection** using machine learning and AWS logs

Monitors:

VPC Flow Logs

AWS CloudTrail event logs

DNS logs

Use Case: Continuous security monitoring and alerting for AWS accounts and workloads.



**AWS CloudTrail**

Enables **governance, compliance, and auditing** by logging all API calls and account activity.

Tracks:

Who did what, when, and from where.

Actions taken via AWS Management Console, SDKs, CLI, and other AWS services.

Use Case: Crucial for forensic analysis, security auditing, and compliance reporting.



**How They Work Together**



Shield + WAF: Protect against external threats — DDoS and web exploits.

GuardDuty: Detects internal threats and anomalies.

CloudTrail: Logs all activity for investigation and compliance.



===========================================================

Encryption: At rest and in transit

2 ways for encryption.



**Encryption at Rest in AWS**

This protects data stored in AWS services like **S3, EBS, RDS, DynamoDB, etc.**



How it's done:

AWS uses AWS **Key Management Service (KMS)** to manage encryption keys.

You can use **AWS-managed keys, customer-managed keys, or bring your own keys (BYOK)**.



**Encryption in Transit in AWS**

This protects data as it moves between clients and AWS services or between AWS services themselves.



How it's done:

AWS uses **TLS (Transport Layer Security)** for secure communication.

Most AWS services support HTTPS endpoints.



==========================

AWS Compliance Programs: GDPR, HIPAA, ISO, SOC

AWS supports a wide range of global compliance standards to help organizations meet regulatory and industry requirements.

 

1\. **GDPR (General Data Protection Regulation)**

Focus: Protects personal data and privacy of EU citizens.



AWS Support:

Data encryption (at rest and in transit)

Data residency options (e.g., choosing EU regions)

IAM and access controls

AWS is a data processor; customers are data controllers.



**2. HIPAA (Health Insurance Portability and Accountability Act)**

Focus: Protects sensitive health information (PHI) - US region



AWS Support:

AWS signs a Business Associate Addendum (BAA) with customers.

HIPAA-eligible services include S3, EC2, RDS, Lambda, etc.

Customers must architect their workloads to meet HIPAA requirements.



**3. ISO Certifications**

ISO 27001, ISO 27017, ISO 27018 - global standards



AWS Support:

AWS is certified for all three.

Customers can build compliant systems using AWS services.



**4. SOC Reports (System and Organization Controls)Types:**



SOC 1: Financial reporting controls

SOC 2: Security, availability, confidentiality

SOC 3: Public summary of SOC 2



AWS Support:



Independent audits conducted regularly.

Reports available via AWS Artifact.





**Tools AWS Provides for Compliance**

AWS Artifact: Access compliance reports and agreements.

AWS Config \& CloudTrail: Monitor and audit resource configurations.

AWS IAM \& Organizations: Manage access and enforce policies.

AWS KMS: Manage encryption keys securely.

=========================

What is AWS Artifact?

AWS Artifact is a **self-service portal that provides on-demand access** to AWS’s security and compliance reports and agreements. It’s especially useful for organizations that need to demonstrate compliance with standards like ISO, SOC, GDPR, and HIPAA.



Features of AWS Artifact

Audit Reports, Agreements, Self-Service, Region-Specific Reports



Use Cases

Preparing for internal or external audits.

Verifying AWS compliance for regulated workloads

=====================================

⚙️ 3. Cloud Technology and Services (34%)

Compute: EC2, Lambda, Elastic Beanstalk, Lightsail



**Amazon EC2 (Elastic Compute Cloud)**



Amazon EC2 (Elastic Compute Cloud) is a core service in the Amazon Web Services (AWS) ecosystem that provides resizable compute capacity in the cloud.



Use Case: Full control over virtual servers.

Scenario: You need to run a custom backend with specific OS-level configurations or install third-party software.

Manual (you manage everything)

Pricing Model:Pay for instance uptime

Pros: Full control, scalable, supports auto-scaling and load balancing.

Cons: Requires manual setup, patching, and scaling.



**Instance Types**

General Purpose: Balanced compute, memory, and networking (e.g., T-series, M-series).

Compute Optimized: High CPU performance for compute-intensive applications (e.g., C-series).

Memory Optimized: High memory capacity for memory-intensive applications (e.g., R-series).

Storage Optimized: High I/O performance for storage-heavy applications (e.g., I-series, D-series).

GPU Instances: Optimized for graphics, ML, and deep learning (e.g., P-series, G-series).

High Performance Computing (HPC): For demanding compute workloads (e.g., HPC6id, C7g).



**Pricing Models**

**On-Demand:** Pay for compute capacity by the hour or second.

**Reserved Instances (RIs):** Commit to a term (1 or 3 years) for discounted pricing.

**Spot Instances:** Bid for unused capacity at lower prices, with possible termination.

**Dedicated Hosts:** Physical servers dedicated to your use, ideal for compliance or licensing reasons.



Key Components]

**Instances:** Virtual machines running on EC2. Various types optimize for different use cases (compute, memory, storage).

**Amazon Machine Images (AMI):** Pre-configured templates for creating EC2 instances, which include the OS and additional software.

**Elastic IP (EIP):** Static IPs associated with your AWS account, useful for maintaining a fixed IP for your instance.

**Security Groups:** Virtual firewalls that control inbound and outbound traffic to instances.

**Elastic Load Balancer (ELB):** Distributes incoming traffic across multiple EC2 instances for high availability.

**Auto Scaling:** Automatically adjusts the number of EC2 instances based on demand to maintain performance and save costs.



===========================



**AWS Lambda**

AWS Lambda is a powerful compute service that allows you to run code in response to events without provisioning or managing servers.

**Serverless:** No servers to manage. You only focus on writing and deploying the code.

**Event-Driven:** Lambda functions can be triggered by various AWS services, like S3, SNS, DynamoDB, API Gateway, and even custom events.

**Auto Scaling:** Lambda automatically scales to meet the demand, from a few requests per day to thousands per second.

**Pay-as-you-go:** You are charged only for the compute time that you use, which is measured in milliseconds.



Event Sources triggered by many AWS services : S3, DynamoDB, API Gateway,SNS (Simple Notification Service),CloudWatch



**Lambda Limits**

Memory: Lambda can allocate between **128 MB and 10 GB** of memory.



Timeout: The maximum execution timeout is **15 minutes.**



Package Size:

Deployment Package (including code and dependencies): **Up to 50 MB (if zipped) and 250 MB (if unzipped).**



Layer Size: Each layer can be up to **50 MB (zipped)**.

Concurrency: By default, AWS Lambda limits the concurrent executions to **1,000 per region** (this can be increased with a request to AWS support).



Use case: Optimize Cold Starts, Keep Function Small and Focused, Error Handling, Monitoring and Logging, Environment Variables, Versioning



==========================

Elastic Beanstalk

Elastic Beanstalk is a fully managed service by AWS that simplifies the deployment and scaling of web applications and services.

Elastic Beanstalk provides a **platform-as-a-service** (**PaaS**) for deploying applications

Elastic Beanstalk comes with built-in support for Auto Scaling,Scaling Strategies and load balancing

Elastic Beanstalk is a great choice for **developers who want to focus on code without managing the infrastructure complexities themselves.**



Key Features: Managed Infrastructure, Supports Multiple Languages, Auto Scaling, Monitoring and Logging, Customization,CI/CD Integration

===================================

Lightsail



Amazon Lightsail is a simplified cloud computing service from AWS, designed for users **who need a straightforward way to deploy and manage virtual private servers (VPS), databases, and networking resources.**



Amazon Lightsail is a **Platform as a Service (PaaS)** offering that provides **VPS hosting** and other cloud services in a user-friendly interface.



**features**:

**Pre-configured VPS:** Launch instances with OS-only or pre-installed apps (WordPress, Node.js, LAMP, etc.)

**Flat Pricing:** Monthly plans starting from $3.50.

**Networking:** Static IPs, DNS management, Load balancers (basic)

**Storage**: SSD-based block storage

**Databases**: Managed MySQL and PostgreSQL databases

**Containers**: Deploy containerized apps using Docker images, Integrated with Lightsail load balancers

**Monitoring**: Basic metrics (CPU, memory, networking), Alerts via email

**Scaling**: Manual or basic load balancing



**When to Use Lightsail**

Hosting websites (e.g., WordPress, static sites)

Small-scale web apps or APIs

Development and testing environments

Learning cloud infrastructure basics



**Quick Decision Guide**

Want minimal setup and fixed pricing? → Go with Lightsail

Want to focus on code, not infrastructure? → Use Elastic Beanstalk

Need full control and customization? → Choose EC2

Building serverless or microservices? → Opt for Lambda



===================================

**AWS Storage Services:** S3, EBS, Glacier, Storage Gateway

Amazon S3 (Simple Storage Service)



Use Case: Object storage for the web, backup, archiving, content distribution, etc.

**Storage Type: Object storage**

Amazon S3 is one of the most popular storage services in AWS, designed for storing and **retrieving any amount of data from anywhere**. It's highly durable, scalable, and designed for 99.999999999% durability over a year.



Use Cases:Data Lakes, Backup and Recovery, Web Hosting, Media Storage



**Architectural Considerations:**

Buckets: S3 stores data in "buckets", which are globally **unique namespaces**. Objects inside buckets are accessed via keys.

Events \& Notifications: S3 can trigger Lambda functions or send notifications through SNS or SQS for various events (object upload, delete, etc.).



===============================

**AWS Storage Services:** EBS

Amazon Elastic Block Store (EBS) is an AWS (Amazon Web Services) **storage service** designed to provide persistent block-level storage for EC2 (Elastic Compute Cloud) instances. It is commonly used to store data that requires frequent updates and is highly available, such as system files, databases, and application data.



What is Amazon EBS?

**Persistent Storage:** EBS provides persistent storage, meaning the data remains available even after the associated EC2 instance is stopped or terminated.

**Block Storage:** It offers block-level storage, which is like a virtual hard drive that can be attached to EC2 instances. This is different from object storage (like Amazon S3), where the storage is unstructured and file-based.

**Common Use Cases:** Databases, Enterprise applications, Virtual machines or container storage

=======================================

**AWS Storage Services:** Amazon S3 Glacier \& S3 Glacier Deep Archive

S3 Glacier and Glacier Deep Archive are low-cost storage classes for data that is rarely accessed and can tolerate retrieval delays (ranging from minutes to hours).



**Common Use Cases:** Long-term backup, Digital preservation and archival, Compliance with data retention regulations

**Key Features:** Low Cost, Retrieval Options, Data Integrity

=========================================================

**AWS Storage Services:** Amazon Elastic File System (EFS)

EFS is a **fully managed, scalable network file system designed** to be used with Amazon **EC2 instance**s. It provides a shared file system with NFS access, making it suitable for workloads that require a file system interface and shared access.



**Common Use Cases**: Content management systems (CMS), Big data and analytics processing, Web server farms and home directories

==================================================

**AWS Storage Services:** Amazon Storage Gateway

Amazon Storage Gateway is a hybrid cloud storage service that enables **on-premises applications** to seamlessly use AWS cloud storage.



**Common Use Cases: Hybrid cloud storage** for on-premises applications,Backup and archival solutions using AWS cloud storage,

Disaster recovery solutions

=========================================

**AWS networking services**

Amazon Virtual Private Cloud **(VPC)**

VPC is foundational for most AWS deployments. It lets developers isolate their **resources, control network traffic, and define IP address ranges**. VPC helps developers build secure and scalable cloud networks.



**Key Features for Developers:**



**Subnets: Split your resources** into different subnets based on security and traffic requirements (e.g., private subnets for databases, public subnets for web servers).



**Security Groups:** **Control access to resources** (like EC2 instances) using security groups, which act as virtual firewalls.



**Network ACLs:** Provide an additional layer of security at the subnet level, **controlling both inbound and outbound traffic.**



**VPC Peering:** Developers often need to **connect different environments** (e.g., dev and prod) within a region. VPC peering allows this.



**VPC Endpoints:** Secure connections to services like **S3 and DynamoDB without routing traffic over** the public internet.



**Common Use Case: Microservices Architecture:** Isolating different microservices into separate VPCs and controlling their communication securely using VPC Peering or Transit Gateway.



**========================================**

**Route 53:**

Route 53 is more than just DNS; it includes features for **domain registration, DNS routing, and health checking**, making it a versatile tool for managing how internet traffic is directed.



Named after **port 53**, which is used by DNS, Route 53 is a highly available and scalable **cloud DNS service**.



**Domain Registration, DNS Service (Hosted Zones), Health Checking and Monitoring.**



**Use Cases:** Multi-Region Failover Website, Latency-Based Routing for Global Users, Split Testing or Canary Deployment, Internal DNS for Microservices

**Service Type:** Scalable DNS and domain registration.



**Core Functions:**

**DNS**: Resolves domain names to IPs.

**Domain Registration**: Register and manage domains.

**Health Checks**: Monitor endpoint health and failover.

**Traffic Routing**: Advanced routing policies based on latency, geography, and health.



========================================

**Networking: CloudFront**

CloudFront is a key service within Amazon Web Services (AWS), designed to provide fast and secure delivery of content to users worldwide. It is a **Content Delivery Network (CDN)** service that leverages AWS's global infrastructure to **deliver data, videos, applications, and APIs with low latency and high transfer speeds.**



**How CloudFront Works: Origin, Distribution, Edge Location** (When a user requests content, CloudFront checks if the content is already cached at a nearby edge location.), **Delivery to End Users** (After the content is cached at the edge location, CloudFront delivers it to users with minimal latency)



CloudFront Use Cases: **Website Performance, Video Streaming, API Acceleration, Global Applications**

==========================================

Databases: RDS, DynamoDB, Redshift



**Amazon RDS (Relational Database Service)**



AWS RDS is a **managed relational database service** by Amazon Web Services. It simplifies the setup, operation, and scaling of relational databases in the cloud.

Instead of handling database software installation, patching, backups, or replication yourself, AWS RDS automates these operational tasks so you can focus on your applications.



**Specify storage type:** General Purpose (SSD), Provisioned IOPS (SSD), or Magnetic.



**Backup \& Recovery:** **Automated** backups stored in S3, enabled by default, Retention period configurable (0–35 days).



**Replication \& High Availability :** Multi-AZ replication uses synchronous replication to standby, Aurora uses distributed storage and automatically replicates six copies across three AZs.



**Supported Database Engines :** Amazon Aurora, MySQL, PostgreSQL, MariaDB, Oracle, Microsoft SQL Server



==============================================

**AWS DynamoDB**

Amazon DynamoDB is a fully managed **NoSQL** database service offered by AWS. DynamoDB is designed to handle **large-scale applications**, especially those that need to scale rapidly in terms of storage and throughput without the need to manage the underlying infrastructure.



Key Features of DynamoDB:

Fully Managed, Scalable, Low Latency, Managed Backups(35 days).

DynamoDB is a **key-value** and document store.



**Performance and Scalability:**

On-Demand Mode: DynamoDB **automatically adjusts** to your workload, charging based on the actual read and write requests rather than setting a fixed capacity.



DynamoDB’s on-demand scaling would help automatically adjust to these fluctuations.



**primary key in DynamoDB** - Partition Key, Composite Key



======================================

**Redshift -** Amazon Redshift is a fully managed **cloud data warehouse** service provided by AWS (Amazon Web Services). It's designed for **online analytical processing (OLAP)** and is optimized for large-scale data storage, querying, and analysis.



Redshift is a **Massively Parallel Processing (MPP)** database with a **shared-nothing architecture.**



\-**columner storage** of data (instead of row)

-pay only for what you use

-handle peta bytes data

-Massively Parallel Processing (MPP)

-Use cases: Reporting, dashboarding application, real time analytics



**Common Use Cases:** Business Intelligence (BI), Data Warehousing, Log and event analytics, ETL workloads, Machine learning data preparation

======================================

**AWS CloudWatch**

AWS CloudWatch is a **monitoring and observability service** provided by Amazon Web Services (AWS). It helps you collect, monitor, and analyze various metrics, logs, and events in your AWS environment. CloudWatch is used for tracking the performance of your AWS resources and applications in real time, enabling you to **detect anomalies, troubleshoot issues, and improve system performance**.



What CloudWatch Does



CloudWatch allows you to:

**Collect logs**, metrics, and events.

Monitor EC2 instances, Lambda functions, RDS databases, and other AWS services.

**Set alarms** to alert you when something goes wrong (e.g., high CPU usage).

**Visualize data** using dashboards and graphs.

Respond automatically to events with AWS Lambda or other actions.



===========================

**AWS CloudFormation**



We use AWS **CloudFormation primarily** because it provides several advantages for managing and automating infrastructure deployment in the cloud.



CloudFormation is commonly used:

CloudFormation enables **Infrastructure as Code (IaC)**, meaning you can define, provision, and manage your infrastructure using templates (written in **JSON or YAML).**



Automate the provisioning, Replicate environments, Version control



We use **AWS CloudFormation** because it provides an automated, repeatable, and consistent way to define and manage AWS resources, using infrastructure as code. This leads to improved productivity, reduced manual effort, better cost management, and less risk of human error.



**Infrastructure as Code (IaC), Consistency \& Reusability, Declarative Approach, Automation \& Efficiency, Version Control and Change Management, Cost Management \& Optimization, Cost Management \& Optimization, Dependency Management, Security \& Compliance, Easier Collaboration and Teamwork, Integration with Other AWS Services**





We use **AWS CloudFormation** because it provides an **automated, repeatable, and consistent** way to define and manage AWS resources, using infrastructure as code.

============================================================

**Trusted Advisor**

AWS Trusted Advisor is a service that helps you optimize your AWS infrastructure by providing real-time guidance to help you follow AWS best practices.



Main features and areas where Trusted Advisor.

1\. Cost Optimization (Underutilized resources, Unused resource)

2\. Performance (Right-sizing , Service limits)

3\. Security ( IAM best practices, Security group settings)

4\. Fault Tolerance(Backup and recovery, Elastic Load Balancing (ELB))

5\. Service Limits (Alerts you when you're nearing the limits of certain AWS resources)

===========================================================

**AWS Monitoring Services**



**Amazon CloudWatch:** Real-time monitoring of AWS resources \& apps; metrics, logs, alarms, dashboards.

**AWS CloudTrail:** Tracks API calls for auditing \& security.

**AWS Config:** Monitors resource configurations \& compliance.

**Amazon EventBridge:** Event routing \& automation based on AWS events.

=======================

**AWS Management Services**

**AWS Systems Manager:** Centralized management, automation, patching, and instance access.

**AWS Trusted Advisor:** Best practice recommendations (cost, security, performance).

**AWS CloudFormation:** Infrastructure as Code for resource provisioning and management.

**AWS OpsWorks:** Configuration management using Chef/Puppet.

**AWS Service Catalog:** Manage approved IT services/products for consistent deployment.

=======================================================



💰 4. Billing, Pricing, and Support (12%)

AWS Pricing Models: On-demand, Reserved, Spot, Savings Plans, AWS Free Tier



AWS pricing is flexible and offers several models to suit different needs:



1\. **Pay-as-you-go (On-demand):** Pay only for what you use (e.g., EC2, S3) with no long-term commitment. Ideal for unpredictable workloads.

**Billing:** Billed by the second or hour, depending on the service.



2\. **Reserved Instances (RIs):** Commit to using specific resources (e.g., EC2) for **1-3 years** in exchange for a discount. - 75% discount

**Billing:** Pay upfront, partially upfront, or monthly, depending on your choice.



**3. Savings Plans:** Save money by committing to a consistent usage level **(1-3 years)** across various services like EC2, Lambda, and Fargate. - 66% discount compared to On-demand

**Billing:** Pay upfront, partially upfront, or monthly.



**4. Spot Instances:** Bid for unused EC2 capacity at lower prices, but with the risk of termination if AWS needs the capacity.

**Billing:** Pay per second for usage, based on the Spot price at the time.



**5. Dedicated Hosts:** Rent a physical server for your use, useful for compliance or isolation needs.

**Billing:** You pay for the host on a **per-hour or per-month basis**, regardless of whether you use all the capacity.



**6. Free Tier:** New users get limited free access to AWS services for **12 months** (e.g., 750 hours of EC2 per month).

**Billing:** Once the **12-month period ends or you exceed** the free tier limits, you’ll be billed according to the pay-as-you-go rates.



**7. Volume Discounts**: Pay less as you use more of certain services (e.g., S3, EC2).

**Billing:** Based on usage, and the price decreases as you use more.



**8. AWS Marketplace:** Third-party software and services available with their own pricing models.



**9. Data Transfer:** Free to transfer data into AWS; costs apply for **outbound** transfers.



AWS also provides tools like the **Pricing Calculator and Cost Explorer** to help manage and optimize costs.





=============================================

**Cost Management Tools: Cost Explorer, Budgets, Pricing Calculator**

AWS offers a suite of **cost management tools** to help users monitor, manage, and optimize their cloud spending.



**AWS Native Cost Management Tools**

**1. AWS Cost Explorer** - Visualizes costs \& usage over time. , Filters by service, region, linked accounts.



**2. AWS Budgets** - Set cost/usage budgets. , Sends alerts when thresholds are crossed.



**3. Cost Anomaly Detection -** Uses ML to detect unusual spending.



**4. Free Tier Alerts -** Warns when you're nearing AWS Free Tier limits.



**5. AWS Compute Optimizer -** Recommends right-sized compute resources (e.g., EC2).



**6. AWS Organizations -** Combines billing across multiple AWS accounts.





**Third-Party Tools**

**1. CloudFix -** Auto-applies cost-saving fixes. , Free scanning; integrates with AWS Change Manager.



**2. CloudSpend (ManageEngine) -** AI-driven insights, resource-level tracking, tagging.



**3. CloudForecast -** Daily cost reports, Slack/Teams alerts, monthly summaries.



**4. Bespin Global -** Free expert cost assessments (RIs, SPs, CloudFront, etc.).



==========================

📊 **AWS Budget**s – Summary Notes

✅ What is it?



**A tool to set custom cost and usage limits**.



Sends alerts when thresholds are exceeded.



🔑 **Types of Budgets**



**Cost Budget** – Track actual vs forecasted spend.

**Usage Budget** – Monitor service usage (e.g., EC2 hours).

**Savings Plans Budget** – Track Savings Plans usage and coverage.

**Reservation Budget** – Track Reserved Instances (RI) utilization.



==============================================

AWS Support Plans: Basic, Developer, Business, Enterprise



**Basic Support**

**Free** for all AWS users

Access to documentation, forums, and customer service

Limited Trusted Advisor checks

Personal Health Dashboard access



**Developer Support**



Costs **$29/month or 3% of AWS usage**

**Business hours email support only**

General guidance and best practices

Limited Trusted Advisor checks

Response time: **< 24 hours for general inquiries**



**Business Support**



Starts at **$100/month or percentage of usage** (scaled tiers)

**24/7** phone, chat, and email support

Full Trusted Advisor checks

Infrastructure Event Management (extra cost)

Response time: **< 1 hour** for urgent issues



**Enterprise Support**



Starts at **$15,000/month or percentage** of usage (scaled tiers)

**24/7** support via all channels (phone, chat, email)

Dedicated Technical Account Manager (TAM)

Concierge support team for billing/account help

Infrastructure Event Management included

Proactive guidance and architecture reviews

Response time: **< 15 minutes for critical issues**



============================================

Consolidated Billing and Organizations



**AWS Organizations**



Centralized service to **manage multiple AWS accounts** under one organization.

Allows creating and grouping accounts into **Organizational Units (OUs)**.

Enables governance through **Service Control Policies (SCPs)** to restrict account permissions.

Simplifies security, compliance, and policy enforcement across accounts.

Supports automated account creation and management.

Useful for separating environments (dev, test, prod) or business units.

Helps enforce company-wide rules and limits on AWS service usage.



**Consolidated Billing**



Feature within AWS Organizations that **combines billing** for multiple AWS accounts.

**One payer (master)** account receives a single, consolidated bill for all linked accounts.

Aggregates usage to unlock volume discounts and share Reserved Instances savings across accounts.

Simplifies payment and cost management.

Each linked account still gets detailed usage and billing reports individually.

Ideal for companies with multiple teams or departments using separate accounts but wanting centralized payment.



=======================

other topics

=========================

**AWS AI/ML services**

AWS offers a broad range of AI/ML services catering to different needs, from pre-built AI services to fully customizable machine learning platforms.

**1. Pre-built AI Services (Ready-made APIs)**



These let you add AI capabilities to your applications without building models from scratch:



**Amazon Rekognition:** Image and video analysis (facial recognition, object detection, etc.)

**Amazon Comprehend:** Natural language processing (sentiment analysis, entity recognition, language detection)

**Amazon Polly:** **Text-to-speech** conversion

**Amazon Lex:** Build conversational chatbots (same tech as Alexa)

**Amazon Transcribe:** Automatic speech recognition (**speech-to-text**)

**Amazon Translate:** Language translation

**Amazon Textract:** Extract text and data from scanned documents



**2. Machine Learning Platforms (Build \& Train Models)**



These provide infrastructure and tools for building, training, and deploying ML models:

**Amazon SageMaker:** Comprehensive platform for building, training, and deploying ML models. It includes tools like:



SageMaker Studio (IDE for ML), AutoPilot (automated ML), Ground Truth (data labeling), Model hosting and endpoints



**3. Data Labeling \& Preparation**



Amazon SageMaker Ground Truth: For labeling datasets to train ML models accurately.



**4. Frameworks \& Infrastructure**



Support for popular ML frameworks like TensorFlow, PyTorch, MXNet, etc.

Elastic infrastructure (GPU/CPU instances) to train large models.



==========================

**AWS analytics services**

AWS Analytics services are designed to help you collect, process, analyze, and visualize data at scale.



**Amazon Athena - Serverless SQL** query service for data in S3, No infrastructure to manage



**Amazon Redshift -** Managed data warehouse, Fast SQL queries on large datasets



**AWS Glue -** Managed ETL service, Data catalog and preparation



**Amazon Kinesis -** Real-time streaming data processing, Includes Data Streams, Firehose, Analytics



**AWS Lake Formation -** Build and secure data lakes on S3



**Amazon QuickSight -** BI service for dashboards and visualizations



**AWS Data Pipeline -** Automate data workflows and movement



**Amazon EMR -** Managed Hadoop/Spark for big data processing



**AWS Glue DataBrew -** Visual data preparation tool (no-code)



**Amazon OpenSearch Service -** Managed Elasticsearch for search and analytics



==============================

AWS Well-Architected Framework



The AWS **Well-Architected Framework** is a set of best practices and guidelines that helps organizations design, build, and maintain secure, high-performing, resilient, and efficient infrastructure on AWS.



**improve architectures based on five key pillars:**



**Operational Excellence**

Focus on continuous improvement, operations as code, and monitoring.

Automate recovery from failures and track performance to optimize operations.



**Security**

Protect data, systems, and assets.

Implement strong access control, encryption, and monitoring/logging.

Regular audits and compliance checks.



**Reliability**

Ensure systems can recover from failures.

Implement redundancy, scaling, and backup/restore processes.

Monitor system health and mitigate risks.



**Performance Efficiency**

Optimize resource usage to meet system demands.

Leverage the latest AWS features and services.

Continuously adapt to optimize performance.



**Cost Optimization**

Avoid unnecessary spending.

Use right-sizing, auto-scaling, and Reserved Instances.

Monitor costs with AWS Cost Explorer and optimize for cost-effective solutions.



=============================

