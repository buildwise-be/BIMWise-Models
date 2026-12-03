# Een BIMWise Models-bestand openen in een gratis online IFC-viewer

**BIMWise Models: Campus** · 5 stappen met IFClite · getest op 3 december 2026

De Campus-modellen staan als IFC-bestanden op GitHub. Om ze te bekijken zonder iets te installeren, gebruikt u
**IFClite** ([www.ifclite.com](https://www.ifclite.com)): een gratis opensource-IFC-viewer die in de browser
werkt. U hebt geen account nodig en het bestand blijft op uw computer.

> [!NOTE]
> IFClite vraagt een recente browser met WebGPU: Chrome of Edge 113+, Firefox 141+ of Safari 26+.
> IFClite bestaat niet in het Nederlands. De knoppen staan hieronder in het Engels, zoals op het scherm.

Voorbeeld in deze gids: `BW_INT_RVT25_PHASE4.ifc`, het model van het interieur in fase 4 (uitvoering /
as-built), 6,07 MB.

## 1. Het bestand vinden op GitHub

1. Ga naar [github.com/buildwise-be/BIMWise-Models](https://github.com/buildwise-be/BIMWise-Models).
2. Open **Campus** › **Architecture-Structure** › **PHASE 4**.
3. Klik op **BW_INT_RVT25_PHASE4.ifc**.

![De map PHASE 4 op GitHub, met het bestand BW_INT_RVT25_PHASE4.ifc](images/step1-github-folder.png)

De bestandsnamen volgen het patroon `BW_<code>_RVT25_PHASE<fase>.ifc`. De `.rvt`-bestanden ernaast zijn voor
Revit.

| Code | Model | Fasen |
|---|---|---|
| `MULTI` | architectuur en structuur samen | 1 |
| `FAC` | gevel | 2, 3, 4 |
| `INT` | interieur | 2, 3, 4 |
| `STR` | structuur | 2, 3, 4 |
| `LAN` | omgevingsaanleg | 2, 3, 4 |
| `FAC-INT` | gevel en interieur samen | 2 |

## 2. Het bestand downloaden

1. GitHub meldt dat het zo'n groot bestand niet kan tonen: dat is normaal.
2. Klik op **Download raw file** (de pijl rechtsboven het bestand).
3. Het bestand komt in uw map **Downloads**.

![De bestandspagina op GitHub, met de knop Download raw file](images/step2-github-download.png)

> [!TIP]
> IFClite opent geen weblinks: download het bestand dus altijd eerst. Alle modellen in één keer? Ga naar de
> startpagina van de repository en kies **Code** › **Download ZIP**.

## 3. Het openen in IFClite

1. Ga naar [www.ifclite.com](https://www.ifclite.com).
2. Klik op **Open model file** en kies `BW_INT_RVT25_PHASE4.ifc`. U kunt het bestand ook in het venster slepen.

![De startpagina van IFClite, met de knop Open model file](images/step3-ifclite-open-en.png)

3. Na enkele seconden verschijnt het model. Het paneel **Hierarchy** toont de drie verdiepingen.

![Het interieurmodel van de Campus, geopend in IFClite](images/step3-ifclite-model-en.png)

> [!NOTE]
> Bij het eerste gebruik meldt IFClite dat het anonieme gebruiksstatistieken verzamelt; u kunt ze uitschakelen
> via **Settings** › **Privacy**. Het rechterpaneel kan ook een melding over georeferentie tonen: die belet het
> bekijken niet.

## 4. Navigeren in het model

| Om | Doe dit |
|---|---|
| Te draaien | sleep met de linkermuisknop |
| Het beeld te verschuiven | sleep met de middelste knop (het wieltje), of gebruik de pijltjestoetsen |
| In en uit te zoomen | draai aan het wieltje |
| Terug te keren naar het overzicht | druk op <kbd>H</kbd>, of klik op **Home** |
| Eén verdieping te tonen | wijs in **Hierarchy** een verdieping aan en klik op het pictogram **Solo storey**; <kbd>Esc</kbd> toont alles weer |

![Verdieping 1-RdC apart getoond](images/step4-ifclite-navigate-en.png)

## 5. Een element selecteren en de eigenschappen lezen

1. Klik op een element, bijvoorbeeld een binnenwand. Het wordt gemarkeerd.
2. Het rechterpaneel toont de IFC-klasse (`IfcWall`), de verdieping en de attributen.
3. Daaronder toont het tabblad **Properties** de eigenschapssets. In `Pset_WallCommon` is deze wand
   niet-dragend (`LoadBearing` = False) en is de brandweerstand EI 60 (`FireRating` = EI60).
4. Het tabblad **Quantities** geeft de afmetingen, oppervlakten en volumes.
5. Druk op <kbd>Esc</kbd> om de selectie op te heffen.

![Een geselecteerde binnenwand, met de eigenschappen](images/step5-ifclite-properties-en.png)

---

**BIMWise Models: Campus** · © 2026 Buildwise · [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/deed.nl). Fictieve referentiemodellen voor onderwijs, onderzoek en tests.

**IFClite** wordt ontwikkeld door LTplus AG (MPL-2.0-licentie) en is niet verbonden aan Buildwise. Gids getest met IFClite 7.6.1; de interface kan veranderen.

Vragen en opmerkingen: [digitalconstruction@buildwise.be](mailto:digitalconstruction@buildwise.be)
