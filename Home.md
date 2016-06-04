Bienvenu sur notre wiki!

# Installation & Configuration 

## DNS :
- installer bind 9


>    # sudo apt-get install bind9

- créer le fichier de dossier "zones" 


>    # mkdir /etc/bind/zones

- copier le ficher de base (/etc/bind/db.local)


>    # cp /etc/bind/db.local /etc/bind/zones/db.wt11.ephec-ti.be

- le configurer 


>    # nano /etc/bind/zones/db.wt11.ephec-ti.be
     
;  
; BIND data file for local loopback interface  
;  
$TTL    604800   
@       IN      SOA     bind.wt11.ephec-ti.be. mail.wt11.ephec-ti.be. (  
                              4         ; Serial  
                           3000         ; Refresh  
                           3600         ; Retry  
                        2419200         ; Expire  
                         604800 )       ; Negative Cache TTL  
;  
@       IN      NS      bind.wt11.ephec-ti.be.  
  
bind    IN      A       51.255.40.216  
www     IN      A       51.255.40.216  
b2b     IN      A       51.255.40.216  
intranet        IN      A       51.255.40.216   
@       IN      A       51.255.40.216  
mail.wt11.ephec-ti.be   IN      A       51.255.40.216  
wt11.ephec-ti.be        IN      MX      10      mail.wt11.ephec-ti.be  

- configurer /etc/bind/named.conf.local (nano)

zone "wt11.ephec-ti.be"{  
        type master;  
        file "/etc/bind/zones/db.wt11.ephec-ti.be";  
};  

- redémarrer le service


>    # service bind9 restart


## Apache2 :

- installer apache2


>    # apt-get install apache2

- créer les dossiers et y placer les pages web  


>      # mkdir /var/www/www.ephec-ti.be/public_html  
>      # nano  /var/www/www.ephec-ti.be/public_html/index.html  

\- exemple de page:  
\<html>  
  \<head>  
    \<title>Welcome to wt11\</title>  
  \</head>  
  \<body>  
    \<h1>Success!  woodytoys is working!\</h1>  
    \<p> (www) \</p>  
  \</body>  
\</html>  


>      # mkdir /var/www/b2b.ephec-ti.be/public_html  
>      # nano  /var/www/b2b.ephec-ti.be/public_html/index.html  

\- exemple de page:  
\<html>  
  \<head>  
    \<title>Welcome to wt11\</title>  
  \</head>  
  \<body>  
    \<h1>Success!  woodytoys is working!\</h1>  
    \<p> (b2b) \</p>  
  \</body>  
\</html>  


>      # mkdir /var/www/intranet.ephec-ti.be/public_html  
>      # nano  /var/www/intranet.ephec-ti.be/public_html/index.html  

\- exemple de page:  
\<html>  
  \<head>  
    \<title>Welcome to wt11\</title>  
  \</head>  
  \<body>  
    \<h1>Success!  woodytoys is working!\</h1>  
    \<p> (intranet) \</p>  
  \</body>  
\</html>  

- copier 000-default.conf et modifier les lignes indiqués (nano)

>      # cp /etc/apache2/sites-available/000-default.conf /etc/apache2/sites-available/www.wt11.ephec-ti.be.conf


ServerAdmin admin@wt11.ephec-ti.be  
DocumentRoot /var/www/www.wt11.ephec-ti.be/public_html  
ServerName wt11.ephec-ti.be  
ServerAlias www.wt11.ephec-ti.be  

>      # cp /etc/apache2/sites-available/000-default.conf /etc/apache2/sites-available/b2b.wt11.ephec-ti.be.conf


ServerAdmin admin@wt11.ephec-ti.be  
DocumentRoot /var/www/b2b.wt11.ephec-ti.be/public_html  
ServerName wt11.ephec-ti.be  
ServerAlias b2b.wt11.ephec-ti.be  

>      # cp /etc/apache2/sites-available/000-default.conf /etc/apache2/sites-available/intranet.wt11.ephec-ti.be.conf


ServerAdmin admin@wt11.ephec-ti.be  
DocumentRoot /var/www/intranet.wt11.ephec-ti.be/public_html  
ServerName wt11.ephec-ti.be  
ServerAlias intranet.wt11.ephec-ti.be  

- accorder les nouveaux hostfiles virtuelles

>      # a2ensite www.wt11.ephec-ti.be.conf
>      # a2ensite b2b.wt11.ephec-ti.be.conf
>      # a2ensite intranet.wt11.ephec-ti.be.conf

- redémarrer le tout

>      # service apache2 restart


