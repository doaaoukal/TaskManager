## 11. Production Deployment

The Task Manager application was successfully deployed to an AWS EC2 virtual machine running Ubuntu 24.04 LTS.

The deployment process included:

- Connecting to the EC2 instance remotely using SSH.
- Installing and verifying Git, Docker, and Docker Compose.
- Cloning the TaskManager repository onto the VPS.
- Building the application Docker images.
- Starting the application services using Docker Compose.
- Verifying that the Laravel, Go Backend, and Nginx containers were running.
- Accessing the application through the EC2 public IP address.

**Production URL:**

http://13.48.27.213:8000/tasks

## 12. Deployment Challenges and Solutions

During the production deployment process, several challenges were encountered:

### 12.1 Limited Server Memory

The EC2 instance had limited available RAM. The host MySQL service was consuming memory even though the Task Manager application uses SQLite.

**Solution:** The unused host MySQL service was stopped to free memory and allow the Docker containers to run more reliably.

### 12.2 Docker Container Issues

Some containers stopped unexpectedly during the deployment process.

**Solution:** Docker Compose was used to inspect container status, restart services, and check logs to identify possible issues.

### 12.3 Laravel Artisan Commands

Running Laravel Artisan commands directly on the VPS host resulted in errors because the Laravel dependencies were installed inside the application container.

**Solution:** Artisan commands were executed inside the Laravel Docker container using Docker Compose.

### 12.4 Deployment Verification

After starting the services, it was necessary to verify that the application was accessible and functioning correctly.

**Solution:** The container status was checked using Docker Compose, and the application was tested through its public EC2 URL. Adding, editing, and deleting tasks were also tested successfully.

## 13. Final Deployment Status

The production deployment was completed successfully.

- Laravel application: Running.
- Go Backend API: Running and healthy.
- Nginx web server: Running.
- Public application access: Verified.
- Task management operations: Tested successfully.

The deployment provided practical experience in cloud computing, Linux server administration, Docker containerization, application deployment, and troubleshooting.

All main application services were successfully deployed and verified on the AWS EC2 instance.
