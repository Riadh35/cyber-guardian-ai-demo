# Cyber Guardian AI — version de démonstration (0.1.0)

Cyber Guardian AI est une console de cyberdéfense **locale** pour Windows 11. Elle surveille votre poste, repère
les comportements suspects et vous propose une réponse. Une IA locale explique chaque incident en clair, mais elle
**conseille sans jamais décider** : vous gardez la main.

![Cyber Guardian AI](docs/images/miniature.png)

> **Préversion 0.1.** Cette version sert à découvrir le produit et à faire des retours. Elle ne doit pas être
> votre seule protection.

## Ce que fait la démo

- Un tableau de bord qui s'ouvre dans votre navigateur, depuis ce poste uniquement (127.0.0.1), protégé par un jeton.
- Des **données de démonstration synthétiques**, signalées par un bandeau. Aucune donnée réelle n'est lue.
- Les écrans : vue d'ensemble, incidents, événements, réseau, réponse, journal d'audit et aide.
- Une réponse **simulée** : la démo ne pose aucune règle de pare-feu et ne modifie rien sur votre poste.

## Ce que la démo ne fait pas

- Elle n'installe ni service, ni pilote, ni tâche planifiée, et ne demande aucun droit administrateur.
- Elle ne désactive ni Windows Defender ni aucun autre antivirus, et ne crée aucune exclusion.
- Elle ne se connecte à aucun serveur distant.
- Le module d'analyse par IA est **désactivé par défaut**. S'il est activé, il s'adresse uniquement à un modèle
  installé sur votre poste (127.0.0.1).

## Télécharger et vérifier

1. Téléchargez `CyberGuardian-0.1.0-win-x64-demo.zip` dans la section **Releases** de ce dépôt.
2. Vérifiez son empreinte SHA-256 ; elle doit correspondre à celle indiquée dans la note de version :
   `Get-FileHash .\CyberGuardian-0.1.0-win-x64-demo.zip -Algorithm SHA256`
3. Décompressez le dossier, puis lancez `Verify-Release.ps1` : il contrôle les 123 fichiers et la signature de
   publication (clé publique incluse dans le paquet).

## Lancer la démo

Double-cliquez sur **`Lancer Cyber Guardian (demo).cmd`**. Le tableau de bord s'ouvre dans votre navigateur.
Pour arrêter : fermez la fenêtre ou appuyez sur Ctrl+C.

Le guide détaillé est dans [GUIDE-TESTEUR.md](GUIDE-TESTEUR.md).

## Vidéo de présentation

La vidéo (16:9 et 9:16, voix off française, sous-titres) est jointe à la note de version. Elle a été conçue pour LinkedIn : l'invitation finale « Commentez TESTEUR » concerne cette diffusion. Pour essayer la démo, téléchargez-la dans la section Releases.

## Code source et licence

Le code source n'est pas publié dans ce dépôt. Le produit est sous **licence propriétaire** : voir
[LICENCE.txt](LICENCE.txt). Copyright (c) 2026 Riadh Ben Khaled.

Pour une version complète ou une utilisation professionnelle, contactez l'éditeur à **contact@guardianwall.fr**.

## Retours

Ouvrez une *issue* sur ce dépôt : ce qui a fonctionné, ce qui a bloqué, ce qui manque. Ne joignez aucune donnée
personnelle, ni journal contenant des informations sur votre réseau ou vos comptes.
