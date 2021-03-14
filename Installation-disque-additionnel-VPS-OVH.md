[[Au sommaire|Home]] > [[Configuration-système]] > Installation disque additionnel VPS OVH

# Installation 
Il faut repérer le disque additionnel
<pre>
# fdisk -l
Disque /dev/sda: 26.8 Go, 26843545600 octets
105 têtes, 43 secteurs/piste, 11612 cylindres
Unités = cylindres de 4515 * 512 = 2311680 octets
Sector size (logical/physical): 512 bytes / 512 bytes
I/O size (minimum/optimal): 512 bytes / 512 bytes
Identifiant de disque : 0x000352e8

Périphérique Amorce  Début        Fin      Blocs     Id  Système
/dev/sda1   *           1       11613    26213376   83  Linux

Disque /dev/sdb: 214.7 Go, 214748364800 octets
255 têtes, 63 secteurs/piste, 26108 cylindres
Unités = cylindres de 16065 * 512 = 8225280 octets
Sector size (logical/physical): 512 bytes / 512 bytes
I/O size (minimum/optimal): 512 bytes / 512 bytes
Identifiant de disque : 0x00000000
</pre>
Ici c'est /dev/sdb. Maintenant, on peut formater
<pre>
# mkfs.ext4 /dev/sdb
</pre>
On crée le répertoire de montage, puis on monte.
<pre>
# mkdir -p /mnt/vdb
# mount /dev/sdb /mnt/vdb
</pre>
On check la présence
<pre>
# df -k
Filesystem     1K-blocks      Used Available Use% Mounted on
/dev/sda1       25680572   6597452  17778920  28% /
tmpfs             936488         0    936488   0% /dev/shm
/dev/sdb       206293688 114584300  81223628  59% /mnt/vdb
</pre>
Le disque est accessible via /mnt/vdb

# Montage automatique au démarrage du VPS 
Pour automatiser le mount au démarrage, il faut récupérer UUID du disque
<pre>
# blkid
/dev/sda1: UUID="7e192559-d669-4919-840b-4c9a846fafa7" TYPE="ext4"
/dev/sdb: UUID="8951681b-1cf3-4556-97d7-2b7843455483" TYPE="ext4"
</pre>
Et ajouter la ligne suivante dans le fichier /etc/fstab
<pre>
UUID="8951681b-1cf3-4556-97d7-2b7843455483" /mnt/vdb ext4 defaults,errors=remount-ro 0  1
</pre>
