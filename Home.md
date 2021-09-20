Welcome to the hgr-dre wiki!


## FILES description

### install-hgr-dre: Run first. It installs: 
1. Docker. 
2. Docker image (aosucas499/guadalinex:hgr)
3. File to boot at init session the app hgr client (it copies the file hgr.desktop to ~/.config/autostart)

### hgr.desktop
File necessary to boot the container when the session starts. It will be copied to folder "~/.config/autostart"

### hgr-server
It runs the the hgr-server application taking into account if the container was created or not.

### hgr
It runs the the docker container and the hgr-client application taking into account if the container was created or not.
>## IMPORTANT
 Don't move this script from the folder "~/hgr-dre/" or it won't work
 because the autoboot file finds the script in that folder

>## IMPORTANTE
 No muevas este script de la carpeta "~/hgr-dre" o no funcionará
 porque el archivo de autoarranque busca este script en esa carpeta

