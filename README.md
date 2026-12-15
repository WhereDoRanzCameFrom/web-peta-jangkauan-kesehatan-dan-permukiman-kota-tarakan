# WebGIS – Healthcare Facility Accessibility Analysis in Tarakan City

An interactive WebGIS dashboard for visualizing and analyzing the accessibility of healthcare facilities in Tarakan City, North Kalimantan, Indonesia. This project uses spatial buffer analysis to identify residential areas within and beyond a 1.5 km radius of healthcare facilities.

## Overview

This WebGIS project aims to provide a spatial overview of healthcare facility accessibility and identify residential areas that are located outside the designated service coverage.

The application combines an interactive map with an analytical dashboard displaying statistical information, spatial layers, and accessibility classifications.

The map was developed using QGIS and exported with qgis2web, while the dashboard interface was customized using HTML and CSS.

## Features

- **Interactive Web Map** – Explore the spatial distribution of healthcare facilities and residential areas in Tarakan City.
- **Spatial Buffer Analysis** – Visualize healthcare facility service coverage within a 1.5 km radius.
- **Blind Spot Identification** – Identify residential areas located outside the healthcare facility coverage.
- **Statistical Dashboard** – Display the total residential area, accessible area, and areas outside the service coverage.
- **Layer Visualization** – View different spatial layers, including administrative boundaries, healthcare facilities, and residential coverage.
- **Interactive Map Information** – Click map objects to view their detailed attribute information.
- **Responsive Interface** – Access the dashboard through desktop and mobile devices.

## Spatial Analysis Results

The analysis produces the following results:

| Analysis Indicator | Area | Percentage |
|---|---:|---:|
| Total Residential Area | 22,277,105 m² | 100% |
| Accessible Residential Area | 350,354 m² | 1.6% |
| Residential Area Outside Coverage (Blind Spot) | 21,926,751 m² | 98.4% |

**Buffer Distance:** 1.5 km

These results illustrate the distribution of residential areas within and outside the defined healthcare facility service coverage.

## Map Layers

The application visualizes the following spatial layers:

- Healthcare Facility Locations
- Healthcare Facility Buffer Coverage (1.5 km)
- Accessible Residential Areas
- Residential Areas Outside Coverage (Blind Spots)
- Administrative District Boundaries

## Technologies Used

- **QGIS** – Spatial data processing and geographic analysis.
- **qgis2web** – Exporting QGIS map projects into interactive web maps.
- **Leaflet.js** – Interactive web mapping library.
- **HTML5** – Dashboard and web page structure.
- **CSS3** – Dashboard styling and responsive layout.
- **JavaScript** – Map interaction and spatial layer visualization.
- **Font Awesome** – Interface icons.
- **Vercel** – Static website hosting and deployment.
- **Google Satellite XYZ Tiles** – Satellite basemap.

## Coordinate Reference System

- **CRS:** WGS 84 / UTM Zone 50N
- **EPSG Code:** 32650

## Data Sources

- RBI Map (Rupa Bumi Indonesia), 1:50,000 scale, provided by the Geospatial Information Agency (BIG).
- Google Satellite XYZ Tiles for satellite basemap visualization.

## Project Structure

```text
webgis-tarakan/
│
├── index.html              # Main dashboard
├── map.html                # Interactive Leaflet map
│
├── css/                    # Stylesheets and map styles
├── custom_code/            # Custom CSS and JavaScript
├── data/                   # Spatial layer data
├── images/                 # Image assets
├── js/                     # JavaScript libraries
├── layers/                 # Layer configuration
├── legend/                 # Map legend images
├── markers/                # Map marker assets
└── webfonts/               # Font assets
```

## Deployment

This project is deployed as a static website using Vercel.

The application can be accessed through its public deployment URL:

**Live Demo:** [Insert Your Vercel URL Here]

## How to Run Locally

1. Clone this repository:

```bash
git clone https://github.com/USERNAME/webgis-tarakan.git
```

2. Open the project directory:

```bash
cd webgis-tarakan
```

3. Run the project using a local development server, such as the VS Code Live Server extension.

4. Open the local website in your browser.

## Author

**Rangga Saputra**  
Computer Engineering

## License

This project is intended for educational and academic purposes. Please refer to the respective licenses of the third-party libraries and data sources used in this project.
