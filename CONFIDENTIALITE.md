# Confidentialité

Pilou n'a ni compte, ni publicité. Vos réglages restent sur votre PC, dans `%APPDATA%\DynamicIslandWindows`.

Certaines fonctions ont besoin d'Internet. Comme pour tout site, le service contacté voit alors votre adresse IP.

## Le compteur de testeurs

Une minute après son premier démarrage, Pilou envoie une seule fois un numéro tiré au hasard, pour compter les PC qui l'ont essayé. Ce numéro ne contient rien sur vous ni sur votre PC. Pour refuser, désactivez **Compter ce PC** dans Réglages, Général : le numéro est retiré du serveur. Tant que le compteur est actif, Pilou consulte aussi le total de temps en temps.

## Les services contactés

| Fonction | Service | Ce qui est envoyé |
| --- | --- | --- |
| Mises à jour | GitHub | La demande de la dernière version |
| Compteur | Vercel | Le numéro tiré au hasard |
| Météo | Open-Meteo | La ville choisie (Paris au départ) |
| Paroles | LRCLIB | Le titre écouté et son artiste |
| Pochettes de l'écran verrouillé | Apple (iTunes) | Le titre écouté et son artiste |
| Titres suivants de Deezer | Deezer | Le numéro des titres |
| Widgets Bourse, crypto et devises | Yahoo Finance, CoinGecko, Frankfurter | Les valeurs suivies |

## Seulement si vous l'activez

- **Demande à Pilou** : vos messages dans cette discussion partent chez Google (Gemini), avec votre propre clé. Celle-ci est chiffrée sur votre PC.
- **Partage par Internet** : les fichiers passent par un lien temporaire de Cloudflare, jusqu'à ce que vous cliquiez sur « Terminer ». En Wi-Fi, ils restent sur votre réseau.
- **Statut Discord** : votre profil montre l'humeur de Pilou, et le titre écouté si vous l'autorisez.
- **Déverrouillage par le visage** : tout se passe sur votre PC. Seuls les modèles d'analyse sont téléchargés depuis GitHub.
- **Agenda** : Pilou lit l'adresse iCal que vous lui donnez.
- **Plugins** : chacun ne joint que les sites que vous avez acceptés.

Une question ? Posez-la dans les [discussions](https://github.com/Censur-e/Pilou/discussions).
