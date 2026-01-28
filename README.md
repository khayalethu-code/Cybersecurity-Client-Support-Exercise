# Cybersecurity-Client-Support
# PROJECTNAME Cybersecurity-Client-Support ##

## Scenario ##

A major news publication has revealed sensitive private information about Daikibo Industrials, our client. A production problem has caused its assembly lines to stop, threatening the smooth operation of supply chains relying on Daikibo’s products. The client suspects the security of their new status board may have been breached.

## Project Objectives ##

* Support a client during a cybersecurity breach

* Apply incident response skills to guide a client through the process of identifying and managing a breach.

* Analyze web activity logs for suspicious behavior

* Develop the ability to read, interpret, and extract meaningful insights from log files.

* Identify the source of a data breach

* Use investigative techniques to trace unusual activity back to its origin.

* Differentiate between normal and suspicious user activity

* Strengthen analytical skills by answering scenario-based questions that highlight risky behaviors.

* Communicate findings effectively to stakeholders

* Present clear, actionable explanations of breach sources and suspicious activity to non-technical clients.

### Skills Learned ##

* Computer Networking
* Log Analysis
* Web Security
  
### Tools Used ##

* GitHub  - for version control, documentation, and sharing the project publicly.

* Microsoft Word -  for drafting reports, documenting findings, and structuring the incident response write‑up.

* Notepad  - for quick log inspection, note‑taking, and lightweight text editing during analysis.

##  Value to the Organization ##

* Improved Incident Response Readiness - Builds the ability to react quickly and effectively when a breach occurs.

* Enhanced Threat Visibility - Log analysis skills help uncover suspicious activity that might otherwise go unnoticed.

* Reduced Downtime & Losses - Faster detection and response minimizes financial, reputational, and operational damage.

* Client & Stakeholder Confidence - Demonstrates that the organization can handle breaches professionally and transparently.

* Knowledge Transfer - Analysts trained in these skills can mentor others, raising the overall security maturity of the team.

## Impact on the Organization ##

* Stronger Security Posture - Proactive detection and response reduces the likelihood of future breaches.

* Operational Efficiency - Automation and structured analysis save time compared to manual investigation.

* Regulatory Compliance - Proper breach handling supports compliance with data protection laws (GDPR, HIPAA, etc.).

* Reputation Protection - Quick, clear communication during incidents helps maintain trust with customers and partners.

* Strategic Decision-Making - Insights from log analysis can guide investments in better tools, policies, and defenses.

## Steps ##

## Step 1 ##

This is the web_activity.log with so many verbose information 

<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/1f26cdf3-c613-437d-950b-97e5d336e4d9" />

## Step 2: Normal login flow (baseline) ##

A normal user session looks like this:

* GET / → 401 Unauthorized

* GET /login + resources (login.css, login.js)

* POST /login - 200 Success

* GET / again - now authorized with a userId

* GET dashboard resources (index.css, index.js)

* GET /api/factory/status → then specific machine queries

* NB: This is the “expected” pattern.

## Step 3: Review each IP block ##

## Normal-looking sessions ##

1. 192.168.0.50 (User ID: 5Eckr4DTaLLDaDMGqmMJ3g)

<img width="1873" height="408" alt="image" src="https://github.com/user-attachments/assets/1264077a-ff09-4650-bc52-fcb72a99a13d" />

* Logs in, checks Meiyo factory status.

* Short, focused session → looks normal.

2. 192.168.0.38 (User ID: irHRppZK35peUiTjxPuCdL)

<img width="1914" height="476" alt="image" src="https://github.com/user-attachments/assets/d0403182-d226-4765-bca9-eea4f467b316" />

* Logs in, checks Seiko factory and one machine (LaserWelder).

* Normal, limited activity.

3. 192.168.0.47 (User ID: t9aWDiPQ5Eg89da1kcqp26)
4. 
<img width="1919" height="525" alt="image" src="https://github.com/user-attachments/assets/f1742025-80a1-49d5-ab2e-cc497ddb7089" />

