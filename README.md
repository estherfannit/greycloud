# Grey Cloud Outdoors homepage concept

Homepage design concept for Grey Cloud Outdoors, a boulder retaining wall and excavation contractor in the Twin Cities east metro. It's a client presentation mockup: one self-contained HTML file (`index.html`) with no build step, plus the photos in `img/`.

## Viewing

Open `index.html` in a browser. Fonts load from Google Fonts and map tiles from CARTO (OpenStreetMap data), so both need an internet connection. If the tiles can't load, the map falls back to a bundled east metro base map (`img/basemap.svg`, from Natural Earth data).

## Page sections

Solid sticky header → Hero with trust line and Google rating → Services (2) → Project map with Areas We Serve → Reviews and videos → Process (5 steps) → About → Quote form → Footer.

- **Design:** flat, full-width sections with straight edges; rounded corners only on buttons and photos. One primary button style (cyan) and one secondary (outlined).
- **Map:** Leaflet (inlined, no API key) with the service area shaded and project pins at city-level locations. Pins open the Problem / Solution / Outcome card; filters for All / Boulder Walls / Excavation & Drainage. The five towns are listed beside the map and link to their future city pages. A Google Maps or Mapbox base map can be swapped in later with an API key.
- **SEO:** title tag, meta description, one H1 and LandscapingBusiness JSON-LD schema follow the copy brief.

## Notes for review

Filled in for the mockup; confirm with the client before launch:

- Phone (651) 321-3439, from the live site.
- Base listed as Woodbury, MN, with no street address.
- Project cities and the Problem / Solution / Outcome lines.
- The reviewer name "Mark R." on the third review (the quote itself is from Google).
- Which video testimonial is from Cottage Grove and which is from Woodbury.
- The service area shape on the map.
- The Unilock Authorized Contractor badge is removed until the official logo file is supplied.
