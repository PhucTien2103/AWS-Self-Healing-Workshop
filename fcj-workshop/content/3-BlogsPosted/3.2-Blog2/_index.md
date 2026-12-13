---
title: "Blog 2"
date: 2026-12-12
weight: 2
chapter: false
pre: " <b> 3.2. </b> "
---

# Diagnosing Running EC2 Instances with Down Applications — Differentiating HTTP 502 and 504

- **Community:** [AWS Study Group](https://www.facebook.com/groups/awsstudygroupfcj)
- **Author (Facebook Account):** Pham Phuc Tien
- **Facebook Post Link:** [View original post on AWS Study Group](https://www.facebook.com/share/p/18rYoP9uXj/)

---

### Overview
A common source of confusion in AWS operations is seeing an EC2 instance in the `Running` state while users receive **HTTP 502** or **HTTP 504** errors. There is no contradiction: `Running` only confirms the virtual machine is powered on—not that the web server, backend application, or network path from the Application Load Balancer (ALB) is healthy.

Instead of rebooting the EC2 instance immediately, troubleshoot systematically from the outside in:
`User → DNS/Internet → ALB → Target Group → Security Group/NACL → OS/Port → Web Server → Application → Database/Dependencies`

Every hop along this chain is a potential point of failure.

![EC2 Running with Down Application — Differentiating HTTP 502 and 504](/images/3-blogs/blog2-ec2-502-504.png)

---

### How HTTP 502 and HTTP 504 Differ
- **HTTP 502 Bad Gateway** typically indicates that the ALB received an invalid response or could not establish a proper connection with the target. Common causes include:
  - Web server is not running or not listening on the expected port.
  - Application closes the connection abruptly.
  - ALB connects to the target but receives a malformed response or a protocol-layer error.
  - HTTP/HTTPS configuration mismatch between the listener, target group, and web server.
  - Security Group or Network ACL blocks the connection.
- **HTTP 504 Gateway Timeout** typically indicates that the ALB did not receive a response within its idle timeout window. Common causes include:
  - Application processing takes too long.
  - Web server is hung or out of worker processes.
  - Connections from the application to a database or external API time out.
  - Route table, Network ACL, or Security Group drops packets.
  - ALB idle timeout or application timeout settings are misaligned.

In short: **502** leans toward connection or malformed-response failures, whereas **504** leans toward waiting too long for a response. However, always verify logs and metrics instead of concluding from the status code alone.

---

### Outside-In Diagnostic Cheat Sheet

#### 1. Pinpoint Where the Error Originates
- First, verify whether users receive the error from ALB, CloudFront, API Gateway, or the application itself. Inspect response headers, timestamps, and request IDs when available.
- In CloudWatch, compare `HTTPCode_ELB_5XX_Count` and `HTTPCode_Target_5XX_Count`. If ALB generates the error, focus on connectivity to targets; if the target returns the error, investigate the web server and application.
- Enable or inspect ALB Access Logs to identify which requests timed out, which target was selected, and per-stage processing times.

#### 2. Inspect Target Group and Health Checks
- Open the Target Group and check target status. If a target is `Unhealthy`, inspect the health-check failure reason:
  - Wrong port.
  - Wrong HTTP/HTTPS protocol.
  - Wrong health-check path.
  - Application returns a status code other than `200`.
  - Response exceeds the configured timeout.
  - Target cannot receive connections from the ALB.
- Keep the health-check path lightweight and independent of heavy operations or database queries whenever possible. An EC2 instance in the `Running` state with an `Unhealthy` target still prevents the ALB from serving traffic.

#### 3. Audit Security Groups and Network ACLs
- The EC2 Security Group must permit inbound traffic from the ALB Security Group on the exact application port (for example, 80, 443, 8080, or 3000). Avoid opening application ports to the entire Internet if only the ALB needs access.
- Also inspect the ALB Security Group, outbound rules, subnet Network ACLs, and route tables. Because NACLs are **stateless**, both inbound and outbound return traffic—including ephemeral ports—must be allowed.
- This is a frequent cause of HTTP 504 errors: EC2 is running, but packets cannot reach the target or return traffic is dropped.

#### 4. Inspect Inside EC2
- If **AWS Systems Manager** is configured, use Run Command or Session Manager to inspect the instance without exposing SSH to the Internet. From inside EC2, verify sequentially:
  - Whether the expected port is in the `LISTEN` state.
  - Whether the web server process is running.
  - Whether the local endpoint returns a response.
  - Whether CPU, memory, and disk are exhausted.
  - Whether file descriptors or connection pools have reached their limits.
- Validate hop by hop:
  - `ALB → EC2 private IP:port`
  - `EC2 → localhost:port of the web server`
  - `Web server → localhost or application upstream`
- If `localhost` does not respond, the root cause lies in the OS, web server, or application—no longer at the ALB layer.

#### 5. Inspect the Web Server
- For Nginx or Apache, review access logs and error logs at the exact incident timestamp. Common causes include:
  - Misconfigured Nginx `proxy_pass` address or port.
  - Upstream application is down.
  - Worker processes are saturated.
  - `proxy_read_timeout` is configured too low.
  - Nginx uses HTTPS to an upstream that only supports HTTP.
  - Web server accepts the request but closes the connection due to a configuration error.
- If Nginx returns HTTP 502, distinguish a 502 generated by Nginx from a 502 generated by the ALB by comparing response headers and logs at both layers.

#### 6. Inspect Application and Dependencies
- If the web server is healthy but requests still time out, inspect application logs and distributed traces, focusing on:
  - Database connection timeouts.
  - Unresponsive third-party APIs.
  - Deadlocks or exhausted thread pools.
  - Long garbage-collection pauses.
  - Slow database queries.
  - Memory leaks.
  - Misconfigured environment variables.
  - Application still starting up even though the health check already passed.
- A request can pass through the ALB, Security Group, and Nginx successfully yet still return HTTP 504 because the application is waiting on the database. Never judge system health solely from the EC2 `Running` status.

#### 7. Check System Resources and Limits
- Low CPU does not guarantee a healthy application. Also inspect memory, swap, disk, inodes, load average, process count, open files, and TCP connections. Common warning signs include:
  - Low CPU while workers are blocked on I/O.
  - Near-exhausted memory triggering OOM Kills.
  - Full disk preventing the web server from writing logs or temporary files.
  - Exhausted connection pools forcing new requests to queue.
  - Exhausted file descriptors preventing new sockets from opening.
- **CloudWatch Agent** helps publish OS-level memory, disk, and system logs to CloudWatch instead of relying solely on default EC2 metrics.

---

### Failure-Point Breakdown

```text
User
  ↓ [DNS or Internet issue]
ALB Listener
  ↓ [Listener rule, TLS certificate, or idle timeout issue]
Target Group
  ↓ [Unhealthy target, wrong port, or failing health check]
Security Group / NACL / Route Table
  ↓ [Inbound or return ephemeral traffic blocked]
EC2 OS
  ↓ [CPU, memory/OOM, disk, process, or listening port issue]
Web Server
  ↓ [Nginx/Apache upstream or timeout misconfiguration]
Application
  ↓ [Database, external API, thread pool, or slow query]
Response to User
```

---

### Elimination Mindset During Incidents
- Avoid changing multiple components simultaneously because doing so obscures the root cause. Record the incident timestamp, affected targets, and results at each step.
- **Health check failing:** Prioritize port, path, protocol, Security Group, and web server logs.
- **Health check passing but users see 502:** Inspect live request paths, upstream responses, ALB access logs, and web server error logs.
- **Users see 504:** Measure latency at each layer and inspect timeouts, workers, database, and external APIs.
- **Single target affected:** Focus on that EC2 instance and its local processes.
- **All targets affected:** Inspect ALB, recent deployments, network policies, shared dependencies, or shared application configuration.

---

### Operational Notes
- **Health checks are not synthetic monitoring:** Health checks only verify minimum readiness. Add real endpoint testing and monitor error rates from the user perspective.
- **Never open all ports to test quickly:** Verify exact Security Group references and required ports rather than opening `0.0.0.0/0`.
- **Do not reboot EC2 immediately:** Rebooting can destroy transient log evidence without fixing configuration or dependency failures.
- **Align timeouts across layers:** ALB, Nginx, application servers, database clients, and API clients should have consistent timeouts so outer layers do not time out before inner layers finish.
- **Monitor both targets and the load balancer:** Distinguish ALB-generated errors from target-returned errors using CloudWatch metrics and access logs.
- **Prepare diagnostic access in advance:** Systems Manager, CloudWatch Agent, and log read permissions accelerate incident investigation without exposing extra management ports.

---

### Conclusion
An EC2 `Running` state only proves that the virtual machine has not stopped. Determining whether the application truly serves users requires inspecting the entire request path—from User, ALB, Target Group, Security Group, OS, and Web Server down to the Application and its downstream dependencies.

HTTP 502 typically points to connection failures or invalid responses, while HTTP 504 typically points to timeouts. The most effective troubleshooting method remains outside-in elimination combining health checks, CloudWatch metrics, ALB access logs, web server logs, and direct host inspection on EC2.

Presented as a structured checklist, this approach shortens incident isolation time and avoids reactive actions such as opening all ports or rebooting servers immediately.

---

### References
- [AWS — Troubleshoot Your Application Load Balancers](https://docs.aws.amazon.com/elasticloadbalancing/latest/application/load-balancer-troubleshooting.html)
- [AWS — Response Code Metrics for Elastic Load Balancing](https://docs.aws.amazon.com/elasticloadbalancing/latest/classic/ts-elb-http-errors.html)
- [AWS — AWSSupport-TroubleshootALB5XXErrors](https://docs.aws.amazon.com/systems-manager-automation-runbooks/latest/userguide/automation-awssupport-troubleshootalb5xxerrors.html)
- [AWS — Application Load Balancer CloudWatch Metrics](https://docs.aws.amazon.com/elasticloadbalancing/latest/application/load-balancer-cloudwatch-metrics.html)
- [AWS — Security Group Rules](https://docs.aws.amazon.com/vpc/latest/userguide/security-group-rules.html)
- [AWS — Control Subnet Traffic with Network ACLs](https://docs.aws.amazon.com/vpc/latest/userguide/vpc-network-acls.html)
- [AWS — AWS Systems Manager Run Command](https://docs.aws.amazon.com/systems-manager/latest/userguide/run-command.html)
- [AWS — Install the CloudWatch Agent Using Systems Manager](https://docs.aws.amazon.com/AmazonCloudWatch/latest/monitoring/installing-cloudwatch-agent-ssm.html)
