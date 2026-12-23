# Cloud Lab 8 Submission — Cost Estimation

- **Student name:** LOU Chumdararith
- **Student ID:** e20220360
- **Date completed:** 2026-12-23
- **Public estimate link:** https://calculator.aws/#/estimate?id=b96d0fb167c38fa187c6fbc0cdb882840e95de13
- **CSV export:** [estimate.csv](estimate.csv)

---

## 1. Services added

![](images/01-services-added.png)

## 2. Load balancer configuration

![](images/02-load-balancer.png)

## 3. EC2 configuration

![](images/03-ec2.png)

## 4. Cost summary

![](images/04-summary.png)

| Service | Monthly cost (USD) | 12-month cost (USD) |
|---|---:|---:|
| Elastic Load Balancing | 51.47 | 617.64 |
| Amazon EC2 | 32.19 | 386.31 |
| Amazon RDS for MySQL | 285.07 | 3,420.84 |
| **Total** | **368.73** | **4,424.76** |

## 5. CSV export

![](images/05-csv-export.png)

## 6. Shared link

![](images/06-share-link.png)

---

## Questions

1. Amazon RDS for MySQL costs the most in my estimate at $285.07 a month, which is way more than EC2 and the load balancer combined. The main reason is it uses a `db.m6g.large` instance with Multi-AZ turned on, so AWS runs a standby copy of the database and its 100 GB storage in a second zone.
2. When I switched RDS from Multi-AZ to Single-AZ without saving it, the monthly cost dropped from $285.07 to $162.61. Both the instance cost ($221.92 down to $110.96) and storage cost ($23.00 down to $11.50) were cut in half. What I'd lose is the standby database in another Availability Zone, so there's no automatic failover if that zone goes down.
3. With Daily spike traffic, I only pay for the 2nd instance during the 8 hours and 30 minutes of peak time on Monday through Friday. Nights and weekends drop back down to 1 instance. Running 2 instances all day every day would waste money paying for idle compute during quiet hours.
4. Estimating the cost before deploying helps me catch expensive choices early, like picking Multi-AZ or a big RDS instance, before I get a surprise bill. It also makes it easy to compare options and share a clear budget number with a team before building anything.
