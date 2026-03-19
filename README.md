# SQL Project: Data Job Analysis and Skill Planning

This project uses SQL to analyze data-related job postings and understand what skills are most demanded and most associated with higher salaries (with a focus on `Data Analyst` roles).

The end goal is practical: translate market signals from real job descriptions into a prioritized skill plan so you know what to learn next (and why).

## Project Goal

1. Identify the **top-paying Data Analyst roles** (by average annual salary).
2. Find the **skills commonly required** for those top-paying roles.
3. Measure the **most demanded skills** across Data Analyst postings.
4. Measure which skills are linked to **higher average salaries**.
5. Combine the above into an **“optimal skills”** view to support career planning.

## Data / Schema Requirements

The SQL in `project_sql/` expects a database with the following (or equivalent) tables/columns:

- `job_postings_fact` columns: `job_id`, `job_title_short`, `job_location`, `salary_year_avg`, `job_posted_date`, `company_id`
- `company_dim` columns: `company_id`, `name` (company name)
- `skills_job_dim` columns: `job_id`, `skill_id`
- `skills_dim` columns: `skill_id`, `skills` (skill name)

You may need to adjust column/table names if your dataset uses a different schema.

## Queries Included (in `project_sql/`)

Run these in numeric order.

### 1. `project_sql/1_top_paying_jobs.sql`

Selects the **top 10** `Data Analyst` jobs (location = `Anywhere`) ordered by `salary_year_avg DESC`, including company name.

Key filters:

- `job_title_short = 'Data Analyst'`
- `job_location = 'Anywhere'`
- `salary_year_avg IS NOT NULL`

### 2. `project_sql/2_top_paying_job_skills.sql`

Builds on the top-paying jobs (from a CTE named `top_paying_jobs`) and returns the **skills** associated with those jobs by joining:

- `top_paying_jobs` -> `skills_job_dim` -> `skills_dim`

This helps answer: *“What skills show up in the highest-paying Data Analyst postings?”*

> Note: This file also includes written insights/comments summarizing common skills observed in the top-paying roles.

Chart:

![Top 10 Most In-Demand Skills for High-Paying Data Analyst Roles (2025)](assets/Code_Generated_Image__2_-0baefd93-3a0c-401b-9cdf-afe9f16d1c71.png)

This highlights which skills appear most frequently across the highest-paying Data Analyst postings (2025).

### 3. `project_sql/3_top_demanded_skills.sql`

Counts how many times each skill appears across Data Analyst job postings (location = `Anywhere`, `salary_year_avg` not null), then returns the top 5 by demand frequency.

This helps answer: *“Which skills are most commonly required for Data Analyst roles?”*

### 4. `project_sql/4_top_paying_skills.sql`

Computes the **average salary per skill** for Data Analyst roles (again filtering to `salary_year_avg IS NOT NULL`), then returns the top 25 skills by `AVG(salary_year_avg)`.

This helps answer: *“Which skills are associated with higher pay?”*

Chart:

![Top 10 Paying Skills and Top 10 Most In-Demand Skills](assets/Code_Generated_Image__3_-a51a9b61-8d50-47c5-bb6e-2c68c7dc48ac.png)

![Average Salary by Skill ($)](assets/Code_Generated_Image-824fbcdc-318f-4f3b-829b-3d2891b1adc0.png)

Together, these charts connect market pay signals to skill demand (left) and show average salary associated with specific skills (right).

### 5. `project_sql/5_optimal_skills.sql`

Creates two CTEs:

- `skills_demand`: demand count per skill
- `average_salary`: average salary per skill

Then joins them together so you can see, per skill:

- how demanded it is (`demand_count`)
- how it correlates with salary (`avg_salary`)

The final results are ordered by `avg_salary DESC`.

This helps answer: *“What are the most ‘optimal’ skills to prioritize based on salary (and also view demand)?”*

Chart:

![Average Annual Salary Associated with Top 10 Most In-Demand Skills](assets/Code_Generated_Image__1_-b0f8435c-1014-42b1-ba45-c6bca7520bd4.png)

This is based on the “optimal skills” join (Q5): demand count + average salary per skill, visualized for the top 10 demanded skills.

## How to Run

1. Load your dataset into a SQL database matching the schema requirements above.
2. Execute the files in order: `project_sql/1_top_paying_jobs.sql`, `project_sql/2_top_paying_job_skills.sql`, `project_sql/3_top_demanded_skills.sql`, `project_sql/4_top_paying_skills.sql`, `project_sql/5_optimal_skills.sql`.
3. Review the output tables to guide your skill learning roadmap.

### Postgres (`psql`) example

If your tables are already loaded in a Postgres database, you can run each script with `psql` like this:

```bash
psql -d your_database_name -f project_sql/1_top_paying_jobs.sql
psql -d your_database_name -f project_sql/2_top_paying_job_skills.sql
psql -d your_database_name -f project_sql/3_top_demanded_skills.sql
psql -d your_database_name -f project_sql/4_top_paying_skills.sql
psql -d your_database_name -f project_sql/5_optimal_skills.sql
```

If your database credentials are not handled via `PG*` environment variables, you may also need to provide `-U your_user_name` (and/or `-h your_host`).

## What I Learned (How This Helps Skill Development)

From the analysis (especially the top-paying-job skills query), the most consistently appearing skills for high-paying Data Analyst roles include:

- `SQL` (foundation for data querying and analysis)
- `Python` (automation, scripting, and analytics workflows)
- `Tableau` (strong presence for analytics/BI visualization needs)

For more specific observations (skill frequency across the top-paying roles), see the written notes embedded in `project_sql/2_top_paying_job_skills.sql`.

This supports a simple career-planning workflow:

1. Start with the **demand + salary fundamentals** (e.g., SQL and Python).
2. Add **high-paying/market-dominant tools** (e.g., Tableau/BI ecosystem).
3. Use `project_sql/5_optimal_skills.sql` to prioritize skills that align with your target role’s market pay signals.

## Notes

- This repo focuses on analysis scripts and documentation.
- The dataset itself is not included here (you may need to provide the dataset separately depending on licensing).

## Files

- `README.md` - GitHub-ready project documentation
- `project_sql/` - SQL scripts used for the analysis
- `sql_course.session.sql` - additional exploratory SQL used during the session

