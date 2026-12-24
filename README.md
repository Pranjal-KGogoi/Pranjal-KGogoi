<img width="1200" height="360" alt="uhi-banner" src="https://github.com/user-attachments/assets/1e0a09f4-ad62-48d1-972b-88c466b0ccad" />


<div align="center">


<a href="https://github.com/Pranjal-KGogoi">
  <img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=600&size=22&pause=900&color=FF8C42&center=true&vCenter=true&width=720&lines=Cities+are+islands+of+heat+%F0%9F%8F%99%EF%B8%8F%F0%9F%94%A5;I+study+them+from+space+%F0%9F%9B%B0%EF%B8%8F;Urban+Heat+Island+%E2%80%A2+Thermal+Remote+Sensing;Land+Surface+Temperature+%E2%80%A2+GeoAI;Turning+thermal+pixels+into+cooler+cities" alt="typing intro"/>
</a>

<p>
  <img src="https://img.shields.io/badge/🌡️_Urban_Heat_Island-researcher-e63946?style=for-the-badge&labelColor=1a1033"/>
  <img src="https://img.shields.io/badge/🛰️_Thermal_Remote_Sensing-domain-fb5607?style=for-the-badge&labelColor=1a1033"/>
  <img src="https://img.shields.io/badge/🤖_GeoAI-ML_%2F_DL-ffb703?style=for-the-badge&labelColor=1a1033"/>
</p>
<p>
  <img src="https://img.shields.io/badge/Ph.D._Scholar-IIT_Roorkee-8B0000?style=flat-square"/>
  <img src="https://img.shields.io/badge/Earth_Sciences-🌏-2a9d8f?style=flat-square"/>
  <img src="https://komarev.com/ghpvc/?username=Pranjal-KGogoi&style=flat-square&color=ff8c42&label=Profile+views"/>
</p>

</div>

<img src="https://capsule-render.vercel.app/api?type=rect&color=0:1d4e89,25:2a9d8f,50:ffd166,75:fb5607,100:d00000&height=4" width="100%"/>

## 🔥 Hi, I'm Pranjal

I'm a **Ph.D. scholar in Earth Sciences at IIT Roorkee**. My domain is the **Urban Heat Island (UHI)** and **thermal remote sensing**: using satellite thermal data to understand why cities get hotter than their surroundings, and what that means for the people who live in them.



<img src="https://capsule-render.vercel.app/api?type=rect&color=0:1d4e89,25:2a9d8f,50:ffd166,75:fb5607,100:d00000&height=4" width="100%"/>

## 🌡️ What I work on

<table>
<tr>
<td width="33%" align="center" valign="top">

### 🏙️
**Urban Heat Islands**

Why cities run hotter than the countryside, where the hotspots are and how they change as cities grow

</td>
<td width="33%" align="center" valign="top">

### 🛰️
**Thermal Remote Sensing**

Land Surface Temperature from satellite thermal infrared sensors, from raw bands to temperature maps

</td>
<td width="33%" align="center" valign="top">

### 🧍
**Heat & People**

Thermal comfort and heat stress: who feels the heat, and how cities can cool down

</td>
</tr>
</table>

<img src="https://capsule-render.vercel.app/api?type=rect&color=0:1d4e89,25:2a9d8f,50:ffd166,75:fb5607,100:d00000&height=4" width="100%"/>

## 🏙️ What is an Urban Heat Island?

> Concrete, asphalt and dense buildings absorb sunlight and hold on to heat. Vegetation and water are replaced, so less heat is lost through evaporation, and traffic, air-conditioning and industry add waste heat.
> The result is a city that is measurably **hotter than its rural surroundings**, by day and especially by night.

From space, it is measured as the **Surface Urban Heat Island Intensity**, the difference in Land Surface Temperature between the city and its rural surroundings:

```math
\Large \mathrm{SUHII} \;=\; \overline{LST}_{\,urban} \;-\; \overline{LST}_{\,rural}
```

Land Surface Temperature itself comes from a satellite's thermal band, by correcting the brightness temperature $BT$ for surface emissivity $\varepsilon$:

