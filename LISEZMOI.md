# Mesure d'angle par vidéo – SI (v1.0, 08/12/2026)

Application web installable (PWA) : mesure de l'angle θ(t) et de la vitesse angulaire ω(t) d'une pièce qui tourne autour d'un axe fixe, filmée au téléphone (de préférence au ralenti), et comparaison à un modèle (rampe à vitesse limitée, avec un premier ordre en option).

Premier système : servo du pouce (S2) de la main uHand:bit (bouton A puis bouton B du programme de la main : 50° → 130° en 150 ms).

## Mise en ligne (GitHub Pages)
1. Sur GitHub (compte gallienne-si), créer un dépôt public **mesure-angle**.
2. Déposer les fichiers : `index.html`, `manifest.webmanifest`, `sw.js`, `icon-192.png`, `icon-512.png`.
3. Settings → Pages → Branch : `main`, dossier `/ (root)` → Save.
4. Adresse : https://gallienne-si.github.io/mesure-angle/ (à transformer en QR code pour les élèves). « Ajouter à l'écran d'accueil » pour l'installer.

Mise à jour : redéposer les fichiers modifiés et changer le nom du cache dans `sw.js` (`mesure-angle-v1.1`…).

## Principe de la mesure
À chaque image, la luminosité est lue sur un anneau centré sur l'axe O (entre 60 % et 100 % de OP), tous les 0,5°. Le profil du bras, enregistré sur l'image de début, est retrouvé dans chaque image par corrélation : son décalage angulaire donne la rotation. ω est la dérivée d'un polynôme de degré 2 glissant (3 à 13 points). Le début du modèle (t0) est calé sur le début du mouvement mesuré (pas de synchronisation avec l'ordre), décalage réglable.

## Validation
Vidéo de synthèse (`servo_ralenti_test.webm` : palonnier blanc, étiquette blanche fixe et biellette noire dans le champ, 240 images/s réelles enregistrées à 30 images/s, rampe 50° → 130° en 150 ms + premier ordre τ = 15 ms, bruit) : 111 images, écart moyen −1,0°, écart maxi 1,5° ; amplitude 79,0° (vraie 80°). Pas encore testé sur une vraie vidéo de téléphone.

## Points d'attention
- Téléphone sur un support, axe de rotation pointé vers l'objectif.
- Ralenti : indiquer la cadence réelle (120, 240…) ; l'appli détecte la cadence du fichier et en déduit le facteur de ralenti.
- Format : les vidéos .mp4 (H.264) se lisent partout ; une vidéo HEVC d'iPhone peut ne pas se lire dans Chrome sur PC (l'analyser sur le téléphone, ou régler l'iPhone sur « Le plus compatible »).
- ω_max du LFD-01 (60° en 0,11 s) est donnée à 6 V : à vérifier avec l'alimentation réelle de la main.
