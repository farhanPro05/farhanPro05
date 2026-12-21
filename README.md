<img src="assets/board.svg" width="100%" alt="Farhan Tanvir: a departure board of recent work, from the CI/CD pipeline in November 2026 back to Movie ROI in November 2025">

I'm Farhan. I build websites for clients and I'm learning DevOps. I studied Computer Science at North South University in Dhaka and graduated Magna Cum Laude. The AWS and Linux projects below are labs from my bongoDev DevOps course: I set up, ran, measured and tore down each one myself.

You can reach me on [LinkedIn](https://www.linkedin.com/in/farhan-tanvir-049889283/).

## Recent work

**[AWS CloudFormation CI/CD pipeline](https://github.com/farhanPro05/aws-cloudformation-cicd-pipeline)** · November 2026\
A push to `main` creates or updates a 9-resource AWS stack through GitHub Actions. It signs in with OIDC, so the repo holds no AWS keys. The first push created the stack in 1 min 7 s, and a one-line change updated it in 8 s.

**[Serverless DynamoDB to S3 backup](https://github.com/farhanPro05/serverless-dynamodb-s3-backup-pipeline)** · November 2026\
One Python Lambda loads records into DynamoDB and a second exports the table to a private S3 bucket every 2 minutes. EventBridge Scheduler ran the export 23 times in 3 hours without an error, and each role can reach only what its code needs.

**[Discount Vai](https://github.com/farhanPro05/discount-vai)** · October 2026\
An online store for a Bangladeshi men's clothing brand, with an admin panel for the owner, built on Next.js and Payload CMS with PostgreSQL. It supports cash on delivery, and SSLCommerz online payment is built in but stays off until the shop has a merchant account.

**[AKHI Furniture](https://github.com/farhanPro05/akhi-furniture)** · October 2026\
A showroom site in English and Bangla for a furniture brand in Dhaka, built with Astro and Tailwind CSS and checked by Playwright on every page from 360 to 1920 px wide. Nothing is sold online: every button opens WhatsApp, Messenger or a phone call.

**[Linux load test](https://github.com/farhanPro05/linux-load-test-farhan)** · September 2026\
Bash scripts that give a no-login service account a 256 MB tmpfs and fill it until writes fail. It ran out of space at the 26th file, and nothing else on the VM crashed. Other scripts run stress-ng and a cron monitor; I set up logrotate and SSH hardening by hand.

**[Movie ROI dashboard](https://github.com/farhanPro05/movie_roi_dashboard)** · November 2025\
I scraped film budgets and box office for 2018 to 2025 with Selenium, cleaned the data in Python and built Tableau dashboards on which films made money. Horror and concert films were among the best returns on budget, and Westerns among the worst.

In 2025 I was an Oracle APEX intern at MySoft Limited (September to November).
