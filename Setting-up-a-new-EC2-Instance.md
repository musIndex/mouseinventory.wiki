This could easily be adapted for any linux distro as well.

These instructions assume you are already familiar with AWS and basic linux commands.

# Install Tomcat
1. Create a new EC2 T2-micro instance using the "Amazon Linux 2" AMI.
3. Modify the security groups to allow TCP traffic over port 8080 from anywhere. This is the default port used by Tomcat.
2. Login to the new server and run the following commands:

```
sudo yum update
sudo yum install java-1.8.0-openjdk-devel tomcat tomcat-webapps tomcat-admin-webapps
```

3. Edit the `/usr/share/tomcat/conf/tomcat-users.xml` to add a Tomcat user for deploying the mouse database.
4. Start Tomcat with `sudo systemctl start tomcat`
5. Enable Tomcat to start at reboot `sudo systemctl enable tomcat`

# Install MariaDB
We're using MariaDB (and OpenJDK) since Oracle is a terrible company and made installing it's "open-source" software painful.

Run

```
printf "[mariadb]\nname = MariaDB\nbaseurl = http://yum.mariadb.org/10.4/centos7-amd64\ngpgkey=https://yum.mariadb.org/RPM-GPG-KEY-MariaDB\ngpgcheck=1\n" | sudo tee -a /etc/yum.repos.d/MariaDB.repo
sudo yum update
yum install MariaDB-server MariaDB-client -y
sudo systemctl start mariadb.service
sudo systemctl enable mariadb.service
sudo /usr/bin/mysql_secure_installation
sudo mysql -u root
> CREATE DATABASE mouse_inventory;
> CREATE USER 'mouseuser'@'localhost' IDENTIFIED BY '<SQL-PASSWORD>';
> GRANT SELECT,UPDATE,INSERT,DELETE ON mouse_inventory.* TO 'mouseuser'@'localhost' WITH GRANT OPTION;
> exit;
sudo mysql -u root mouse_inventory < <MYSQL-BACKUP>
printf 'ft_min_word_len=2\nft_stopword_file=""\n' | sudo tee -a /etc/my.cnf
