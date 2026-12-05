# Mishwar (formerly MAGYM Logistics)

A multi-vendor delivery platform for local restaurants and pharmacies. One basket can hold items from several shops, and checkout splits it into a part for each one, with its own rider.

A three-milestone team project for CSEN 501 (Databases I) at the German University in Cairo, September to December 2026. **Complete:** all three milestones were delivered. The project was built as MAGYM Logistics; in December 2026 the team renamed the web app Mishwar (مشوار, Egyptian Arabic for an errand or a trip) and gave it a new design. The repository and the database keep the old name.

**[Case study](https://mm6111.github.io/projects/magym-logistics/) · [Try the live app](https://mm6111.github.io/projects/magym-logistics/live/) · [EERD (PDF)](https://github.com/MM6111/magym-logistics/blob/main/milestones/ms1/eerd.pdf)**

SQL Server · T-SQL · Python · Flask

[![The Mishwar home page: Many shops. One basket. At your door.](https://mm6111.github.io/assets/img/magym-app-720.webp)](https://mm6111.github.io/projects/magym-logistics/live/)

| Milestone | Deliverable | Files |
| --- | --- | --- |
| 1 | Enhanced entity-relationship diagram and a relational schema of 25 relations | [`milestones/ms1`](https://github.com/MM6111/magym-logistics/tree/main/milestones/ms1) |
| 2 | A 25-table SQL Server database with T-SQL stored procedures, functions and 8 reporting views. Passes all 108 public tests. | [`milestones/ms2/Team_44.sql`](https://github.com/MM6111/magym-logistics/blob/main/milestones/ms2/Team_44.sql) |
| 3 | Mishwar, a Flask web app with a dashboard for each role, in English and Egyptian Arabic | [`milestones/ms3`](https://github.com/MM6111/magym-logistics/tree/main/milestones/ms3) |

## How an order moves

1. A customer fills a basket with products from local businesses.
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

The third milestone puts a Flask interface on the database. Admins see platform health, manage zones, riders and businesses, and read revenue reports. Partners manage their business and products. Riders follow their deliveries. Customers browse shops, check out a split basket and follow their orders. The interface works in English and Egyptian Arabic, with right-to-left layout for Arabic, and in day and night themes with two colour palettes.

In December 2026 the team renamed the app Mishwar, gave it a new cream, pistachio and burgundy design with a shopping-basket logo, and added:

- Search that opens any page or action from the keyboard (K, Ctrl+K or /), on every role's pages.
- A short tour on a first visit, and installing the site as an app with an offline page.
- Live updates as each part of a customer's order moves on, and a printable receipt for delivered orders.
- Mishwar Bolt, a help assistant for customers (not AI) that answers from their own orders: where an order is, cancelling, rating, vouchers and whether a shop is open.
- An apology and clear options when an order runs more than two hours late.
- CSV downloads of every report, nearby shops and vouchers on the customer home page, and the products that need attention on the partner home page.

I built the admin's zone and insight pages:

- A platform health dashboard on the admin home page that flags any order whose totals do not add up.
- Zone management, where a super admin creates zones and changes delivery fees.
- A comparison of zones by businesses, orders, delivery speed and commission over a chosen date range.
- A daily revenue report: where the day's money came from and what the platform earned.
- Rider rankings for a period, with the best riders and those falling behind.
- A market page with the best-selling products and the businesses customers rate highest and lowest.
- A reusable date-range picker with preset periods, used by the zone comparison and rider rankings.

[My commits in this repository](https://github.com/MM6111/magym-logistics/commits/main/?author=MM6111)

## The live app

The [live app](https://mm6111.github.io/projects/magym-logistics/live/) runs the team's code on its own SQL Server database, built from the project's SQL files. It follows the team repository, and the database starts again from the seed data with each update. Seed accounts and their passwords are in [`seed_data.sql`](https://github.com/MM6111/magym-logistics/blob/main/milestones/ms2/official/seed_data.sql).

## About this fork

This is my copy of the team repository, [Adam-Ahmed1/magym-logistics](https://github.com/Adam-Ahmed1/magym-logistics), and it stays in sync with it automatically.

Mohamed Mostafa Hassan · [Portfolio](https://mm6111.github.io) · [LinkedIn](https://www.linkedin.com/in/mm611)
