# Lumora — version gratuite branchée

Application web en un seul fichier (`index.html`) pour créer des vidéos verticales 9:16 :
montage, hook, sous-titres incrustés, flou d'arrière-plan, masquage/effacement de sous-titres,
musique, script IA et voix IA.

## Moteurs branchés (gratuits, sans clé)

| Fonction | Moteur | Limite à connaître |
|---|---|---|
| Script IA, optimisation, adaptation à une audience | Pollinations (`text.pollinations.ai`), sans clé. Clé DeepSeek facultative si tu en as une. | Gratuit mais limité : environ 1 requête à la fois, attente possible (~45 s) et plafond quotidien. Sans clé, l'IA ne « voit » pas les images de ta vidéo : décris le thème dans « Instructions pour l'IA ». |
| Voix off humaine dans la vidéo | Voix neurales Microsoft Edge via ton serveur gratuit `doublo-gateway` (Render), débit +12 % dynamique, jeunes créateurs en premier (Rémy par défaut, Éloïse…). Aperçu ▶ = la vraie voix. Secours : TTS.ai/Kokoro sans clé. | La première génération peut prendre jusqu'à une minute, le temps que le serveur gratuit se réveille. Ensuite c'est rapide. |
| Transcription vidéo → script | Whisper (Transformers.js) directement dans le navigateur | Aucun serveur, aucun envoi de ta vidéo. Premier chargement lourd (modèle téléchargé une fois) : Wi-Fi et patience conseillés sur téléphone. |
| Import de liens TikTok / YouTube / Instagram | Ton serveur gratuit `doublo-gateway`, route `/download` (+ noembed.com pour le titre) | La vidéo est récupérée sans filigrane et ajoutée au montage. Vidéos privées ou bloquées : importe le fichier depuis ta galerie. Ne réutilise que des vidéos que tu as le droit d'utiliser. |
| Montage, sous-titres, flou, masque, musique générée | 100 % dans le navigateur (Canvas + MediaRecorder) | Garde l'écran ouvert pendant le rendu. Les musiques nommées dans l'app doivent être importées en MP3 par toi : vérifie que tu as le droit de les utiliser. |

Ce qui n'existe pas en gratuit illimité : clonage de voix de qualité, effacement IA parfait
des sous-titres incrustés, voix premium illimitées.
Lumora fait au mieux avec les moteurs gratuits ci-dessus, sans abonnement.

## Mettre en ligne gratuitement avec GitHub Pages

1. Crée un dépôt GitHub public nommé par exemple `lumora`.
2. Mets tous les fichiers de ce dossier à la racine du dépôt
   (`index.html`, `manifest.webmanifest`, `icon.svg`, `README.md` et le dossier `.github`).
3. Dans le dépôt : **Settings → Pages → Build and deployment → Source : GitHub Actions**.
4. À chaque envoi (push) sur `main`, le workflow `.github/workflows/pages.yml`
   publie le site gratuitement à l'adresse `https://TON-PSEUDO.github.io/lumora/`.

Alternative sans Actions : Settings → Pages → Source : « Deploy from a branch », branche `main`, dossier `/ (root)`.

## Sécurité

- Ne mets **jamais** de clé API dans ce dépôt public. La clé DeepSeek facultative se colle
  uniquement dans l'application, sur ton appareil.
- Tes vidéos restent sur ton appareil pour le montage et la transcription.
  Seuls le texte du script (IA/voix) et les liens à importer partent vers les services gratuits.
