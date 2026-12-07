# Épure

*Créé et développé par **Lenny Alidor**. © 2026 Lenny Alidor — tous droits réservés ([licence](LICENCE.txt)).*

**Épure donne à Windows 11 une interface plus simple, plus pratique et plus utile au quotidien** : un Dock, une barre des menus en haut de l'écran, une île, la grille **Applications**, **Fichiers**, un explorateur de fichiers propre à Épure, et ton **téléphone** relié au PC.

- Aucun droit administrateur, ni pour l'installer ni pour l'utiliser. Seule exception : la première fois que tu relies un téléphone, le pare-feu de Windows demande un accord d'administrateur, une seule fois.
- Rien d'autre à installer : tout est inclus. Seule la lecture des images WebP, HEIC et AVIF demande des extensions gratuites de Microsoft, que l'installateur propose d'ajouter.
- Windows reste intact : on le retrouve tel quel en arrêtant ou en désinstallant Épure.

> Épure est en **phase de test**. Les versions sont publiées dans [Releases](../../releases), avec la description de leurs changements.

---

## Sommaire

1. [Ce que fait Épure](#1-ce-que-fait-épure)
2. [Installer](#2-installer)
3. [Les raccourcis clavier](#3-les-raccourcis-clavier)
4. [Les mises à jour](#4-les-mises-à-jour)
5. [Revenir à une version précédente](#5-revenir-à-une-version-précédente)
6. [Signaler un problème](#6-signaler-un-problème)
7. [Désinstaller](#7-désinstaller)
8. [Licence](#8-licence)

---

## 1. Ce que fait Épure

### Le bureau
- **Dock** en bas de l'écran : loupe au survol, applis épinglées et ouvertes, **4 dernières applis utilisées gardées jusqu'au redémarrage du PC**, applis en arrière-plan, Téléchargements et Corbeille, masquage automatique.
- **Fichiers avec un ruban d'actions** : les opérations courantes (nouveau dossier, copier, coller, renommer, extraire, corbeille…) en un clic.
- **Barre des menus** en haut, une par écran :
  - menus de l'appli au premier plan ;
  - **son** avec le choix de la sortie audio en un clic ;
  - **batterie** avec le temps restant ;
  - Wi-Fi, Centre de contrôle, date et calendrier.
- **Île** en haut, au centre :
  - musique et vidéos en cours (clic sur la pochette pour revenir à l'appli qui joue) ;
  - téléchargements, minuteur, bloc-notes, volume et luminosité ;
  - **notifications** des applis (messages, mails, rappels…) à la place des bannières de Windows, avec les dernières reçues au survol ; pendant un jeu, une petite île par-dessus montre seulement les messages (ou tout, ou rien : clic droit sur « Activées ») ;
  - annonces (Wi-Fi, Bluetooth, batterie, mode Avion…).
- **Menu Démarrer** (touche Windows) : recherche, **favoris épinglés** (clic droit sur une appli › Épingler au menu Démarrer), documents récents, réglages rapides.
- **Applications** : toutes les applis en grille, recherche, dossiers par glisser-déposer. Clic droit › **Trier les applications** : par ordre alphabétique, ou par catégorie avec des dossiers créés tout seuls (annulable).
- **Centre de contrôle** : Wi-Fi, Bluetooth, Ne pas déranger, mode sombre, mode Avion, mode d'alimentation, éclairage nocturne (clic droit ou molette sur la tuile pour choisir son intensité ; il reste actif pendant les jeux), volume, luminosité…
- **Vue d'ensemble** (Windows + Tab) :
  - toutes les fenêtres, avec leur nom toujours lisible ;
  - les fenêtres ancrées ensemble restent groupées ;
  - bureaux virtuels, avec un **aperçu des fenêtres** de chacun : **glisse une fenêtre sur un autre bureau** pour l'y envoyer, ou sur « + » pour en créer un nouveau avec elle.
- **Sélecteur d'applis** (Alt + Tab) : les applis ouvertes dans plusieurs fenêtres montrent la liste de leurs fenêtres.
- **Coins de l'écran** : pousse la souris dans un coin pour ouvrir la Vue d'ensemble, Applications, le bureau, Fichiers… L'action de chaque coin se choisit dans le Gestionnaire de tâches.

### Fichiers, l'explorateur d'Épure
- Remplace l'Explorateur de Windows partout : dossiers, Corbeille, Windows + E, Windows + R.
- Vues icônes, liste et colonnes, aperçu rapide avec Espace, mode clair ou sombre.
- **Photos et vidéos** : zoom, rotation et suppression des photos ; lecteur vidéo avec barre de temps, volume, vitesse et plein écran, dans l'aperçu comme dans sa propre fenêtre.
- Barre latérale : Accueil, Récents, Applications, Nettoyage, Corbeille, épinglés, Emplacements (tes dossiers, Vidéos, Musique, Code, Archives), cloud, disques, Linux (WSL).
- **Ctrl + Z** annule les dernières opérations faites dans Fichiers (corbeille, déplacement, copie, renommage, nouveau dossier).
- **Images** : convertir (PNG, JPG, BMP, TIFF, GIF ; WebP et HEIC en lecture) et **retirer le fond**.
- **Nettoyage** : installeurs déjà utilisés, doublons, très gros fichiers, vieux téléchargements, fichiers temporaires. Tout part à la Corbeille.
- **« Choisir dans Fichiers »** sous les fenêtres Enregistrer et Ouvrir des autres applis.

### Téléphone
- Relie ton téléphone au PC sur le même Wi-Fi, avec l'appli gratuite **KDE Connect** (Play Store sur Android, App Store sur iPhone). Menu du logo › **Téléphone…**, puis **Associer**.
- Une appli **Téléphone** : ton téléphone dessiné avec l'heure, la batterie, le réseau et ses dernières notifications, et les onglets Notifications, Presse-papiers, Messages, Fichiers et Appareils.
- **Notifications du téléphone** sur le PC, dans l'Île (Android) : les lire, les effacer, y répondre pour les messageries qui le permettent.
- **Presse-papiers commun** : un texte copié d'un côté se colle de l'autre.
- **Fichiers dans les deux sens** : glisse un fichier sur le téléphone dessiné pour l'envoyer ; depuis le téléphone, « Partager » › KDE Connect.
- **Batterie** du téléphone dans l'Île, alerte quand elle est faible, **Faire sonner** pour le retrouver.
- Le téléphone s'affiche aussi à côté du menu Démarrer d'Épure (touche Windows).
- Tout reste sur ton réseau, chiffré. Désactivé, le téléphone ne coûte rien à Épure.

### Outils
- **Gestionnaire de tâches** (Ctrl + Maj + Échap) : remplace celui de Windows. Processus avec processeur, mémoire, disque et GPU, fin de tâche, mode efficacité, priorité ; courbes de performances ; applis au démarrage ; services ; page **Vitesse** (mémoire, applis préparées au survol, menus instantanés, applis en arrière-plan calmées) ; coins de l'écran ; réglages.
- **Exécuter** (Windows + R), **presse-papiers** avec historique (Windows + V).
- **Projeter** (Windows + P), **recopie de l'écran** sans fil (Windows + K).
- **Assistant** (Windows + Espace) :
  - réponses, recherche web, lecture de l'écran et du document ouvert, actions sur le PC (son, Wi-Fi, Ne pas déranger…), écriture dans Word, Excel ou VS Code, micro ;
  - **ouvre tes applis, fichiers et dossiers** : « ouvre Discord », « lance Spotify et WhatsApp », « ouvre les applis du dossier Jeux », groupes à toi (« crée le groupe Travail avec Word et Teams », « ouvre le groupe Travail »), « ouvre le fichier rapport », « ouvre mes téléchargements » ; « ferme toutes les applis » (avec confirmation, l'appli que tu utilises reste ouverte) ; et « cherche les mises à jour d'Épure », « relance Épure », « quitte Épure » ;
  - **pilote tes applis ouvertes** : « va sur Word », « masque Discord », « agrandis Chrome », « mets Word à gauche et Edge à droite », « mets Chrome sur l'autre écran », « quelles applis sont ouvertes ? », « relance Spotify », « force Discord à quitter », « épingle Spotify au Dock » ;
  - **lance ta musique** : « mets de la musique », « joue … », « … sur Apple Music » : l'appli s'ouvre réduite, sans passer devant ce que tu fais, cherche le titre et le lance ; ce qui joue s'affiche dans l'Île ;
  - **animé, sans rien coûter au repos** : ouverture et fermeture en douceur, lueur pendant qu'il réfléchit, réponse qui se dévoile, boutons en cascade, coche quand une action a marché, micro vivant, carte de la musique qui joue ;
  - **fichiers joints** : trombone, glisser-déposer ou Ctrl + V (PDF, Word, PowerPoint, texte, code, images) ;
  - quand ta demande est floue, il te pose une question avec des réponses à cliquer ;
  - quand ta question porte sur l'écran, il se pousse sur le côté pour te laisser voir ;
  - sous chaque réponse : « Plus court », « Plus de détails », « Un exemple », « Plus simple » et des questions de suite ; sélectionne un passage pour le faire expliquer, simplifier, traduire ou le citer ; clique sur un mot souligné pour son explication.
- **Dictée** (Windows + Alt + Espace, ou « dicte quand je ferme » à l'assistant) : parle, le texte s'écrit en haut de l'écran sans quitter ton appli ; ensuite écris-le dans l'appli, envoie-le à l'assistant, copie-le ou enregistre-le en note.
- **Audio partagé** sur plusieurs sorties.

---

## 2. Installer

Tu as reçu deux fichiers : **`Installer-Epure.cmd`** et **`Installer-Epure.ps1`**.

1. Mets-les dans le **même dossier**.
2. Double-clique sur **`Installer-Epure.cmd`**, tape **`1`**, puis Entrée.
3. Réponds **O** si tu veux qu'Épure démarre avec Windows.
4. L'installateur vérifie les **compléments** (extensions d'image WebP, HEIF, AV1 et HEVC de Microsoft). S'il en manque, réponds **O** pour les installer : ça passe par le Microsoft Store, sans droit administrateur. Si l'installation automatique échoue, la page du Store s'ouvre : clique sur **Obtenir**.
5. Épure se lance : le Dock, la barre des menus et l'île apparaissent.

> Les compléments sont facultatifs : sans eux, Épure marche entièrement, seules les images .webp, .heic et .avif ne s'affichent pas. L'extension **HEVC** (pour la plupart des photos .heic de téléphone) est gratuite sur certains PC, sinon payante (0,99 €) : elle n'est jamais achetée sans toi.

> Si Windows affiche **« Windows a protégé votre ordinateur »**, clique sur **Informations complémentaires**, puis sur **Exécuter quand même**. L'appli n'est simplement pas signée.

Tu peux ensuite supprimer les deux fichiers : l'installateur reste sur ton PC, sous le nom **« Épure - outils »** dans le menu Démarrer.

---

## 3. Les raccourcis clavier

| Raccourci | Ce que ça fait |
|---|---|
| `Windows` (seul) | Menu Épure |
| `Windows + E` | Ouvrir **Fichiers** |
| `Windows + R` | Fenêtre **Exécuter** d'Épure |
| `Windows + Tab` | Vue d'ensemble |
| `Windows + A` | Centre de contrôle |
| `Windows + Espace` | Assistant |
| `Windows + Alt + Espace` | **Dictée** sans ouvrir l'assistant ; un 2e appui l'arrête |
| `Windows + V` | Presse-papiers (historique, recherche, épingles) |
| `Windows + P` | Projeter |
| `Windows + K` | Recopie de l'écran sans fil |
| `Alt + Tab` | Sélecteur d'applis : `↑ ↓` choisissent la fenêtre, `Q` quitte l'appli, `H` la masque |
| `Ctrl + Maj + Échap` | **Gestionnaire de tâches** d'Épure (processus, performances, démarrage, services) |
| `Ctrl + Alt + Échap` | Forcer une appli à quitter |

---

## 4. Les mises à jour

Épure vérifie s'il y a une nouvelle version **40 secondes après son démarrage, puis toutes les 6 heures**. Quand il y en a une, une petite fenêtre apparaît en haut à droite : **« Épure X est disponible »**, avec un résumé de ce qui change.
- **Installer** : Épure télécharge la version, se remplace et redémarre tout seul.
- **Plus tard** : la fenêtre se ferme ; elle reviendra au prochain démarrage d'Épure (ou de ton PC).

Le détail de chaque version est dans [Releases](../../releases), et dans le fichier `Nouveautes.md` du dossier d'Épure.

---

## 5. Revenir à une version précédente

Ouvre **« Épure - outils »** dans le menu Démarrer :

| Choix | Ce qu'il fait |
|---|---|
| **1** | Installer la dernière version |
| **2** | **Revenir à la version précédente** (instantané, sans Internet) |
| **3** | **Installer la dernière version stable** (la plus sûre) |
| **4** | Choisir une version dans la liste |
| **5** | Désinstaller Épure |
| **6** | Vérifier et installer les compléments (images WebP, HEIC, AVIF) |
| **7** | **Démarrage rapide** : Épure apparaît plus tôt au démarrage du PC (désactivé au départ). Windows ne fait alors plus attendre les applis du démarrage : elles se lancent toutes en même temps, ce qui peut ralentir les premières secondes sur un PC modeste. |

Après un retour en arrière, la version qui posait problème ne te sera plus proposée. La suivante le sera normalement.

---

## 6. Signaler un problème

Envoie à Lenny Alidor une phrase sur ce qui s'est passé, avec le journal d'Épure :

1. Dans la barre des menus, en haut de l'écran, ouvre **Aide**.
2. Clique sur **Copier le journal (pour signaler un problème)**.
3. Colle-le (**Ctrl + V**) dans ton message.

Si Épure s'est bloqué, il se relance tout seul en une trentaine de secondes, et l'île te le dit : c'est le bon moment pour copier le journal.

**Épure ne s'affiche plus du tout ?** Copie le journal depuis PowerShell :

```powershell
Get-Content "$env:APPDATA\Epure\dock-natif.log" -Tail 200 | Set-Clipboard
```

**Épure a disparu (plus de Dock ni de barre des menus) ?** Relance-le depuis le raccourci **Épure** du menu Démarrer ou du Bureau.

---

## 7. Désinstaller

**« Épure - outils »**, choix **`5`**. La barre des tâches de Windows et les bannières de notification de Windows reviennent. Tu peux aussi effacer tes réglages et le journal.

---

## 8. Licence

Épure est le travail de **Lenny Alidor**. Tu peux l'utiliser gratuitement pour le tester, mais pas le redistribuer, le modifier ni le décompiler. Voir [`LICENCE.txt`](LICENCE.txt).

Windows est une marque de Microsoft. Épure n'est ni affilié à Microsoft, ni approuvé par Microsoft.
