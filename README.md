# Lab: QGIS Mutant Team — Independent Spatial Analysis
## Worth: 40 Points

## Overview

Recent reports of mutant creatures emerging from Tucson's sewer manholes at night have prompted a local realtor to hire you to conduct a geospatial analysis identifying the neighborhoods most at risk of after-dark encounters. You will use City of Tucson open data to calculate the density of manhole covers within each neighborhood association and produce a graduated symbology map ranking neighborhoods by density.

![PBF Comic: Secret Mutant Hero Team](PBF198-Secret_Mutant_Hero_Team.jpg)

This is an **independent analysis lab** — you are not following a step-by-step tutorial. You will need to apply the skills from previous assignments to design and execute the full workflow yourself.

## Deliverables

Submit a Pull Request merging a branch named `assignment` into `master`. Your branch must contain:

| File | Points | Description |
|------|--------|-------------|
| `screenshot-manhole-density.png` | 20 pts | Graduated symbology map of manhole density by neighborhood |
| `neighborhood-manhole-density.csv` | 20 pts | CSV containing the 5 highest-density neighborhoods |

---

## Source Data

Download the following two datasets from **D2L** (Module 2 content page):
- **Manhole Lines** (`manholes.zip`) — Line features tracing the outline of each manhole cover
- **Neighborhood Associations** (`neighborhoods.zip`) — Polygon features representing Tucson neighborhood association boundaries

> **Note:** This data was originally published by the City of Tucson Open GIS Data portal but was archived. It is provided directly via D2L for this assignment. Contact the instructor if you cannot locate the files.

---

## Workflow

Follow the steps below to complete the analysis. Each step describes the objective and the QGIS tool to use.

### Step 1 — Inspect the Data

Load both layers into QGIS. Open the attribute tables to understand the fields available. Note the geometry type of the manhole data (it is a **line** feature, not a point — this matters for the next step).

### Step 2 — Derive Manhole Centroids

The manhole data is digitized as line features (the outline of each manhole opening). You cannot use line features directly for a density-by-count calculation because some manholes may be digitized with more or fewer vertices depending on how they were mapped. Converting line outlines to a single centroid point per manhole gives you one point per manhole regardless of digitization detail.

**Tool:** `Vector` → `Geometry Tools` → `Centroids`
- Input layer: Manhole Lines
- Output: a new point layer with one point per manhole

### Step 3 — Reproject to a Metric CRS

The source data is in **EPSG:4326** (geographic coordinates in decimal degrees). Distance and area calculations in degrees are meaningless at the city scale — one degree of latitude is about 111 km, and one degree of longitude varies by latitude. You must reproject to a coordinate system that uses meters.

Use **UTM Zone 12N (NAD83)** — `EPSG:26912` — which is the appropriate projected CRS for Tucson, Arizona.

**Tool:** `Vector` → `Data Management Tools` → `Reproject Layer`
- Reproject **both** the centroid point layer and the neighborhood polygon layer to `EPSG:26912`

> **Why not EPSG:102206?** EPSG:102206 is an ESRI-proprietary code that may not be available in all QGIS installations. Use the standard EPSG:26912 (UTM Zone 12N NAD83) instead — it covers the same area with identical results for this analysis.

### Step 4 — Spatial Join (Count Manholes per Neighborhood)

Join the manhole centroids to the neighborhood polygons to count how many manhole points fall within each neighborhood.

**Tool:** Open the **Processing Toolbox** (`Ctrl+Alt+T`), search for `join`, and select **`Join attributes by location (summary)`** — NOT the standard "Join attributes by location" which does not offer summarization options.

![Join attributes by location (summary) in Processing Toolbox](join_processing.png)

Settings:
- Input layer: Neighborhood Associations (reprojected)
- Join layer: Manhole Centroids (reprojected)
- Geometric predicate: `contains`
- Fields to summarize: select a field from the manhole layer (any field works)
- Summaries to calculate: check `count`

The output will be a new neighborhood layer with a `count` field recording how many manhole centroids fall within each neighborhood polygon.

### Step 5 — Calculate Density Using the Field Calculator

Density = Count ÷ Area. Open the attribute table of your joined neighborhood layer, enable editing, and open the **Field Calculator** to add a new field:

- Output field name: `density`
- Output field type: `Decimal number (real)`
- Expression: `"count" / $area`

`$area` returns the polygon area in the layer's native CRS units. Since you reprojected to EPSG:26912 (meters), `$area` returns square meters and density will be in manholes per square meter. You may want to multiply by 1,000,000 to get manholes per square kilometer:

```
"count" / ($area / 1000000)
```

![Field Calculator screenshot](field_calculator.png)

Save your edits when done.

### Step 6 — Apply Graduated Symbology

Open the Layer Properties for your neighborhood layer → **Symbology** tab:
- Set the renderer to `Graduated`
- Column: `density`
- Classification method: `Equal Count (Quantile)` or `Natural Breaks (Jenks)`
- Classes: `10`
- Color ramp: choose any ramp you like (e.g., YlOrRd for a heat-map feel)

Click `Apply` to see the density map. Your result should look similar to the example:

![Sample density map](sample_screenshot.png)

Take a screenshot of your full QGIS workspace showing the map and save it as `screenshot-manhole-density.png`.

### Step 7 — Export the Top 5 Neighborhoods

In the attribute table, click the `density` column header to sort descending. Select the **top 5 rows** (highest density neighborhoods) by clicking each row header while holding `Ctrl`.

Right-click the neighborhood layer in the Layers panel → `Export` → `Save Selected Features As`:
- Format: `CSV`
- File name: `neighborhood-manhole-density.csv`

---

## Common Issues

**"Join attributes by location (summary)" produces no count field:**
Make sure you checked `count` in the Summaries list. If you used the wrong join type (standard, not summary), re-run the tool.

**Density values seem unreasonably large or small:**
Check that both input layers are reprojected to EPSG:26912. If either is still in EPSG:4326, `$area` will return values in square degrees, which will make densities nonsensical.

**Processing Toolbox tool looks different than expected:**
QGIS updates tool interfaces between versions. If a parameter name looks slightly different, hover over it for the tooltip description — the logic is the same.

For additional guidance on the spatial join step, refer to the course Piazza page or contact the instructor.

---

## Submission

1. Add `screenshot-manhole-density.png` and `neighborhood-manhole-density.csv` to the `assignment` branch
2. Commit with a descriptive message
3. Push to GitHub and open a Pull Request from `assignment` → `master`
4. Do not merge — leave the PR open for instructor review
