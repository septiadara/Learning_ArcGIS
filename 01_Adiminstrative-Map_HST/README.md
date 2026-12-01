# Administrative Map of Hulu Sungai Tengah Regency

<img width="1587" height="1123" alt="Administrative-Map_HST" src="https://github.com/user-attachments/assets/11b0bbad-1a57-4378-ba84-60b71f89d5de" />

Created an Administrative Map of Hulu Sungai Tengah Regency, South Kalimantan, Indonesia using ArcMap, following Asep Asafah's YouTube Tutorial.

## Objective
To plot spatial data to get administrative boundaries in Hulu Sungai Tengah Regency. This tutorial is for ArcGIS beginners. The shapefile data provided in this tutorial may only be used for educational purposes.

## Key Findings
1. Hulu Sungai Tengah Regency is a regency of South Kalimantan, Indonesia.
2. The administrative boundaries of Hulu Sungai Tengah Regency are as follows:
   - North: Balangan Regency
   - East: Kotabaru Regency
   - South: Hulu Sungai Selatan Regency
   - West: Hulu Sungai Utara Regency
3. Administratively, Hulu Sungai Tengah Regency is divided into 11 districts, consisting of Barabai, Batang Alai Selatan, Batang Alai Timur, Batang Alai Utara, Batu Benawa, Hantakan, Haruyan, Labuan Amas Selatan, Labuan Amas Utara, Limpasu, and Pandawan.
4. Barabai is the regency capital and the center of government and economic activities.
5. The distribution of district capitals is concentrated in the central and southern areas, following the main road network and river flow.

## What I Learned

This tutorial taught me how shapefile data can be turned into a visualized map using ArcMap and SQL Query. I learned how to customize the visualization to analyze administrative boundaries. For further application, this map can be used for other purposes by plotting longitude and latitude coordinates.

## Data Source
- **Source:** Learning Tutorial by Asep Assafah (for educational purposes)
- **Format:** Shapefile (.shp) - see `data-hst.zip`
- **Coordinate System:** WGS 1984 UTM Zone 50S

## Layers
- Province
- Regency
- District
- District Capital
- Road
- River

## My Process
1. Imported 6 layers of SHP into ArcMap, consisting of: Province, Regency, District, River, Street, and District Capital
2. Filtered labels using SQL Query:
   ```sql
   "Nama_Kab" <> 'KAB. HULU SUNGAI TENGAH'
3. Styled each district using Categories in Symbology
4. Added map elements: North Arrow, Scale Bar, Legend, and Grid
5. Exported the final layout as JPG and packaged the shapefiles as ZIP for sharing

## Tools
ArcMap 10.8, Shapefile, SQL Query

  
