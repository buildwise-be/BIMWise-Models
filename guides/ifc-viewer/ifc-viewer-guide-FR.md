# Ouvrir un modèle BIMWise Models dans une visionneuse IFC gratuite en ligne

**BIMWise Models : Campus** · 5 étapes avec IFClite · testé le 3 décembre 2026

Les modèles du Campus sont publiés sur GitHub au format IFC. Pour les consulter sans rien installer, utilisez
**IFClite** ([www.ifclite.com](https://www.ifclite.com)) : une visionneuse IFC gratuite et open source qui
fonctionne dans le navigateur. Aucun compte n'est demandé et le fichier reste sur votre ordinateur.

> [!NOTE]
> IFClite demande un navigateur récent compatible WebGPU : Chrome ou Edge 113+, Firefox 141+ ou Safari 26+.

Exemple utilisé dans ce guide : `BW_INT_RVT25_PHASE4.ifc`, le modèle de l'intérieur en phase 4 (exécution /
as-built), 6,07 Mo.

## 1. Trouver le fichier sur GitHub

1. Allez sur [github.com/buildwise-be/BIMWise-Models](https://github.com/buildwise-be/BIMWise-Models).
2. Ouvrez **Campus** › **Architecture-Structure** › **PHASE 4**.
3. Cliquez sur **BW_INT_RVT25_PHASE4.ifc**.

![Le dossier PHASE 4 sur GitHub, avec le fichier BW_INT_RVT25_PHASE4.ifc](images/step1-github-folder.png)

Les noms de fichier suivent le modèle `BW_<code>_RVT25_PHASE<phase>.ifc`. Les fichiers `.rvt` voisins sont
destinés à Revit.

| Code | Modèle | Phases |
|---|---|---|
| `MULTI` | architecture et structure réunies | 1 |
| `FAC` | façade | 2, 3, 4 |
| `INT` | intérieur | 2, 3, 4 |
| `STR` | structure | 2, 3, 4 |
| `LAN` | abords | 2, 3, 4 |
| `FAC-INT` | façade et intérieur réunis | 2 |

## 2. Télécharger le fichier

1. GitHub indique qu'il ne peut pas afficher un fichier aussi lourd : c'est normal.
2. Cliquez sur **Download raw file** (la flèche en haut à droite du fichier).
3. Le fichier est enregistré dans votre dossier **Téléchargements**.

![La page du fichier sur GitHub, avec le bouton Download raw file](images/step2-github-download.png)

> [!TIP]
> IFClite n'ouvre pas les liens web : téléchargez toujours le fichier d'abord. Pour obtenir tous les modèles
> d'un coup, allez sur la page d'accueil du dépôt et choisissez **Code** › **Download ZIP**.

## 3. L'ouvrir dans IFClite

1. Allez sur [www.ifclite.com](https://www.ifclite.com). L'interface est en français si votre navigateur
   l'est ; sinon, choisissez **Settings** › **Language** › **Français**.
2. Cliquez sur **Ouvrir un fichier de modèle** et choisissez `BW_INT_RVT25_PHASE4.ifc`. Vous pouvez aussi
   glisser le fichier dans la fenêtre.

![La page d'accueil d'IFClite, avec le bouton Ouvrir un fichier de modèle](images/step3-ifclite-open-fr.png)

3. Le modèle apparaît en quelques secondes. Le panneau **Hiérarchie** affiche ses trois étages.

![Le modèle de l'intérieur du Campus ouvert dans IFClite](images/step3-ifclite-model-fr.png)

> [!NOTE]
> À la première utilisation, IFClite indique qu'il collecte des statistiques d'usage anonymes ; vous pouvez
> les désactiver dans **Paramètres** › **Confidentialité**. Le panneau de droite peut aussi afficher un message
> de géoréférencement : il n'empêche pas la consultation.

## 4. Naviguer dans le modèle

| Pour | Faites |
|---|---|
| Tourner | glissez avec le bouton gauche de la souris |
| Déplacer la vue | glissez avec le bouton du milieu (la molette), ou utilisez les flèches du clavier |
| Zoomer | tournez la molette |
| Revenir à la vue d'ensemble | appuyez sur <kbd>H</kbd>, ou cliquez sur **Accueil** |
| Afficher un seul étage | dans **Hiérarchie**, pointez un étage et cliquez sur l'icône **Isoler cet étage** ; <kbd>Échap</kbd> réaffiche tout |

![L'étage 1-RdC affiché seul](images/step4-ifclite-navigate-fr.png)

## 5. Sélectionner un élément et lire ses propriétés

1. Cliquez sur un élément, par exemple un mur intérieur. Il est mis en évidence.
2. Le panneau de droite affiche sa classe IFC (`IfcWall`), son étage et ses attributs.
3. Plus bas, l'onglet **Propriétés** liste ses jeux de propriétés. Dans `Pset_WallCommon`, ce mur est non
   porteur (`LoadBearing` = Faux) et sa résistance au feu est EI 60 (`FireRating` = EI60).
4. L'onglet **Quantités** donne ses dimensions, surfaces et volumes.
5. Appuyez sur <kbd>Échap</kbd> pour annuler la sélection.

![Un mur intérieur sélectionné, avec ses propriétés](images/step5-ifclite-properties-fr.png)

---

**BIMWise Models : Campus** · © 2026 Buildwise · [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/deed.fr). Modèles de référence fictifs pour l'enseignement, la recherche et les tests.

**IFClite** est développé par LTplus AG (licence MPL-2.0) et n'a pas de lien avec Buildwise. Guide testé avec IFClite 7.6.1 ; son interface peut changer.

Questions et remarques : [digitalconstruction@buildwise.be](mailto:digitalconstruction@buildwise.be)
