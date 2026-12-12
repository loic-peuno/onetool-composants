# OneTool · composants

Fichiers téléchargés par OneTool (Suite One) au premier lancement, depuis l'écran « Composants ».
Ce dépôt ne contient que ces fichiers à télécharger, pas le code de l'application.

| Fichier | Contenu |
|---|---|
| `onetool-moteur.zip` | Moteur IA local (Windows 64 bits) : transcription (faster-whisper), traduction (MADLAD-400 via CTranslate2), détourage (RMBG-2.0 / BiRefNet), visages (YuNet, CodeFormer, GFPGAN), effacement (LaMa), séparation (MDX-Net), PDF. Les modèles se téléchargent séparément au premier usage. |

Chaque fichier est accompagné de son empreinte SHA-256 (`.sha256`), vérifiée par OneTool avant installation.

Licences des bibliothèques incluses : faster-whisper (MIT), CTranslate2 (MIT), ONNX Runtime (MIT), OpenCV (Apache 2.0), NumPy (BSD), Pillow (MIT-CMU), pypdfium2 (Apache 2.0 / BSD), SentencePiece (Apache 2.0), huggingface_hub (Apache 2.0).
Licences des modèles : voir la rubrique Aide de OneTool.
