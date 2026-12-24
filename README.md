# Omeka S Digital Ocean Manual Installation Tutorial

This repository contains a step-by-step guide for installing [Omeka S](https://omeka.org/s/) on a [DigitalOcean Droplet](https://www.digitalocean.com/).  
It is written with **students, scholars, and cultural heritage professionals** in mind — people who are experts in their own fields but may not have much technical background.  

**Please note, this tutorial was designed for graduate students in the Cultural Heritage Informatics Initiative Graduate Fellowship.  When originally deployed, it was available on the closed CHI Knowledgebase.  It has been moved to GitHub for public access**

The tutorial is designed to do two things at once:
1. Help you successfully install and run Omeka S.  
2. Teach you the basics of how servers work, how to connect to them, and how software like Omeka S fits together with web servers, databases, and the command line.  

If you follow it carefully, you will not only have a working Omeka S installation but also a clearer picture of how server-based web applications are managed.  

---

This guide walks you through a **manual install of Omeka S** on a fresh [DigitalOcean Droplet](https://www.digitalocean.com/).  
It is written for **students and scholars with little to no server experience**. Every step explains **what you are doing** and **why** you are doing it, so you not only get Omeka S running but also learn how servers and web applications work.

---

## Table of Contents
1. [What is Omeka S?](#what-is-omeka-s)
2. [What You’ll Need](#what-youll-need)
3. [Step 1: Create the Droplet](#step-1-create-the-droplet-your-small-cloud-server)
4. [Step 2: Connect to the Server with SSH](#step-2-connect-to-the-server-with-ssh)
5. [Step 3: Create a Safe Admin User](#step-3-create-a-safe-admin-user-recommended)
6. [Step 4: Turn on a Simple Firewall](#step-4-turn-on-a-simple-firewall)
7. [Step 5: Update the System](#step-5-update-the-system)
8. [Step 6: Install Apache (the Web Server)](#step-6-install-apache-the-web-server)
9. [Step 7: Install PHP (the Language Omeka S Runs On)](#step-7-install-php-the-language-omeka-s-runs-on)
10. [Step 8: Install MySQL (the Database)](#step-8-install-mysql-the-database)
11. [Step 9: Download Omeka S](#step-9-download-omeka-s-into-your-web-folder)
12. [Step 10: Configure Omeka S Database Connection](#step-10-tell-omeka-s-how-to-reach-the-database)
13. [Step 11: Permissions for Files](#step-11-allow-apache-to-write-where-it-needs-to)
14. [Step 12: Configure Apache for Omeka S](#step-12-make-apache-serve-omeka-s-from-your-ip-or-domain)
15. [Step 13: Run the Web Installer](#step-13-run-the-omeka-s-web-installer)
16. [Step 14: Optional Domain and HTTPS](#step-14-optional-use-a-real-domain-and-https)
17. [Step 15: Verify and Explore Omeka S](#step-15-verify-the-system-add-modules-and-understand-omeka-s-features)
18. [Troubleshooting](#troubleshooting-cheatsheet)
19. [Quick Command Summary](#quick-command-summary-copy-paste-block)
20. [Official References](#reference-links-official)

---

## What is Omeka S?

[Omeka S](https://omeka.org/s/) is a web publishing platform designed for galleries, libraries, archives, and museums.  
Unlike Omeka Classic, **one installation of Omeka S can power multiple sites** that all share a common pool of items and metadata. It also:

- Uses **linked open data (JSON-LD)** for interoperability.
- Provides separate themes for each site.
- Can be extended with **modules** (plugins) such as [IIIF Server](https://omeka.org/s/modules/) or CSV import.
- Is ideal for institutions or projects running more than one collection-based website.

---

## What You’ll Need

- A [DigitalOcean account](https://www.digitalocean.com/).  
- A basic Droplet (Ubuntu 24.04 LTS, 1–2 GB RAM is fine).  
- Optional: a domain name (for easier access and HTTPS).  
- Patience: this guide is step-by-step but assumes no prior server background.

Omeka S official requirements: Linux, Apache with `AllowOverride All` and `mod_rewrite`, MySQL 5.7.9+ (or MariaDB 10.2.6+), PHP 8.2+ (Ubuntu 24.04 installs PHP 8.3). See: [Omeka S Manual](https://omeka.org/s/docs/user-manual/install/).

---

## Step 1: Create the Droplet (your small cloud server)

Open the [Create Droplet page](https://cloud.digitalocean.com/droplets/new) in the DigitalOcean control panel and work down it:

1. Under **Choose a datacenter region**, pick one close to you.
2. Under **Choose an image**, select **Ubuntu** and version **24.04 (LTS) x64**.
3. Under **Choose a Droplet Plan**, select **Basic**, then **Regular**, then the $6/month plan with 1 GB of RAM (enough to start).
4. Under **Authentication**, select **Password** for simplicity and make up a strong password. Write it down, because you need it in Step 2.
5. Under **Give your Droplet a name**, type `omeka-server`.
6. Click **Create Droplet**.

When the Droplet is ready, the control panel shows its **IP address**, four numbers separated by dots. Copy it, because every later step uses it. DigitalOcean's [own guide](https://docs.digitalocean.com/products/droplets/how-to/create/) has pictures of each section of this page.

**Why.** A Droplet is just a virtual computer. It will run Omeka S and serve your sites to the world.

---

## Step 2: Connect to the Server with SSH

On your computer, you need a way to send commands to the server. This is done through something called the **terminal**:

- **Mac:** Open the **Terminal** application (search for "Terminal" in Spotlight).  
- **Linux:** Use your built-in Terminal application.  
- **Windows:** Open **PowerShell** (search for it in the Start menu).  

Now connect to your server using **SSH (Secure Shell)**. Replace `YOUR_SERVER_IP` with the IP address of your Droplet:

```bash
ssh root@YOUR_SERVER_IP
```

The first time you connect, your computer asks whether you trust this server. Type `yes` (**A**) and press Enter. Then enter the password you chose when creating the Droplet (**B**). Nothing appears on the screen while you type a password, which is normal. When you see `root@omeka-server:~#` (**C**), you are working on the server.

![Terminal window after connecting. A marks yes, typed after the question about continuing to connect. B marks the password prompt. C marks the new prompt, root@omeka-server.](images/ssh-login.png)

The examples in the pictures use the made-up IP address `203.0.113.10`. Yours will be different.

**Why.** The terminal is a text-based way to talk to computers. SSH is the safe, standard way to control a remote server.

---

## Step 3: Create a Safe Admin User (recommended)

```bash
adduser sammy
usermod -aG sudo sammy
```

`adduser` asks you to make up a password for the new user (**A**). It then asks for a name and phone numbers (**B**). You can press Enter to skip each of those, and Enter again to confirm.

![Terminal window after running adduser. A marks the two prompts for a new password. B marks the questions about the user's name, room and phone numbers, all left blank.](images/new-user.png)

Then log back in as that user:

```bash
exit
ssh sammy@YOUR_SERVER_IP
```

**Why.** It’s safer to work as a regular user with “sudo” powers, rather than root.

---

## Step 4: Turn on a Simple Firewall

```bash
sudo ufw allow OpenSSH
sudo ufw allow http
sudo ufw allow https
sudo ufw enable
```

The first time you use `sudo`, it asks for the password you gave `sammy`. When `ufw enable` warns about SSH connections, type `y` and press Enter. SSH is already allowed, so you will not be cut off.

Check the result:

```bash
sudo ufw status
```

You should see that the firewall is active (**A**), and that SSH, port 80 (http) and port 443 (https) are allowed (**B**).

![Terminal window showing the firewall status. A marks Status: active. B marks the rules that allow OpenSSH, 80/tcp and 443.](images/firewall-status.png)

**Why.** A firewall blocks unwanted traffic while allowing web and SSH access.

---

## Step 5: Update the System

```bash
sudo apt update
sudo apt upgrade -y
```

**Why.** Updates bring in the latest security patches and fixes.

---

## Step 6: Install Apache (the Web Server)

```bash
sudo apt install -y apache2
sudo systemctl enable --now apache2
```

Check in your browser: `http://YOUR_SERVER_IP` should show the Apache default page, with the words **It works!** (**A**).

![Apache2 Default Page in a browser. A marks the heading It works!](images/apache-default-page.png)

**Why.** Apache serves web pages to visitors.

---

## Step 7: Install PHP (the Language Omeka S Runs On)

```bash
sudo apt install -y php libapache2-mod-php php-mysql php-xml php-mbstring php-gd php-imagick php-zip php-cli imagemagick
sudo a2enmod rewrite
sudo systemctl restart apache2
```

**Why.** Omeka S runs on PHP and needs specific extensions for databases and XML. It uses a separate program, ImageMagick, to make thumbnails. Without ImageMagick, uploading an image causes an error.

---

## Step 8: Install MySQL (the Database)

```bash
sudo apt install -y mysql-server
sudo systemctl enable --now mysql
```

Enter MySQL:

```bash
sudo mysql
```

The prompt changes to `mysql>`. Create a database and user, putting your own password in place of `STRONG_PASSWORD`:

```sql
CREATE DATABASE omeka_s;
CREATE USER 'omekauser'@'localhost' IDENTIFIED BY 'STRONG_PASSWORD';
GRANT ALL PRIVILEGES ON omeka_s.* TO 'omekauser'@'localhost';
FLUSH PRIVILEGES;
EXIT;
```

After each line except the last, MySQL should answer `Query OK` (**A**).

![Terminal window with the database commands. A marks one of the Query OK replies.](images/database-created.png)

**Why.** Omeka S needs a database to store all your items and metadata.

---

## Step 9: Download Omeka S into Your Web Folder

```bash
cd /var/www
sudo mkdir -p /var/www/omeka-s
sudo chown $USER:$USER /var/www/omeka-s
cd /var/www/omeka-s

sudo apt install -y unzip
wget -O omeka-s.zip https://github.com/omeka/omeka-s/releases/download/v4.3.0/omeka-s-4.3.0.zip
unzip omeka-s.zip
shopt -s dotglob
mv omeka-s*/* .
rm -rf omeka-s* omeka-s.zip
```

**Why.** This gets the official Omeka S release and puts it in the folder Apache will serve.

---

## Step 10: Tell Omeka S How to Reach the Database

```bash
sudo nano /var/www/omeka-s/config/database.ini
```

This opens the file in `nano`, a simple text editor. The four settings are already there but empty. Fill them in (**A**), using the password you chose in Step 8:

```
user     = "omekauser"
password = "STRONG_PASSWORD"
dbname   = "omeka_s"
host     = "localhost"
```

To save, press **Ctrl+O** (**B**) and then Enter. To close the editor, press **Ctrl+X** (**C**). The bottom of the screen lists these shortcuts, with `^` standing for Ctrl.

![The database.ini file open in nano. A marks the four settings filled in. B marks the Write Out shortcut. C marks the Exit shortcut.](images/database-settings.png)

**Why.** This is how Omeka S connects to your MySQL database.

---

## Step 11: Allow Apache to Write Where It Needs To

```bash
sudo chown -R www-data:www-data /var/www/omeka-s/files
sudo find /var/www/omeka-s/files -type d -exec chmod 775 {} \;
sudo find /var/www/omeka-s/files -type f -exec chmod 664 {} \;
```

**Why.** Only the `files/` directory needs to be writable (for uploads and thumbnails). Everything else stays read-only.

---

## Step 12: Make Apache Serve Omeka S from Your IP or Domain

```bash
sudo nano /etc/apache2/sites-available/omeka-s.conf
```

Paste the text below. Change `YOUR_DOMAIN_OR_IP` to your Droplet's IP address, or to your domain name if you have one (**A**):

```
<VirtualHost *:80>
    ServerName YOUR_DOMAIN_OR_IP
    DocumentRoot /var/www/omeka-s

    <Directory /var/www/omeka-s>
        AllowOverride All
        Require all granted
    </Directory>

    ErrorLog ${APACHE_LOG_DIR}/omeka-s_error.log
    CustomLog ${APACHE_LOG_DIR}/omeka-s_access.log combined
</VirtualHost>
```

![The omeka-s.conf file open in nano. A marks the ServerName line, with an IP address filled in.](images/apache-site-settings.png)

Save with **Ctrl+O** and Enter, and close with **Ctrl+X**.

Enable the site:

```bash
sudo a2ensite omeka-s.conf
sudo a2dissite 000-default.conf
sudo systemctl reload apache2
```

**Why.** This tells Apache where to find your Omeka S site.

---

## Step 13: Run the Omeka S Web Installer

In your browser, go to:

```
http://YOUR_DOMAIN_OR_IP/admin
```

Fill in:
- Your **email** twice, a **display name**, and a **password** twice (**A**). You will log in with the email, not the name.
- An **installation title**, which is the name for the whole installation, and your **time zone** (**B**).

Leave the other settings as they are and click **Submit** (**C**).

![Omeka S installer. A marks the fields for the first user's email, display name and password. B marks the installation title and time zone. C marks the Submit button.](images/omeka-s-installer.png)

Omeka S then asks you to log in. Enter the email and password you just chose (**A**) and click **Log in** (**B**).

![Omeka S login page. A marks the email and password fields. B marks the Log in button.](images/omeka-s-login.png)

You should see the admin dashboard. Step 15 uses the three places marked here: **Modules** (**A**), **Add site** (**B**) and **System information** (**C**).

![Omeka S admin dashboard. A marks Modules in the menu on the left. B marks the Add site button. C marks the System information link at the bottom right.](images/omeka-s-dashboard.png)

**Why.** This sets up the first user and the name of your installation. You create your first site in Step 15.

---

## Step 14: Optional: Use a Real Domain and HTTPS

- [Point your domain to DigitalOcean DNS](https://docs.digitalocean.com/products/networking/dns/getting-started/dns-registrars/).  
- Add an **A record** for your domain, and another for `www`, that point to your Droplet's IP address. See [how to manage DNS records](https://docs.digitalocean.com/products/networking/dns/how-to/manage-records/).
- In `/etc/apache2/sites-available/omeka-s.conf`, set `ServerName` to your domain and add a line under it for `www`:

```
    ServerName yourdomain.org
    ServerAlias www.yourdomain.org
```

- Reload Apache with `sudo systemctl reload apache2`.
- Install free HTTPS certificates with Let’s Encrypt:

```bash
sudo apt install -y certbot python3-certbot-apache
sudo certbot --apache -d yourdomain.org -d www.yourdomain.org
```

**Why.** HTTPS makes your site secure and professional.

---

## Step 15: Verify the System, Add Modules, and Understand Omeka S Features

### Check the system

Click **System information** at the bottom right of any admin page. It lists your Omeka S (**A**), PHP (**B**) and MySQL (**C**) versions:

![Omeka S System information page. A marks Omeka S version 4.3.0. B marks PHP version 8.3.6. C marks the MySQL server version, 8.0.](images/omeka-s-system-information.png)

### Create your first site

Omeka S lets you run **multiple sites** from one installation. To create the first one:

1. On the dashboard, click **Add site**.
2. Type a title (**A**) and click **Add** (**B**).

   ![The New site page. A marks the Title field, with My First Site typed in. B marks the Add button.](images/omeka-s-add-site.png)

3. You are now on the site's admin page, where you add pages and choose a theme. To see the public site, click the small arrow next to its name (**A**).

   ![The admin page for My First Site, with the message Site successfully created. A marks the arrow that opens the public site.](images/omeka-s-site-admin.png)

4. A new site is empty until you add pages, so it says **This site has no pages** (**A**).

   ![The public page of My First Site. A marks the message This site has no pages.](images/omeka-s-new-site.png)

### Add a module

[Modules](https://omeka.org/s/modules/) add features to Omeka S. You put a module's files on the server first, and then install it in the admin. This example adds [CSV Import](https://omeka.org/s/modules/CSVImport/), which loads items from a spreadsheet:

```bash
cd /var/www/omeka-s/modules
wget https://github.com/omeka-s-modules/CSVImport/releases/download/v2.7.0/CSVImport-2.7.0.zip
unzip CSVImport-2.7.0.zip
rm CSVImport-2.7.0.zip
```

In the admin, click **Modules** in the menu on the left (**A**). Find CSV Import and click **Install** (**B**).

![The Modules page, listing CSV Import. A marks Modules in the menu. B marks the Install button.](images/omeka-s-modules.png)

Omeka S confirms that the module was installed (**A**), and **CSV Import** appears in the menu (**B**).

![The Modules page after installing. A marks the success message. B marks CSV Import in the menu.](images/omeka-s-module-installed.png)

---

## Troubleshooting Cheatsheet

- **Database driver error**: make sure `php-mysql` is installed.  
- **URLs not working**: check Apache rewrite is enabled (`a2enmod rewrite`).  
- **Error when you upload an image, or thumbnails missing**: make sure ImageMagick is installed (`sudo apt install -y imagemagick`).  
- **PHP version**: the current Omeka S (4.3) needs PHP 8.2 or newer. Ubuntu 24.04 installs PHP 8.3, which works.

---

## Quick Command Summary (Copy-Paste Block)

First, as `root`, create your user and log back in (Step 3):

```bash
adduser sammy
usermod -aG sudo sammy
exit
```

```bash
ssh sammy@YOUR_SERVER_IP
```

Then run the rest as `sammy`. Replace `STRONG_PASSWORD` in both places and `YOUR_DOMAIN_OR_IP` before you paste.

```bash
# Firewall
sudo ufw allow OpenSSH
sudo ufw allow http
sudo ufw allow https
sudo ufw --force enable

# Update and install
sudo apt update && sudo apt upgrade -y
sudo apt install -y apache2 mysql-server unzip
sudo apt install -y php libapache2-mod-php php-mysql php-xml php-mbstring php-gd php-imagick php-zip php-cli imagemagick
sudo a2enmod rewrite && sudo systemctl restart apache2

# MySQL database
sudo mysql -e "CREATE DATABASE omeka_s; CREATE USER 'omekauser'@'localhost' IDENTIFIED BY 'STRONG_PASSWORD'; GRANT ALL PRIVILEGES ON omeka_s.* TO 'omekauser'@'localhost'; FLUSH PRIVILEGES;"

# Download Omeka S
sudo mkdir -p /var/www/omeka-s && sudo chown $USER:$USER /var/www/omeka-s && cd /var/www/omeka-s
wget -O omeka-s.zip https://github.com/omeka/omeka-s/releases/download/v4.3.0/omeka-s-4.3.0.zip
unzip -q omeka-s.zip && shopt -s dotglob && mv omeka-s*/* . && rm -rf omeka-s* omeka-s.zip

# Configure DB
echo -e "user = \"omekauser\"\npassword = \"STRONG_PASSWORD\"\ndbname = \"omeka_s\"\nhost = \"localhost\"" | sudo tee /var/www/omeka-s/config/database.ini

# Permissions
sudo chown -R www-data:www-data /var/www/omeka-s/files
sudo find /var/www/omeka-s/files -type d -exec chmod 775 {} \;
sudo find /var/www/omeka-s/files -type f -exec chmod 664 {} \;

# Apache site
sudo tee /etc/apache2/sites-available/omeka-s.conf > /dev/null <<'EOF'
<VirtualHost *:80>
    ServerName YOUR_DOMAIN_OR_IP
    DocumentRoot /var/www/omeka-s

    <Directory /var/www/omeka-s>
        AllowOverride All
        Require all granted
    </Directory>

    ErrorLog ${APACHE_LOG_DIR}/omeka-s_error.log
    CustomLog ${APACHE_LOG_DIR}/omeka-s_access.log combined
</VirtualHost>
EOF
sudo a2ensite omeka-s.conf
sudo a2dissite 000-default.conf
sudo systemctl reload apache2
```

Then open `http://YOUR_DOMAIN_OR_IP/admin` and finish with [Step 13](#step-13-run-the-omeka-s-web-installer).

---

## Reference Links (Official)

- **Omeka S**
  - [Home](https://omeka.org/s/)  
  - [Download](https://omeka.org/s/download/)  
  - [User Manual](https://omeka.org/s/docs/user-manual/install/)  
  - [GitHub Repo](https://github.com/omeka/omeka-s)  
  - [Modules](https://omeka.org/s/modules/)

- **DigitalOcean**
  - [Create a Droplet](https://docs.digitalocean.com/products/droplets/how-to/create/)  
  - [Initial Ubuntu Setup](https://www.digitalocean.com/community/tutorials/initial-server-setup-with-ubuntu)  
  - [Apache on Ubuntu](https://www.digitalocean.com/community/tutorials/how-to-install-the-apache-web-server-on-ubuntu-22-04)  
  - [MySQL on Ubuntu](https://www.digitalocean.com/community/tutorials/how-to-install-mysql-on-ubuntu-20-04)  
  - [Firewall with UFW](https://www.digitalocean.com/community/tutorials/how-to-set-up-a-firewall-with-ufw-on-ubuntu)  
  - [Let’s Encrypt SSL](https://www.digitalocean.com/community/tutorials/how-to-secure-apache-with-let-s-encrypt-on-ubuntu)  
  - [DNS and Domains](https://docs.digitalocean.com/products/networking/dns/getting-started/dns-registrars/)


