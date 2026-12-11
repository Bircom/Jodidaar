# Jodidaar App — Development Plan & Intentions

## Project Overview
- **App Name:** Jodidaar
- **Platform:** iOS and Android (Flutter — APK and IPA)
- **Purpose:** Companion safety app with community hubs, medical partnerships, safety profiles, and care coordination

## Architecture

### Local Development (Current Phase)
```
Flutter App (iOS/Android)
       ↓ HTTPS
API Server: pi55 (ro.gogie.com)
       ↓ Secure connection
Database: go (PostgreSQL)
```

### Server Roles
| Server | Hostname | Role | Access |
|--------|----------|------|--------|
| pi55 | ro.gogie.com | API Server (reverse VPN, internet accessible) | `ssh pi55` |
| go | go | PostgreSQL Database Server | `ssh go` |

### Future Migration
- **Target:** Oracle Cloud Free Tier
- **Reason:** Production hosting, scalability, managed PostgreSQL
- **Timeline:** After local development and testing are complete

## Technology Stack
- **Frontend:** Flutter (Dart) — iOS APK and Android IPA
- **Backend API:** To be built on pi55 (Node.js, Python, or Dart/Serverpod)
- **Database:** PostgreSQL on `go`
- **Version Control:** GitHub (SSH access via Bircom org)
- **OpenAI:** API key stored in `.env` (never committed)

## Repository
- **GitHub Org:** Bircom
- **Repo Name:** Jodidaar
- **Local Path:** `C:\jodidaar\flutter_app\`
- **SSH Remote:** `git@github-bircom:Bircom/Jodidaar.git`

## Immediate Next Steps
1. [x] Create local Flutter project folder `C:\jodidaar\flutter_app\`
2. [x] Add PLAN.md with intentions
3. [ ] Create GitHub repo `Jodidaar` under Bircom org
4. [ ] Push local code to GitHub
5. [ ] SSH into pi55, verify `/var/www/ro.gogie.com/public_html/`
6. [ ] Add holder index page saying "Jodidaar" to ro.gogie.com
7. [ ] Verify PostgreSQL access on `go`
8. [ ] Create database user `jodidaar` on `go`
9. [ ] Design database schema
10. [ ] Build API server on pi55
11. [ ] Integrate Flutter app with API
12. [ ] Test on iOS and Android
13. [ ] Migrate to Oracle Cloud when ready

## Notes
- All API keys and database credentials stored in `.env` — never committed
- Flutter app must never connect directly to PostgreSQL — API server is the gateway
- Domain `ro.gogie.com` is internet accessible for API endpoints
- SSH key `id_ed25519_bircom` configured for GitHub Bircom org access