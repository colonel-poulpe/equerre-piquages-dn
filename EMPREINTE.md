# Empreinte du fichier de conception / Design file fingerprint

Le fichier de conception natif (Autodesk Fusion) de l'équerre **n'est pas publié**. Son empreinte SHA-256 est publiée ici : elle permet de prouver plus tard que ce fichier existait, sous cette forme exacte, à la date de ce commit, sans en dévoiler le contenu.

The native design file (Autodesk Fusion) is **not published**. Its SHA-256 fingerprint is published here: it allows proving later that this exact file existed at the date of this commit, without revealing its content.

| Fichier / File | Version | Taille / Size | Modifié le / Modified | SHA-256 |
|---|---|---|---|---|
| `équerre tuyauterie.f3d` | V1.2 | 3 895 818 octets / bytes | 2026-12-07 18:50:38 (Europe/Paris) | `81a4ea19befb623678fc585ac7658d3c2c001d2ea11e308a6ef7bfeeede8159b` |

Les versions V1.3 et V2.0 sont datées par leur publication dans ce dépôt et par la release v2.0 (horodatage GitHub).

V1.3 and V2.0 are dated by their publication in this repository and by the v2.0 release (GitHub timestamp).

Vérification / Check:
- Windows : `certutil -hashfile <fichier>.f3d SHA256`
- macOS / Linux : `shasum -a 256 <fichier>.f3d`
