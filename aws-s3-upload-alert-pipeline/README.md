# AWS S3 File-Upload Email Alert Pipeline

An event-driven serverless notification pipeline on AWS that automatically sends an email alert whenever a new object is uploaded to an Amazon S3 bucket.

---

## Project Overview

In real-world cloud environments, teams need instant visibility when critical files (logs, reports, backups, or data drops) arrive in object storage without manually polling buckets. This project builds an automated, serverless alerting workflow in the **Asia Pacific (Mumbai) — `ap-south-1`** region using core AWS services and least-privilege IAM permissions.

### Key Highlights
- **100% Serverless & Event-Driven:** Zero servers to manage; triggers automatically only when an object upload occurs.
- **Least-Privilege Security:** Custom IAM execution role scoped strictly to required SNS publish and CloudWatch logging actions.
- **Full Observability:** Execution logs, payload details, and delivery status captured in Amazon CloudWatch Logs.

---

## Architecture Summary

```text
[ User / Application ]
         │
         │  1. Uploads file (s3:ObjectCreated:*)
         ▼
[ Amazon S3 Bucket ] ──── 2. Event Notification ────▶ [ AWS Lambda (Python) ]
                                                              │
                                   ┌──────────────────────────┴──────────────────────────┐
                                   │ 3. Writes execution logs                            │ 4. Publishes alert message
                                   ▼                                                     ▼
                       [ Amazon CloudWatch Logs ]                             [ Amazon SNS Topic ]
                                                                                         │
                                                                                         │ 5. Delivers email
                                                                                         ▼
                                                                               [ Email Subscriber ]
