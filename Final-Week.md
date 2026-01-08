Date Range: 02/01/2026 - 09/01/2026

Status: In Progress 🚧

Priority: CRITICAL 🔴
🎯 Weekly Objectives

This week focuses on polishing the system, ensuring stability, finalizing documentation, and preparing for the demo day.

    System Integration: Ensure C++ App and PostgreSQL talk seamlessly via Docker Compose.

    Quality Assurance: Check for memory leaks and handle edge-case errors.

    Documentation: Finalize README.md, INSTALL.md, MANUAL.md, and DECISION_LOG.md.

    Release: Tag the final version (v1.0.0) and push images to Docker Hub.

    Presentation: Create slides and rehearse the demo.

✅ Final Pre-Submission Checklist

Mark these as completed before sending the final email.
🛠 Technical

    [ ] Docker Compose: docker compose up --build works without errors on a fresh machine.

    [ ] Data Persistence: Database data survives docker compose down (Volumes check).

    [ ] Memory Leaks: Code checked with Valgrind or similar tools.

    [ ] CRUD Operations: Create, Read, Update, Delete functions verified manually.

    [ ] Clean Code: Removed debug prints, formatted code (clang-format).

🐳 Docker Hub (Mandatory)

    [ ] PostgreSQL Image: Pushed to [Student2_Username]/sis-project-postgres:v1.0

    [ ] App Image: Pushed to [Student2_Username]/sis-project-app:v1.0

    [ ] Accessibility: Verified that images are Public (tested pulling without login).

    [ ] Links: Docker Hub links added to README.md.

📄 Documentation

    [ ] README.md: Contains project summary, team info, and Docker Hub links.

    [ ] INSTALL.md: Validated by following steps on a clean environment.

    [ ] DECISION_LOG.md: All major decisions recorded.

    [ ] Wiki: All weekly reports updated.

📦 Repository & Git

    [ ] All Issues closed.

    [ ] All Feature branches merged into develop.

    [ ] develop merged into main.