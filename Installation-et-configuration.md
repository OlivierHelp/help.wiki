[[Au sommaire|Home]] > [[Configuration-système]] > Virtualmin 

# Necessaire 
* VPS ou Serveur avec CentOS 7 64 bits

# Au final 
* CentOS 7
* Apache 2.4.7
* MySQL 5.5
* Php 5.4, 5.6 et 7.0
* Fail2ban
* Let's encrypt

# Step 1: Install de Virtualmin 
* Connexion en root
<pre>
# yum update
# yum install rsync
# yum install wget
# yum install perl
# wget http://software.virtualmin.com/gpl/scripts/install.sh
# hostname -f
#> the hostname
</pre>
* Reponse Y
* Ouvrir dans un navigateur: https://<hostname>:10000/
* Clic Next
* "Memory Use", Choisir No puis clic Next
* "Virus scanning", Choisir No, puis clic Next
* "Spam filtering", Choisir No, puis clic Next
* "Database server", Mettre Yes pour MySQL, puis clic Next
* Define MySQL password
* Confirme la suppression de la base test et de l'utilisateur anonymous
* clic Next
* "MySQL database size", choisir "Leave default settings"
* Définir sdns2.ovh.net comme "Secondary domainservers"
* Clic Next
* Choisir "Only store hashed passwords", clic Next
* Clic Next
* Clic "Re-check configuration
* Aller  dans "System Settings" #> "Virtualmin Configuration"
* Choisir Yes pour "Request Let's Encrypt certificate at domain creation time?"
* Choisir Yes pour "Redirect HTTP to HTTPS by default?"

# Step 2: Securisation 
<pre>
# cd /etc/httpd/conf.d
# vi ssl.conf
</pre>
Remplacer la ligne:
<pre>
SSLProtocol all -SSLv2
</pre>
par
<pre>
SSLProtocol all -SSLv2 -SSLv3
</pre>
On redémarre Apache
<pre>
# service httpd restart
</pre>
Mise à jour de webmin
<pre>
# vi /etc/webmin/miniserv.conf
</pre>
Ajouter la ligne:
<pre>
ssl_version#10
</pre>
On redémarre webmin
<pre>
# /etc/init.d/webmin restart
</pre>
Mise à jour de usermin
<pre>
# vi /etc/usermin/miniserv.conf
</pre>
Ajouter la ligne:
<pre>
ssl_version#10
</pre>
On redémarre usermin
<pre>
# /etc/init.d/usermin restart
</pre>

# Step 3: Install de Fail2ban 
* Aller dans Webmni
* Aller dans Un-used Modules
* Clic sur Fail2ban
* Clic sur "Click here" pour downloader et installer
* Clic sur "Return to Fail2Ban module"
* Choisir Yes puis clic sur "Start at boot"
* Clic "Start Fail2ban Server"

# Step 4: Fix bug Bind 
* Aller dans Webmin puis Servers puis BIND DNS Server
* Clic sur engrenage en haut à gauche
* Choisir "Date based" pour "Serial number style"

# Step 5: On deplace le repertoire de MySQL vers /home/mysql 
* Aller dans Virtualmin
* Arreter le serveur MySQL
<pre>
# mkdir /home/mysql
# chown mysql:mysql /home/mysql
# rsync -progv /var/lib/mysql/ /home/mysql/
</pre>
* Clic sur l'engrenage en haut à gauche
* Remplacer /var/lib/mysql par /home/mysql dans "Path to MySQL databases directory"
* Click Save
* Clic Start MySQL Server

# Step 6: Install de php-fpm 
<pre>
# yum install php-fpm
# systemctl start php-fpm
# systemctl enable php-fpm
</pre>

# Step 7: Install Php 5.6 et 7 
<pre>
# yum install centos-release-scl
# yum install rh-php56 rh-php56-php-mysqlnd
# yum install rh-php70 rh-php70-php-mysqlnd
</pre>
* Aller dans Virtualmin puis "System Settings"
* Clic sur "Re-check configuration"
* #> 3 versions sont disponibles
