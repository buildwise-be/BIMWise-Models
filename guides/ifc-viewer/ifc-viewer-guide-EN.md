# Open a BIMWise Models file in a free online IFC viewer

**BIMWise Models: Campus** · 5 steps with IFClite · tested on 3 December 2026

The Campus models are published as IFC files on GitHub. To view them without installing anything, use
**IFClite** ([www.ifclite.com](https://www.ifclite.com)): a free, open-source IFC viewer that runs in your web
browser. No account is needed, and the file stays on your computer.

> [!NOTE]
> IFClite needs a recent browser with WebGPU: Chrome or Edge 113+, Firefox 141+ or Safari 26+.

Example used in this guide: `BW_INT_RVT25_PHASE4.ifc`, the interior model of phase 4 (execution / as-built),
6.07 MB.

## 1. Find the file on GitHub

1. Go to [github.com/buildwise-be/BIMWise-Models](https://github.com/buildwise-be/BIMWise-Models).
2. Open **Campus** › **Architecture-Structure** › **PHASE 4**.
3. Click **BW_INT_RVT25_PHASE4.ifc**.

![The PHASE 4 folder on GitHub, with the file BW_INT_RVT25_PHASE4.ifc](images/step1-github-folder.png)

File names follow `BW_<code>_RVT25_PHASE<phase>.ifc`. The `.rvt` files next to them are for Revit.

| Code | Model | Phases |
|---|---|---|
| `MULTI` | architecture and structure, combined | 1 |
| `FAC` | facade | 2, 3, 4 |
| `INT` | interior | 2, 3, 4 |
| `STR` | structure | 2, 3, 4 |
| `LAN` | landscape | 2, 3, 4 |
| `FAC-INT` | facade and interior, combined | 2 |

## 2. Download the file

1. GitHub says it cannot show such a big file: this is normal.
2. Click **Download raw file** (the arrow icon at the top right of the file).
3. The file is saved in your **Downloads** folder.

![The file page on GitHub, with the Download raw file button](images/step2-github-download.png)

> [!TIP]
> IFClite cannot open a web link: always download the file first. To get every model at once, go to the
> repository home page and choose **Code** › **Download ZIP**.

## 3. Open it in IFClite

1. Go to [www.ifclite.com](https://www.ifclite.com).
2. Click **Open model file** and choose `BW_INT_RVT25_PHASE4.ifc`. You can also drag the file into the window.

![The IFClite start page, with the Open model file button](images/step3-ifclite-open-en.png)

3. The model appears after a few seconds. The **Hierarchy** panel lists its three storeys.

![The Campus interior model open in IFClite](images/step3-ifclite-model-en.png)

> [!NOTE]
> On first use, IFClite says it collects anonymous usage statistics; you can switch them off in **Settings** ›
> **Privacy**. The right-hand panel may also show a georeferencing message: it does not affect viewing.

## 4. Navigate in the model

| To | Do this |
|---|---|
| Rotate | drag with the left mouse button |
| Pan | drag with the middle button (the wheel), or use the arrow keys |
| Zoom | turn the wheel |
| Return to the overall view | press <kbd>H</kbd>, or click **Home** |
| Show one storey only | in **Hierarchy**, point at a storey and click the **Solo storey** icon; <kbd>Esc</kbd> shows everything again |

![Storey 1-RdC shown on its own](images/step4-ifclite-navigate-en.png)

## 5. Select an element and read its properties

1. Click an element, for example an interior wall. It is highlighted.
2. The right-hand panel shows its IFC class (`IfcWall`), its storey and its attributes.
3. Below, the **Properties** tab lists its property sets. In `Pset_WallCommon`, this wall is
   non-load-bearing (`LoadBearing` = False) and its fire resistance is EI 60 (`FireRating` = EI60).
4. The **Quantities** tab gives its dimensions, areas and volumes.
5. Press <kbd>Esc</kbd> to clear the selection.

![An interior wall selected, with its properties](images/step5-ifclite-properties-en.png)

---

**BIMWise Models: Campus** · © 2026 Buildwise · [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). Fictitious reference models for education, research and testing.

**IFClite** is developed by LTplus AG (MPL-2.0 licence) and is not affiliated with Buildwise. Guide tested with IFClite 7.6.1; its interface may change.

Questions and feedback: [digitalconstruction@buildwise.be](mailto:digitalconstruction@buildwise.be)
