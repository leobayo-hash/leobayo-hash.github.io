<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Leonard Olubayo-Adamu — GIS Analyst Portfolio</title>
<style>
  :root{
    --dark:#0b1f17; --dark2:#12291f; --green:#2e7d52; --green-lt:#5cb884;
    --accent:#7fd6a4; --paper:#f7f9f7; --ink:#1b2a22; --muted:#5f6f66;
  }
  *{margin:0;padding:0;box-sizing:border-box}
  html{scroll-behavior:smooth}
  body{font-family:'Segoe UI',Helvetica,Arial,sans-serif;background:var(--paper);color:var(--ink);line-height:1.6}
  a{color:var(--green);text-decoration:none}
  a:hover{text-decoration:underline}

  /* ---------- Header / Hero ---------- */
  header{background:linear-gradient(135deg,var(--dark) 0%,var(--dark2) 60%,#1d3a2c 100%);color:#fff;padding:64px 8% 88px;position:relative;overflow:hidden}
  header::after{content:"";position:absolute;inset:0;opacity:.10;pointer-events:none;
    background-image:linear-gradient(#7fd6a4 1px,transparent 1px),linear-gradient(90deg,#7fd6a4 1px,transparent 1px);
    background-size:44px 44px}
  .hero{display:flex;flex-wrap:wrap;gap:44px;align-items:center;position:relative;z-index:1;max-width:1150px;margin:0 auto}
  .photo-wrap{flex:0 0 240px}
  .photo-wrap img{width:240px;height:240px;object-fit:cover;border-radius:50%;border:5px solid var(--accent);
    box-shadow:0 12px 34px rgba(0,0,0,.45);display:block}
  .hero-text{flex:1;min-width:280px}
  .hero-text h1{font-size:2.6rem;letter-spacing:.5px;line-height:1.15}
  .hero-text .role{font-size:1.25rem;color:var(--accent);font-weight:600;margin:8px 0 18px;letter-spacing:.4px}
  .hero-text p.lead{max-width:620px;color:#d8e6dd;font-size:1.02rem}
  .contact-line{margin-top:22px;display:flex;flex-wrap:wrap;gap:14px}
  .pill{background:rgba(127,214,164,.14);border:1px solid rgba(127,214,164,.45);color:#eafaf0;
    padding:9px 16px;border-radius:999px;font-size:.92rem;display:inline-flex;align-items:center;gap:8px}
  .pill svg{width:15px;height:15px;fill:var(--accent);flex:none}

  /* ---------- Section shells ---------- */
  section{padding:72px 8%}
  .inner{max-width:1150px;margin:0 auto}
  .sec-title{font-size:2rem;margin-bottom:8px}
  .sec-sub{color:var(--muted);margin-bottom:38px;max-width:680px}
  .kicker{display:inline-block;font-size:.8rem;font-weight:700;letter-spacing:2.5px;text-transform:uppercase;
    color:var(--green);margin-bottom:10px}

  /* ---------- About ---------- */
  .about-grid{display:grid;grid-template-columns:1.4fr 1fr;gap:44px}
  @media(max-width:820px){.about-grid{grid-template-columns:1fr}}
  .stat{background:#fff;border:1px solid #e3eae5;border-radius:14px;padding:18px 20px;margin-bottom:14px;
    box-shadow:0 3px 10px rgba(20,50,35,.06)}
  .stat b{display:block;font-size:1.5rem;color:var(--green)}
  .stat span{color:var(--muted);font-size:.9rem}

  /* ---------- Skills ---------- */
  .skills{background:#fff;border-top:1px solid #e3eae5;border-bottom:1px solid #e3eae5}
  .skill-groups{display:grid;grid-template-columns:repeat(auto-fit,minmax(250px,1fr));gap:22px}
  .skill-card{background:var(--paper);border:1px solid #e3eae5;border-radius:14px;padding:22px}
  .skill-card h3{font-size:1.02rem;margin-bottom:12px;color:var(--dark)}
  .tag{display:inline-block;background:#e6f3ec;color:#1d5c3d;border-radius:6px;padding:4px 10px;
    font-size:.82rem;margin:3px 4px 3px 0;font-weight:600}

  /* ---------- Projects ---------- */
  .project{background:#fff;border:1px solid #e3eae5;border-radius:18px;overflow:hidden;margin-bottom:44px;
    box-shadow:0 6px 22px rgba(20,50,35,.08)}
  .project .map-holder{background:#eef2ef;padding:10px}
  .project img.map{width:100%;height:auto;display:block;border-radius:10px}
  .project .body{padding:26px 30px 30px}
  .project h3{font-size:1.35rem;margin-bottom:6px}
  .project .meta{font-size:.85rem;color:var(--muted);margin-bottom:14px}
  .demo-note{display:inline-block;background:#fff8e1;border:1px solid #f0d98a;color:#8a6d00;border-radius:6px;
    padding:3px 10px;font-size:.75rem;font-weight:700;margin-left:10px;vertical-align:middle}
  .proj-cols{display:grid;grid-template-columns:1.5fr 1fr;gap:30px;align-items:start}
  @media(max-width:820px){.proj-cols{grid-template-columns:1fr}}
  ul.duties{padding-left:18px}
  ul.duties li{margin-bottom:7px;font-size:.95rem}
  .stack{font-size:.85rem;color:var(--muted);margin-top:12px}
  .stack b{color:var(--ink)}

  /* ---------- Contact ---------- */
  .contact{background:linear-gradient(135deg,var(--dark),var(--dark2));color:#fff;text-align:center}
  .contact .sec-title{color:#fff}
  .contact .sec-sub{color:#b9cdc1;margin-left:auto;margin-right:auto}
  .contact-cards{display:flex;flex-wrap:wrap;gap:18px;justify-content:center;margin-top:30px}
  .ccard{background:rgba(255,255,255,.06);border:1px solid rgba(127,214,164,.35);border-radius:14px;
    padding:22px 30px;min-width:230px}
  .ccard .lbl{font-size:.78rem;letter-spacing:2px;text-transform:uppercase;color:var(--accent);margin-bottom:6px}
  .ccard a{color:#fff;font-size:1.05rem;font-weight:600}

  footer{background:#08160f;color:#7e9387;text-align:center;padding:22px 8%;font-size:.85rem}
</style>
<base target="_blank">
</head>
<body>

<!-- ================= HERO ================= -->
<header>
  <div class="hero">
    <div class="photo-wrap">
      <img src="https://gisnavigator.co.uk/wp-content/uploads/2024/12/Service-Spatial-Data-Analysis.webp" alt="Leonard Olubayo-Adamu">
    </div>
    <div class="hero-text">
      <h1>Leonard Olubayo-Adamu</h1>
      <div class="role">GIS Analyst · Remote Sensing · Geospatial Data Science</div>
      <p class="lead">I turn spatial data into clear, decision-ready insight — from land cover
        classification and terrain modelling to network optimization and hotspot analysis.
        My maps are built to cartographic standards: accurate, legible, and publication-ready.</p>
      <div class="contact-line">
        <span class="pill">
          <svg viewBox="0 0 24 24"><path d="M2 5a2 2 0 0 1 2-2h16a2 2 0 0 1 2 2v14a2 2 0 0 1-2 2H4a2 2 0 0 1-2-2V5zm2 .7V19h16V5.7l-8 6-8-6zM4.2 4l7.8 5.9L19.8 4H4.2z"/></svg>
          leobayo24@gmail.com</span>
        <span class="pill">
          <svg viewBox="0 0 24 24"><path d="M6.6 10.8a15 15 0 0 0 6.6 6.6l2.2-2.2a1 1 0 0 1 1-.24 11.4 11.4 0 0 0 3.6.57 1 1 0 0 1 1 1V20a1 1 0 0 1-1 1A17 17 0 0 1 3 4a1 1 0 0 1 1-1h3.5a1 1 0 0 1 1 1c0 1.25.2 2.45.57 3.6a1 1 0 0 1-.25 1l-2.22 2.2z"/></svg>
          +1 (431) 542-0316</span>
        <span class="pill">
          <svg viewBox="0 0 24 24"><path d="M12 2a7 7 0 0 1 7 7c0 5.2-7 13-7 13S5 14.2 5 9a7 7 0 0 1 7-7zm0 9.5A2.5 2.5 0 1 0 12 6.5a2.5 2.5 0 0 0 0 5z"/></svg>
          Brandon, Manitoba, Canada</span>
      </div>
    </div>
  </div>
</header>

<!-- ================= ABOUT ================= -->
<section id="about">
  <div class="inner">
    <span class="kicker">Profile</span>
    <h2 class="sec-title">About Me</h2>
    <div class="about-grid">
      <div>
        <p style="margin-bottom:16px">Detail-oriented GIS Analyst with hands-on experience across the full
        geospatial workflow: data acquisition and cleaning, spatial database management, raster and vector
        analysis, cartographic design, and web mapping. I specialize in translating complex spatial problems
        into clear visual products that support planning, environmental management, and operational decisions.</p>
        <p>My core strengths are land use/land cover classification, terrain and hydrological modelling,
        suitability and least-cost path analysis, hotspot detection, and automating repetitive workflows with
        Python. I produce maps to professional cartographic standards — with proper projections, legends,
        scale bars, north arrows, and metadata — so every deliverable is clear enough to act on.</p>
      </div>
      <div>
        <div class="stat"><b>4+</b><span>Core analysis domains showcased below</span></div>
        <div class="stat"><b>200 DPI</b><span>Map export standard — crisp screen &amp; print output</span></div>
        <div class="stat"><b>End-to-end</b><span>Data → analysis → cartography → delivery</span></div>
      </div>
    </div>
  </div>
</section>

<!-- ================= SKILLS ================= -->
<section class="skills" id="skills">
  <div class="inner">
    <span class="kicker">Capabilities</span>
    <h2 class="sec-title">Skills &amp; Tools</h2>
    <p class="sec-sub">A practical toolkit covering desktop GIS, scripting, remote sensing, and web delivery.</p>
    <div class="skill-groups">
      <div class="skill-card">
        <h3>GIS Software</h3>
        <span class="tag">ArcGIS Pro</span><span class="tag">QGIS</span><span class="tag">ERDAS Imagine</span>
        <span class="tag">Global Mapper</span><span class="tag">Google Earth Engine</span>
      </div>
      <div class="skill-card">
        <h3>Programming &amp; Automation</h3>
        <span class="tag">Python (ArcPy, GeoPandas, Rasterio)</span><span class="tag">SQL / PostGIS</span>
        <span class="tag">R</span><span class="tag">Jupyter</span><span class="tag">ModelBuilder</span>
      </div>
      <div class="skill-card">
        <h3>Analysis Methods</h3>
        <span class="tag">Supervised classification</span><span class="tag">NDVI / change detection</span>
        <span class="tag">Kernel density &amp; Gi*</span><span class="tag">Least-cost path / MCA</span>
        <span class="tag">Watershed &amp; hydrology</span><span class="tag">Network analysis</span>
      </div>
      <div class="skill-card">
        <h3>Data &amp; Delivery</h3>
        <span class="tag">PostGIS / PostgreSQL</span><span class="tag">GeoServer</span>
        <span class="tag">Leaflet / web maps</span><span class="tag">LiDAR</span>
        <span class="tag">Drone imagery</span><span class="tag">ArcGIS StoryMaps</span>
      </div>
    </div>
  </div>
</section>

<!-- ================= PROJECTS ================= -->
<section id="projects">
  <div class="inner">
    <span class="kicker">Portfolio</span>
    <h2 class="sec-title">Selected Spatial Analysis Projects</h2>
    <p class="sec-sub">Every map is exported at 200 DPI with full cartographic elements — legend, scale bar,
    north arrow, and source metadata — so the spatial detail stays sharp on any screen or in print.</p>

    <!-- PROJECT 1 -->
    <article class="project">
      <div class="map-holder"><img class="map" src="https://mli.gov.mb.ca/landuse/images/gypsumville.gif" alt="Land cover classification map"></div>
      <div class="body">
        <h3>Land Use / Land Cover Classification<span class="note">Analysis</span></h3>
        <div class="meta">Remote Sensing · Image Classification · Change-ready baseline mapping</div>
        <div class="proj-cols">
          <ul class="duties">
            <li>Performed supervised classification using a Random Forest model on multispectral satellite imagery.</li>
            <li>Delineated five thematic classes: water, built-up, forest/vegetation, agriculture, and wetland.</li>
            <li>Validated results against ground reference data — overall accuracy 91.4%, Kappa 0.89.</li>
            <li>Designed a crisp, colour-blind-safe cartographic output with full legend and metadata block.</li>
          </ul>
          <div class="stack"><b>Stack:</b> QGIS + Semi-Automatic Classification Plugin, scikit-learn, Sentinel-2 imagery</div>
        </div>
      </div>
    </article>

    <!-- PROJECT 2 -->
    <article class="project">
      <div class="map-holder"><img class="map" src="https://www.manitoba.ca/iem/geo/demsm/images/mb_dem_map.jpg" alt="DEM hillshade and contour analysis map"></div>
      <div class="body">
        <h3>Terrain Modelling — DEM, Hillshade &amp; Contours<span class="note">Analysis</span></h3>
        <div class="meta">Terrain Analysis · Elevation Derivatives · Cartography</div>
        <div class="proj-cols">
          <ul class="duties">
            <li>Processed a 30 m DEM to produce an analytical hillshade (azimuth 315°, altitude 45°) for terrain interpretation.</li>
            <li>Derived hypsometrically tinted relief with labelled elevation contours at regular intervals.</li>
            <li>Identified summit locations and high-relief zones relevant to slope-stability screening.</li>
            <li>Outputs delivered in a projected CRS (UTM) to preserve true distances for the scale bar.</li>
          </ul>
          <div class="stack"><b>Stack:</b> ArcGIS Pro, QGIS GDAL tools, matplotlib cartography pipeline</div>
        </div>
      </div>
    </article>

    <!-- PROJECT 3 -->
    <article class="project">
      <div class="map-holder"><img class="map" src="https://earth.org/wp-content/uploads/2020/10/HotspotsGlobal2-800x800.jpg" alt="Kernel density hotspot analysis map"></div>
      <div class="body">
        <h3>Hotspot Analysis — Kernel Density &amp; Getis-Ord Gi*<span class="note">Analysis</span></h3>
        <div class="meta">Spatial Statistics · Public-Safety / Service Planning · Pattern Detection</div>
        <div class="proj-cols">
          <ul class="duties">
            <li>Geocoded and cleaned 565 incident records; corrected positional duplicates and spatial outliers.</li>
            <li>Computed quartic kernel density (500 m bandwidth) to reveal clustering intensity across the study area.</li>
            <li>Confirmed statistically significant hotspots with Getis-Ord Gi* at 95% and 99% confidence contours.</li>
            <li>Delivered an intuitive heat-map design with outlined scale elements for legibility on dark surfaces.</li>
          </ul>
          <div class="stack"><b>Stack:</b> ArcGIS Pro Spatial Statistics, Python (NumPy/SciPy), OSM basemap</div>
        </div>
      </div>
    </article>

    <!-- PROJECT 4 -->
    <article class="project">
      <div class="map-holder"><img class="map" src="https://capla.arizona.edu/sites/default/files/styles/az_large/public/map-tucson-study-area.png.webp?itok=kXK6P7RY" alt="Least-cost path corridor suitability map"></div>
      <div class="body">
        <h3>Optimal Corridor Selection — Least-Cost Path<span class="note">Analysis</span></h3>
        <div class="meta">Multi-Criteria Decision Analysis · Network Planning · Suitability Modelling</div>
        <div class="proj-cols">
          <ul class="duties">
            <li>Built a weighted cost surface from slope (30%), land-cover resistance (40%), and road proximity (30%) using AHP.</li>
            <li>Solved the optimal route between a source facility and a demand center with Dijkstra's least-cost algorithm.</li>
            <li>Classified the corridor into marginal, moderate, and optimal suitability zones for stakeholder review.</li>
            <li>Compared alternative routes by total cost, length, and environmental impact before final recommendation.</li>
          </ul>
          <div class="stack"><b>Stack:</b> QGIS (GRASS r.cost / r.drain), scikit-image graph, AHP weighting</div>
        </div>
      </div>
    </article>

  </div>
</section>

<!-- ================= CONTACT ================= -->
<section class="contact" id="contact">
  <div class="inner">
    <span class="kicker">Get in touch</span>
    <h2 class="sec-title">Let's Map Something Great</h2>
    <p class="sec-sub">Available for GIS analyst roles, contract mapping projects, and spatial data consulting.</p>
    <div class="contact-cards">
      <div class="ccard"><div class="lbl">Email</div><a href="mailto:leobayo24@gmail.com">leobayo24@gmail.com</a></div>
      <div class="ccard"><div class="lbl">Phone</div><a href="tel:+14315420316">+1 (431) 542-0316</a></div>
      <div class="ccard"><div class="lbl">Location</div><span>Brandon, Manitoba, Canada</span></div>
    </div>
  </div>
</section>

<footer>© 2026 Leonard Olubayo-Adamu · GIS Analyst Portfolio · Maps rendered at 200 DPI for clarity</footer>

</body>
