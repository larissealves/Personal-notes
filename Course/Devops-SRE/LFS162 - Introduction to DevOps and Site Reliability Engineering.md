Link: https://training.linuxfoundation.org/training/introduction-to-devops-and-site-reliability-engineering-lfs162/

DevOps and Site Reliability Engineering

DevOps and SRE are two different disciplines of Software Engineering, but they are deeply 
interconnected and rely on each other for success.

DevOps and Site Reliability Engineering (SRE). DevOps is a cultural and professional movement 
focused on collaboration, communication, and integration between software developers 
and IT operations teams

*DevOps (Development + Operations)* is a set of practices, principles, and cultural philosophies 
that aim to enhance collaboration and communication between software development (Dev) and IT operations (Ops) teams. 
The primary goal is to automate and streamline the processes of software delivery and infrastructure changes, 
fostering a culture of continuous improvement and faster, more reliable releases.

*Site Reliability Engineering, or SRE*, is a discipline that incorporates aspects of software engineering and applies them to infrastructure and operations 
problems. It was developed at Google to create scalable and highly reliable software systems.

Lessons Learned from the PSN Outage
Here are some of the lessons learned from the PSN outage:

# *Challenges: Example 1: Sony PlayStation Network Outage (2011)*
23 days and affected over 100 million users. This incident is considered a classic example of the challenges faced in the pre-DevOps era and serves as a cautionary tale

The importance of breaking down silos and fostering collaboration between development and operations teams.
The need for automated deployments and infrastructure changes to enable faster response times.
The importance of building scalable and flexible infrastructure to handle unexpected spikes in demand.
The necessity for implementing effective monitoring tools to gain real-time insights into system health and performance.
The value of building a culture of shared responsibility and collaboration to prevent future incidents.

Challenges: Example 2: The Launch of healthcare.gov Website (2013)

# *Key Principles of DevOps*

Collaboration
DevOps emphasizes breaking down silos between development and operations teams, encouraging shared responsibilities and improved communication.

Automation
Automation is a core tenet of DevOps, involving the use of tools to automate manual and repetitive tasks in the software development and delivery pipeline.

Close Continuous Integration (CI)
Developers integrate their code into a shared repository multiple times a day, with automated builds and tests to detect and address issues early in the development process.

Close Continuous Deployment (CD)
Continuous Deployment involves automatically deploying code changes to production environments after passing automated tests. This ensures rapid and reliable releases.

Close Infrastructure as Code (IaC)
IaC involves managing and provisioning infrastructure through code, enabling consistent and repeatable infrastructure deployments.

Close Monitoring and Feedback
DevOps emphasizes continuous monitoring of applications and infrastructure, providing real-time feedback to identify and address issues promptly.

# *Benefits of DevOps*
DevOps offers several benefits to organizations, including:

- Speed
DevOps enables faster software delivery by automating processes and eliminating manual handoffs between development and operations teams. 
- Rapid Delivery
DevOps allows organizations to release new features and updates quickly and reliably. Continuous integration, delivery, and deployment ensure that software is always in a deployable state and ready to be released.
- Reliability
DevOps focuses on testing and quality assurance to ensure that software is delivered with high quality and reliability. Automated testing and quality checks help identify and fix issues early, reducing the risk of defects and downtime in production.
- Scalability
DevOps enables organizations to scale their software development and deployment processes. Organizations can quickly and easily spin up new environments and scale their applications as needed by automating processes and using containerization platforms.
- Improved Collaboration
DevOps provide enhanced collaboration and communication among development and operation teams.
- Security
DevOps emphasizes security and compliance by incorporating security testing and compliance checks into the development and deployment process. This helps organizations identify and address security vulnerabilities early in the development cycle, reducing the risk of security incidents and breaches.
- Improved Customer Satisfaction
DevOps enables organizations to respond to customer needs quickly and efficiently, delivering software that meets or exceeds customer expectations. This leads to improved customer satisfaction and loyalty, driving revenue growth and profitability.
- Cost Savings
DevOps practices can help organizations reduce software development and deployment costs by optimizing their resources and reducing waste.

# *Tools in DevOps*
> These tools, along with many others, form an ecosystem that supports the principles of DevOps, facilitating collaboration, automation, and efficiency throughout the software development lifecycle

Version Control: git, github, subversion, bitbucket, 

Continuous Integration/Continuous Deployment (CI/CD)
Jenkins is an open source automation server that facilitates building, testing, and deploying code changes.
Travis CI is a CI/CD service that integrates with GitHub repositories for automated testing and deployment.
CircleCI is a cloud-based CI/CD platform supporting automation and parallel testing

