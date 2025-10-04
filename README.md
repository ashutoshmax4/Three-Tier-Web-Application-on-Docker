# Three-Tier Web Application (Docker Compose)

**Project type:** Demo three-tier web application (Web / App / DB)
**Purpose:** Containerize a simple PHP web app using **Nginx (web tier)**, **PHP-FPM (app tier)**, and **MySQL (db tier)** with Docker Compose. This README uses the repository layout where app code lives in `app/code` and is mounted inside containers as `/app/code`.

---

## Table of Contents

* [Overview](#overview)
* [Architecture](#architecture)
* [Tech Stack](#tech-stack)
* [Repository Structure](#repository-structure)
* [Files (examples)](#files-examples)
* [Step-by-step Setup & Run](#step-by-step-setup--run)
* [Verify the Setup](#verify-the-setup)
* [Troubleshooting](#troubleshooting)
* [Push to GitHub](#push-to-github)
* [Useful Commands](#useful-commands)
* [Next Steps / Improvements](#next-steps--improvements)

---

## Overview

This project demonstrates a reproducible three-tier architecture:

* **Nginx** serves static files and forwards PHP requests to **PHP-FPM**,
* **PHP-FPM** runs the PHP application and connects to **MySQL**,
* **MySQL** stores persistent data in a Docker volume.

Everything can be started with `docker compose up --build -d`.

---

## Architecture

```
[Browser] <--> [Nginx container] <--> [PHP-FPM container (app)] <--> [MySQL container (db)]
```

* Communication between containers uses Docker network and service names (`app`, `db`, `web`).
* PHP connects to the DB using host `db` (service name) — **not** `localhost
