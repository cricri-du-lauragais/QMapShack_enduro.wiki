l'IGN mets en libre téléchargement les fichiers du [**RGEALTI 5m**](https://geoservices.ign.fr/rgealti#telechargement5m)

vous pouvez les utiliser directement dans **QMapShack** après les avoir téléchargés et décompressés pour obtenir les atitudes ou les pentes et un ombrage du relief.

la manipulation est la même que celle décrite dans la documentation de **QMapShack** pour les [**DEM**](https://github.com/Maproom/qmapshack/wiki/DocInstallMapDem#installing-raster-maps-or-dem-data) a quelques détails près.

lors de l'utilisation du **générateur de VRT** vous devez
- donner le chemin d'accès au fichier *.prj fourni par l'IGN dans le champ "projection cible" *(vous pouvez le renommer et le placer où bon vous semble)*
- renseigner les champs suivant comme sur la copie d'écran

![alt](https://github.com/cricri-du-lauragais/QMapShack_enduro/blob/main/screenshots/legende/VRT.png)

A l'utilisation sur la zone couverte par le VRT que vous venez de créer vous obtiendrez cette précision d'affichage
(ici sur une mine à ciel ouvert)

![5m](https://github.com/cricri-du-lauragais/QMapShack_enduro/blob/main/screenshots/legende/5m.png)

avec l'affichage des pentes

![5m pentes](https://github.com/cricri-du-lauragais/QMapShack_enduro/blob/main/screenshots/legende/5m_pente.png)

par rapport à la précision fourni par les DEM 30m habituels

![30m](https://github.com/cricri-du-lauragais/QMapShack_enduro/blob/main/screenshots/legende/30m.png)

et les pentes

![30m pentes](https://github.com/cricri-du-lauragais/QMapShack_enduro/blob/main/screenshots/legende/30m_pente.png)

Enfin si vous utilisez cette ["carte" en ligne de l'IGN](https://github.com/cricri-du-lauragais/QMapShack_enduro/blob/main/online%20maps/IGN_LIDAR.tms) qui propose un ombrage du relief sur le territoire Français avec une résolution de 1m, visuellement vous obtiendrez cette précision

![1m](https://github.com/cricri-du-lauragais/QMapShack_enduro/blob/main/screenshots/legende/1m.png)

