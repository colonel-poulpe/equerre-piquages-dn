# Équerre de piquages DN — outil de traçage pour tuyauteurs

*English version: [README.en.md](README.en.md)*

Équerre imprimable en 3D pour **tracer et centrer des piquages** sur des tubes de tuyauterie industrielle, du **DN 40 au DN 350** (DN 400 en plus sur la grande branche de la V1.2).

Ce dépôt est la **publication technique de référence** de l'outil. Il est publié gratuitement pour que tous les tuyauteurs puissent l'utiliser, l'imprimer et l'améliorer. Sa date de publication sur GitHub (historique Git et release horodatée) fait foi de sa divulgation publique.

> Version actuelle : **V2.0** — voir [CHANGELOG.md](CHANGELOG.md)

## Versions disponibles

| Version | Conçue le | Particularités | Fichiers |
|---|---|---|---|
| **V2.0** | 09/12/2026 | Logement pour **bulle de niveau** intégrée, **rebord guide** pour la pointe du marqueur, **congés** sur les arêtes pour éviter de se couper | [STL](stl/equerre-piquages-dn-v2.0.stl) · [3MF](3mf/equerre-piquages-dn-v2.0.3mf) |
| **V1.3** | 09/12/2026 | Mêmes évolutions que la V2.0, **sans logement de bulle** | [STL](stl/equerre-piquages-dn-v1.3.stl) · [3MF](3mf/equerre-piquages-dn-v1.3.3mf) |
| V1.2 | 23/11/2026 | Version de référence décrite dans la notice PDF | [STL](stl/equerre-piquages-dn-v1.2.stl) · [3MF](3mf/equerre-piquages-dn-v1.2.3mf) |

Toutes les versions partagent la même géométrie de base : encombrement 245 × 220 mm, encoches au demi-diamètre extérieur, DN 40 → DN 350 sur les deux branches et DN 400 sur la branche longue.

![Équerre V2.0](photos/vue-3d-v2.0.png)

*V2.0 : on distingue le logement de la bulle sur la branche longue.*

### Nouveautés V2.0

- **Bulle de niveau intégrée.** Un logement sur la branche longue reçoit une fiole à bulle. Le contrôle de niveau de l'étape 3 se fait directement sur l'équerre, sans niveau séparé, et sans perdre les deux appuis sur le tube.
- **Guide de marqueur.** Un rebord guide la pointe du marqueur au droit des encoches, pour un trait centré et répétable.
- **Congés.** Les arêtes vives sont arrondies pour éviter de se couper en manipulant l'outil.

---

## Description

