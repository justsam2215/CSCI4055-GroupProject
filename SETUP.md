# Setup (Ubuntu / WSL)

1. Install: sudo apt install default-jdk mysql-server
2. Start MySQL: sudo service mysql start
3. The application defaults to the existing `company` database login used by Dr. Smith: user `root` with an empty password.
4. To use the team's `projuser` setup instead, in `sudo mysql`: CREATE DATABASE company; CREATE DATABASE company2;
   CREATE USER 'projuser'@'localhost' IDENTIFIED BY 'your_password';
   GRANT ALL PRIVILEGES ON company.* TO 'projuser'@'localhost';
   GRANT ALL PRIVILEGES ON company2.* TO 'projuser'@'localhost';
5. Load data if needed: mysql -u projuser -p company < buildCOMPANYdb.sql  (repeat for company2)
6. The tracked JDBC driver is in `lib` and `.classpath` loads it automatically when the repository is imported into Eclipse.
7. For `projuser`, set both overrides (do not commit credentials):
   export DB_USER='projuser'
   export DB_PASS='your_password'
8. Compile: javac -cp "lib/mysql-connector-j-8.4.0.jar" EmployeeSearchFrame.java
9. Run: java -cp ".:lib/mysql-connector-j-8.4.0.jar" EmployeeSearchFrame
