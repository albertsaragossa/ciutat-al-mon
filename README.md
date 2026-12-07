# Una ciutat al món

Aplicació web per cercar una ciutat o zona sobre un mapa aeri, bloquejar-ne la silueta i arrossegar-la a qualsevol altre lloc del món per comparar-ne la mida amb altres territoris.

## Com funciona

1. Escriu el nom d'un lloc i prem **Cerca**.
2. Apareix el contorn sobre la vista aèria (Esri World Imagery) i se'n mostra la superfície en km².
3. Arrossega la silueta a qualsevol punt del mapa. Es conserva la mida real (es corregeix la deformació per latitud).
4. **Tornar** la porta de nou al lloc original.

- La icona es carrega del repositori principal: `https://albertsaragossa.github.io/icons/ciutat-al-mon.svg`.

## Tecnologia

- HTML, CSS i JavaScript en un sol fitxer
- [Leaflet](https://leafletjs.com/) per al mapa
- Nominatim (OpenStreetMap) per obtenir els contorns

## Publicació a GitHub Pages

Puja `index.html` i `README.md` al repositori i activa GitHub Pages (Settings → Pages → branca `main`, carpeta `/root`).

## Autoria

Albert Saragossa Alòs
