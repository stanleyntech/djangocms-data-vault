Django CMS Data Vault
Project Overview

In many organizations, data stays trapped in dashboards. This project is a Django CMS Plugin that allows administrators to embed "Live Data Insights" directly into corporate CMS pages. It acts as a secure bridge between a production Data Warehouse (PostgreSQL/Snowflake) and a public-facing or internal CMS.
Key Implementation Details

    Custom CMS Plugin: A drag-and-drop component for the Django CMS placeholder system.

    Secure Query Builder: Admin-only interface to select pre-approved "Data Views," preventing SQL injection while allowing data flexibility.

    Caching Layer: Uses Redis to cache query results for 1 hour, ensuring that high-traffic CMS pages don't overwhelm the production database.

    Visual Components: Integrated with Chart.js, allowing users to toggle between "Value Cards" (e.g., Total Revenue) and "Trend Charts" via the CMS UI.

Detailed Tech Stack

    Framework: Django / Django CMS

    Frontend: JavaScript (Chart.js), Tailwind CSS

    Cache: Redis

    Database Connectivity: Django ORM / SQLAlchemy (for external connections)
