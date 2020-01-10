Install Nextcloud 17 on CentOS 8

	yum install httpd mariadb-server mariadb wget unzip -y

  	yum install -y php php-mysqlnd php-common php-json php-xml  php-gd php-mbstring php-process  php-pecl-zip php-pdo php-intl  php-ldap

         systemctl start httpd
	
         systemctl start mariadb


        systemctl enable httpd
        systemctl enable mariadb

        mysql_secure_installation
       
	mysql -u root -p
	create database nextcloud;
        grant all on nextcloud.* to 'nextclouduser'@'localhost' identified by 'PASSWORD';
        FLUSH PRIVILEGES;
        exit;

	wget https://download.nextcloud.com/server/releases/nextcloud-17.0.2.zip
   	unzip nextcloud-17.0.2.zip
        mv nextcloud /var/www/html/
        mkdir /var/www/html/nextcloud/data
        chown -R apache:apache /var/www/html/nextcloud/
        firewall-cmd --permanent --add-service=http
        firewall-cmd --reload 

        http://185.243.112.193/
	http://185.243.112.193/nextcloud

       
	vi /etc/httpd/conf/httpd.conf


1.	<Directory "/var/www">
    	AllowOverride None
    	# Allow open access:
   	 Require all granted
	</Directory>
        
       Change to

        <Directory "/var/www">
         AllowOverride All
  	  # Allow open access:
    	Require all granted
	</Directory>
     
       	
2.      <Directory "/var/www/html">
	this

   	 AllowOverride None
	to

   	 AllowOverride All
	then

	systemctl restart httpd



	echo Apache on RHEL 8 / CentOS 8 > /var/www/html/index.html
   	chown -R apache:apache /var/www/html/nextcloud/

        yum install -y policycoreutils-python-utils
        semanage fcontext -a -t httpd_sys_rw_content_t '/var/www/html/nextcloud/data(/.*)?'
     	semanage fcontext -a -t httpd_sys_rw_content_t '/var/www/html/nextcloud/config(/.*)?'
     	semanage fcontext -a -t httpd_sys_rw_content_t '/var/www/html/nextcloud/apps(/.*)?'
     	semanage fcontext -a -t httpd_sys_rw_content_t '/var/www/html/nextcloud/.htaccess'
     	semanage fcontext -a -t httpd_sys_rw_content_t '/var/www/html/nextcloud/.user.ini'
     	semanage fcontext -a -t httpd_sys_rw_content_t '/var/www/html/nextcloud/3rdparty/aws/aws-sdk-php/src/data/logs(/.*)?'

	restorecon -Rv '/var/www/html/nextcloud/'

        Access Nextcloud UI and finish installation









