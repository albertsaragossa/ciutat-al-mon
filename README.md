# Una ciutat al món

Aplicació web per cercar ciutats o zones sobre un mapa aeri, bloquejar-ne la silueta i arrossegar-la a qualsevol altre lloc del món per comparar-ne la mida amb altres territoris.

## Funcions

- Cerca de ciutats i zones, sempre visible a la part superior.
- Diverses siluetes alhora, cadascuna amb el seu color i la superfície en km².
- Panell per activar o desactivar cada ciutat, centrar-s'hi, tornar-la al lloc original o eliminar-la.
- Contorn original discontinu per veure d'on ve cada silueta.
- Capes de mapa: aèria, mapa polític i fosc, amb etiquetes de ciutats i límits administratius opcionals.
- Control de transparència del farcit i opció d'afegir les noves ciutats al centre de la vista.
- La mida real es manté en moure la silueta (es corregeix la deformació per latitud).

## Tecnologia

- HTML, CSS i JavaScript en un sol fitxer
- [Leaflet](https://leafletjs.com/) per al mapa
- Nominatim (OpenStreetMap) per obtenir els contorns
- Icona al repositori principal: `https://albertsaragossa.github.io/icons/ciutat-al-mon.svg`

## Publicació a GitHub Pages

Puja `index.html` i `README.md` al repositori i activa GitHub Pages (Settings → Pages → branca `main`, carpeta `/root`).

## Autoria

Albert Saragossa Alòs
