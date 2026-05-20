# NB1 Project - Web2 Assignment

## About The Project
This project is a comprehensive Laravel-based web application that manages and displays data regarding Hungarian football. It demonstrates modern web development practices including responsive design, robust authentication, database management, and cloud deployment. 

## Key Features

* **Responsive & Dynamic UI:** The frontend is built using Tailwind CSS, automatically configured via Laravel Breeze. It utilizes Blade components (`x-app-layout`, `x-guest-layout`) for a dynamic layout design. The landing page features a modern hero section and responsive feature cards using SVG icons.
* **Authentication & Role Management:** Standard authentication (login, register, logout) is handled by Laravel Breeze. Users are categorized into three database-level roles: Visitor, Registered Visitor (default upon registration), and Admin.
* **Relational Database & ORM:** The database consists of linked tables for Clubs (`klubok`), Positions (`posztok`), and Players (`labdarugok`) using foreign keys. It is populated with over 300 player records using Laravel Seeders. Data is queried efficiently using Eloquent ORM's Eager Loading to prevent N+1 query issues.
* **Messaging System:** Visitors can send messages to the site owners via a Contact form, which includes strict server-side validation before saving to the database. Authenticated users have access to a secure "Messages" menu where they can view their sent messages in reverse chronological order.
* **Data Visualization:** The application integrates the Chart.js library to render a dynamic bar chart that displays the total number of players per club.
* **Secure Admin CRUD:** Administrators have exclusive access to a CRUD (Create, Read, Update, Delete) interface to manage football clubs. This is heavily protected by a custom `AdminMiddleware` that hides the menu items and blocks unauthorized route access. Safe deletion is ensured by catching foreign key exceptions if a club still has associated players.

## Tech Stack
* **Backend:** PHP, Laravel Framework, Eloquent ORM
* **Frontend:** Tailwind CSS, Blade Templates, Chart.js
* **Database:** MySQL

## Deployment
Due to the limitations of free PaaS hosting tiers, the application utilizes a hybrid deployment strategy:
* **Database:** Hosted on Railway.app configured on a public network.
* **Application:** The Laravel code is deployed from GitHub to Koyeb. 
* **Configuration:** The two services are connected via environment variables securely stored in Koyeb. Database migrations and initial seeding were executed directly via the Koyeb shell.
