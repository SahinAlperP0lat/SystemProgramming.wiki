# Week 3 – Docker & DevOps Improvements

## Objective
The objective of Week 3 was to enhance the existing Docker infrastructure by improving security, maintainability, and development workflow. This week focused on environment variable management, Docker Compose configuration improvements, and applying a professional Git workflow.

---

## Docker Compose Improvements

During Week 3, the Docker Compose configuration was refined to improve container stability and development efficiency.

### Improvements made:
- Added `tty: true` to the application container to keep it running in interactive mode and prevent unexpected exits.
- Added a bind mount volume (`.:/app`) to synchronize the project directory between the host machine and the container, enabling live code updates during development.
- Ensured that application and database services communicate over a dedicated Docker bridge network.

---

## Environment Variable Management

To improve security and follow best practices, sensitive configuration values were externalized.

### Implemented changes:
- Created a `.env` file to store database credentials and connection parameters.
- Updated `docker-compose.yml` to use environment variables instead of hard-coded values.
- Passed database connection details to the application container via environment variables.
- Added `.env` to `.gitignore` to prevent sensitive data from being committed to the repository.

This approach aligns with real-world DevOps configuration management practices.

---

## Git Workflow and Version Control

A professional Git workflow was applied throughout Week 3 development:

- All changes were implemented on a dedicated feature branch (`feature/rapor-AliEmir-Nur`).
- Clear and descriptive commit messages were used.
- Changes were pushed to the remote repository using secure authentication.
- A Pull Request was opened from the feature branch to the `develop` branch to keep the `main` branch stable.

This workflow improves collaboration, code review, and project stability.

---

## Testing and Validation

All changes were tested on an Ubuntu virtual machine.

### Validation steps:
- Verified that both application and PostgreSQL containers start successfully.
- Confirmed PostgreSQL automatic recovery using persistent volumes.
- Ensured the database was ready to accept connections.
- Validated live file synchronization via bind-mounted volumes.

No runtime errors were observed during testing.

---

## Outcome

By the end of Week 3:
- The Docker setup became more secure and maintainable.
- Development workflow was improved with live synchronization.
- Sensitive configuration data was protected from version control.
- A clean and professional Git-based development process was established.

Week 3 objectives were completed successfully and prepared the project for future development phases.
