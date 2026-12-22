## My Orchard 0.6.0 for Windows 11

My Orchard is a free, portable journal for home growers. Record what you planted, explore regional cultivars and see when fruit ripens across your orchard. Your journal, photos and reference books work offline without an account.

**[Download the Windows ZIP](https://github.com/Fey142/My-Orchard/releases/download/0.6.0/My-Orchard-0.6.0-Windows.zip)** · [SHA-256 checksum](https://github.com/Fey142/My-Orchard/releases/download/0.6.0/SHA256SUMS.txt) · [Release notes](https://github.com/Fey142/My-Orchard/releases/tag/0.6.0) · [User guide](https://github.com/Fey142/My-Orchard/blob/0.6.0/Instructions.txt)

[![Beličnik apple in Plants with a planting date, ripening period, location, M9 rootstock and separate cultivar photo](https://raw.githubusercontent.com/Fey142/My-Orchard/c727902e025e9be3c8e779b35bbcc3d191077408/docs/screenshots/tree-details.png)](https://raw.githubusercontent.com/Fey142/My-Orchard/c727902e025e9be3c8e779b35bbcc3d191077408/docs/screenshots/tree-details.png)

*Plants in 0.6.0. The header illustrates the species. The photograph below the description shows the selected cultivar. Both screenshots on this page use fictional plant records.*

[Getting started](#getting-started) · [Plant cards](#plant-cards) · [Cultivars and rootstocks](#cultivars-and-rootstocks) · [Harvest Overview](#harvest-overview) · [Orchard Map](#orchard-map) · [Reference books](#reference-books) · [Backups and upgrades](#backups-and-upgrades)

## Getting started

1. Download **My-Orchard-0.6.0-Windows.zip** and choose **Extract All**. Use a writable folder on 64-bit Windows 11 with .NET Framework 4.8 or 4.8.1. The executable is unsigned. If you already have a journal, follow [Backups and upgrades](#backups-and-upgrades) first.
2. Open **My Orchard.exe**. Keep the **Catalog** and **references** folders beside it.
3. Open the gear icon for **Settings**. Under **Language**, choose **English**, **Slovenščina** or **Deutsch**. Under **Color Palette**, choose **Daylight Blaze**, **Mossy Midnight** or **Charcoal Grove**. The app remembers both choices.
4. In **Plants**, click **+ Add plant** beside the plant count. Only **Fruit species** is required. Try **Apple**, then type `Belicnik` in **Variety** and choose **Beličnik**.
5. Choose **Planned** or **Planted**. Enter as much of the planting date as you know, such as **2023**, **Nov 2023** or **15 Nov 2023**. Click **Save plant**.

## Plant cards

Select a plant to see its recorded planting date, ripening period, location and rootstock in the header. Empty fields disappear. Click the **pencil beside the species name** to edit the record, then choose **Save changes**.

- **Find a plant.** Search by name or notes. The species filter lists only species in your journal, including planned plants. The plant forms offer the full catalog. **Sort by** remembers your choice of alphabetical order, planting year or ripening time.
- **Edit a description.** In the form, click the **pencil beside Variety details**. Start with the reference summary or your previous text. Click the pencil again to preview your changes, then save. Your description belongs to that plant and keeps its original language. Clear the text and save to restore the catalog summary.
- **Keep personal photos and notes.** Add your own pictures under **Photos**. To remove one, click its red ×. You have five seconds to click **Undo** and restore it to its original position. **Notes** stays separate from the variety description.

All 74 species have [AI-generated header illustrations](https://github.com/Fey142/My-Orchard/blob/0.6.0/Catalog/species-photos.tsv). Where available, a separate **Cultivar photo** shows the identified variety. The Beličnik photograph above is from the National Fruit Collection, Brogdale, © Crown copyright, under the [Open Government Licence v2.0](https://www.nationalarchives.gov.uk/doc/open-government-licence/version/2/). See the [photo register](https://github.com/Fey142/My-Orchard/blob/0.6.0/Catalog/variety-photos.tsv) for credits and sources.

## Cultivars and rootstocks

The catalog covers **74 fruit types** in five groups. Search by part of a name, with or without accents, or by a documented synonym. For example, searching for **Cigančica** under **Apple** finds **Rdeči jesenski kalvil**. Press **Alt+Down** to browse, use the arrow keys to highlight a suggestion and press **Enter** to select it.

| What you know | What to choose |
| --- | --- |
| The plant is an unnamed seedling | Select **Chance seedling** in **Variety**. The app also fills in **Rootstock** where available. |
| The plant grows on its own roots | Choose **Own roots (ungrafted)** in **Rootstock**. |
| You do not know the rootstock | Choose **Unknown** or leave the field blank. |
| A name is missing from the list | Type it, press **Esc** to keep your text and save the plant. |

The **Rootstock** field is available for **50 fruit types**. The catalog documents **359 species and rootstock combinations**, including propagation options and trial selections. Suggestions depend on the species. Check compatibility with your cultivar before grafting. See the [catalog guide](https://github.com/Fey142/My-Orchard/blob/0.6.0/Catalog/Instructions.txt) and [sources](https://github.com/Fey142/My-Orchard/blob/0.6.0/Catalog/sources.tsv).

### Manage your own suggestions

Saving a plant adds new species, varieties and rootstocks to the relevant lists with a **User added** label. Cancelling a form leaves the lists unchanged. Varieties and rootstocks appear only for their species. Suggestions remain available after you delete a plant.

To remove a typo, click the **trash icon** beside the suggestion or highlight it and press **Shift+Delete**. Confirm removal. Saved plant records keep their original text, so edit the plant separately to correct it there. Built-in suggestions cannot be deleted.

## Harvest Overview

[![Group everything with three cultivars ripening on 16 September and two plants without dates](https://raw.githubusercontent.com/Fey142/My-Orchard/c727902e025e9be3c8e779b35bbcc3d191077408/docs/screenshots/harvest-overview.png)](https://raw.githubusercontent.com/Fey142/My-Orchard/c727902e025e9be3c8e779b35bbcc3d191077408/docs/screenshots/harvest-overview.png)

*On 16 September, Zlati delišes, Conference and Rdeči delišes overlap. The gap before Ontario in October has no recorded ripening period.*

Under **No ripening date**, click **Edit** beside a plant. Open **Ripening period** and pick 13 July to mark 13–19 July. Select 26 July to extend the range, confirm and save. Periods repeat annually, can cross New Year and can last up to 100 days. Enter your own observations for each plant.

| View | How to use it |
| --- | --- |
| **Individual plants** | Compare varieties and locations in ripening order. Hover over a bar for details. |
| **Group by species** | Collapse a species to see its combined periods or expand it to edit individual plants. |
| **Group everything** | Hover over the timeline to see what ripens together. Click to pin a day and use the left and right arrow keys to move. |

Green marks recorded periods. Dark green marks overlapping named varieties in grouped views. Blank days stay visible. My Orchard remembers the view, expanded groups and pinned date.

## Orchard Map

Search for a town or coordinates. Zoom with the wheel, drag to pan and use **Fit to view** to see your plants. Click a fruit marker to open its record.

To position a plant, click the pin beside **Location** in the form, select the trunk position, choose **Confirm location** and save. **Cancel** keeps the previous position. You can also click an empty spot on the map and choose **Add tree here**. A written location such as “North row” stays separate from the coordinates.

Place search runs locally. Online imagery requires an internet connection and shares your IP address and the visible area with imagery providers. No API key is required. Detailed coverage varies by region and includes GURS in Slovenia. **Open in Google Satellite** sends the selected point or map center to Google when you click it.

## Reference books

Click the **book icon** to open **References**. The Windows ZIP includes six editions of *Sadni izbor* (1928, 2010, 2014, 2018, 2022 and 2026) and Martin Humek’s *Praktični sadjar* (1923). All seven open inside My Orchard.

- Click **Open PDF** under **Variety details** to jump to a cited section. Printed page numbers may differ from the PDF toolbar.
- Press **Ctrl+F** to search the current book. Use **Enter** and **Shift+Enter** to move between matches. Older scans can contain recognition errors.
- Scroll with the mouse wheel, zoom with **Ctrl+wheel** or press **F11** for full screen. Keep the bundled PDFs in **references** for offline search.

## Backups and upgrades

1. In the old app, click the disk icon and choose **Backups → Export backup**. Keep the ZIP on a separate drive. It includes your plant records, personal descriptions, saved suggestions and personal photos.
2. Extract the new version into a **separate writable folder**. Open it and choose **Backups → Restore backup**. Confirm only after checking the destination. Restoring replaces the destination orchard.
3. Check your plants and photos before removing the old folder. If the destination already contained plants, look in **Data** for a safety ZIP beginning with **Before restore**.

The journal lives in `Data/orchard.json` and personal photos in `Data/Photos` beside the executable. Keep separate copies of any manually edited catalog files, local map and settings.

[Project home](https://github.com/Fey142/My-Orchard) · [Release history](https://github.com/Fey142/My-Orchard/blob/0.6.0/CHANGELOG.md) · [Report an issue](https://github.com/Fey142/My-Orchard/issues/new/choose) · [Contribute](https://github.com/Fey142/My-Orchard/blob/0.6.0/CONTRIBUTING.md) · [Roadmap](https://github.com/Fey142/My-Orchard/blob/main/ROADMAP.md)