![Vue de l'équerre V1.2](photos/vue-v1.2.png)

*Vue Fusion du modèle V1.2 (23 novembre 2026). Pas un plan à l'échelle.*

![Vue 3D de l'équerre V1.2](photos/vue-3d-v1.2.png)

*Vue 3D du modèle V1.2 (aperçu du fichier 3MF).*

- Équerre à **deux branches perpendiculaires**.
- Sur l'arête intérieure de chaque branche, une série d'**encoches repérées directement par leur diamètre nominal (DN)**.
- Plage commune aux deux branches : **DN 40 à DN 350**. **DN 400** en plus sur la branche longue (V1.2).
- Diamètres extérieurs de référence : **EN 10220 série 1 / ISO 4200** (inscrits sur l'outil ; ce n'est pas une certification).
- Encombrement : **245 × 220 × 25 mm** (V2.0 : +2 mm de rebord) (branche longue × branche courte × épaisseur).
- Fabrication par **impression 3D** (STL et 3MF fournis).

### Placement des encoches

L'origine est l'intersection théorique des deux arêtes intérieures, prolongées au-delà du dégagement d'angle. Sur chaque arête, la distance entre cette origine et l'axe de l'encoche vaut **la moitié du diamètre extérieur** de référence du tube (et non la moitié du DN).

Exemple : DN 250, Ø extérieur 273 mm → encoche à 136,5 mm de l'origine. Prendre 250 / 2 donnerait une erreur de 11,5 mm.

| DN | Ø extérieur (mm) | Distance origine → encoche (mm) | Branches |
|---|---|---|---|
| 40 | 48,3 | 24,15 | Les deux |
| 50 | 60,3 | 30,15 | Les deux |
| 65 | 76,1 | 38,05 | Les deux |
| 80 | 88,9 | 44,45 | Les deux |
| 100 | 114,3 | 57,15 | Les deux |
| 125 | 139,7 | 69,85 | Les deux |
| 150 | 168,3 | 84,15 | Les deux |
| 200 | 219,1 | 109,55 | Les deux |
| 250 | 273,0 | 136,50 | Les deux |
| 300 | 323,9 | 161,95 | Les deux |
| 350 | 355,6 | 177,80 | Les deux |
| 400 | 406,4 | 203,20 | Longue seule |

*Cotes théoriques. Vérifier la série du tube et les cotes du fichier de fabrication avant utilisation.*

### Pourquoi les deux marques sont à 90°

En coupe droite, les deux arêtes intérieures sont tangentes au tube. Les rayons qui rejoignent les points de contact sont perpendiculaires aux arêtes ; les arêtes étant d'équerre, ces deux rayons forment eux aussi un angle droit. Les points de contact sont exactement aux encoches du DN considéré (OA = OB = rayon extérieur), d'où deux lignes espacées d'un quart de tour.

## Fonctionnement

1. **Choisir le repère.** Mesurer le diamètre extérieur sur la surface d'appui et vérifier sa correspondance avec la table. Une gaine, un revêtement épais ou une autre série de tubes peuvent décaler la marque.
2. **Positionner l'équerre.** Sur un tube horizontal, placer l'équerre dans un plan perpendiculaire à l'axe du tube, les deux arêtes intérieures en appui simultané, sans basculement.
3. **Reprendre la référence de la bride.** Si la bride a été orientée au niveau, utiliser la même référence horizontale pour la branche choisie et contrôler au niveau sans perdre les deux appuis. Pour une bride orientée autrement, reporter son angle réel.
4. **Tracer les deux positions.** Marquer au centre de chaque encoche portant le même DN. Pour prolonger les marques en génératrices, répéter à une deuxième section en conservant l'orientation et relier les points homologues.
5. **Contrôler avant perçage.** La distance entre les deux marques le long de la circonférence vaut π × Ø ext. / 4 (≈ 214,4 mm pour Ø 273 mm). Vérifier aussi la position longitudinale du piquage.

Sur la V2.0, l'étape 3 se fait directement avec la bulle intégrée.

Notice complète (V1.2, principe identique pour toutes les versions) : [docs/Notice_V1.2.pdf](docs/Notice_V1.2.pdf)

## Impression

Réglages indicatifs (imprimante FDM, buse 0,4 mm) :

| Paramètre | Recommandation |
|---|---|
| Matière | PETG (ou PLA pour un usage en atelier tempéré) |
| Hauteur de couche | 0,16 à 0,2 mm |
| Parois | 4 |
| Remplissage | 20 % (gyroïde) |
| Supports | Aucun en principe |
| Orientation | À plat, face gravée vers le haut |

Après impression, **vérifier une ou deux encoches** sur un tube de DN connu avant utilisation.

## Contenu du dépôt

```
stl/        Fichiers STL imprimables
3mf/        Projets 3MF (si disponibles)
docs/       Notice PDF
photos/     Vues du modèle
CHANGELOG.md   Historique des versions
EMPREINTE.md   Empreinte SHA-256 du fichier de conception (non publié)
LICENSE        Licence CC BY-NC-SA 4.0
```

## Antériorité connue et état de la technique

Le principe consistant à reporter sur une équerre de tuyauteur des repères placés au **rayon extérieur** des tubes, sur ses deux branches, pour tracer des positions à 90° sur la circonférence, **est connu et n'est pas revendiqué ici**. Voir notamment :

- **US 4 095 346 A** — *Pipefitting square*, Huey Cox, déposé le 13/12/1976, publié le 20/06/1978 (expiré). Figure 3 : division en quatre de la circonférence extérieure d'un tube à l'aide des repères des deux branches.
  https://patents.google.com/patent/US4095346A/en

Ce dépôt documente une **réalisation pratique**, conçue par l'auteur sous Autodesk Fusion (empreinte du fichier de conception : [EMPREINTE.md](EMPREINTE.md)) de ce type d'outil : encoches physiques au rayon extérieur, repérage direct en DN (DN 40 à DN 400), utilisation avec un niveau et une bride orientée, fabrication par impression 3D. Cette description est rendue publique afin que ces caractéristiques fassent partie de l'état de la technique et restent librement utilisables par tous.

## Licence

© colonel-poulpe, 2026.

Les fichiers, la documentation et les images de ce dépôt sont mis à disposition sous licence **Creative Commons Attribution – Pas d'Utilisation Commerciale – Partage dans les Mêmes Conditions 4.0 International (CC BY-NC-SA 4.0)**.

Vous pouvez gratuitement : télécharger, imprimer pour votre usage, modifier, et redistribuer gratuitement, **à condition** de citer l'auteur et ce dépôt, de ne pas en faire un usage commercial, et de partager vos modifications sous la même licence.

Texte de la licence : https://creativecommons.org/licenses/by-nc-sa/4.0/deed.fr

**Précisions :**
- Ce projet est **gratuit et partagé**, mais il n'est **pas « open source »** au sens strict (la clause non commerciale l'exclut des définitions OSI / Open Source Hardware).
- La licence porte sur les fichiers, textes et images de ce dépôt. Elle ne crée ni ne revendique aucun droit exclusif sur le principe technique de l'outil.
- Le modèle a été conçu avec Autodesk Fusion sous licence d'usage personnel non commercial ; il est diffusé ici à titre gratuit et non commercial.

## Avertissement

Outil fourni **tel quel**, sans garantie. L'utilisateur reste responsable de vérifier la précision de son impression et de ses tracés avant toute découpe ou soudure.
