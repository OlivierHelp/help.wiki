[[Au sommaire|Home]] > [[Configuration outils]] > Mails MX Plan OVH sur Iphone

# Ajouter une boite mail 
Voici le lien d'OVH: [OVH mail](https://docs.ovh.com/fr/emails/mail-mutualise-guide-configuration-iphone-ios-91/)

# Problème pour envoyer des mails 
Sur l'iphone
* Aller dans « Réglages"
* Aller dans  « Mots de passe et comptes »
* Clic sur le compte mail concerné
* Clic sur l’adresse mail
=> Serveur d’envoi (SMTP) pointe vers ssl0.ovh.net
* Clic sur ssl0.ovh.net dans SMTP
=> Serveur primaire pointe ssl0.ovh.net et positionné à OUI, un clic sur le OUI indique:
<pre>
- Serveur Oui, 
- ssl0.ovh.net, 
- facultatif, 
- facultatif, 
- Oui SSL, 
- port du serveur 465
</pre>

Autres Serveurs SMTP:
ssl0.ovh.net à OUI (Si à NON, le mettre à OUI) avec les réglages suivant: 
<pre>
- Serveur Oui, 
- ssl0.ovh.net, 
- adresse mail
- Mot de passe
- Pas de SSL
- Authentification => Mot de passe
- Port: 587
</pre>
* Clic sur "OK" pour enregistrer les changements
