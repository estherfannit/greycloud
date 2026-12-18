# Grey Cloud Outdoors homepage concept

Homepage design concept for Grey Cloud Outdoors, a boulder retaining wall and excavation contractor in the Twin Cities east metro. It's a client presentation mockup: one self-contained HTML file (`index.html`) with no build step, plus the photos in `img/`.

## Viewing

Open `index.html` in a browser. Fonts load from Google Fonts, so the intended typography needs an internet connection.

## Page sections

Floating pill header → Layered hero (copy aligned left) → Trust strip → Services (stacking cards) → Project map → Areas We Serve map → Reviews, videos and Google rating → Process (5 steps) → About → Quote form → Footer.

- **Project map:** filterable pins (All / Boulder Walls / Excavation & Drainage). Each pin opens a Problem / Solution / Outcome card.
- **Service area map:** drawn from Natural Earth map data (rivers, interstates, state line), with the five cities linked to their future city pages.
- **Header:** a floating pill (logo, links, Request a Quote, Call Us) that stays in view and highlights the section on screen. Tablets and phones get a Menu button that opens the full-screen menu.
- **Trust strip:** Owner on site every day · Bids that don't change · 2-year warranty · Licensed & insured, overlapping the bottom of the hero.
- **Stacking services:** the two service cards pin as you scroll and the second slides over the first, which eases back (a vanilla version of the React Bits ScrollStack, since the page isn't a React app).
- **Full-screen menu:** on tablets and phones the links move into a full-screen menu opened from the Menu button. Closes with Escape, the close button or any link.
- **Sticky call buttons:** on phones (portrait and landscape) a bottom bar keeps Request a Quote and Call Us in view; it steps aside while someone types in the form. On larger screens the header buttons stay in view.
- **Layered design:** the hero photo and text move at different speeds on scroll, and the About section layers the owners photo, a jobsite photo and a patterned slab.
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
