---
title: Coop Game Home
layout: home
nav_order: 1
---

# Welcome to the Coop Game

The **Coop Game** is a research tool developed to assist autistic children in developing cooperative skills. This project is a collaboration between the Department of Computer Science and the Department of Psychology at Bar-Ilan University.

## Overview

The Coop Game is an innovative blend of various technologies designed to create a seamless and dynamic experience for users. Below is a detailed overview of the different components and technologies involved in this project.

### Game Technology

- **Game Development**: The game is developed using **Phaser**, a powerful cross-platform game development framework for JavaScript. The HTML version ensures accessibility and a smooth gaming experience across different devices.
  - [Phaser](https://phaser.io){:target="\_blank"}
  - [Phaser Community](https://discord.com/invite/phaser){:target="\_blank"}

### Backend Infrastructure

- **Serverless Computing**: The backend is entirely serverless, with all functionalities based on cloud functions deployed on **Google Cloud Platform (GCP)**. This architecture ensures scalability and efficient resource management.
- **Database**: The project utilizes **MongoDB** for its database needs, providing robust and flexible data storage solutions.

### Additional Services

1. **Admin Panel**: An admin panel provides access to analytical data and information for each user. This panel helps researchers and administrators manage and analyze game data effectively. Not actively maintained — see the [Admin Panel page]({% link docs/Addons/Admin-Panel.md %}) for its status and for a note on a URL that was corrected here on 2026-12-15.
   - [Admin Panel Platform](https://admin-panel-791222378113.europe-central2.run.app/login){:target="\_blank"}
   - [GitHub Repository](https://github.com/Etelis/Coop-Admin-Panel){:target="\_blank"}
2. **PDF Creator**: A service for creating PDFs with participant information, facilitating the documentation and analysis of individual progress and data.
3. **Prolific Survey Template**: The participant-facing interface for Prolific studies, where a participant enters their completion code and answers the demographic and feedback questions. Backed by the `prolific-*` cloud functions and the `prolific/participants` collection.
   - [Prolific Survey](https://prolific-survey-791222378113.europe-central2.run.app){:target="\_blank"}
4. **Coop Game Website**: This website is the main entry point for the Coop Game. It provides information about the game, its features, and how to get started.
   - [Coop Game Website](https://www.coopworld.net){:target="\_blank"}
   - [GitHub Repository](https://github.com/CoOp-World/Co-Op-Website){:target="\_blank"}
5. **Coop User Management**: This service is used to manage users.
   - [Coop User Management](https://co-op-user-management-791222378113.europe-central2.run.app){:target="\_blank"}
   - [GitHub Repository](https://github.com/CoOp-World/Co-op-user-management){:target="\_blank"}
6. **Coop Game**: This service is used to run the game.
   - [GitHub Repository](https://github.com/CoOp-World/CO-OP-client){:target="\_blank"}
7. **Repository Documentation**: A repository-by-repository guide that explains what each codebase does, how it works, and how it fits into the project.
   - [Repository Docs](docs/Repositories/){:target="\_blank"}

## Getting Started with Coop Game Development

Explore the comprehensive guides and documentation provided on this site to get started with Coop Game development:

- **Explore Phaser**: Learn the basics of game development using the Phaser framework. Set up your development environment, create sprites, manage game physics, and integrate sound and music.
- **Backend Development with Python on GCP**: Explore the Python-based backend hosted on GCP, which handles multiplayer interactions, data storage, and real-time game state synchronization. Learn how to deploy and manage backend infrastructure using Google Cloud Platform services.
- **Project History**: Design decisions, early meeting outcomes and the roadmap from the team's former Notion workspace are kept in the [Project History]({% link docs/Project History/index.md %}) section. Notion has been retired.
- **GitHub Repository**: The source code is hosted on GitHub, allowing developers to contribute, report issues, and collaborate. The repository includes setup instructions and guidance for running the game locally.
  - [GitHub Organization](https://github.com/CoOp-World){:target="\_blank"}
- **GitHub Pages for Documentation**: This site uses GitHub Pages and the Just the Docs theme, providing a user-friendly documentation site that can be easily maintained and updated alongside game development.
