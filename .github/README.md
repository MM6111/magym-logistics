# MAGYM Logistics

A multi-vendor delivery platform for local restaurants and pharmacies. One cart can hold items from several shops, and checkout splits it into a suborder for each one.

A three-milestone team project for CSEN 501 (Databases I) at the German University in Cairo, September to December 2026. **Complete:** all three milestones were delivered.

**[Case study](https://mm6111.github.io/projects/magym-logistics/) · [Try the live app](https://mm6111.github.io/projects/magym-logistics/live/) · [EERD (PDF)](https://github.com/MM6111/magym-logistics/blob/main/milestones/ms1/eerd.pdf)**

SQL Server · T-SQL · Python · Flask

| Milestone | Deliverable | Files |
| --- | --- | --- |
| 1 | Enhanced entity-relationship diagram and a relational schema of 25 relations | [`milestones/ms1`](https://github.com/MM6111/magym-logistics/tree/main/milestones/ms1) |
| 2 | A 25-table SQL Server database with T-SQL stored procedures, functions and 8 reporting views. Passes all 108 public tests. | [`milestones/ms2/Team_44.sql`](https://github.com/MM6111/magym-logistics/blob/main/milestones/ms2/Team_44.sql) |
| 3 | A Flask web app with a dashboard for each role, in English and Egyptian Arabic | [`milestones/ms3`](https://github.com/MM6111/magym-logistics/tree/main/milestones/ms3) |

## How an order moves

1. A customer fills a cart with products from local businesses.
2. At checkout the order splits into one suborder per business. The payment belongs to the main order.
3. Riders deliver each suborder.
4. The customer leaves feedback on each suborder separately.

Zones decide where the platform delivers and what delivery costs. Vouchers give customers discounts. There are four roles (admin, partner, rider and customer) and two kinds of business (restaurant and pharmacy).

## Milestone 1: the design

We modelled the platform as an enhanced entity-relationship diagram, then mapped it to a relational schema. I worked on the EERD.

- [Complete EERD (PDF)](https://github.com/MM6111/magym-logistics/blob/main/milestones/ms1/eerd.pdf)
- [Relational schema (PDF)](https://github.com/MM6111/magym-logistics/blob/main/milestones/ms1/relational-schema.pdf)
- [Editable EERD (draw.io)](https://github.com/MM6111/magym-logistics/blob/main/milestones/ms1/magym-logistics.drawio), which opens in [diagrams.net](https://app.diagrams.net/)

## Milestone 2: the database

We turned the schema into a Microsoft SQL Server database covering accounts and administration, the catalogue and checkout, delivery and refunds, and reporting.

I built the database's setup and its zone and moderation side:

- The database itself, and the procedures that create every table, drop them, drop every procedure, function and view, and clear all the data.
- Creating delivery zones and changing their fees.
- Suspending a business, which takes its products off sale and cancels and refunds every suborder that was not picked up yet, and reinstating it.
- Reports on active businesses per zone, a zone's orders and platform commission over a date range, and one day's revenue by zone and business type.

## Milestone 3: the web app

The third milestone puts a Flask interface on the database. Admins see platform health, manage zones, riders and businesses, and read revenue reports. Partners manage their business and products. Riders follow their deliveries. Customers browse shops, check out a split cart and follow their orders. The interface works in English and Egyptian Arabic, with right-to-left layout for Arabic.

I built the admin's zone and insight pages:

- A platform health dashboard on the admin home page that flags any order whose totals do not add up.
- Zone management, where a super admin creates zones and changes delivery fees.
- A comparison of zones by businesses, orders, delivery speed and commission over a chosen date range.
- A daily revenue report: where the day's money came from and what the platform earned.
- Rider rankings for a period, with the best riders and those falling behind.
- A market page with the best-selling products and the businesses customers rate highest and lowest.

[My commits in this repository](https://github.com/MM6111/magym-logistics/commits/main/?author=MM6111)

## The live app

The [live app](https://mm6111.github.io/projects/magym-logistics/live/) runs the team's code on its own SQL Server database, built from the project's SQL files. It follows the team repository, and the database starts again from the seed data with each update. Seed accounts and their passwords are in [`seed_data.sql`](https://github.com/MM6111/magym-logistics/blob/main/milestones/ms2/official/seed_data.sql).

## About this fork

This is my copy of the team repository, [Adam-Ahmed1/magym-logistics](https://github.com/Adam-Ahmed1/magym-logistics), and it stays in sync with it automatically.

Mohamed Mostafa Hassan · [Portfolio](https://mm6111.github.io) · [LinkedIn](https://www.linkedin.com/in/mm611)
