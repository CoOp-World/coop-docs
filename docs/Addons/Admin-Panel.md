---
layout: default
title: Admin Panel
nav_order: 8
parent: Addons
---

# Coop Admin Panel

The Coop Admin Panel repository contains the admin dashboard used to inspect analytical data and user information.

It is primarily a researcher-facing tool for monitoring platform data and supporting administrative tasks.

## What It Does

- Shows analytical data about users and gameplay.
- Supports administrative review workflows.
- Provides a login-protected management interface.

## Access Information

- **Repository**: [Coop Admin Panel](https://github.com/Etelis/Coop-Admin-Panel){:target="_blank"} — note that this repository is hosted under a personal GitHub account, not under the `CoOp-World` organisation.
- **Cloud Run service**: `admin-panel`, region `europe-central2`, in the `co-op-world-game` project.
- **Dashboard URL**: [Admin Panel Platform](https://admin-panel-791222378113.europe-central2.run.app/login){:target="_blank"}

## Status

The last commit to the repository is from July 2024 and the deployed revision dates from May 2024. The service is not actively maintained. Check with the project owner before relying on it, and see the project decision log for its current status.

## Key Components

- Admin dashboard UI.
- Authentication and access controls.
- User analytics and reporting views.

## How It Works

The admin panel gathers the relevant platform data and organizes it into an operational dashboard. That gives the research team a central place to inspect usage, review player data, and support day-to-day management.

---

## Correction note — 2026-12-15

**What was wrong.** Until this edit, the **Dashboard URL** on this page (and the matching link on the site home page) pointed to `https://prolific-survey-xpdmwwgl7a-lm.a.run.app/login`. That address does not belong to the admin panel at all. `prolific-survey` is the **Prolific participant interface** — the page an online study participant lands on to enter a completion code and answer the demographic and feedback questions. It is backed by the `prolific-*` cloud functions (see Backend → Functions) and by the [`prolific/participants`]({% link docs/MongoDB/Collections/prolific__participants.md %}) collection. The home page already listed the Prolific survey separately from the admin panel, so the two entries contradicted each other.

**Why it mattered.** Anyone trying to find or evaluate the admin panel was sent to an unrelated service, and could reasonably have concluded that the admin panel was the participant survey, or that the two were the same system. That is the kind of error that is cheap to fix once and expensive to rediscover.

**How the correct target was established.** From the repository's own deployment workflow, `.github/workflows/gcr-deploy.yml`, which builds the image and runs `gcloud run deploy "admin-panel" --region "europe-central2"` in the `co-op-world-game` project. The service name and region above come from that file, not from inference.

**What was changed.** The dashboard URL on this page and on the home page now point to the `admin-panel` service; the home page's "Prolific Survey Template" entry now carries the `prolific-survey` URL, which is where it belonged; and the Status and repository notes above were added.
