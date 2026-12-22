<!-- Profile README · Pranjal Kumar Gogoi · upload this file AND uhi-banner.svg to the Pranjal-KGogoi repository -->

<div align="center">

<img src="./uhi-banner.svg" width="100%" alt="Thermal skyline showing the urban heat island temperature profile"/>

<a href="https://github.com/Pranjal-KGogoi">
  <img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=600&size=22&pause=900&color=FF8C42&center=true&vCenter=true&width=720&lines=Cities+are+islands+of+heat+%F0%9F%8F%99%EF%B8%8F%F0%9F%94%A5;I+measure+them+from+space+%F0%9F%9B%B0%EF%B8%8F;LST+%E2%80%A2+SUHII+%E2%80%A2+UTFVI+%E2%80%A2+LULC;Random+Forest+%2B+SHAP+%E2%80%A2+ConvLSTM+%E2%80%A2+WRF;From+thermal+pixels+to+heat+action+plans" alt="typing intro"/>
</a>

<p>
  <img src="https://img.shields.io/badge/🌡️_Urban_Heat_Island-researcher-e63946?style=for-the-badge&labelColor=1a1033"/>
  <img src="https://img.shields.io/badge/🛰️_Thermal_Remote_Sensing-Landsat_%7C_MODIS-fb5607?style=for-the-badge&labelColor=1a1033"/>
  <img src="https://img.shields.io/badge/🤖_GeoAI-ML_%2F_DL-ffb703?style=for-the-badge&labelColor=1a1033"/>
</p>
<p>
  <img src="https://img.shields.io/badge/IIT_Roorkee-Earth_Sciences-8B0000?style=flat-square"/>
  <img src="https://img.shields.io/badge/Study_period-2015–2025-2a9d8f?style=flat-square"/>
  <img src="https://img.shields.io/badge/Projections-2030_%7C_2050-1d4e89?style=flat-square"/>
  <img src="https://komarev.com/ghpvc/?username=Pranjal-KGogoi&style=flat-square&color=ff8c42&label=Profile+views"/>
</p>

</div>

<img src="https://capsule-render.vercel.app/api?type=rect&color=0:1d4e89,25:2a9d8f,50:ffd166,75:fb5607,100:d00000&height=4" width="100%"/>

## 🔥 Hi, I'm Pranjal

I'm a **Ph.D. scholar at IIT Roorkee** studying the **Urban Heat Island (UHI)**: why Indian cities run hotter than the countryside around them, what drives that heat, and how it will grow.
I work with **satellite thermal data**, **machine learning and deep learning**, and **urban climate models**, and I try to connect what the pixels show to the people living under them.

```yaml
researcher:  Pranjal Kumar Gogoi
lab:         Department of Earth Sciences, IIT Roorkee
supervisor:  Prof. Ajanta Goswami
question:    How do land-use change and urban form drive surface heat across India's climate zones?
cities:      [Jodhpur, Patna, Guwahati, Visakhapatnam, Pune]
period:      2015 → 2025   # projections to 2030 & 2050
home:        Duliajan, Assam 🍃
```

<img src="https://capsule-render.vercel.app/api?type=rect&color=0:1d4e89,25:2a9d8f,50:ffd166,75:fb5607,100:d00000&height=4" width="100%"/>

## 🏙️ What is an Urban Heat Island?

> Concrete, asphalt and dense buildings absorb sunlight and hold on to heat. Vegetation and water are replaced, so less heat is lost through evaporation, and traffic, air-conditioning and industry add waste heat.
> The result is a city that is measurably **hotter than its rural surroundings**, by day and especially by night.

From space, I measure it as the **Surface Urban Heat Island Intensity**:

$$
\text{SUHII} = \overline{LST}_{\text{urban}} - \overline{LST}_{\text{rural}}
$$

<details>
<summary><b>🛰️ How Land Surface Temperature is retrieved (click to expand)</b></summary>
<br>

From the Landsat 8/9 TIRS thermal band, brightness temperature $BT$ is corrected for surface emissivity $\varepsilon$ (estimated from NDVI):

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

## 🔬 Research pipeline

```mermaid
flowchart LR
    A["🛰️ Satellite data<br/>Landsat 8/9 · MODIS · Sentinel-2"]:::sat --> B["🌡️ LST retrieval<br/>Google Earth Engine"]:::hot
    A --> C["🗺️ LULC mapping<br/>2015 → 2025"]:::cool
    B --> D["🔥 SUHII & hotspots<br/>trends · patterns"]:::hot
    C --> D
    D --> E["🤖 Heat drivers<br/>Random Forest + SHAP"]:::ml
    D --> F["🔮 Future heat<br/>ConvLSTM → 2030 / 2050"]:::ml
    C --> G["🌀 Urban climate<br/>WRF · LULC scenarios"]:::cool
    D --> H["🧍 Heat stress<br/>UTFVI"]:::hot
    E --> I["🏛️ Heat action plans<br/>& policy"]:::policy
    F --> I
    G --> I
    H --> I

    classDef sat fill:#1d4e89,stroke:#4cc9f0,color:#ffffff
    classDef hot fill:#fb5607,stroke:#ffd166,color:#ffffff
    classDef cool fill:#2a9d8f,stroke:#9be7da,color:#ffffff
    classDef ml fill:#6a1b9a,stroke:#ce93d8,color:#ffffff
    classDef policy fill:#d00000,stroke:#ffd166,color:#ffffff
```