Configuration Management: Ansible, Chef, puppet]

Containerization and Orchestration: docker, podman, LXC (Linux Control), Kubernetes, openshift, apache mesos

Infrastructure as Code (IaC): 
Terraform is a tool for building, changing, and versioning infrastructure efficiently and safely.
AWS CloudFormation is Amazon's IaC service for provisioning and managing AWS resources using templates.
OpenTofu is a fork of Terraform that is open source, community-driven, and managed by the Linux Foundation.

Continuous Monitoring: Prometheus, Zabbix, Nagios, OpenNMS, Grafana

Collaboration and Communication: slack, microsoftTeams

Source Code Management (SCM): Bitbucket, gitlab, github

*The Future of DevOps: Exciting Trends and Predictions*: 
AI-powered automation, Security-first approach, Shift towards self-service platforms, 
Rise of low-code/no-code tools, Focus on observability and monitoring,
Collaboration across the entire value chain, Embracing the "everything as code" (EaC) approach,
Continuous learning and upskilling.

# Cloud
*Cloud Providers (Mid 2000s)*
-Amazon Web Services (AWS): 2006-2007
-Google Cloud Platform (GCP): 2008-2012
-Microsoft Azure: 2008-2010

 Hybrid clouds combine on-premises infrastructure with cloud services, offering flexibility and compliance.
 Meanwhile, multi-cloud strategies involve using services from multiple cloud providers, 
 mitigating vendor lock-in and optimizing costs.

Types of Clouds:
- Infrastructure as a Service (IaaS): With IaaS in the cloud, developers get the basic tools (servers, storage, and networking) to create and manage their own digital 'houses' (applications). It's like having your own digital construction site.
- Platform as a Service (PaaS): PaaS lets developers focus only on building and improving their applications. They don't need to bother with 'construction' details such as servers; they just focus on creating a great 'house' (application).
- Software as a Service (SaaS): SaaS provides fully developed applications that developers and users can use right away without worrying about building or maintaining anything. It's like moving into a ready-made 'digital house.'
- Function as a Service (FaaS): FaaS allows developers to deploy applications without managing the servers. The cloud provider dynamically manages the allocation of machine resources. This model allows the developers to focus on application functionality, scaling the application based on usage and only pay for the resources the application consumes during the execution

# *The Difference Between Containers and Virtual Machines*
Unlike virtual machines, which virtualize the entire hardware stack, containers share the underlying operating system (OS) with other containers, making them much more lightweight and efficient.

Virtual Machines: Isolated and Versatile
Virtual machines provide a fully isolated virtual environment, complete with an operating system and all necessary dependencies. Each VM runs on a hypervisor, a layer that abstracts the physical hardware and allows multiple VMs to coexist on a single physical machine.

- Strong isolation: 
Each VM operates as an independent entity, with its own dedicated resources and a separate OS instance
- Compatibility
Virtual machines can run different operating systems within the same hardware.
- Complete abstraction
VMs completely abstract the underlying hardware, providing hardware-level virtualization. This means VMs operate as if they are running on dedicated physical machines, giving them full control over the virtual environment.
- Resource overhead
VMs consume more resources compared to containers due to the need for a separate OS instance for each VM.

Containers: Lightweight and Efficient
Containers provide a way to package and run applications with their dependencies, isolated from the underlying host system

- Resource efficiency
Containers share the host system's operating system (OS) kernel, eliminating the need for multiple OS instances
- Rapid startup and scalability
Containers can start and stop almost instantaneously, often in seconds. This rapid startup time makes them highly scalable and allows for horizontal scaling, meaning you can easily spin up multiple instances of an application to handle increased workload.
- Isolation and security
Containers are isolated from one another and from the host system, providing strong isolation of resources.
- Ease of management
Containers are easier to manage due to their lightweight nature

Which One to Choose?
- containers:
  -  Development and testing
  Containers are widely used in development and testing environments due to their agility and ease of management.
  - Microservices architecture
  Containers are a natural fit for microservices-based architectures, where applications are broken down into small, independent services.

-VM: 
  - Legacy applications
  Virtual machines are preferable for running legacy applications that may not be compatible with modern container environments.
  - High isolation requirements
  In scenarios where strict isolation and security are crucial, VMs provide stronger guarantees compared to containers. Industries such as finance and healthcare, where data privacy is paramount, often opt for VMs.

# Docker: What’s under the hood?
is a platform that uses containerization technology to simplify the development, deployment, and scaling of applications.

