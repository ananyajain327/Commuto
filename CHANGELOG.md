# Changelog

All notable changes to **Commuto** are documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [1.0.0] - 2026-12-14

First public stable release of Commuto — a full-stack, real-time carpooling and
smart ride-sharing platform. 🎉

### Added
- **Authentication & Authorization**: JWT registration/login plus cryptographically
  verified Google OAuth 2.0, with role-based access control (`PASSENGER`, `DRIVER`, `ADMIN`).
- **Ride posting & search**: drivers publish scheduled trips (timings, seats, fares);
  passengers search and filter by origin, destination, and date.
- **Custom ride requests**: passengers broadcast on-demand pickup/drop requests with budgets.
- **Real-time tracking & interactive map**: live route visualization and driver coordinates
  using Leaflet + OpenStreetMap.
- **Safety Center & SOS**: emergency contact management and 1-click SOS that captures live
  GPS coordinates and broadcasts alerts to safety contacts.
- **Women-only commute mode**: dedicated filter for verified women-only travel.
- **In-app digital wallet & payments**: balance management with Razorpay top-ups and settlement.
- **Live ride chatrooms**: bi-directional messaging over Spring STOMP WebSockets.
- **Driver KYC verification**: license/vehicle document upload with admin approval workflow.
- **Ratings & reviews**: 5-star mutual rating system.
- **1-click dark mode**: glassmorphism "Electric Violet & Neon Obsidian" design system.
- **DevOps**: Docker Compose for full-stack local runs and a GitHub Actions CI pipeline
  (frontend lint/type-check/build, backend Maven `verify`, and Docker Compose validation).

### Infrastructure
- PostgreSQL 16 with Flyway migrations (v1–v7) and H2 for tests.
- Vercel deployment for the Next.js frontend.

### Notes
- This is the first tagged release; all prior commits are included in this baseline.

[1.0.0]: https://github.com/ananyajain327/Commuto/releases/tag/v1.0.0
