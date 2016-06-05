# Mettre en place le service mail

## DNS

- ajout de configuration pour le DNS

>    # nano /etc/bind/zones/db.wt11.ephec-ti.be

@       IN      A       51.255.40.216  
mail.wt11.ephec-ti.be   IN      A       51.255.40.216  
wt11.ephec-ti.be        IN      MX      10      mail.wt11.ephec-ti.be  

## postfix

- installer postfix

>    # apt-get install postfix

- installer mailutils pour savoir consulter et écrire en commande "mail" les messages

>    # apt-get install mailutils

- configurer main.cf de postfix (remplacer alis_maps par virtual_alias_maps)

myhostname = wt11.ephec-ti.be  
virtual_alias_maps = hash:/etc/postfix/virtual  
mydestination = wt11.ephec-ti.be  
relayhost =  
mynetworks = 127.0.0.1 127.0.0.0/8 [::ffff:127.0.0.0]/104 [::1]/128  

- ajouter et mapper les nouvelles adresses 

>    # nano /etc/postfix/virtual

admin@wt11.ephec-ti.be  root, marco  
contact@wt11.ephec-ti.be        alexandre  
marco@wt11.ephec-ti.be  marco  
alexandre@wt11.ephec-ti.be      alexandre  

- mettre à jour la table de mappage

>    # postmap /etc/postfix/virtual

- créer les utilisateurs 

>    # adduser marco
>    # adduser alexandre

- démarrer le service postfix

>    # service postfix start