* Logs in, checks Seiko factory, then Berlin factory.

* Slightly broader, but still plausible user behavior.

⚠️ ## Suspicious sessions ##
1. 192.168.0.73 (User ID: 1FtyZHWX9c8JJTZiYqq4Bs)
 
<img width="1909" height="958" alt="image" src="https://github.com/user-attachments/assets/1e72f8cd-6d87-4d62-af16-197dfaedbff3" />

* Logs in, then queries multiple factories and machines in quick succession:

* Meiyo → LaserWelder

* Berlin → LaserCutter, MetalPress

* Back to Meiyo → HeavyDutyDrill

* This looks like systematic probing or data scraping.

2. 192.168.0.25 (User ID: bqZd59gNjgDxywqXFEtjT6)
   
<img width="1919" height="784" alt="image" src="https://github.com/user-attachments/assets/531671a2-e0d1-4846-a56b-b76eab4012e3" />

* Multiple sessions across different dates.

* Queries Seiko, Meiyo, Berlin factories and multiple machines (CNC, MetalPress, Furnace).

* Extended activity across different factories = suspicious.

4. 192.168.0.117 (User ID: 5zo6DEqnYN4zHDZYtbCXMt)
   
<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/c82b8061-8f2e-4309-8de9-a41988e0c671" />
<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/55199229-a061-437b-97cf-3500d4e4f168" />

* Very long sequence: Berlin → Furnace → ConveyorBelt → Meiyo → LaserWelder.

* Multiple factories, repeated queries.

* Looks automated or unauthorized.

5. 192.168.0.51 (User ID: pi39xN2d89ije7wfR7Du2y)
   
<img width="1917" height="513" alt="image" src="https://github.com/user-attachments/assets/08a91f0f-ab42-4437-8e78-391050779b86" />

* Queries Meiyo → multiple machines → Shenzhen factory.

* Cross-factory access suggests suspicious behavior.

6. 192.168.0.100 (User ID: 5CJfYcJAMKAkhEQZLPAuTy)
   
<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/cf90854c-1672-4e3d-b7f5-68925a0190e2" />
<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/5061fb20-5201-4535-a64b-7fdcf52735cb" />

* Very long session across Berlin, Meiyo, Seiko, Shenzhen factories.

* Multiple machines queried systematically.

* Strong sign of automation or data scraping.

7. 192.168.0.108 (User ID: 3ZBu4TumfETr3ruTL4A7ZM)
   
<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/e2c17680-2286-4f6b-95a3-534f088a44ae" />
<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/45933a0c-3bb9-49a6-8efb-afc6ddc50c31" />

* Queries Meiyo, Shenzhen, Seiko factories.

* Multiple machines in sequence.

* Suspicious cross-factory probing.

8. 192.168.0.95 (User ID: 2tc3ZXAMyqzxfGX6AvQ8gj)
   
<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/24325e6e-3703-4166-8537-cfdf8beddd4d" />

* Queries Seiko → multiple machines → Berlin factory.

* Again, cross-factory activity.

   ## Executive Summary ##
 
Daikibo Industrials experienced a suspected breach of its internal manufacturing status dashboard. A major news outlet reported sensitive information, raising concerns about unauthorized access. An investigation was conducted to determine whether the breach could have originated from the internet and to identify suspicious user activity within the company’s intranet.

Findings confirm that the dashboard is internal-only and cannot be accessed directly from the internet. However, several user accounts exhibited suspicious behavior, including cross-factory queries, repeated API requests, and systematic probing of machine statuses. These patterns suggest possible automation or data scraping, which could expose sensitive operational data and disrupt supply chains.
  
## Step 5: Final conclusion ##

* The breach could not have come directly from the internet → all IPs are internal (192.168.x.x).

* Suspicious activity is linked to specific user IDs making systematic, cross-factory queries.

* These patterns suggest automation or unauthorized data scraping.
