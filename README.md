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

```yaml
domain:     [Urban Heat Island, Thermal Remote Sensing, Urban Climate]
tools_of:   [Land Surface Temperature, Spectral Indices, GeoAI]
based_in:   India 🇮🇳
open_to:    collaborations · discussions · learning together
```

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

From space, it is measured as the **Surface Urban Heat Island Intensity**:

$$
\text{SUHII} = \overline{LST}_{\text{urban}} - \overline{LST}_{\text{rural}}
$$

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

<details>
<summary><b>🛰️ How Land Surface Temperature is retrieved (click to expand)</b></summary>
<br>

From a satellite thermal band, brightness temperature $BT$ is corrected for surface emissivity $\varepsilon$:

$$
LST = \frac{BT}{1 + \left(\frac{\lambda \, BT}{\rho}\right)\ln \varepsilon}
\qquad \rho = \frac{hc}{\sigma} \approx 1.438 \times 10^{-2}\ \text{m K}
$$

| Step | Input | Output |
|---|---|---|
| 1 | Thermal DN → radiance | $L_\lambda$ |
| 2 | Radiance → brightness temperature | $BT$ |
| 3 | NDVI → fractional vegetation → emissivity | $\varepsilon$ |
| 4 | Emissivity correction | **LST (°C)** |

</details>

<img src="https://capsule-render.vercel.app/api?type=rect&color=0:1d4e89,25:2a9d8f,50:ffd166,75:fb5607,100:d00000&height=4" width="100%"/>

## 🧮 Thermal toolbox

<table>
<tr>
<td width="50%" valign="top">

**Spectral indices**

| Index | Formula | Tells me |
|---|---|---|
| 🌿 NDVI | $\frac{NIR - Red}{NIR + Red}$ | Vegetation cooling |
| 🏢 NDBI | $\frac{SWIR_1 - NIR}{SWIR_1 + NIR}$ | Built-up surfaces |
| 💧 MNDWI | $\frac{Green - SWIR_1}{Green + SWIR_1}$ | Water bodies |
| 🔥 UTFVI | $\frac{T_s - T_{mean}}{T_s}$ | Thermal discomfort |

</td>
<td width="50%" valign="top">

**UTFVI ecological evaluation**

| UTFVI | UHI phenomenon | Ecology |
|---|---|---|
| 🟦 < 0 | None | Excellent |
| 🟩 0 – 0.005 | Weak | Good |
| 🟨 0.005 – 0.010 | Middle | Normal |
| 🟧 0.010 – 0.015 | Strong | Bad |
| 🟥 0.015 – 0.020 | Stronger | Worse |
| 🟪 > 0.020 | Strongest | Worst |

</td>
</tr>
</table>

<img src="https://capsule-render.vercel.app/api?type=rect&color=0:1d4e89,25:2a9d8f,50:ffd166,75:fb5607,100:d00000&height=4" width="100%"/>

## 🧰 Tech stack

<p align="center">
  <img src="https://skillicons.dev/icons?i=python,js,r,pytorch,tensorflow,sklearn,linux,git,vscode,latex&theme=dark&perline=10"/>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Google_Earth_Engine-4285F4?style=for-the-badge&logo=googleearth&logoColor=white"/>
  <img src="https://img.shields.io/badge/QGIS-589632?style=for-the-badge&logo=qgis&logoColor=white"/>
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
  <a href="mailto:YOUR_EMAIL"><img src="https://img.shields.io/badge/Email-D14836?style=for-the-badge&logo=gmail&logoColor=white"/></a>
  <a href="https://scholar.google.com/citations?user=YOUR_SCHOLAR_ID"><img src="https://img.shields.io/badge/Google_Scholar-4285F4?style=for-the-badge&logo=googlescholar&logoColor=white"/></a>
  <a href="https://orcid.org/YOUR_ORCID"><img src="https://img.shields.io/badge/ORCID-A6CE39?style=for-the-badge&logo=orcid&logoColor=white"/></a>
  <a href="https://www.researchgate.net/profile/YOUR_RG"><img src="https://img.shields.io/badge/ResearchGate-00CCBB?style=for-the-badge&logo=researchgate&logoColor=white"/></a>
  <a href="https://www.linkedin.com/in/YOUR_LINKEDIN"><img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white"/></a>
</p>

<div align="center">

*🌳 Every tree is a tiny air-conditioner. 🛰️ Every thermal pixel tells a story.*

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:1d4e89,35:2a9d8f,60:ffd166,80:fb5607,100:d00000&height=120&section=footer" width="100%"/>

</div>
