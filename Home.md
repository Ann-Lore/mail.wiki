
### Services nécessaires pour le fonctionnement du mail

#### 1. SMTP (Simple Mail Transfer Protocol) : 
Il est utilisé pour l'envoi des mail depuis le client vers le serveur ou entre serveurs jusqu'à l'arrivée au serveur de destination. Ce protocole utilise le port 25.
Il y a plusieurs parties lors d'un échange avec SMTP comme on peut le voir sur cette trace Wiresharck:

![image](https://github.com/user-attachments/assets/500e1247-3a68-4eb7-9ade-4e296cc5bfc4)
![image](https://github.com/user-attachments/assets/645b640a-3c31-41f4-947c-1b3aa46e843c)

HELO direction permet l'initialisation de l’échange, où le client s’identifie auprès du serveur.

MAIL FROM: <toto@woodytoys.lab> indique qui envoie le mail.

RCPT TO: <tutu@woodytoys.lab> indiquer le destinataire du mail. 

DATA : indique le début du message que l'expéditeur veut envoyer. Pour signaler que cet envoi est terminé, le client devra envoyer une ligne composée d’un point unique 

QUIT: signale la fin de l’envoi des mails et fin de la conversation SMTP.

#### 2. **POP (Post Office Protocol)** :
Il permet de télécharger les mails depuis le serveur sur le client destinataire et généralement les supprime du serveur. Son port est le 110. Maintenant, on utilise le protocole POP3 qui apporte de la robustesse, des commandes pratiques, une meilleure gestion des connexions et une sécurité relative par rapport à POP. Cependant, il reste limité en termes de synchronisation et de gestion sur plusieurs appareil.

#### 3. **IMAP (Internet Message Access Protocol)** :
Il permet de gérer les mails directement sur le serveur sans les télécharger en local. Les mails restent donc sur le serveur et peuvent être consultés depuis plusieurs appareils. Ce protocole est sur le port 143.

A partir de ces images, on peut savoir combien de mails sont présents dans la boite, on peut en ouvrir un est on obtient les informations suivantes:
l'adresse mail de l'expéditeur, du destinataire, la date du mail, le sujet et le message voulu être transmis.
![image](https://github.com/user-attachments/assets/ae9472f5-3697-44fc-82e5-896c4fab4050)
![image](https://github.com/user-attachments/assets/e160b989-a40c-4401-b985-372a158f5abe)

