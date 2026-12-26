# Cloud Lab 8 Submission — Cost Estimation

Copy this template to `cc-lab-YOUR_ID/lab8/README.md` in your own repository. Follow [the instructions](lab8-instruction.md). Put your screenshots in `lab8/images/` and your CSV export in `lab8/estimate.csv`.

- **Student name:** Nget Darapich
- **Student ID:** e20221646
- **Learner Lab user name:** voclabs/user5622976=NGET_DARAPICH
- **Public estimate link:** https://calculator.aws/#/estimate?id=4ef1d87d9c43565cb0dfeff5992ecdf5aee955bd
- **CSV export:** [estimate.csv](estimate.csv)

---

## 1. Services added

![My Estimate with three services](images/01-services-added.png)

## 2. Load balancer configuration

![Elastic Load Balancing configuration](images/02-load-balancer.png)

## 3. EC2 configuration

![EC2 configuration](images/03-ec2.png)

## 4. Cost summary

![Estimate summary](images/04-summary.png)

| Service | Monthly cost (USD) | 12-month cost (USD) |
|---|---:|---:|
| Elastic Load Balancing | 51.47 | 617.64 |
| Amazon EC2 | 32.19 | 386.28 |
| Amazon RDS for MySQL | 285.07 | 3,420.84 |
| **Total** | **368.73** | **4,424.76** |

## 5. CSV export

![CSV export](images/05-csv-export.png)

## 6. Shared link

![Share dialog](images/06-share-link.png)

---

## Questions

1. Which service costs the most in your estimate? Give one reason from its configuration.
2. Change the RDS deployment from **Multi-AZ** to **Single-AZ** (do not save it in your shared estimate). How does the RDS cost change, and what do you lose by choosing Single-AZ?
3. The EC2 workload uses **Daily spike traffic** (1 instance, 2 at peak). Why is this cheaper than running 2 instances all the time?
4. Why is it useful to estimate the cost of an architecture **before** deploying it?

## Answers

1. Amazon RDS for MySQL costs the most ($285.07/month). The main reason is that it uses **Multi-AZ** deployment, which runs a backup standby database in another Availability Zone and roughly doubles the cost of the `db.m6g.large` instance and 100 GB storage.

2. When I changed it to Single-AZ, the RDS cost dropped by about half. However, by choosing Single-AZ, I lose high availability and automatic failover—meaning if the main database or Availability Zone goes down, the app will have downtime until it recovers.

3. It is cheaper because I only pay for 1 instance most of the time, and only pay for the 2nd instance during peak traffic hours (Monday–Friday). Running 2 instances all day and night would waste money on extra capacity that isn't needed.

4. It helps plan the budget in advance, compare cheaper vs. more reliable options (like Single-AZ vs. Multi-AZ), and avoid getting a surprise high bill from AWS after deploying.
## AI note (optional)

One suggestion an AI tool gave you and how you checked it.
