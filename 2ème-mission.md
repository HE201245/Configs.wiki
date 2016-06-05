# Configs de la 2ème mission

## DNS

- ajout de configuration pour le DNS

>    # nano /etc/bind/zones/db.wt11.ephec-ti.be

@       IN      A       51.255.40.216  
mail.wt11.ephec-ti.be   IN      A       51.255.40.216  
wt11.ephec-ti.be        IN      MX      10      mail.wt11.ephec-ti.be  

