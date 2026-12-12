Link: https://training.linuxfoundation.org/training/introduction-to-devops-and-site-reliability-engineering-lfs162/

DevOps and Site Reliability Engineering

# Introduction to Observability
The three pillars of observability form a crucial framework for comprehensively assessing the health and efficiency of IT infrastructures, especially within cloud-based and microservices ecosystems
Observability can help you to identify and diagnose problems quickly and efficiently.

It’s about gaining deep insight into how the entire system behaves — from application code to the underlying infrastructure — and using that knowledge to enhance reliability, performance, and continuous improvement.

Where monitoring tells you what went wrong, observability helps you understand why it happened.



- Complexity of Modern Systems: With the rise of microservices architecture, cloud computing, and distributed systems, applications have become more complex. Observability is crucial for understanding and managing this complexity.
- Faster Incident Resolution: Observability tools enable quicker detection and resolution of issues. identify problems, understand their root causes
- Improved User Experience: identifying and addressing performance issues before users are affected.
- Improved Troubleshooting: By analyzing logs, metrics, and traces, you can pinpoint the root cause of an issue and take corrective action.
- Enhanced Performance: identifying bottlenecks and resource constraints.
- Reduced Costs: can help you reduce the cost of downtime and lost productivity.
  
Logs: 
Logs are digital records of events that have occurred within a system. These records are sequential and time-stamped, offering a granular, time-stamped audit trail of activities.
  Application Logs record the events happening within the application layer, such as user actions, system errors, or transactions. These logs are crucial for understanding how applications behave in real-world scenarios and for identifying application-level issues.
  System Logs document events at the operating system level, including system calls, scheduled tasks, and messages from the kernel. These logs help in diagnosing hardware and software issues not directly related to the application but affecting its performance.
  Audit Logs focus on security-related events, tracking user activities and changes to the system configurations. They are essential for compliance, security monitoring, and forensic analysis

Metrics:
offering measurable insights into system behavior. Metrics in observability are defined as numerical values that represent the characteristics of a system at a given point in time. These can range from simple measurements, like CPU utilization and memory usage, to more complex aggregations, such as request rates, error counts, or transaction durations
metrics offer a high-level, aggregated view of system behavior and performance.
  System Metrics provide insights into the health and performance of the underlying infrastructure, such as CPU load, memory consumption, disk I/O, and network bandwidth.
  Application Metrics are focused on the software layer, tracking application performance, including request latency, throughput, error rates, and transaction volumes.
  Business Metrics (like daily active users, conversion rates, and revenue metrics), though not directly related to system or application health, offer a view into the impact of system performance on business outcomes.

Traces: 
They represent the journey of a single request or transaction across a distributed system, capturing the path it takes and measuring its latency across various services
  A span represents a single operation or component interaction within a trace, often including start and end times, thus allowing for the measurement of latency.
  A trace context carries the trace's identity across process, network, and service boundaries, ensuring that all spans belonging to a single trace are correctly associated.
  Annotations and metadata are additional information attached to spans, such as user IDs, error messages, or other contextual data, enriching the trace with details that aid in analysis and debugging

  types:
  Distributed Tracing tracks the journey of requests through microservices or distributed architectures, highlighting the interactions and latency between services.
  Real User Monitoring (RUM) captures traces of actual user interactions with a system, providing insights into user experience and performance issues.
  Synthetic Monitoring uses simulated requests to monitor system performance and availability in a controlled manner, complementing real user data with consistent, baseline measurements.

*Components of an Observability Stack*
- Data Collection: 
  - Instrumentation
    This involves adding code to your applications and infrastructure to collect telemetry data, including metrics, logs, and traces. Popular technologies include OpenTelemetry, Prometheus, and ELK Stack (Elasticsearch, Logstash, Kibana).
  - Agents
    These are lightweight programs that run on your systems and collect data from various sources, such as applications, containers, and operating systems. Some popular agents include Datadog Agent, Fluentd, and Telegraf.
- Data Storage and Management: Metric stores, Log aggregators, Trace storage
- Data Analysis and Visualization: Dashboards and graphs, Alerting and notification, Analytics and troubleshooting tools
- Additional Components: Service mesh, Chaos engineering

Monitoring Tools: Systems for collecting and aggregating data, such as Prometheus, Grafana, or Datadog.
Logging Systems: Platforms like ELK Stack (Elasticsearch, Logstash, Kibana) or Splunk for collecting and analyzing logs.
Tracing Systems: Distributed tracing tools like Jaeger, Zipkin, or OpenTelemetry for tracking requests as they move through a distributed system.

*The Importance of SLA, SLO, and SLI in Observability*
A solid understanding of Service Level Agreement (SLA), Service Level Objective (SLO), and Service Level Indicator (SLI) is essential in the world of cloud native technologies and observability. These three concepts form the foundation of how organizations define, measure, and maintain the reliability and performance of their services.

A Service Level Indicator (SLI) is a measurable metric, such as latency, error rate, or availability, that quantifies a system’s performance.
A Service Level Objective (SLO) defines the target or acceptable range for that indicator (for example, "99.9% uptime per month").
A Service Level Agreement (SLA) is a formal contract or commitment made to customers, often including consequences if SLOs are not met.

*What observability challenges can you expect?*
- Data Volume and Overhead:  Modern systems generate vast amounts of data, including logs, metrics, and traces.  Implementing intelligent data sampling and aggregation techniques can help reduce the data volume without sacrificing essential insights.
- Integration Complexity: Integrating various observability tools and platforms into a system can be complex. Adopting standard formats, such as OpenTelemetry for tracing, and using observability platforms that offer easy integration
- Lack of Standardization:
- Complex Distributed Systems: microservices architectures and distributed systems, understanding the relationships and dependencies between different components can be complex. Tracing requests across various services and components can be challenging. Implementing distributed tracing tools and practices, combined with well-defined service meshes, can help visualize and understand the flow of requests through a system.
- Security and Privacy Concerns: mplementing proper access controls, encryption, and anonymization of sensitive data can help address security and privacy concerns.
- Alert Fatigue: Too many false positives or irrelevant alerts can lead to alert fatigue. Fine-tuning alerting thresholds, implementing intelligent alerting strategies, and using anomaly detection techniques can help reduce alert fatigue.
- Tool Proliferation: Carefully evaluate and select observability tools based on specific use cases
- Cultural Resistance: Fostering a culture of collaboration and emphasizing the benefits of observability in terms of faster issue resolution, improved system reliability, and better user experience can help overcome resistance.

