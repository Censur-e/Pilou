# Sécurité

*English reports are welcome.*

## Versions suivies

Seule la [dernière version](https://github.com/Censur-e/Pilou/releases/latest) reçoit des corrections. Pilou la propose dans Réglages, Mise à jour.

## Signaler une faille

N'ouvrez pas de ticket public. Utilisez le [signalement privé de GitHub](https://github.com/Censur-e/Pilou/security/advisories/new) et indiquez :

- la version de Pilou et celle de Windows ;
- les étapes pour reproduire le problème ;
- ce qu'une personne malveillante pourrait en faire.

Pilou est développé par une seule personne : les réponses se font dès que possible, sans délai garanti. Merci de ne rien publier avant qu'un correctif soit disponible.

## Vérifier l'installateur

Téléchargez Pilou uniquement depuis [ce dépôt](https://github.com/Censur-e/Pilou/releases/latest). L'installateur n'est pas signé, mais GitHub affiche l'empreinte SHA-256 de chaque fichier publié. Pour la comparer à la vôtre :

```powershell
Get-FileHash .\PilouSetup.exe -Algorithm SHA256
```

Lors d'une mise à jour, Pilou contrôle lui-même la taille et l'empreinte du fichier avant de l'ouvrir.
