# [cite_start]NB1 Project - Web2 Assignment [cite: 1, 2]


## About The Project
[cite_start]This project is a comprehensive Laravel-based web application that manages and displays data regarding Hungarian football[cite: 13, 62]. [cite_start]It demonstrates modern web development practices including responsive design, robust authentication, database management, and cloud deployment[cite: 12, 32, 75, 293]. 

## Key Features

* [cite_start]**Responsive & Dynamic UI:** The frontend is built using Tailwind CSS, automatically configured via Laravel Breeze[cite: 14, 15, 17]. [cite_start]It utilizes Blade components (`x-app-layout`, `x-guest-layout`) for a dynamic layout design[cite: 30]. [cite_start]The landing page features a modern hero section and responsive feature cards using SVG icons[cite: 66, 69, 71].
* [cite_start]**Authentication & Role Management:** Standard authentication (login, register, logout) is handled by Laravel Breeze[cite: 34, 35]. [cite_start]Users are categorized into three database-level roles: Visitor, Registered Visitor (default upon registration), and Admin[cite: 41, 49, 51, 52].
* [cite_start]**Relational Database & ORM:** The database consists of linked tables for Clubs (`klubok`), Positions (`posztok`), and Players (`labdarugok`) using foreign keys[cite: 82, 83, 84]. [cite_start]It is populated with over 300 player records using Laravel Seeders[cite: 88]. [cite_start]Data is queried efficiently using Eloquent ORM's Eager Loading to prevent N+1 query issues[cite: 91, 100, 103].
* [cite_start]**Messaging System:** Visitors can send messages to the site owners via a Contact form, which includes strict server-side validation before saving to the database[cite: 114, 115, 132]. [cite_start]Authenticated users have access to a secure "Messages" menu where they can view their sent messages in reverse chronological order[cite: 148, 149].
* [cite_start]**Data Visualization:** The application integrates the Chart.js library to render a dynamic bar chart that displays the total number of players per club[cite: 193, 194].
* [cite_start]**Secure Admin CRUD:** Administrators have exclusive access to a CRUD (Create, Read, Update, Delete) interface to manage football clubs[cite: 229, 230, 231]. [cite_start]This is heavily protected by a custom `AdminMiddleware` that hides the menu items and blocks unauthorized route access[cite: 268, 270]. [cite_start]Safe deletion is ensured by catching foreign key exceptions if a club still has associated players[cite: 261, 262].

## Tech Stack
* [cite_start]**Backend:** PHP, Laravel Framework, Eloquent ORM [cite: 16, 77, 92]
* [cite_start]**Frontend:** Tailwind CSS, Blade Templates, Chart.js [cite: 15, 23, 193]
* [cite_start]**Database:** MySQL [cite: 297]

## Deployment
[cite_start]Due to the limitations of free PaaS hosting tiers, the application utilizes a hybrid deployment strategy[cite: 294]:
* [cite_start]**Database:** Hosted on Railway.app configured on a public network[cite: 297, 301].
* [cite_start]**Application:** The Laravel code is deployed from GitHub to Koyeb[cite: 305]. 
* [cite_start]**Configuration:** The two services are connected via environment variables securely stored in Koyeb[cite: 315]. [cite_start]Database migrations and initial seeding were executed directly via the Koyeb shell[cite: 321].
