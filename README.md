<img width="1200" height="360" alt="uhi-banner" src="https://github.com/user-attachments/assets/1e0a09f4-ad62-48d1-972b-88c466b0ccad" />

<!<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 1200 360" width="1200" height="360" font-family="Segoe UI, Helvetica, Arial, sans-serif" xmlns:c2pa="http://c2pa.org/manifest">
  <defs>
    <linearGradient id="sky" x1="0" y1="0" x2="0" y2="1">
      <stop offset="0" stop-color="#070b1a"/>
      <stop offset="0.7" stop-color="#1a1033"/>
      <stop offset="1" stop-color="#3b1229"/>
    </linearGradient>
    <linearGradient id="hot" x1="0" y1="0" x2="0" y2="1">
      <stop offset="0" stop-color="#fff3b0"/>
      <stop offset="0.35" stop-color="#ffb703"/>
      <stop offset="0.7" stop-color="#fb5607"/>
      <stop offset="1" stop-color="#b5179e"/>
    </linearGradient>
    <linearGradient id="warm" x1="0" y1="0" x2="0" y2="1">
      <stop offset="0" stop-color="#ffb347"/>
      <stop offset="1" stop-color="#c2410c"/>
    </linearGradient>
    <linearGradient id="cool" x1="0" y1="0" x2="0" y2="1">
      <stop offset="0" stop-color="#4cc9f0"/>
      <stop offset="1" stop-color="#1d4e89"/>
    </linearGradient>
    <linearGradient id="name" x1="0" y1="0" x2="1" y2="0">
      <stop offset="0" stop-color="#ffd166"/>
      <stop offset="0.5" stop-color="#ff8c42"/>
      <stop offset="1" stop-color="#ff4d6d"/>
    </linearGradient>
    <linearGradient id="lst" x1="0" y1="0" x2="1" y2="0">
      <stop offset="0" stop-color="#1d4e89"/>
      <stop offset="0.25" stop-color="#2a9d8f"/>
      <stop offset="0.5" stop-color="#ffd166"/>
      <stop offset="0.75" stop-color="#fb5607"/>
      <stop offset="1" stop-color="#d00000"/>
    </linearGradient>
    <linearGradient id="ground" x1="0" y1="0" x2="1" y2="0">
      <stop offset="0" stop-color="#1d4e89"/>
      <stop offset="0.12" stop-color="#2a9d8f"/>
      <stop offset="0.2" stop-color="#f4a261"/>
      <stop offset="0.3" stop-color="#e63946"/>
      <stop offset="0.42" stop-color="#ffd166"/>
      <stop offset="0.52" stop-color="#e63946"/>
      <stop offset="0.555" stop-color="#2a9d8f"/>
      <stop offset="0.605" stop-color="#2a9d8f"/>
      <stop offset="0.64" stop-color="#e63946"/>
      <stop offset="0.7" stop-color="#ffd166"/>
      <stop offset="0.76" stop-color="#e63946"/>
      <stop offset="0.84" stop-color="#f4a261"/>
      <stop offset="0.92" stop-color="#2a9d8f"/>
      <stop offset="1" stop-color="#1d4e89"/>
    </linearGradient>
    <radialGradient id="glow" cx="0.5" cy="1" r="0.6">
      <stop offset="0" stop-color="#ff6b35" stop-opacity="0.45"/>
      <stop offset="1" stop-color="#ff6b35" stop-opacity="0"/>
    </radialGradient>
    <filter id="soft" x="-10%" y="-50%" width="120%" height="200%">
      <feGaussianBlur stdDeviation="2.5" result="b"/>
      <feMerge><feMergeNode in="b"/><feMergeNode in="SourceGraphic"/></feMerge>
    </filter>
  </defs>

  <!-- night sky -->
  <rect width="1200" height="360" fill="url(#sky)"/>
  <g fill="#ffffff" opacity="0.55">
    <circle cx="640" cy="30" r="1.2"/><circle cx="720" cy="62" r="0.9"/><circle cx="820" cy="24" r="1.1"/>
    <circle cx="880" cy="90" r="0.8"/><circle cx="700" cy="110" r="1"/><circle cx="1010" cy="120" r="0.9"/>
    <circle cx="590" cy="80" r="0.8"/><circle cx="930" cy="45" r="1.2"/><circle cx="1150" cy="140" r="0.8"/>
  </g>

  <!-- heat dome over the city -->
  <ellipse cx="625" cy="320" rx="420" ry="170" fill="url(#glow)">
    <animate attributeName="opacity" values="0.7;1;0.7" dur="4s" repeatCount="indefinite"/>
  </ellipse>

  <!-- title block -->
  <text x="50" y="66" font-size="40" font-weight="700" fill="url(#name)">Pranjal Kumar Gogoi</text>
  <text x="52" y="98" font-size="18" fill="#ffd6a5">Urban Heat Island  ·  Thermal Remote Sensing  ·  GeoAI</text>
  <text x="52" y="124" font-size="14" fill="#94a3b8">Ph.D. Scholar  ·  Department of Earth Sciences  ·  IIT Roorkee</text>

  <!-- LST legend -->
  <text x="960" y="40" font-size="12" fill="#cbd5e1">Land Surface Temperature</text>
  <rect x="960" y="48" width="200" height="10" rx="5" fill="url(#lst)"/>
  <text x="960" y="74" font-size="11" fill="#7dd3fc">cool</text>
  <text x="1160" y="74" font-size="11" fill="#ff8c69" text-anchor="end">hot</text>

  <!-- rural vegetation (left) -->
  <g fill="url(#cool)">
    <circle cx="40" cy="310" r="10"/><circle cx="70" cy="313" r="8"/><circle cx="110" cy="308" r="11"/>
    <circle cx="150" cy="312" r="9"/><circle cx="182" cy="314" r="7"/>
  </g>
  <!-- suburbs (left) -->
  <g fill="url(#warm)">
    <rect x="210" y="296" width="22" height="24"/><rect x="238" y="290" width="26" height="30"/>
    <rect x="270" y="298" width="20" height="22"/><rect x="296" y="286" width="24" height="34"/>
    <rect x="324" y="294" width="22" height="26"/>
  </g>
  <!-- downtown A -->
  <g fill="url(#hot)">
    <rect x="355" y="268" width="28" height="52"/><rect x="388" y="250" width="22" height="70"/>
    <rect x="414" y="238" width="30" height="82"/><rect x="448" y="256" width="24" height="64"/>
    <rect x="476" y="226" width="26" height="94"/><rect x="506" y="246" width="30" height="74"/>
    <rect x="540" y="232" width="22" height="88"/><rect x="566" y="252" width="28" height="68"/>
    <rect x="598" y="262" width="32" height="58"/>
  </g>
  <!-- urban park (cool island) -->
  <g fill="url(#cool)">
    <circle cx="660" cy="308" r="12"/><circle cx="686" cy="303" r="14"/>
    <circle cx="712" cy="308" r="12"/><circle cx="734" cy="310" r="9"/>
  </g>
  <!-- downtown B -->
  <g fill="url(#hot)">
    <rect x="748" y="246" width="26" height="74"/><rect x="778" y="234" width="22" height="86"/>
    <rect x="804" y="252" width="30" height="68"/><rect x="838" y="242" width="24" height="78"/>
    <rect x="866" y="260" width="28" height="60"/>
  </g>
  <!-- suburbs (right) -->
  <g fill="url(#warm)">
    <rect x="908" y="288" width="24" height="32"/><rect x="938" y="296" width="20" height="24"/>
    <rect x="962" y="284" width="26" height="36"/><rect x="994" y="294" width="22" height="26"/>
  </g>
  <!-- rural vegetation (right) -->
  <g fill="url(#cool)">
    <circle cx="1050" cy="313" r="8"/><circle cx="1080" cy="309" r="10"/><circle cx="1112" cy="305" r="12"/>
    <circle cx="1145" cy="311" r="9"/><circle cx="1176" cy="308" r="10"/>
  </g>

  <!-- rising heat shimmer -->
  <g fill="none" stroke="#ffb347" stroke-width="2" stroke-linecap="round">
    <path d="M440,226 q6,-8 0,-16 t0,-16 t0,-16" opacity="0">
      <animate attributeName="opacity" values="0;0.7;0" dur="3s" repeatCount="indefinite"/>
      <animateTransform attributeName="transform" type="translate" values="0,0;0,-24" dur="3s" repeatCount="indefinite"/>
    </path>
    <path d="M500,218 q6,-8 0,-16 t0,-16 t0,-16" opacity="0">
      <animate attributeName="opacity" values="0;0.7;0" dur="3s" begin="1s" repeatCount="indefinite"/>
      <animateTransform attributeName="transform" type="translate" values="0,0;0,-24" dur="3s" begin="1s" repeatCount="indefinite"/>
    </path>
    <path d="M555,224 q6,-8 0,-16 t0,-16 t0,-16" opacity="0">
      <animate attributeName="opacity" values="0;0.7;0" dur="3s" begin="2s" repeatCount="indefinite"/>
      <animateTransform attributeName="transform" type="translate" values="0,0;0,-24" dur="3s" begin="2s" repeatCount="indefinite"/>
    </path>
    <path d="M790,228 q6,-8 0,-16 t0,-16 t0,-16" opacity="0">
      <animate attributeName="opacity" values="0;0.7;0" dur="3s" begin="0.5s" repeatCount="indefinite"/>
      <animateTransform attributeName="transform" type="translate" values="0,0;0,-24" dur="3s" begin="0.5s" repeatCount="indefinite"/>
    </path>
    <path d="M850,236 q6,-8 0,-16 t0,-16 t0,-16" opacity="0">
      <animate attributeName="opacity" values="0;0.7;0" dur="3s" begin="1.5s" repeatCount="indefinite"/>
      <animateTransform attributeName="transform" type="translate" values="0,0;0,-24" dur="3s" begin="1.5s" repeatCount="indefinite"/>
    </path>
  </g>

  <!-- classic UHI temperature profile -->
  <line x1="480" y1="162" x2="1185" y2="162" stroke="#ffffff" stroke-opacity="0.18" stroke-dasharray="4 6"/>
  <line x1="40" y1="236" x2="1185" y2="236" stroke="#ffffff" stroke-opacity="0.12" stroke-dasharray="4 6"/>
  <path stroke-dasharray="1500" stroke-dashoffset="0"
        d="M40,236 C120,236 220,226 320,206 C380,194 420,166 480,162 C540,158 600,160 640,180 C665,194 680,200 695,200 C715,200 730,190 760,170 C800,160 860,164 890,176 C940,196 980,210 1040,226 C1090,234 1130,236 1170,236"
        fill="none" stroke="#ffffff" stroke-width="3" stroke-linecap="round" filter="url(#soft)">
    <animate attributeName="stroke-dashoffset" from="1500" to="0" dur="3s" fill="freeze"/>
  </path>
  <!-- SUHII arrow -->
  <g stroke="#ffd166" stroke-width="2" fill="#ffd166">
    <line x1="1185" y1="168" x2="1185" y2="230"/>
    <path d="M1185,162 l-5,8 h10 z" stroke="none"/>
    <path d="M1185,236 l-5,-8 h10 z" stroke="none"/>
  </g>
  <text x="1174" y="204" font-size="13" font-weight="600" fill="#ffd166" text-anchor="end">ΔT = SUHII</text>

  <!-- thermal ground strip -->
  <rect x="0" y="320" width="1200" height="12" fill="url(#ground)"/>
  <rect x="0" y="332" width="1200" height="28" fill="#070b1a"/>
  <g font-size="12" fill="#cbd5e1" text-anchor="middle">
    <text x="100" y="351">Rural</text>
    <text x="278" y="351">Suburban</text>
    <text x="492" y="351">Downtown</text>
    <text x="697" y="351" fill="#7dd3fc">Park</text>
    <text x="820" y="351">Downtown</text>
    <text x="962" y="351">Suburban</text>
    <text x="1110" y="351">Rural</text>
  </g>
