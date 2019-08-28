This could easily be adapted for any linux distro as well.

These instructions assume you are already familiar with AWS and basic linux commands.

# Install Tomcat
1. Create a new EC2 T2-micro instance using the "Ubuntu 18.04" AMI.
3. Modify the security groups to allow TCP traffic over port 8080 from anywhere. This is the default port used by Tomcat.
2. Login to the new server and run the following commands:

```
sudo apt update
sudo apt install mariadb-server tomcat9 tomcat9-admin openjdk-8-jdk
// Edit the `/usr/share/tomcat/conf/tomcat-users.xml` to add a Tomcat user for deploying the mouse database.
// you'll want to add a user with both the 'manager-gui' and 'manager-script' roles
sudo systemctl enable tomcat9
sudo systemctl start tomcat9
```

# Install MariaDB
We're using MariaDB (and OpenJDK) since Oracle make installing it's "open-source" software painful.

```
sudo systemctl enable mariadb
sudo systemctl start mariadb
sudo /usr/bin/mysql_secure_installation
sudo mysql -u root
> CREATE DATABASE mouse_inventory;
> CREATE USER 'mouseuser'@'localhost' IDENTIFIED BY '<SQL-PASSWORD>';
> GRANT ALL PRIVILEGES ON mouse_inventory.* TO 'mouseuser'@'localhost' WITH GRANT OPTION;
> exit;
sudo mysql -u root mouse_inventory < <MYSQL-BACKUP>
printf '[mysqld]\nft_min_word_len=2\nft_stopword_file=""\n' | sudo tee -a /etc/my.cnf