# Guide du testeur — Cyber Guardian AI 0.1.0 (démonstration)

## 1. Ce qu'il vous faut
- Windows 11 (64 bits). Aucun droit administrateur n'est nécessaire.
- Un navigateur récent (Edge, Chrome, Firefox).
- Environ 150 Mo d'espace libre.

## 2. Installer (aucune installation)
1. Téléchargez le zip depuis la section **Releases**.
2. Avant de le décompresser : clic droit sur le zip → **Propriétés** → cochez **Débloquer** → OK.
   (Sans cela, Windows peut signaler un fichier « provenant d'Internet ».)
3. Décompressez le dossier où vous voulez (par exemple `Documents\CyberGuardian`).

## 3. Vérifier le paquet
Dans le dossier décompressé, faites un clic droit sur un espace vide → *Ouvrir dans le terminal*, puis :
```
powershell -ExecutionPolicy Bypass -File .\Verify-Release.ps1
```
Le résultat attendu :
- `Intégrité OK : 123 fichier(s) conformes.`
- `Signature OK : version publiée par le détenteur de la clé de publication.`

Si un message d'erreur apparaît, n'utilisez pas le paquet et signalez-le (voir section 6).

## 4. Lancer la démonstration
Double-cliquez sur **`Lancer Cyber Guardian (demo).cmd`**.
- La console s'ouvre dans votre navigateur, avec un bandeau « données de démonstration ».
- Ne lancez **jamais** le mode Lab : il est réservé à un laboratoire isolé et refuse de démarrer ailleurs.

## 5. Ce que nous vous demandons de regarder
1. **Vue d'ensemble** : le score et les incidents ouverts sont-ils compréhensibles en 30 secondes ?
2. **Incidents** : ouvrez un incident. Les preuves sont-elles claires ?
3. **Réponse** : la réponse est-elle bien *simulée* et explicitée comme telle ? Essayez l'arrêt d'urgence et la
   restauration.
4. **Aide** : les explications correspondent-elles à ce que vous voyez ?
5. Votre impression générale : qu'est-ce qui vous rassure, qu'est-ce qui vous freine ?

## 6. Nous écrire
Ouvrez une *issue* sur ce dépôt. Indiquez :
- votre version de Windows et votre navigateur ;
- ce que vous faisiez, le résultat attendu et le résultat obtenu ;
- une capture d'écran de la console (sans information personnelle).

Ne joignez jamais de mot de passe, de jeton, de journal système brut ou d'adresse de vos comptes.

## 7. Désinstaller
Arrêtez la démo (fermez la fenêtre ou Ctrl+C), puis supprimez le dossier décompressé. Rien d'autre n'a été
installé sur votre poste.
