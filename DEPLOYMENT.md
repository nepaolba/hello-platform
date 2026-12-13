# Deployment Workflow - hello-platform

Dokumentasi alur lengkap build, push, dan deploy aplikasi **hello-platform** menggunakan Docker & Docker Hub, termasuk otomasi CI/CD via GitHub Actions.

- **Docker Hub**: [`servernbk/hello-platform`](https://hub.docker.com/r/servernbk/hello-platform)
- **GitHub**: [`nepaolba/hello-platform`](https://github.com/nepaolba/hello-platform)
- **Aplikasi**: Node.js + Express, listening di port `3000`
- **Endpoint**: `/` (JSON), `/health` (teks `OK`)

---

## 1. Prasyarat

- Docker Desktop (Windows/macOS) atau Docker Engine (Linux) sudah terpasang & berjalan
- Akun Docker Hub dengan akses **push** ke repositori `servernbk/hello-platform`
- Akses ke server target (pada praktik ini: mesin lokal Windows)
- (Untuk CI/CD) Repositori GitHub dengan dua repository secret:
  - `DOCKERHUB_USERNAME` = `servernbk`
  - `DOCKERHUB_TOKEN` = Access Token Docker Hub (scope: **Read & Write**)

Verifikasi Docker terpasang:
```bash
docker --version