<metadata><c2pa:manifest>AAAWgmp1bWIAAAAeanVtZGMycGEAEQAQgAAAqgA4m3EDYzJwYQAAABZcanVtYgAAAEdqdW1kYzJtYQARABCAAACqADibcQN1cm46YzJwYTo2NmYxYzk5MC03NmM3LTQ4NDgtOTkzZC1kYmZhNjM3ZDQ0MjMAAAADl2p1bWIAAAApanVtZGMyYXMAEQAQgAAAqgA4m3EDYzJwYS5hc3NlcnRpb25zAAAAALxqdW1iAAAARGp1bWRjYm9yABEAEIAAAKoAOJtxE2MycGEuaW5ncmVkaWVudC52MwAAAAAYYzJzaJ7FtXJatkdqfoCnRDwuO6wAAABwY2JvcqNpZGM6Zm9ybWF0bWltYWdlL3N2Zyt4bWxqaW5zdGFuY2VJRHgseG1wOmlpZDo5MjhlMjQ3Ni00YzZmLTRmZTQtOTI4Zi0xYjJlZTgzMWFlZWZscmVsYXRpb25zaGlwaHBhcmVudE9mAAAB4mp1bWIAAABBanVtZGNib3IAEQAQgAAAqgA4m3ETYzJwYS5hY3Rpb25zLnYyAAAAABhjMnNoaxHjOIbG6+QtFavMQZVHwQAAAZljYm9yomdhY3Rpb25zgqJmYWN0aW9ua2MycGEub3BlbmVkanBhcmFtZXRlcnOha2luZ3JlZGllbnRzgaJjdXJseC1zZWxmI2p1bWJmPWMycGEuYXNzZXJ0aW9ucy9jMnBhLmluZ3JlZGllbnQudjNkaGFzaFgggaP041Qpww5C+lM6clEYsIuDwB0uAgQxI+XEhwyhly6kZmFjdGlvbngdY29tLmFudGhyb3BpYy5jbGF1ZGUucHJvdmlkZWRqcGFyYW1ldGVyc6F4H2NvbS5hbnRocm9waWMub3JpZ2luLWNvbmZpZGVuY2VndW5rbm93bmtkZXNjcmlwdGlvbnhmQ2xhdWRlIHByb3ZpZGVkIHRoaXMgZmlsZSBhdCB0aGUgcmVxdWVzdCBvZiBhIHVzZXIgYW5kIG1heSBoYXZlIGNyZWF0ZWQgb3IgbW9kaWZpZWQgdGhlIGZpbGUgY29udGVudHMubXNvZnR3YXJlQWdlbnShZG5hbWVmQ2xhdWRlcmFsbEFjdGlvbnNJbmNsdWRlZPUAAADIanVtYgAAAEBqdW1kY2JvcgARABCAAACqADibcRNjMnBhLmhhc2guZGF0YQAAAAAYYzJzaAepcCIdForB1QMauL79mDAAAACAY2JvcqVjYWxnZnNoYTI1NmNwYWRMAAAAAAAAAAAAAAAAZGhhc2hYIN788K6CA3aQsDDoLCgmLOWG5SDXU3+tQNVLYRjSeZVKZG5hbWVuanVtYmYgbWFuaWZlc3RqZXhjbHVzaW9uc4GiZXN0YXJ0GSTgZmxlbmd0aBkeBAAAAj5qdW1iAAAAJ2p1bWRjMmNsABEAEIAAAKoAOJtxA2MycGEuY2xhaW0udjIAAAACD2Nib3KlY2FsZ2ZzaGEyNTZpc2lnbmF0dXJleE1zZWxmI2p1bWJmPS9jMnBhL3VybjpjMnBhOjY2ZjFjOTkwLTc2YzctNDg0OC05OTNkLWRiZmE2MzdkNDQyMy9jMnBhLnNpZ25hdHVyZWppbnN0YW5jZUlEeCx4bXA6aWlkOmIzNTY1NTAyLTZjNTYtNDc1ZC04ZDE4LTUzMDdhODY2OGUwZHJjcmVhdGVkX2Fzc2VydGlvbnODomN1cmx4LXNlbGYjanVtYmY9YzJwYS5hc3NlcnRpb25zL2MycGEuaW5ncmVkaWVudC52M2RoYXNoWCCBo/TjVCnDDkL6UzpyURiwi4PAHS4CBDEj5cSHDKGXLqJjdXJseCpzZWxmI2p1bWJmPWMycGEuYXNzZXJ0aW9ucy9jMnBhLmFjdGlvbnMudjJkaGFzaFggfNnb2yGoXORoGzVmbAb7KEM5rV6Fm4wbTiCOh+fpSfuiY3VybHgpc2VsZiNqdW1iZj1jMnBhLmFzc2VydGlvbnMvYzJwYS5oYXNoLmRhdGFkaGFzaFggva4r8P+jVUjp+5TjF/Cwb2hWOJzf9G8rw9MM0qg5T/l0Y2xhaW1fZ2VuZXJhdG9yX2luZm+jZG5hbWVvQW50aHJvcGljIEZpbGVzZ3ZlcnNpb25lMS4wLjBrc3BlY1ZlcnNpb25lMi40LjAAABA4anVtYgAAAChqdW1kYzJjcwARABCAAACqADibcQNjMnBhLnNpZ25hdHVyZQAAABAIY2JvctKEWQISogEmGCFZAgowggIGMIIBjaADAgECAhRA5aAK7sI50L64g/oGQgU9Z1UTADAKBggqhkjOPQQDAzBJMRcwFQYDVQQKEw5BbnRocm9waWMsIFBCQzEuMCwGA1UEAxMlQW50aHJvcGljIENvbnRlbnQgQ3JlZGVudGlhbHMgUm9vdCBDQTAeFw0yNjA4MDcxODQzNTZaFw0yODA4MDYxOTQzNTZaMEQxFzAVBgNVBAoTDkFudGhyb3BpYywgUEJDMSkwJwYDVQQDEyBBbnRocm9waWMgQ2xhdWRlIENvbnRlbnQgU2lnbmluZzBZMBMGByqGSM49AgEGCCqGSM49AwEHA0IABJh6CmvLUBgFFNU0vUKlOVtE6djd17L5SuwX0LemFisBM3dkd/3cyjxFA3Qo5S46fX0/ihY0VZ7mfb9KF703t5OjWDBWMA4GA1UdDwEB/wQEAwIHgDAVBgNVHSUEDjAMBgorBgEEAYPoXgIBMAwGA1UdEwEB/wQCMAAwHwYDVR0jBBgwFoAUzlHiBIFOZFsj+OPEz5o+nMHXXMIwCgYIKoZIzj0EAwMDZwAwZAIwMXMdFJ4BetLLVY7ORuE9noqbbAZOZn/aArXyTwFAZfKrPzxF2vPoJNf1+UCdg1XGAjBwX1zd9WGqYkqmL5SFqw1QySjr1zJfpJM9+1rdDwSPLMOPOjKuiXjoU/pUUeG9RwmhY3BhZFkNngAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAPZYQDZiQJu1wfEDQDzPYoBNmEqXydux1m9DDsIZ8kWOO/OTcT9jfzveNkZkPuKnzsnelXp3tpRfspvfK/jMcTcwNPM=</c2pa:manifest></metadata></svg>
-- Profile README · Pranjal Kumar Gogoi · keep uhi-banner.svg next to this file in the Pranjal-KGogoi repository -->

<div align="center">

<img src="./uhi-banner.svg" width="100%" alt="Thermal skyline showing the urban heat island temperature profile"/>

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