- Docker Engine
Docker Engine, often simply referred to as Docker, is the heart of Docker technology, providing the necessary functionality to create and manage container lifecycle
- Docker Client
Docker client is a command-line tool that allows users to interact with the Docker daemon (Docker Engine).  perform actions like building, running, and managing containers.
- Docker Images
Docker images are lightweight, standalone, and executable packages that include the application and all its dependencies. can be easily shared and distributed.
- Docker Registry
Docker images are stored in registries, which are repositories for sharing and distributing container images.
- Docker Compose
Docker Compose is a tool for defining and running multi-container Docker applications. It allows users to describe the services, networks, and volumes in a docker-compose.yml file, making it easy to define complex applications with multiple components.
- Docker Swarm
Docker Swarm is Docker's native clustering and orchestration solution.
- Networking and Storage Drivers
Docker provides various networking and storage drivers that allow containers to communicate with each other and with external networks.

> Podman: An Alternative to Docker

Why is Container Orchestration Essential?
managing a large number of them across different environments can quickly become complex and cumbersome
Container orchestration platforms address this challenge by automating the deployment, scaling, and management of containerized applications.

- Automating container management: Orchestrators can automatically - deployment, scaling, health monitoring, network orchestrators
- Streamlining complex workflows
Container orchestration platforms can help to simplify and streamline complex workflows, such as continuous integration and continuous delivery (CI/CD) pipelines. These platforms can automate the build, test, and deployment of containerized applications, allowing developers to focus on writing code and delivering value.
- Improving resource utilization
Container orchestration platforms can help improve resource utilization by ensuring that containers are only running when needed
- Enforcing consistency and control
Container orchestration platforms can help to enforce consistency and control over containerized applications
- Container orchestration platforms can enable multi-cloud deployments, where applications are deployed across multiple cloud providers.

> Some popular container orchestration platforms are: kubernetes, docker, apache  mesos, nomad

# Kubernetes: The Orchestrator of Containerized Applications
Kubernetes, often abbreviated as k8s, is an open source platform for automating the deployment, scaling, and management of containerized applications.
core functionalities: Deployment, scaling, load balanceing, Health Monitoring, 

> Kubernetes is not a Containerization Platform
While Kubernetes works with containers, it is not a containerization platform itself. It relies on container runtimes like containerd or Docker to manage and run containers. Kubernetes focuses on orchestrating and automating container deployment, scaling, and management.

- Service Discovery: It enables applications to discover and communicate with each other, regardless of their location within the cluster.
- Security: Kubernetes provides a robust security framework for managing access control and protecting your applications.
- Self-healing: Kubernetes restarts containers that fail, replaces containers, kills containers that don't respond to your user-defined health check, and doesn't advertise them to clients until they are ready to serve.
- Horizontal scaling: Scale your application up and down with a simple command, with a UI, or automatically based on CPU usage.

Worker Node (Minion)
Worker nodes in Kubernetes are the machines (physical or virtual) where your actual applications (containers) run

components of control plane nodes:
API Server, Cluster Data Store – etcd, Controller Manager, Scheduler

# *Infrastructure as Code (IaC) tools*
In traditional setups, infrastructure deployment was a manual and often error-prone process. With IaC, this paradigm shifts towards automation, enabling developers to define infrastructure configurations using high-level programming languages.

Infrastructure as Code (IaC) tools empower teams to automate the provisioning and management of infrastructure, treating it as code.

IaC not only simplifies initial deployments but also facilitates scaling, updates, and teardowns.
In essence, Infrastructure as Code is not just a technical practice; it's a business strategy that empowers software professionals and product managers alik

promoting collaboration, reducing manual errors, and enhancing the overall efficiency of software development and IT operations.

Why Should You Bother?
Software Engineers
 Efficiency and Consistency
 Collaboration and Version Control
 Automation and DevOps Practices
Developers
 Scalability and Flexibility
 Reduced Downtime and Rollbacks
 Cross-Platform Compatibility
Product Managers
 Cost Optimization
 Rapid Prototyping and Experimentation
 Risk Mitigation and Compliance

Short-term and long-term business impact:

Agility and Innovation
 In the short term, IaC accelerates development cycles, allowing quick adaptation to market changes. In the long term, this agility fosters continuous innovation and keeps products competitive.
Reliability and Stability
 IaC promotes stability by minimizing configuration drifts and automating error-prone manual processes. In the long term, this reliability contributes to a positive user experience and customer satisfaction.
Resource Optimization and Cost Savings
 While immediate cost savings are seen by optimizing resource usage, in the long term, companies benefit from sustained efficiency, contributing to overall financial health.

- Declarative IaC Tools
Declarative tools focus on describing the desired state of the infrastructure. Users specify what they want, and the tool ensures the system reaches that state. Terraform, Pulumi, saltsatck

