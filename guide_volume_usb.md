# Guide : Créer un volume virtuel montable comme une clé USB sous Linux

Ce guide explique comment créer un fichier image disque qui peut être formaté et monté sur votre système Linux, simulant ainsi le comportement d'une clé USB.

## Étape 1 : Créer le fichier image disque

Utilisez la commande `dd` pour créer un fichier vide de la taille souhaitée. Par exemple, pour un volume de 1 Go :

```bash
dd if=/dev/zero of=mon_volume_usb.img bs=1M count=1024
```

*   `if=/dev/zero` : Origine des données (des zéros).
*   `of=mon_volume_usb.img` : Nom du fichier de sortie.
*   `bs=1M` : Taille d'un bloc (1 Mo).
*   `count=1024` : Nombre de blocs (1024 * 1 Mo = 1 Go).

## Étape 2 : Formater le volume

Pour qu'il soit reconnu comme une clé USB classique, il est recommandé de le formater en FAT32 (vfat).

```bash
mkfs.vfat mon_volume_usb.img
```

*Note : Si la commande `mkfs.vfat` n'est pas installée, vous pouvez l'installer via le paquet `dosfstools` ou utiliser `mkfs.ext4` pour un système de fichiers Linux uniquement.*

## Étape 3 : Créer un point de montage

Créez un répertoire dans lequel vous allez "brancher" votre volume virtuel.

```bash
sudo mkdir -p /mnt/mon_usb_virtuel
```

## Étape 4 : Monter le volume

Utilisez la commande `mount` avec l'option `loop` pour monter le fichier image comme s'il s'agissait d'un périphérique physique.

```bash
sudo mount -o loop mon_volume_usb.img /mnt/mon_usb_virtuel
```

## Étape 5 : Utilisation et démontage

Vous pouvez maintenant copier des fichiers dans `/mnt/mon_usb_virtuel`. Une fois terminé, démontez le volume proprement :

```bash
sudo umount /mnt/mon_usb_virtuel
```

## Bonus : Monter automatiquement au démarrage

Si vous souhaitez que ce volume soit monté automatiquement, ajoutez une ligne dans votre fichier `/etc/fstab` :

```text
/chemin/vers/mon_volume_usb.img  /mnt/mon_usb_virtuel  vfat  loop,defaults  0  0
```