```math
\Large LST \;=\; \frac{BT}{1 + \left(\dfrac{\lambda\,BT}{\rho}\right)\ln\varepsilon}
```

```mermaid
flowchart LR
    A["🛰️ Thermal infrared<br/>satellite data"]:::sat --> B["🌡️ Land Surface<br/>Temperature"]:::hot
    B --> C["🔥 Urban Heat<br/>Island"]:::hot
    C --> D["🧍 Heat stress<br/>on people"]:::ml
    D --> E["🌳 Cooler, livable<br/>cities"]:::cool

    classDef sat fill:#1d4e89,stroke:#4cc9f0,color:#ffffff
    classDef hot fill:#fb5607,stroke:#ffd166,color:#ffffff
    classDef ml fill:#d00000,stroke:#ffd166,color:#ffffff
    classDef cool fill:#2a9d8f,stroke:#9be7da,color:#ffffff
```

</td>
<td width="33%" align="center" valign="top">

## Why UHI matters for India

<p align="center">
 <img width="1200" height="520" alt="india-heat" src="https://github.com/user-attachments/assets/0122964f-5acc-4676-8354-d1bcee71228f" />
</p>

India is urbanising fast, and much of the country is already hot. When cities replace fields, trees and water bodies with concrete, the extra urban heat lands on top of heatwaves that are getting longer and more intense.

<table>
<tr>
<td width="33%" align="center" valign="top">

### 🏙️ 480 M → 951 M
Urban population expected to almost **double between 2020 and 2050**, so most of tomorrow's cities are still to be built

</td>
<td width="33%" align="center" valign="top">

### 🔥 +71 %
Rise in **exposure to extreme heat** in India's largest cities over the past three decades

</td>
<td width="33%" align="center" valign="top">

### 🏛️ 2013
**Ahmedabad** launched South Asia's first **Heat Action Plan** after the deadly 2010 heatwave

</td>
</tr>
</table>

**Who feels it most:** outdoor workers, street vendors, the elderly, children, and families in dense settlements with tin or concrete roofs and little shade. Hot nights give the body no chance to recover.

**What helps:** more trees and green space, cool and reflective roofs, protecting water bodies, smarter building design, and heat action plans that warn people before extreme heat arrives. Thermal remote sensing shows **where** a city is hottest, so these measures can go where they are needed most.

<sub>Sources: World Bank, <a href="https://www.worldbank.org/en/news/press-release/2025/07/22/india-has-a-critical-opportunity-to-drive-resilient-urban-development-says-new-world-bank-report"><i>Towards Resilient and Prosperous Cities in India</i> (2025)</a> · NRDC, <a href="https://www.nrdc.org/resources/increasing-resilience-extreme-heat-health-risks-across-rapidly-urbanizing-india">Ahmedabad Heat Action Plan</a></sub>

<img src="https://capsule-render.vercel.app/api?type=rect&color=0:1d4e89,25:2a9d8f,50:ffd166,75:fb5607,100:d00000&height=4" width="100%"/>

## 🧰 Tech stack

<p align="center">
  <img src="https://skillicons.dev/icons?i=python,js,r,pytorch,tensorflow,sklearn,linux,git,vscode,latex&theme=dark&perline=10"/>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Google_Earth_Engine-4285F4?style=for-the-badge&logo=googleearth&logoColor=white"/>
  <img src="https://img.shields.io/badge/QGIS-589632?style=for-the-badge&logo=qgis&logoColor=white"/>
  <img src="https://img.shields.io/badge/🌐_ArcGIS_Pro-2C7AC3?style=for-the-badge"/>
  <img src="https://img.shields.io/badge/🗺️_ArcMap-005E95?style=for-the-badge"/>
  <img src="https://img.shields.io/badge/🐍_ArcPy-2C7AC3?style=for-the-badge"/>
  <img src="https://img.shields.io/badge/GDAL_·_Rasterio-5CAE58?style=for-the-badge&logo=osgeo&logoColor=white"/>
  <img src="https://img.shields.io/badge/GeoPandas-139C5A?style=for-the-badge&logo=pandas&logoColor=white"/>
  <img src="https://img.shields.io/badge/Jupyter-F37626?style=for-the-badge&logo=jupyter&logoColor=white"/>
