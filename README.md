# Language Institute ERP & Data Warehouse

End-to-end operational database, ETL pipeline, and multi-page Power BI analytics solution designed for a multi-branch language institute.

## Architecture & Workflow
1. **Operational Database (`LanguageInstituteERP`):** Relational SQL Server schema tracking branches, language levels, teachers, students, batches, sessions, attendance, payments, exams, and placement tests.
2. **ETL & Data Warehouse (`LanguageInstituteDW`):** Automated SSIS ETL workflows extracting, transforming, and loading operational records into a dimensional Star Schema model.
3. **Business Intelligence (`Power BI`):** Multi-page interactive dashboards covering financial overview, attendance & batches, academic performance, and individual student profiles.

## Recommendations
- Monitor attendance and exam scores early across batches and branches to identify and support at-risk students.
- Balance instructor workloads and session scheduling across morning, evening, and weekend batches.

## Project Previews
- `Lan1.png`: Overview & Financials Dashboard
- `Lan2.png`: Attendance & Batches Dashboard
- `Lan3.png`: Academic Performance Dashboard
- `Lan4.png`: Student Profile / Details Dashboard
- `Lan5.png`: SSIS ETL Control Flow (`Package.dtsx`)
- `Lan6.png`: SQL Server Relational Schema Creation (`LanguageInstituteERP`)
- `Lan7.png`: SQL Server Seed Data Population
