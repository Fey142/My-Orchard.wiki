## My Garden Planner 0.9.3 for Windows 11

My Garden Planner (formerly My Orchard) is a free, portable journal for home growers. Record what you planted, explore regional cultivars and see when fruit ripens across your orchard. Your journal, photos and reference books work offline without an account.

**[Download the Windows ZIP](https://github.com/Fey142/My-Garden-Planner/releases/download/0.9.3/My-Garden-Planner-0.9.3-Windows.zip)** · [SHA-256 checksum](https://github.com/Fey142/My-Garden-Planner/releases/download/0.9.3/SHA256SUMS.txt) · [Release notes](https://github.com/Fey142/My-Garden-Planner/releases/tag/0.9.3) · [User guide](https://github.com/Fey142/My-Garden-Planner/blob/0.9.3/Instructions.txt)

[![Gala apple in Plants with a planting date, ripening period, location, M9 rootstock and separate cultivar photo](https://raw.githubusercontent.com/Fey142/My-Garden-Planner/0.9.2/docs/screenshots/tree-details.png)](https://raw.githubusercontent.com/Fey142/My-Garden-Planner/0.9.2/docs/screenshots/tree-details.png)

*Plants in 0.9.2 using the Charcoal Grove theme. The header illustrates the species. The photograph below the description shows the selected cultivar. All screenshots use fictional plant records. In the current release, the version number appears beside My Garden Planner in the top bar.*

[Getting started](#getting-started) · [Plant cards](#plant-cards) · [Plant archive](#plant-archive) · [Cultivars and rootstocks](#cultivars-and-rootstocks) · [Calendar](#calendar) · [Location](#location) · [Reference books](#reference-books) · [Backups and upgrades](#backups-and-upgrades)

**New in 0.9.3** · Browse 106 fruit choices in ten groups, search cultivar synonyms across three languages, and read the complete release notes in a scrollable window. The document icon in Settings opens the installed changelog offline.

## Getting started

1. Download **My-Garden-Planner-0.9.3-Windows.zip** and choose **Extract All**. Use a writable folder on x64 Windows 11 with .NET Framework 4.8 or 4.8.1. The executable is unsigned. If you already have a journal, follow [Backups and upgrades](#backups-and-upgrades) first.
2. Open **My Garden Planner.exe**. Keep the **Catalog** and **references** folders beside it. On first startup, My Garden Planner moves the asset pack and WebView2 DLLs to Data; leave these files there.
3. Open the gear icon for **Settings**. Under **Language**, choose **English**, **Slovenščina** or **Deutsch**. Under **Color Palette**, choose **Daylight Blaze**, **Mossy Midnight** or **Charcoal Grove**. The app remembers both choices.
4. In **Plants**, click **+ Add plant** beside the plant count. Only **Fruit species** is required. Try **Apple**, then type `Gal` in **Variety** and choose **Gala**.
5. Choose **Planned** or **Planted**. Enter as much of the planting date as you know, such as **2023**, **Nov 2023** or **15 Nov 2023**. Click **Save plant**.

If no plants are planned, open **Plants → Planned** and select **Add plants**. The form opens with **Planned** already selected.

[![Add plant with a planned Crimson Seedless grapevine and grape-use selector](https://raw.githubusercontent.com/Fey142/My-Garden-Planner/0.9.2/docs/screenshots/add-tree.png)](https://raw.githubusercontent.com/Fey142/My-Garden-Planner/0.9.2/docs/screenshots/add-tree.png)

## Plant cards

Select a plant to see its recorded planting date, ripening period, location and rootstock in the header. Empty fields disappear. Click the **pencil beside the species name** to edit the record, then choose **Save changes**.

- **Find a plant.** Search by name or notes. The species filter lists active species in **All**, **Planted** and **Planned**. In **Archived**, it lists archived species. Typing in the search box does not shrink the species list. The plant forms offer the full catalog. **Sort by** remembers your choice of alphabetical order, planting year or ripening time.
- **Edit a description.** In the form, click the **pencil beside Variety details**. Start with the reference summary or your previous text. Click the pencil again to preview your changes, then save. Your description belongs to that plant and keeps its original language. Clear the text and save to restore the catalog summary.
- **Keep personal photos and notes.** Select **+** beside **Photos** on an active card. The gallery expands when you add a photo. To remove one, click its red ×. You have five seconds to click **Undo** and restore it to its original position. **Notes** stays separate from the variety description.

All 106 catalog species have [AI-generated header illustrations](https://github.com/Fey142/My-Garden-Planner/blob/0.9.3/Catalog/species-photos.tsv). Where available, a separate **Cultivar photo** shows the identified variety. The Gala photograph above is from the National Fruit Collection, Brogdale, © Crown copyright, under the [Open Government Licence v3.0](https://www.nationalarchives.gov.uk/doc/open-government-licence/version/3/). See the [photo register](https://github.com/Fey142/My-Garden-Planner/blob/0.9.3/Catalog/variety-photos.tsv) for credits and sources.

## Plant archive

Use the archive when you want to keep the history of a plant that has died, moved away or been dropped from your planting plans.

1. In **Plants**, open the record and select **Archive** in the footer. The button stays visible as you scroll.
2. Enter a reason in your own words or leave it blank. Select **Archive plant**. The app records the local date automatically and displays it as DD-MM-YYYY.
3. Choose **Archived** to find the record again. The card keeps the original status, planting date, location, coordinates, ripening period, notes and photos. The reason remains in the language you used.

[![Archived blueberry with date and reason, restore arrows and shredder](https://raw.githubusercontent.com/Fey142/My-Garden-Planner/0.9.2/docs/screenshots/archived.png)](https://raw.githubusercontent.com/Fey142/My-Garden-Planner/0.9.2/docs/screenshots/archived.png)

The **All** filter, active counts, Location and Calendar exclude archived records. A backup includes both active and archived plants.

| To do this | Choose |
| --- | --- |
| Return an archived plant to the orchard | **Circular arrows** to restore its previous Planted or Planned status. |
| Delete an archived record permanently | **Shredder**, then **Confirm deletion** on the same button. |
| Delete an active record permanently | **Trash** beside Archive or in Edit plant, then **Confirm deletion**. |
| Cancel a pending deletion | Press **Esc** or click elsewhere. Unsaved edits stay in the form. |

Permanent deletion cannot be undone. If you may want the record later, archive it instead.

## Cultivars and rootstocks

### Fruit species

The catalog offers **106 choices in ten groups**. In **Add plant** and **Edit plant**, open the species list to see the count for each group. Names are sorted alphabetically in the selected language. Typing searches all groups at once.

| Group | Choices | Fruit species in the picker |
| --- | ---: | --- |
| Pome fruit | 11 | Apple, European crabapple, Japanese quince, Loquat, Medlar, Nashi, Pear, Quince, Rowan, Saskatoon, Service tree |
| Stone fruit | 11 | Apricot, Cherry, Cherry plum, Cornelian cherry, Flat peach, Nanking cherry, Nectarine, Peach, Plum, Sloe, Sour cherry |
| Berries | 27 | Aronia, Autumn olive, Bilberry, Black currant, Black raspberry, Blackberry, Blueberry, Boysenberry, Cloudberry, Cranberry, Elderberry, Goji, Gooseberry, Haskap, Japanese rose hip, Japanese wineberry, Jostaberry, Lingonberry, Loganberry, Mulberry, Raspberry, Red currant, Rose hip, Sea buckthorn, Strawberry, Tayberry, White currant |
| Nuts | 6 | Almond, Chestnut, Hazelnut, Pecan, Pistachio, Walnut |
| Fruit vines | 6 | Akebia, Grapevine, Kiwi, Kiwiberry, Passionfruit, Schisandra |
| Citrus | 12 | Bergamot, Bitter orange, Calamondin, Citron, Grapefruit, Kumquat, Lemon, Lime, Mandarin, Orange, Pomelo, Trifoliate orange |
| Mediterranean fruit | 9 | Argan, Caper, Carob, Date, Fig, Olive, Pomegranate, Prickly pear, Strawberry tree |
| Uncommon temperate fruit | 3 | Jujube, Pawpaw, Persimmon |
| Guavas and relatives | 7 | Cas guava, Feijoa, Guava, Jaboticaba, Jambolan, Pitanga, Strawberry guava |
| Tropical and subtropical fruit | 14 | Amla, Avocado, Banana, Cherimoya, Dragon fruit, Longan, Lucuma, Lychee, Mango, Papaya, Pineapple, Sapodilla, Tamarillo, White sapote |

### Choosing a cultivar or rootstock

Search for White Transparent, Beličnik or Klarapfel to find the same apple. The preferred name follows the interface language when documented. Changing languages preserves your saved records.

Search by part of a name, with or without accents, or by a documented synonym. For example, typing `Granny` under **Apple** finds **Granny Smith**. Press **Alt+Down** to browse, use the arrow keys to highlight a suggestion and press **Enter** to select it.

| What you know | What to choose |
| --- | --- |
| The plant is an unnamed seedling | Select **Chance seedling** in **Variety**. The app also fills in **Rootstock** where available. |
| The plant grows on its own roots | Choose **Own roots (ungrafted)** in **Rootstock**. |
| You do not know the rootstock | Choose **Unknown** or leave the field blank. |
| A name is missing from the list | Type it, press **Esc** to keep your text and save the plant. |

The **Rootstock** field is available for **71 fruit choices**. The catalog documents **389 species and rootstock combinations**, including propagation options and trial selections. Suggestions depend on the species. Check compatibility with your cultivar before grafting. See the [catalog guide](https://github.com/Fey142/My-Garden-Planner/blob/0.9.3/Catalog/Instructions.txt) and [sources](https://github.com/Fey142/My-Garden-Planner/blob/0.9.3/Catalog/sources.tsv).

The expanded catalog includes 5,388 translated offline summaries and a [separately attributed Pomology overlay](https://github.com/Fey142/My-Garden-Planner/blob/0.9.3/Catalog/pomology.tsv) covering 2,670 public profiles. The Slovenian names Bavarski kivi and Rumeni dren replace the former labels, which remain searchable. The species and cultivar dropdowns open and filter while you type.

### Grapevine and pollination

Grapevine has 189 distinct cultivar choices: 92 table-only, 86 wine-only and 11 for both purposes. Choose All, Table, Wine or Both beside Variety, and use names or verified aliases when searching. For example, type `Crimson` to find **Crimson Seedless**. All 60 varieties in the [Slovenian vine selection, Appendix 2](https://pisrs.si/api/datoteke/integracije/358406863) show recommended and permitted regions in their details.

A blue male symbol, rose female symbol or combined symbol appears for documented flower types. A question mark indicates uncertainty; P marks independently documented parthenocarpy. These indicators describe the cultivar, not a guarantee of fruit set. Use the source links to check requirements.

### Manage your own suggestions

Saving a plant adds new species, varieties and rootstocks to the relevant lists with a **User added** label. Cancelling a form leaves the lists unchanged. Varieties and rootstocks appear only for their species. Suggestions remain available after you delete a plant.

To remove a typo, click the **trash icon** beside the suggestion or highlight it and press **Shift+Delete**. Confirm removal. Saved plant records keep their original text, so edit the plant separately to correct it there. Built-in suggestions cannot be deleted.

## Calendar

[![Group everything showing the combined ripening periods of eleven fictional plants](https://raw.githubusercontent.com/Fey142/My-Garden-Planner/0.9.2/docs/screenshots/harvest-overview.png)](https://raw.githubusercontent.com/Fey142/My-Garden-Planner/0.9.2/docs/screenshots/harvest-overview.png)

*The sample orchard shows combined planted and planned ripening periods, including an autumn gap. The highlighted date, 12 July, shows Kordia and Cumberland.*

Documented non-fruiting male cultivars display Pollinator, cannot select ripening dates and are excluded from all calendar views and counts. The counter shows how many eligible active plants have a saved ripening period. Under **No ripening date**, click **Edit** beside a plant. Open **Ripening period** and pick 13 July to mark 13–19 July. Select 26 July to extend the range, confirm and save. Periods repeat annually, can cross New Year and can last up to 100 days. Enter your own observations for each plant.

| View | How to use it |
| --- | --- |
| **Individual plants** | Compare varieties and locations in ripening order. Hover over a bar for details. |
| **Group by species** | Collapse a species to see its combined periods or expand it to edit individual plants. |
| **Group everything** | See every recorded period on a single timeline and identify gaps between harvests. |

In **all three views**, move the crosshair along the timeline to read the date and see the plants ripening that day. Click once to pin the date and list. Click another date or press **Left** or **Right** to move one day at a time. Click the pinned day again or press **Esc** to release it.

Green bands show planted plants and amber bands show planned plants. In grouped views, olive marks dates shared by both. Darker shades mark overlapping varieties of the same status. Gaps remain blank.

Turn off **Show planned plants** to see only planted plants in all three views, counts and lists, including **No ripening date**. Calendar remembers your choice, view, expanded groups and pinned date.

## Location

The map shows progress while downloading and preparing imagery. Wide views use lower-resolution imagery. If loading fails, the last usable layer stays aligned with your markers. Select **Retry** when the connection is available again.

Search for a town or coordinates. Zoom with the wheel, drag to pan and use **Fit to view** to see your active plants. Click a fruit marker to open its record.

Choose **Bookmarks** to save the current map center and zoom under a name. Select a saved bookmark to return there. Editing can rename it or use the current view; deletion removes only the bookmark.

Enter GPS latitude followed by longitude in decimal degrees, DMS (degrees, minutes and seconds), or D96/TM easting followed by northing. Invalid coordinates leave the map in place.

To position a plant, click the pin beside **Location** in the form, select the trunk position, choose **Confirm location** and save. **Cancel** keeps the previous position. You can also click an empty spot on the map and choose **Add plant here**. A written location such as “North row” stays separate from the coordinates.

Place search runs locally. Online imagery requires an internet connection and shares your IP address and the visible area with imagery providers. No API key is required. Detailed coverage varies by region and includes GURS in Slovenia. **Open in Google Satellite** sends the selected point or map center to Google when you click it.

[![Location with eleven plants on an illustrative local test plot](https://raw.githubusercontent.com/Fey142/My-Garden-Planner/0.9.2/docs/screenshots/orchard-map.png)](https://raw.githubusercontent.com/Fey142/My-Garden-Planner/0.9.2/docs/screenshots/orchard-map.png)

*The screenshot uses a synthetic GeoTIFF to demonstrate the local map viewer; it is not GURS aerial imagery despite the standard local-map footer. The Windows ZIP does not contain this plot or any private imagery.*

### Aerial imagery in Slovenia

Zoom in over your orchard and pause. At zoom level 17 or closer, My Garden Planner uses the [CLSS viewer](https://clss.si/) to download only missing 1 km squares and align them across sheet boundaries. The source is Geodetska uprava Republike Slovenije (GURS), CLSS 2023–2025, POF RGB, 16 cm per pixel. New downloads require the Microsoft Edge WebView2 Runtime. DOF025 (25 cm) fills gaps where available.

A sheet can exceed 80 MB. If the view spans more than 10 squares, zoom in further. The [CLSS instructions](https://assets.flycom.si/clss/navodila_pregledovalnik_clss.pdf#page=7) limit downloads to 20 per day. My Garden Planner counts its attempts over the previous 24 hours. Downloads made outside the app also count toward the provider’s allowance.

Revisit the same area offline on this computer. The sheets and viewer profile stay in `%LOCALAPPDATA%\My Orchard Public\CLSS-2023-2025` and are separate from the backup ZIP. These files can reveal areas you viewed.

## Reference books

Click the **book icon** to open **References**. The Windows ZIP includes six editions of *Sadni izbor* (1928, 2010, 2014, 2018, 2022 and 2026) and Martin Humek’s *Praktični sadjar* (1923). All seven open inside My Garden Planner.

- Click **Open PDF** under **Variety details** to jump to a cited section. Printed page numbers may differ from the PDF toolbar.
- Press **Ctrl+F** to search the current book. Use **Enter** and **Shift+Enter** to move between matches. Older scans can contain recognition errors.
- Scroll with the mouse wheel, zoom with **Ctrl+wheel** or press **F11** for full screen. Keep the bundled PDFs in **references** for offline search.

## Backups and upgrades

**Repository migration:** The project is now hosted at Fey142/My-Garden-Planner. Older links redirect to the new repository, but versions through 0.9.0 validate download URLs against the original repository name. If an automatic download fails, export a backup, download the latest Windows ZIP from the new repository, extract it to a separate writable folder and restore the backup. Check your plants, photos and bookmarks before retiring the old installation.

**From 0.9.1 onward:** In 0.9.3 a small red dot appears on Settings and beside Updates when a stable release is available. Open **Settings → Updates**, click the circular refresh arrow, then **Update now**. Scroll through the release notes and select the download arrow to install, or the cross to cancel. The document icon opens the installed changelog offline. The updater verifies SHA-256, exports a journal backup, replaces only distribution files and restarts the app. Versions 0.9.1 and 0.9.2 download the full ZIP. Keep separate backups of custom catalog files. Developer source checkouts cannot install updates.

**Manual upgrade or recovery:**

1. In the old app, click the disk icon and choose **Backups → Export backup**. Keep the ZIP on a separate drive. It includes active and archived records, personal descriptions, saved suggestions, personal photos and map bookmarks.
2. Extract the new version into a **separate writable folder**. Open it and choose **Backups → Restore backup**. Confirm only after checking the destination. Restoring replaces the destination orchard and bookmarks; older backups without bookmarks restore an empty bookmark list.
3. Check your plants and photos before removing the old folder. If the destination already contained plants, look in **Data** for a safety ZIP beginning with **Before restore**.

Since 0.9.1 a valid backup can be restored even if the current garden has missing or damaged photos: choose whether to save a recovery copy before proceeding. Records from before 0.7.0 open as active. Use 0.7.0 or later to restore a backup that contains archived plants. Your palette, language, sort order and calendar preferences are local settings outside the backup.

The journal lives in `Data/orchard.json` and personal photos in `Data/Photos` beside the executable. Keep separate copies of any manually edited catalog files, local map and settings.

[Project home](https://github.com/Fey142/My-Garden-Planner) · [Release history](https://github.com/Fey142/My-Garden-Planner/blob/0.9.3/CHANGELOG.md) · [Report an issue](https://github.com/Fey142/My-Garden-Planner/issues/new/choose) · [Contribute](https://github.com/Fey142/My-Garden-Planner/blob/0.9.3/CONTRIBUTING.md) · [Roadmap](https://github.com/Fey142/My-Garden-Planner/blob/main/ROADMAP.md)
