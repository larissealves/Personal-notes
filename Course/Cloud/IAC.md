
Creating an environment in Google Cloud can mean lots of work, like setting up a compute network and storage resources, and then monitoring their configurations.
This process can be done manually by writing the commands you need to set up your environment the way you want.
> IaC tools allow for the creation of entire architectures by using templates.
IaC, is taking what a required infrastructure needs to look like and defining it as code.
You capture the code in a template file that is both human readable and machine consumable.

# TERRAFORM
open source Infrastructure as Code tool that lets you use templates to provision Google Cloud resources.

To use Terraform, you create a template file by using HashiCorp configuration language (HCL), which describes what the components of the environment should look like.

A deployment can be repeated as many times as required with consistent results, and you can delete an entire deployment with one command or click.

Terraform uses the underlying APIs of each Google Cloud service to deploy your resources.

With monitoring, you can ensure continued system operations, uncover trend analyses over time, build dashboards, alert personnel when systems violate

predefined service-level objectives (SLOs), compare systems and systems changed, and provide data for improved incident response–just to name a few tasks.

# monitor and manage existing services, applications, and infrastructure

It reveals what needs urgent attention and shows trends in application usage patterns, which can. yield better capacity planning, and generally help improve an application client's experience and minimize their pain.


*Monitoring is the foundation of product reability*

product <-  developing, <-  capacity planning <-  testing <-  postmortems/root cause analyses <-  incident response <- monitoring

*Google Cloud Observability*
Google Cloud Observability provides powerful monitoring, logging, error reporting, and debugging for applications in the cloud.

It equips you with insight into the health, performance, and availability of cloud-powered apps; enabling you to find and fix issues faster.

It collects metrics, events, and metadata from projects, logs, services, systems, agents, custom code, and various common application components, including Cassandra, NGINX, Apache Web Server, and Elasticsearch.

insights through dashboards, metrics explorer charts, and automated alerts.

monitoring apps: 
    bigQuery: allows analysts to examine logging data through SQL queries.
    compute: cpu memory utilization uptime, disk throughput
    cloudrun: cpu utilization, billable time, memory utilization
    apllication: opentelemetry custom metrics


Key logs categories
caloud audit logs ->  agent loops -> network logs -> service logs

