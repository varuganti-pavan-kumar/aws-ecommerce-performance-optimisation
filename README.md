# AWS Global E-Commerce Performance Optimisation

## Project Overview
Redesigned and optimised the cloud infrastructure for a globally accessed e-commerce application on Amazon Web Services. The existing architecture suffered from slow page load times due to single-origin content delivery. The solution implemented a multi-service AWS architecture to improve global performance, ensure high availability, and enable automatic scaling.

---

## Architecture

```
        Global Users (Worldwide)
                │
                ▼
        ┌───────────────┐
        │   Route 53    │  ← DNS Routing
        └───────┬───────┘
                │
                ▼
        ┌───────────────┐
        │  CloudFront   │  ← CDN (Edge Locations Worldwide)
        │  (CDN Cache)  │
        └───────┬───────┘
                │
        ┌───────┴────────┐
        │                │
        ▼                ▼
┌──────────────┐  ┌──────────────┐
│  Amazon S3   │  │     ELB      │  ← Elastic Load Balancer
│(Static Files)│  └──────┬───────┘
└──────────────┘         │
                ┌────────┼────────┐
                │        │        │
                ▼        ▼        ▼
           ┌────────┐ ┌──────┐ ┌──────┐
           │  EC2   │ │ EC2  │ │ EC2  │  ← Auto Scaling Group
           └────────┘ └──────┘ └──────┘
                │        │        │
                └────────┼────────┘
                         │
                         ▼
                  ┌─────────────┐
                  │    EFS      │  ← Shared File Storage
                  └─────────────┘
                         │
                         ▼
                  ┌─────────────┐
                  │ CloudWatch  │  ← Monitoring & Alerts
                  └─────────────┘


## Technologies Used

| Technology | Purpose |
|------------|---------|
| Amazon Route 53 | DNS routing and traffic management |
| Amazon CloudFront | CDN — cache content at global edge locations |
| Amazon S3 | Static asset storage |
| Elastic Load Balancer (ELB) | Traffic distribution across EC2 instances |
| Amazon EC2 | Application servers |
| Auto Scaling | Automatic instance scaling based on traffic |
| Amazon EFS | Shared file storage between EC2 instances |
| Amazon CloudWatch | Infrastructure monitoring and alerting |

---

## Problem Statement
A client's e-commerce application was experiencing:
- **Slow page load times** for international users
- **Single point of failure** — all traffic routed to one server
- **No auto scaling** — manual intervention required during traffic spikes
- **High origin load** — static content served directly from application servers

---

## Implementation Steps

### Step 1 — DNS Configuration with Route 53
- Configured Route 53 as the DNS service for the application domain
- Set up routing policies to direct traffic to CloudFront distribution
- Configured health checks to monitor application availability

### Step 2 — CloudFront CDN Integration
- Created CloudFront distribution with S3 and ELB as origins
- Configured edge locations to cache static content globally
- Set appropriate TTL (Time to Live) values for cached content
- Users now receive content from the nearest edge location instead of origin server

### Step 3 — Static Asset Storage with S3
- Moved all static files (images, CSS, JavaScript) to Amazon S3
- Configured S3 bucket as CloudFront origin for static content
- Reduced load on application servers significantly
- S3 serves static content directly through CloudFront

### Step 4 — High Availability with ELB
- Deployed Elastic Load Balancer in front of EC2 instances
- Configured health checks to monitor EC2 instance availability
- Load balancer distributes traffic only to healthy instances
- Eliminated single point of failure at application tier

### Step 5 — Auto Scaling Configuration
- Created Auto Scaling Group for EC2 instances
- Configured scaling policies based on CPU utilisation
- Set minimum, desired, and maximum instance counts
- Infrastructure automatically adds instances during traffic spikes
- Scales in during low traffic to optimise costs

### Step 6 — Shared File Storage with EFS
- Deployed Amazon EFS for shared file storage
- Mounted EFS on all EC2 instances in the Auto Scaling Group
- Ensures all instances access the same files regardless of which instance serves the request

### Step 7 — Monitoring with CloudWatch
- Configured CloudWatch metrics for EC2, ELB, and Auto Scaling
- Created CloudWatch alarms for CPU, network, and request count thresholds
- Set up notifications for infrastructure health events
- Dashboard created for centralised monitoring view

---

## Outcome
- ✅ Improved global page load times — content served from edge locations near users
- ✅ High availability — ELB and multiple EC2 instances eliminate single points of failure
- ✅ Auto scaling — infrastructure handles traffic spikes without manual intervention
- ✅ Reduced origin load — static content served from S3 via CloudFront
- ✅ Cost optimised — Auto Scaling reduces instances during low traffic periods
- ✅ Full observability — CloudWatch monitoring across all infrastructure components

---

## Key Learnings
- CloudFront dramatically reduces latency for global users by caching at edge locations
- Separating static and dynamic content (S3 vs EC2) improves performance and reduces costs
- Auto Scaling must be paired with ELB for truly elastic and highly available architecture
- EFS is essential when multiple EC2 instances need access to the same files
- CloudWatch should be configured from day one — not as an afterthought

---

## AWS Services Reference

| Service | Documentation |
|---------|--------------|
| Amazon Route 53 | https://docs.aws.amazon.com/route53/ |
| Amazon CloudFront | https://docs.aws.amazon.com/cloudfront/ |
| Amazon S3 | https://docs.aws.amazon.com/s3/ |
| Elastic Load Balancing | https://docs.aws.amazon.com/elasticloadbalancing/ |
| Amazon EC2 Auto Scaling | https://docs.aws.amazon.com/autoscaling/ |
| Amazon EFS | https://docs.aws.amazon.com/efs/ |
| Amazon CloudWatch | https://docs.aws.amazon.com/cloudwatch/ |
