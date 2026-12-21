# AuraBrew – Omnichannel Coffee Shop Management System

*Status:* Planning & Documentation Phase (UI/UX & Development in progress)

## Overview
AuraBrew is a modern, full-stack omnichannel platform designed to digitize coffee shop operations across Web, Mobile, and In-Store Staff dashboards.

## Core Modules
- *Customer Web Portal:* Menu browsing, drink customization, table reservations, and online ordering.
- *Customer & Rider Mobile App:* On-the-go ordering, real-time order tracking, and QR-based loyalty rewards.
- *Admin & Staff Dashboard:* Real-time order queue (Kitchen Display System), menu management, and sales analytics.

## Key User Roles (RBAC)
- Guest User
- Registered Customer
- Barista (Kitchen Staff)
- Waiter (Floor Staff)
- Delivery Rider
- Administrator (Owner)

## Order Fulfillment Workflows
- *Pickup:* PENDING → PREPARING → READY_FOR_PICKUP → COMPLETED
- *Dine-In:* PENDING → PREPARING → READY_TO_SERVE → SERVED
- *Delivery:* PENDING → PREPARING → READY_FOR_DELIVERY → OUT_FOR_DELIVERY → DELIVERED

## Proposed Technology Stack
- *UI/UX:* Figma
- *Web Frontend:* Next.js (React), TypeScript, Tailwind CSS
- *Mobile App:* React Native (Expo)
- *Backend:* Node.js, Express.js
- *Database & ORM:* PostgreSQL, Prisma ORM
- *Hosting:* Vercel, Render / Supabase

## Documentation
- [AuraBrew Proposal](./01_Project_Proposal.docx)
- [AuraBrew SRS](./02_SRS_Document.docx)
- [Database Schema](./03_Database_Design.docx)
