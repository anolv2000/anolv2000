# Cyran Aizan

Data Engineer, Database Administrator and BI Developer, based in Clarksville, Tennessee.

I've spent more than ten years working with databases: SQL Server, Azure SQL, Oracle and MySQL. Over time my work moved from keeping databases healthy to building what runs on top of them: pipelines that turn raw exports into clean data, models that hold business rules, and the dashboards and apps people actually use.

I currently work as a SQL Server Database Administrator II and Computer Security Specialist at the Regional Network Enterprise Center at Fort Campbell, Kentucky. Before that I served in the U.S. Army (2019–2023). I'm also working on a doctorate in Computer Science with a concentration in Artificial Intelligence at Westcliff University. I speak English and French.

## LEPUS

LEPUS is the largest thing I've built on my own. It's a management system for a commercial rabbit farm in Bénin, and it has been running the farm's daily operations since October 2026: breeding, health, feed stock, slaughter, sales, payroll and reporting.

I designed the data model (50 tables, 28 views) in PostgreSQL on Supabase, wrote the business logic as 70 transactional SQL functions, and secured it with row-level security across 7 roles. The farm's history came from Google Sheets and AppSheet, so I wrote the import scripts and reconciliation checks to move it over. A scheduled job checks the data every day and raises alerts. Around 600 automated checks cover the database, and the app is written in Flutter.

## Work projects

**Vulnerability reporting pipeline.** Monthly vulnerability-scan exports used to be summarized by hand in Excel pivot tables. I replaced that with a pipeline from CSV exports through SharePoint and Power Query into a Power BI dashboard, with per-site workbooks sent out each month by Power Automate.

**Training compliance dashboard.** A Power BI report that tracks cyber-awareness training and acceptable-use agreement compliance across the organization.

**Account inactivity reminders.** A Power Automate and SharePoint flow that warns users 7, 3 and 1 day before their account reaches the inactivity limit, so accounts stop getting disabled.

**Warehouse inventory reporting.** Power BI reports on material usage by technician and on inventory levels.

Outside work, I practice end-to-end pipelines on public datasets (currently the Olist e-commerce dataset) and build websites for small businesses.

## Tools I use

- Data engineering: SQL, ETL/ELT, Power Query, data modeling, data migration
- Databases: SQL Server, Azure SQL, PostgreSQL, Oracle, MySQL, T-SQL, PL/pgSQL
- BI and automation: Power BI, DAX, Power Automate, SharePoint
- Cloud and platforms: Azure, Supabase, Windows Server
- Development: Flutter, Dart, HTML, CSS, JavaScript, Git

## Certifications

- Microsoft Certified: Azure Database Administrator Associate (DP-300)
- Microsoft Certified: Windows Server Hybrid Administrator Associate
- CompTIA Security+
- Cisco CCNA

## Contact

[LinkedIn](https://www.linkedin.com/in/cyran-aizan-allagbe/) · [Email](mailto:anolv2000@gmail.com)
