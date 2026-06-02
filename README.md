# Task Management System (To-Do App)

A relational productivity workspace application built using the Laravel framework.

## Setup Instructions

Follow these step-by-step instructions to initialize the environment and database operations locally:

1. **Environment Initialization:** Ensure XAMPP (Apache & MySQL modules) is actively running.
2. **Database Configuration:** Create an empty database in phpMyAdmin named `task_manager_db`.
3. **Environment Syncing:** Ensure your `.env` file matches your local XAMPP configuration variables:
   ```env
   DB_CONNECTION=mysql
   DB_HOST=127.0.0.1
   DB_PORT=3306
   DB_DATABASE=task_manager_db
   DB_USERNAME=root
   DB_PASSWORD=