- Configuration Management Tools
These tools focus on configuring and maintaining software applications on existing infrastructure:
ansible yaml script, chef use Ruby-based domain-specific language (DSL), puppet

- Container Orchestration Tools: Container orchestration tools automate the deployment, scaling, and management of containerized applications. While not traditional IaC, they often integrate IaC principles for infrastructure provisioning. Kubernets, nomad, cloudHedge

- Cloud Native IaC Tools: azure and aws

*Considerations for Choosing IaC Tools*
- Compatibility with your infrastructure
- Scalability
- Ease of Learning
- Security

*Five Fundamental Features of an IaC Tool*
- Declarative Configuration: Declarative configuration allows users to specify the desired state of their infrastructure without detailing the steps to reach that state. In a declarative IaC tool like Terraform, you describe the infrastructure components you want, such as servers, networks, and databases, in a configuration file. Terraform then takes care of orchestrating the provisioning process.

- Idempotent operations ensure that applying the same configuration multiple times produces the same result, regardless of the initial or intermediate states. Running the script multiple times won't create duplicate machines. Instead, the tool recognizes the existing state and ensures it matches the defined configuration.

- Version Control Integration: Integration with version control systems allows users to track changes, collaborate, and revert to previous configurations. your infrastructure configurations are stored in version-controlled files. If a change introduces issues, you can roll back to a previous version, just as you would with application code

- Dependency Management: Dependency management ensures that components are provisioned in the correct order, respecting dependencies. It's like assembling a puzzle – each piece falls into place at the right time.

- Parallel Execution: Parallel execution allows the tool to perform multiple operations simultaneously, enhancing speed and efficiency. In AWS CloudFormation, templates can define various resources. The tool analyzes dependencies and provisions independent resources concurrently, reducing the overall time needed to deploy the entire infrastructure.

*Terraform*
IaC tool that lets you define your infrastructure in human-readable configuration files. Instead of manually clicking through clunky web interfaces, you write code that describes the infrastructure you need.

- Provision and manage infrastructure across multiple cloud providers like AWS, Azure, GCP, and even on-premises data centers.
- Automate infrastructure changes in a safe and reliable way. No more manual errors or configuration drift!
- Version control your infrastructure like any other code, making collaboration and rollbacks a breeze.
- Re-use infrastructure components as modular "Terraform modules," promoting consistency and efficiency.

What is OpenTofu?
OpenTofu is an open source IaC tool forked from Terraform version 1.5. It inherits the familiar syntax and functionality of Terraform, making it easy for existing Terraform users to pick up and use

*AWS CloudFormation*
Infrastructure as Code (IaC) service offered by Amazon Web Services (AWS) that allows you to define, provision, and manage your cloud infrastructure in a declarative way.
you can describe your infrastructure using templates, which are written in JSON or YAML

Key Concepts of AWS CloudFormation

 - Templates: They are written in JSON or YAML and define the resources you want to create and configure in your AWS account.
 - Stacks are collections of AWS resources that are created and managed together using a CloudFormation template.
 Resources are the building blocks of your cloud infrastructure, such as Amazon EC2 instances, Amazon S3 buckets, and AWS Lambda functions.
 - Parameters allow you to pass values into your CloudFormation templates at the time of stack creation or update.
 - Outputs allow you to retrieve information about the resources created in your CloudFormation stacks.

- Improved consistency and reliability
- Increased agility and speed
- Reduced costs: By automating infrastructure management, CloudFormation can help you optimize your resource utilization and reduce your overall costs.
- Enhanced traceability and auditability
- Improved code reusability
- Simplified infrastructure management
- Enhanced collaboration
- Reduced risk of configuration errors
- Faster infrastructure deployment

# Continuous Integration (CI)/Continuous Delivery (CI/CD)
Delivery to automate the entire software delivery pipeline, from code changes to production deployment. A CI/CD pipeline automates the process of building images, running tests, and deploying software updates. It minimizes manual errors, provides developer feedback, and enables rapid product iterations.

CI/CD facilitates the early detection of bugs and issues in the development cycle. By integrating code changes frequently, developers can identify and rectify issues at an early stage.
This consistency is crucial for collaboration among developers and teams, as everyone works with a known and stable codebase. It minimizes the "it works on my machine" problem, fostering a more collaborative and productive development environment.

Automating repetitive tasks through CI/CD not only saves time but also reduces the risk of human errors. This, in turn, leads to cost-efficiency as resources can be allocated more effectively. With CI/CD, developers can focus on creating value through innovation rather than spending significant time on manual and error-prone processes.

