# Voxel Horror – Android PWA

Tämä on selaimessa toimiva Android-paketti. Android Studioa ei tarvita.

## Käyttö
1. Julkaise tämän kansion tiedostot HTTPS-palvelimelle.
2. Avaa sivu Android-puhelimen Chrome-selaimella.
3. Valitse selaimen valikosta **Lisää aloitusnäyttöön** / **Asenna sovellus**.
4. Peli avautuu omassa sovellusikkunassaan.

## Tiedostot
- index.html – peli
- manifest.webmanifest – Android/PWA-asetukset
- sw.js – välimuisti/offline-tuki
- icon.svg – sovelluskuvake

Huom: Three.js haetaan CDN:stä, joten ensimmäinen lataus tarvitsee internet-yhteyden. Pelin omat tiedostot jäävät välimuistiin.
