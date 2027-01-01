---
layout: project
permalink: /:title/
category: projects

meta:
  keywords: "Data Management, Medallion Architecture, Data Warehousing"

project:
  title: "Untangling & Redesigning the Sales Commissions Data Model"
  type: "Data Management"
  url: ""
  logo: "/assets/images/projects/sales-commissions/sales-commissions-medallion-architecture.jpeg"
  tech: "Data Management, Medallion Architecture, Data Warehousing"
  year: "2016 - Present"


images:
  - image:
    url: "/assets/images/projects/sales-commissions/sales-commissions-medallion-architecture.jpeg"
    alt: "Sales Commissions Medallion Architecture"
  
---
<p>At a managed IT services company, sales commissions ran on a heavily customised legacy warehouse processes where years of ad-hoc patches, one-off rules and manual overrides had made the original model unrecognisable. Because the putput directly calculated pay sent to payroll, every ad-hoc exception carried real financial and trust risk.</p> 

<p>I redesigned the underlying relational models to a <b>Medallion-architectured warehousing</b>, separating raw ingestion (Bronze) from business logic (Silver) and standardising the commission model (Gold) around clear counting grainsm effective dates and hierarchies.</p>

<p>In corporate Sales Operations, things moved fast, but data couldn't be treated that way without creating rework. I partnered with stakeholders to map data flows, separate real rules from legacy workarounds and build foundational documentation - which includes a <b>data dictionary</b>, business definitions and a <b>Record of Processing Activities (ROPA)</b> - giving us defined, governed rules so we could still act fast without breaking things.</p>

<p>The result was a single, auditable source of truth feeding both Payroll calculations and a <b>Power BI</b> performance dashboard secured with Row-Level Security (RLS), ensuring each salesperson could only see their own figures while keeping reporting aligned with actual payouts.</p>

<p>With clean schemas, mapped data lineage and well defined business rules in place, the foundation is also theoretically <b>AI-ready</b> - structured and governed so future automation or AI tools can draw reliable context rather than amplifying legacy guesswork.</p>