</p>

**🛰️ Sensors & data I work with**

<p>
  <img src="https://img.shields.io/badge/Landsat_8%2F9-TIRS_·_OLI-d00000?style=flat-square"/>
  <img src="https://img.shields.io/badge/MODIS-LST-fb5607?style=flat-square"/>
  <img src="https://img.shields.io/badge/Sentinel--2-MSI-ffb703?style=flat-square"/>
  <img src="https://img.shields.io/badge/ECOSTRESS-thermal-2a9d8f?style=flat-square"/>
  <img src="https://img.shields.io/badge/SRTM-DEM-1d4e89?style=flat-square"/>
  <img src="https://img.shields.io/badge/ERA5-Reanalysis-6a1b9a?style=flat-square"/>
</p>

<img src="https://capsule-render.vercel.app/api?type=rect&color=0:1d4e89,25:2a9d8f,50:ffd166,75:fb5607,100:d00000&height=4" width="100%"/>

## 📊 GitHub heat map

<div align="center">
  <img height="170" src="https://github-readme-stats.vercel.app/api?username=Pranjal-KGogoi&show_icons=true&count_private=true&hide_border=true&bg_color=0d1117&title_color=ff8c42&icon_color=ffd166&text_color=c9d1d9&ring_color=fb5607"/>
  <img height="170" src="https://github-readme-stats.vercel.app/api/top-langs/?username=Pranjal-KGogoi&layout=compact&hide_border=true&bg_color=0d1117&title_color=ff8c42&text_color=c9d1d9"/>
</div>

<div align="center">
  <img src="https://streak-stats.demolab.com?user=Pranjal-KGogoi&hide_border=true&background=0D1117&ring=FB5607&fire=FFD166&currStreakNum=FF8C42&sideNums=FF8C42&currStreakLabel=FFD166&sideLabels=C9D1D9&dates=8B949E"/>
</div>

<div align="center">
  <img width="100%" src="https://github-readme-activity-graph.vercel.app/graph?username=Pranjal-KGogoi&bg_color=0d1117&color=ffd166&line=fb5607&point=ffffff&area=true&area_color=fb5607&hide_border=true&title_color=ff8c42"/>
</div>

<img src="https://capsule-render.vercel.app/api?type=rect&color=0:1d4e89,25:2a9d8f,50:ffd166,75:fb5607,100:d00000&height=4" width="100%"/>

## 🤝 Let's connect: let's cool our cities together

<p align="center">
  <a href="https://pranjal-kgogoi.github.io"><img src="https://img.shields.io/badge/Portfolio-ff6b2c?style=for-the-badge"/></a>
  <a href="mailto:pranjalkg.iitr@gmail.com"><img src="https://img.shields.io/badge/Email-D14836?style=for-the-badge&logo=gmail&logoColor=white"/></a>
  <a href="https://scholar.google.com/citations?user=Um0R4cMAAAAJ&hl=en"><img src="https://img.shields.io/badge/Google_Scholar-4285F4?style=for-the-badge&logo=googlescholar&logoColor=white"/></a>
  <a href="[https://orcid.org/my-orcid?orcid=0009-0007-1781-1482]"><img src="https://img.shields.io/badge/ORCID-A6CE39?style=for-the-badge&logo=orcid&logoColor=white"/></a>
  <a href="https://www.researchgate.net/profile/Pranjal-Gogoi-5?ev=hdr_xprf"><img src="https://img.shields.io/badge/ResearchGate-00CCBB?style=for-the-badge&logo=researchgate&logoColor=white"/></a>
  <a href="https://www.linkedin.com/in/pranjal-kumar-gogoi-b8a910209"><img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white"/></a>
</p>

<div align="center">

*🌳 Every tree is a tiny air-conditioner. 🛰️ Every thermal pixel tells a story.*

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:1d4e89,35:2a9d8f,60:ffd166,80:fb5607,100:d00000&height=120&section=footer" width="100%"/>

</div>