*What Is Continuous Integration?*
CI involves the regular merging of code changes from multiple contributors into a shared repository.

The key principle of CI is integrating early and often. CI encourages developers to integrate changes several times a day.

Every push triggers an automated pipeline that builds the application, runs tests, and generates deployable artifacts.

This frequent, automated process ensures that every code change is validated against a consistent standard, reducing manual effort and minimizing the risk of integration errors.

Immediate Feedback Loop: A defining feature of CI is its rapid feedback loop

- Automated Builds and Testing: 
When code is committed, a CI system, such as Jenkins, GitHub Actions, or GitLab CI, automatically performs a sequence of tasks, including:
- Compiling code (e.g., using Maven or Gradle for Java projects)
- Running automated tests such as unit, integration, and end-to-end tests
- Packaging the application into deployable artifacts like Docker images or JAR files

Advantages of Continuous Integration: 
- Early Bug Detection, Consistent Codebase, Enhanced Collaboration,
- Greater Confidence: Automated testing ensures each change is verified, allowing developers to deploy updates with confidence.

Continuous Integration (CI) Principles
 Frequent Code Integration
 Automated Builds
 Automated Testing
 Immediate Feedback
Continuous Integration (CI) Practices
 Version Control
 Automated Builds
 Automated Testing
 Continuous Integration Server

*What Is Continuous Delivery (CD)?*
extends the principles of Continuous Integration to ensure that the codebase is always in a deployable state
The primary objective is to make software releases reliable, predictable, and sustainable. In a Continuous Delivery pipeline, automated testing, and deployment processes are integral components.

involves automating the deployment process to create a consistent and repeatable method of releasing software. While the deployment to production may not occur automatically, the process leading up to deployment is automated.

Continuous Deployment (CD) and Continuous Delivery (CD) are practices closely related to Continuous Integration (CI) in the realm of software development. While they share some similarities, each has distinct characteristics that contribute to the overall goal of delivering high-quality software efficiently.

Continuous Delivery emphasizes a reliable and automated process up to the production environment, with human intervention required for the final release decision. On the other hand, Continuous Deployment takes automation further by automatically deploying code changes to production, providing immediate access to new features for end-users

The choice between Continuous Delivery and Continuous Deployment depends on factors such as the organization's risk tolerance, regulatory requirements, and the need for human oversight in the release process.

Principles
 Consistent Deployment Process
 Automated Deployment
 Environment Parity
Practices
 Continuous Delivery
 Continuous Deployment
 Close Feature Toggles:  Use feature toggles or feature flags to enable or disable specific features in production. This allows for the decoupling of deployment and release, enabling the gradual rollout of features.
 Rollback Mechanisms
 Monitoring and Logging

*Understanding Release Strategies:*
determining how and when new features, enhancements, and bug fixes are delivered to end-users. Different release strategies offer varying degrees of control, risk management, and flexibility.

> Choosing the right release strategy depends on factors such as the nature of the software, the user base, the acceptable level of risk, and the organization's development and deployment practices.

- Rolling Release: new features and updates are continuously and incrementally released as soon as they are ready. Continuous Updates and Incremental Improvements: Users consistently receive small, incremental improvements. Use Cases: Web applications and services that can be updated seamlessly without user disruption.
Software where continuous evolution and rapid delivery of features are critical.

- Feature Toggles (Feature Flags): Feature toggles involve wrapping new features in conditional statements that can be controlled externally. Characteristics:
  Selective Activation: Features can be selectively activated or deactivated.
  Gradual Rollout: Enables a gradual rollout of features to specific user groups.
  Rapid Experimentation: Facilitates A/B testing and rapid experimentation.
  Testing new features with a subset of users.
  Safely releasing features that might be turned off if issues arise.

- Blue-Green Deployment: In a blue-green deployment, two environments (blue and green) are maintained. One environment serves as the production environment (e.g., blue), while the other is used for deploying and testing new releases (e.g., green)
 - Zero Downtime, Quick Rollback
 - Web applications where downtime is not acceptable.
 - Ensuring seamless transition between releases in critical systems.

- Canary Release: releases involve deploying a new version of the software to a small subset of users (the "canaries") before a full release. Gradual Rollout, Real-time Monitoring, risk mitigation.
  - Web and mobile applications where real-world user feedback is valuable.
  - Minimizing the impact of potential issues on a small user subset.
 
- Phased (Staged) Rollout: he new version is released to a limited subset of users initially and then progressively to a broader audience over time. Controlled Progression, Feedback and Monitoring, risk mitigation.
   - Large-scale applications with diverse user bases.
   - Ensuring stability and performance in a controlled manner.
 
