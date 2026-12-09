# Nguyen Thanh Lam

Team Leader / Full Stack Developer at [HT Plus Software](https://htplus.jp/), Da Nang, Vietnam.

I have 7+ years of software development experience, building web systems with PHP/Laravel, Vue/Nuxt, React and Angular. At HT Plus I lead the teams on our production systems, interview candidates, train interns to fresher level, and have spoken at seminars at the University of Science and Technology – The University of Da Nang (Apr 2025, Oct 2026).

I work steadily, stay with a hard problem until it is solved, and like helping teammates. One example: I proposed connecting the office time-attendance device to our internal system, so timesheets are generated from check-in data and the back office no longer compiles them by hand.

## How I work with AI

I use Claude Code across the whole delivery cycle, as a closed loop:

- A subagent for each phase: Initiation & Planning, Requirement Analysis, System & UI/UX Design, Development, Testing (QA/QC), UAT & Deployment.
- Project Skills and CLAUDE.md conventions so every phase follows the team's standards.
- Model choice per task: lighter models for search and routine work, stronger ones for analysis, design and review, to keep token cost down.

I also build AI features with the Gemini API (translation, poster generation) and automate business workflows with n8n.

## Stack

- **Backend:** PHP, Laravel 9–12, CodeIgniter, Node.js, REST APIs, MySQL, PostgreSQL, Redis
- **Frontend:** Vue 3, Nuxt 3, React 18, Angular, Vuetify, Pinia
- **Infrastructure:** Docker, Dokploy, Nginx, AWS (S3, Lambda, API Gateway), GitHub Actions, GitLab CI
- **Payments and integrations:** Stripe subscriptions and webhooks, Apple IAP, Google Play Billing, Firebase, Socket.io
- **Project management:** PMP course (PMA, 2026), Agile/Scrum, Jira, Redmine

## Architecture and design patterns

Patterns I use in production Laravel code:

- **Repository and Service layer:** data access in repositories, business rules in services, thin controllers.
- **Strategy with Factory:** one strategy per billing provider (Stripe, Apple IAP, Google Play), OTP channel, request type or device type, resolved through a factory.
- **Adapter:** SMS gateways (Twilio, AWS SNS, SpeedSMS, Zalo, LINE) behind a single sender interface.
- **Template Method, Observer, Command:** abstract base strategies, model observers for change history and notifications, queued jobs for long-running work.
- **Dependency Injection, Chain of Responsibility, Policy:** container bindings to interfaces, middleware pipelines, authorisation in policy classes.
- **Null Object, Unit of Work, Idempotency:** log-only senders for test environments, transactions with row locks, idempotency keys on payments and webhooks.
- **Also:** query filters and scopes, form requests and API resources, typed enums, domain exceptions, Redis cache-aside, SOLID and MVC.

## Recent work

| Project | What it is | Stack |
| --- | --- | --- |
| HTP Loyalty | SaaS loyalty platform: QR points, offers and reviews for shops, Stripe subscriptions | Laravel 12, React 18, Stripe, Gemini API, Docker, Dokploy |
| HTPlus System | Internal HR and operations platform: attendance, leave, equipment, projects, approvals | Laravel 11, PostgreSQL, Vue 3, Vuetify 3, n8n |
| Imatomi | Real-estate appraisal platform for the Japanese market, with map data and price estimation | Laravel 9, Nuxt 3, Python, AWS Lambda, S3 |
| Real estate management (NAPA Global) | Property management for houses, apartments and office leases | Laravel, Vue, Nuxt, MySQL |
| ABELON Meet (VinaSaver) | Online meeting and event platform | Laravel, Angular, MySQL |

## Side projects

Company, product and e-commerce sites built and maintained outside office hours:

- Laravel: [youtubestore.vn](https://youtubestore.vn), [ttbgroup.vn](https://ttbgroup.vn) (Laravel 12, auto-deploy to Hostinger via GitHub Actions)
- WordPress / WooCommerce: [anthomevn.vn](https://anthomevn.vn), [centralbuild.au](https://centralbuild.au), [evoplumbenergysaver.com](https://evoplumbenergysaver.com), [giaiphapmkt.com](https://giaiphapmkt.com)
- FB Automations: a Python bot that scans Facebook groups for rental leads, reports them to Telegram and posts listings on command (Playwright, Telegram Bot API, Google Sheets).
- Hot News: a WordPress news theme with a built-in affiliate manager (link management, timed pop-ups, click tracking).

## Contact

- Email: [lnguyen24794@gmail.com](mailto:lnguyen24794@gmail.com)
- LinkedIn: [linkedin.com/in/lamnguyen247](https://www.linkedin.com/in/lamnguyen247/)
- Open to full-stack and team lead roles.