<table>
<tr>
<td width="33%" valign="top">

### 🌡️ Objective 1
**Heat from space + ML**

- SUHII trends & hotspots, 2015–2025
- LULC change detection
- Drivers with **RF + SHAP**
- **ConvLSTM** projections to 2030 / 2050

</td>
<td width="33%" valign="top">

### 🌀 Objective 2
**Modelling urban climate**

- **WRF** simulations
- LULC 2015 vs 2025 scenarios
- How land cover change alters urban heat

</td>
<td width="33%" valign="top">

### 🧍 Objective 3
**Heat & people**

- Thermal comfort via **UTFVI**
- Where people are most exposed
- Inputs for city **heat action plans**

</td>
</tr>
</table>

<img src="https://capsule-render.vercel.app/api?type=rect&color=0:1d4e89,25:2a9d8f,50:ffd166,75:fb5607,100:d00000&height=4" width="100%"/>

## 🗺️ Study cities: five climates, one question

| | City | Köppen climate | Why it matters for UHI |
|:-:|---|:-:|---|
| 🏜️ | **Jodhpur** | BWh · hot desert | Bare dry surroundings, so the city can even act as a daytime *cool* island |
| 🌾 | **Patna** | Cwa · humid subtropical | Dense, fast-growing city on the Gangetic plain |
| ⛰️ | **Guwahati** | Cwa · humid subtropical | Hills, wetlands and rapid expansion in the Northeast |
| 🌊 | **Visakhapatnam** | Aw · tropical savanna | Coastal city where sea breezes shape the heat |
| 🏞️ | **Pune** | Aw / BSh · tropical wet–dry | Plateau city with strong peri-urban growth |

<img src="https://capsule-render.vercel.app/api?type=rect&color=0:1d4e89,25:2a9d8f,50:ffd166,75:fb5607,100:d00000&height=4" width="100%"/>

## 🧮 My thermal toolbox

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
  <img src="https://img.shields.io/badge/SHAP-Explainable_AI-8A2BE2?style=for-the-badge"/>
  <img src="https://img.shields.io/badge/WRF-Urban_Modelling-1f6feb?style=for-the-badge"/>
  <img src="https://img.shields.io/badge/Jupyter-F37626?style=for-the-badge&logo=jupyter&logoColor=white"/>
</p>

**🛰️ Data I work with**

<p>
  <img src="https://img.shields.io/badge/Landsat_8%2F9-TIRS_·_OLI-d00000?style=flat-square"/>
  <img src="https://img.shields.io/badge/MODIS-MOD11_·_MYD11-fb5607?style=flat-square"/>
  <img src="https://img.shields.io/badge/Sentinel--2-MSI-ffb703?style=flat-square"/>
  <img src="https://img.shields.io/badge/ESA-WorldCover-2a9d8f?style=flat-square"/>
  <img src="https://img.shields.io/badge/SRTM-DEM-1d4e89?style=flat-square"/>
  <img src="https://img.shields.io/badge/ERA5-Reanalysis-6a1b9a?style=flat-square"/>
</p>

<img src="https://capsule-render.vercel.app/api?type=rect&color=0:1d4e89,25:2a9d8f,50:ffd166,75:fb5607,100:d00000&height=4" width="100%"/>

## 🚧 Currently heating up

- [x] Study design: 5 cities × 5 climates, 2015–2025
- [ ] 🌡️ GEE pipelines for LST, SUHII and LULC *(in progress)*
- [ ] 📄 Paper 1: **SUHII trends, LULC change & drivers (RF + SHAP)**, target April 2027
- [ ] 🔮 ConvLSTM forecasting of urban LST
- [ ] 🌀 WRF experiments on LULC-driven warming
- 🎓 Also guiding a bachelor's project on **ML-based LULC → LST → UTFVI prediction**

## 📌 Featured repositories

<!-- Swap these for your real repos once they are live -->
<p align="center">
  <a href="https://github.com/Pranjal-KGogoi/uhi-india-gee"><img src="https://github-readme-stats.vercel.app/api/pin/?username=Pranjal-KGogoi&repo=uhi-india-gee&theme=transparent&title_color=ff8c42&icon_color=ffd166&text_color=c9d1d9&hide_border=true"/></a>
  <a href="https://github.com/Pranjal-KGogoi/suhi-drivers-rf-shap"><img src="https://github-readme-stats.vercel.app/api/pin/?username=Pranjal-KGogoi&repo=suhi-drivers-rf-shap&theme=transparent&title_color=ff8c42&icon_color=ffd166&text_color=c9d1d9&hide_border=true"/></a>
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
