[[Au sommaire|Home]] > [[Configuration outils]] > CakePhp

# Configuration 
Une fois l'extraction du fichier zip terminée. Il est nécessaire d'effectuer quelques réglages. 
## La base de données 
<pre>
cd <repertoire cakephp>
cd app/Config
cp database.php.default database.php
vi database.php
=> Saisir les paramètres de connexion à la base de données.
</pre>
## Définir la timezone 
<pre>
cd <repertoire cakephp>
cd app/Config
vi core.php
=> A la ligne 232 mettre 'Europe/Paris' comme valeur de paramètre à la fonction date_default_timezone_set.
=> Supprimer les commentaires (//) devant l'appel de cette fonction.
</pre>
# Problème rencontré 
## Warning sur la fonction strtotime 
Ce problème est dû à l'absence de timezone par defaut. La solution:
<pre>
cd <repertoire cakephp>
cd app/Config
vi core.php
=> A la ligne 232 mettre 'Europe/Paris' comme valeur de paramètre à la fonction date_default_timezone_set.
=> Supprimer les commentaires (//) devant l'appel de cette fonction.
</pre>
