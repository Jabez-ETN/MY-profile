<!-- DYNAMIC HEADER -->
<p align="center">
  <img src="https://capsule-render.vercel.app/api?type=wave&color=078930&height=300&section=header&text=Jabez%20Tech%20👋&fontSize=65&animation=fadeIn&fontAlignY=38&desc=Software%20Engineering%20%26%20Technology%20Services%20%7C%20Addis%20Ababa,%20Ethiopia%20🇪🇹&descAlignY=51&descAlign=62" alt="Header Banner"/>
</p>

<div align="center">
  <a href="https://www.linkedin.com/in/yabets-abebe-53866136a" target="_blank">
    <img src="https://img.shields.io/badge/LinkedIn-0077B5?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn"/>
  </a>
  <a href="https://t.me/ethiominore" target="_blank">
    <img src="https://img.shields.io/badge/Telegram-2CA5E0?style=for-the-badge&logo=telegram&logoColor=white" alt="Telegram"/>
  </a>
  <a href="mailto:yabetsabebe544@gmail.com">
    <img src="https://img.shields.io/badge/Gmail-D14836?style=for-the-badge&logo=gmail&logoColor=white" alt="Gmail"/>
  </a>
</div>

---

### <p align="center">🚀 About Jabez Tech</p>

<table>
  <tr>
    <td valign="top">
      <b>Jabez Tech</b> is a solo-founded technology services studio delivering end-to-end software development and engineering solutions for client projects. Built on clean architecture, strong security practices, and reliable delivery, we transform complex business problems into scalable digital products.
      <br/><br/>
      - 💻 <b>Web Applications:</b> Modern, responsive client web interfaces engineered with TypeScript.
      <br/>
      - ⚙️ <b>Backend & APIs:</b> High-performance REST/GraphQL backend systems built with Python & TypeScript.
      <br/>
      - 📱 <b>Mobile Apps:</b> Native iOS mobile applications crafted in Swift.
      <br/>
      - 🤖 <b>Machine Learning:</b> Applied ML models, intelligence pipelines, and data integration solutions.
      <br/>
      - 👯 <b>Open Source & Community:</b> Active contributor to the <b>ETN ecosystem</b> <a href="https://github.com/Jabez-ETN"><img src="https://raw.githubusercontent.com/Jabez-ETN/Jabez-ETN/main/assets/etn_coin.jpg" width="22" alt="ETN Coin"/></a>.
    </td>
    <td width="30%" align="center">
      <img src="https://raw.githubusercontent.com/Jabez-ETN/Jabez-ETN/main/assets/jebena.jpg" alt="Ethiopian Jebena" width="180"/>
    </td>
  </tr>
</table>

---

### <p align="center">🛠️ Core Tech Arsenal</p>

<p align="center">
  <em>The core technologies powering Jabez Tech's client delivery across web, backend, mobile, and ML:</em>
  <br/><br/>
  
  <a href="https://skillicons.dev">
    <!-- Updated skill icons to explicitly feature TypeScript, Python, Swift, React, Node, FastAPI, Postgres, Docker, etc. -->
    <img src="https://skillicons.dev/icons?i=ts,python,swift&perline=3" alt="Core Languages"/>
    <img src="https://skillicons.dev/icons?i=react,nodejs,fastapi&perline=3" alt="Web & Backend Frameworks"/>
    <img src="https://skillicons.dev/icons?i=postgres,redis,docker&perline=3" alt="Database & Infrastructure"/>
    <img src="https://skillicons.dev/icons?i=git,github,nginx&perline=3" alt="DevOps & Tools"/>
  </a>
</p>

---

### <p align="center">📊 GitHub Activity & Metrics</p>

<p align="center">
  <img src="https://github-readme-stats.vercel.app/api?username=Jabez-ETN&show_icons=true&theme=tokyonight&hide_border=true&include_all_commits=true&count_private=true" alt="Jabez Tech GitHub Stats" />
  <br/>
  <img src="https://github-readme-streak-stats.herokuapp.com/?user=Jabez-ETN&theme=tokyonight&hide_border=true" alt="Jabez Tech Streak" />
  <br/>
  <img src="https://github-readme-stats.vercel.app/api/top-langs/?username=Jabez-ETN&layout=compact&theme=tokyonight&hide_border=true" alt="Top Languages" />
</p>

<p align="center">
  <img src="https://raw.githubusercontent.com/Jabez-ETN/Jabez-ETN/main/dist/github-contribution-grid-snake.svg" alt="snake">
</p>

<!-- FOOTER -->
<p align="center">
  <img src="https://capsule-render.vercel.app/api?type=waving&color=078930&height=150&section=footer" alt="Footer Banner"/>
</p>

---
<!-- 
======================================================================
=       CREATE A FILE AT .github/workflows/main.yml AND PASTE THIS:   =
======================================================================
-->
```yml
# .github/workflows/main.yml
name: Generate Snake Animation

on:
  schedule:
    # Runs every 6 hours
    - cron: "0 */6 * * *"
  workflow_dispatch:

jobs:
  build:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v2
      - uses: Platane/snk@v3
        with:
          github_user_name: ${{ github.repository_owner }}
          outputs: |
            dist/github-contribution-grid-snake.svg
            dist/github-contribution-grid-snake-dark.svg?palette=github-dark
        env:
          GITHUB_TOKEN: ${{ secrets.GITHUB_TOKEN }}
      - uses: crazy-max/ghaction-github-pages@v3
        with:
          target_branch: main
          build_dir: dist
        env:
          GITHUB_TOKEN: ${{ secrets.GITHUB_TOKEN }}
