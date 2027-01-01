---
layout: project
permalink: /:title/
category: projects

meta:
  keywords: "Data Management, Medallion Architecture, Data Warehousing"

project:
  title: "Untangling the Sales Commissions Data Model"
  type: "Data Management"
  logo: "/assets/images/projects/sales-commissions/sales-commissions-thumbnail.svg"
  tech: "Data Management, Medallion Architecture, Data Warehousing"
  year: "2026"


images:
  - image:
    url: "/assets/images/projects/sales-commissions/sales-commissions-medallion-architecture.svg"
    alt: "Sales Commissions Medallion Architecture"
  
---
<p>At a managed IT services company, sales commissions ran on a heavily customised legacy data model, where years of ad-hoc patches and manual overrides had made the original model unrecognisable. Because the output directly calculated pay sent to payroll, every exception made carried real financial and trust risk.</p> 

<p>I redesigned the underlying relational models to a Medallion-architectured model, separating raw ingestion (Bronze) from business logic (Silver) and standardising the commission model (Gold) around clear KPI grains, effective dates and hierarchies that was flexible enough to accomodate shifting sales compensation plans.</p>

<p>In sales operations, things moved fast, but data should not be treated that way. I partnered with stakeholders to establish real, governed rules and build foundational documentation - which includes a data dictionary, business glossary and a Record of Processing Activities (ROPA) - so we could still act fast without breaking things.</p>

<p>The result was a single, auditable source of truth feeding both Payroll calculations and a Power BI performance dashboard secured with Row-Level Security (RLS), ensuring each salesperson could only see their own figures while keeping reporting aligned with actual payouts.</p>

<p>With clean schemas, mapped data lineage and well defined business rules in place, the foundation is also theoretically AI-ready - structured and governed so future automation or AI tools can draw reliable context rather than amplifying legacy guesswork.</p>