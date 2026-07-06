# Project Overview

## About the Project
SMG-web is a high-end, premium web application built for a forward-thinking Social Media Marketing (SMM) agency. The primary goal is to immediately grab the user's attention with unique, modern animations, a dark-mode first design, and a seamless user experience. It serves as the agency's digital portfolio and lead generation engine.

## The Problem It Solves
Standard agency websites fail to stand out. Mid-level businesses looking for SMM services need to see creativity and technical excellence from the first second they land on the page. SMG-web solves this by providing an unforgettable first impression, clear presentation of services, and a frictionless way to submit requests (zayafka). 

## Pages
```text
/                  → Homepage (High impact hero, brief about, services overview, lead form CTA)
/about             → About the agency, team, vision
/services          → Detailed SMM services, pricing or tiers
/projects          → Portfolio / Case Studies with dynamic filtering
/contact           → Dedicated Contact Page (Lead Generation Form)
/dashboard         → Protected Admin Panel to manage leads (zayafkalar), projects, and content
```

## Core User Flow
- **Public User:** Arrives at the site, gets wowed by animations (reactbits.dev), reads services/projects, and submits a request via the `/contact` page.
- **Admin:** Logs in securely via `/dashboard`, views submitted requests, updates project portfolio, and manages site content.

## Key Features
- **Premium Aesthetics:** Dark mode support, advanced Framer Motion and Reactbits animations.
- **Multi-language (i18n):** Support for multiple languages (Uzbek, Russian, English) for broader reach.
- **Dynamic Content:** Projects and Leads are managed via a Supabase backend.
- **Secure Dashboard:** Supabase Auth restricted only to the agency admin. No public sign-ups.

## Target Audience
Mid-level businesses, entrepreneurs, and brands looking for professional Social Media Marketing services.

## Success Criteria
- User is immediately engaged by the hero animation and design.
- Contact form submissions (leads) are securely saved in Supabase and visible in the Admin Dashboard.
- The site feels blazing fast (Vite) and looks perfect on both desktop and mobile.
