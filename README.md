# Hi, I'm Juan Ignacio Pintos Elso

**Software Engineer & Data Scientist** · Buenos Aires, Argentina · Open to remote roles

I build data pipelines, statistical models and the products on top of them: live election projections, composite indices, survey analysis and cloud document-processing systems. Background in applied economics and political science, so I care about what the numbers actually mean.

[![LinkedIn](https://img.shields.io/badge/LinkedIn-0A66C2?style=flat&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/juan-ignacio-pintos-elso)
[![Email](https://img.shields.io/badge/Email-EA4335?style=flat&logo=gmail&logoColor=white)](mailto:juanpintoselso33@gmail.com)

## Now

- **Software Developer @ Samu Legal Technology:** serverless document-processing and semantic-search platform for a US law firm (AWS, TypeScript, RAG).
- **Data Scientist & Data Engineer @ [Fundación CiGob](https://monitor.cigob.org/):** daily pipeline of 40+ official-data collectors, composite indices with Monte Carlo robustness and a weighted poll aggregator.
- **Data partner @ El Observador (Uruguay):** surveys, census microdata and interactive widgets behind 19 published stories.
- **Master's thesis (UBA):** causal impact of Uruguay's SUCIVE vehicle-tax coordination (DiD + event study, 19 departments, 1990–2023).

## Live dashboards

Models that run on election night and update as official results come in.

<table>
  <tr>
    <td width="50%" valign="top">
      <a href="https://juanpintoselso33.github.io/espana-2026-proyeccion/"><img src="assets/espana.png" alt="Spain 2026 live projection"/></a><br/>
      <b><a href="https://github.com/Juanpintoselso33/espana-2026-proyeccion">Spain 2026 general election</a></b><br/>
      Municipality-level ecological regression (NNLS), bootstrap and d'Hondt in 52 constituencies.
    </td>
    <td width="50%" valign="top">
      <a href="https://juanpintoselso33.github.io/midterms-2026-proyeccion/"><img src="assets/midterms.png" alt="US midterms 2026 live projection"/></a><br/>
      <b><a href="https://github.com/Juanpintoselso33/midterms-2026-proyeccion">US midterms 2026</a></b><br/>
      Senate, House and governors in 50 states: hierarchical logit with correlated national/state errors.
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <a href="https://juanpintoselso33.github.io/brasil-2026-proyeccion/"><img src="assets/brasil.png" alt="Brazil 2026 runoff live projection"/></a><br/>
      <b><a href="https://github.com/Juanpintoselso33/brasil-2026-proyeccion">Brazil 2026 presidential runoff</a></b><br/>
      Projected shares, win probability and municipality map, updated from the official count.
    </td>
    <td width="50%" valign="top">
      <a href="https://bps-2026-proyeccion.vercel.app"><img src="assets/bps.png" alt="Uruguay BPS 2026 live projection"/></a><br/>
      <b><a href="https://github.com/Juanpintoselso33/bps-2026-proyeccion">Uruguay BPS 2026</a></b><br/>
      Stratified ratio estimator (quick count) by department, with cluster-sampling uncertainty.
    </td>
  </tr>
</table>

## Featured projects

| Project | What it is | Stack |
|---|---|---|
| [Uruguay Electoral Map](https://github.com/Juanpintoselso33/uruguay-electoral-map) · [live](https://uruguay-electoral-map.vercel.app) | 19 departments + national view, 14 elections (2014–2025) down to circuit level, list-by-list results | Vue, TypeScript, GeoJSON |
| [Bayesian ecological inference, Uruguay 2024](https://github.com/Juanpintoselso33/ecological-inference-uruguay-2024) | Vote transfers between the 2024 rounds: King's EI in PyMC over 7,271 circuits, with sensitivity analysis | Python, PyMC |
| [CiGob economic and political monitor](https://github.com/Juanpintoselso33/cigob-informe-coyuntura) · [live](https://monitor.cigob.org/) | Daily data pipeline, composite indices and public report site | Python, GitHub Actions, Astro |
| [Uruguay 2025 departmental elections](https://github.com/Juanpintoselso33/departamentales-2025) | Real-time processing of Electoral Court data on election night | Python |

## Published work

- **Thesis:** B.A. in Political Science, UDELAR ([published](https://colibri.udelar.edu.uy/jspui/handle/20.500.12008/43989)).
- **El Observador:** data analysis behind 19 stories (2025–2026), for example:
  - [Mental-health hospital admissions up 30% after the pandemic](https://www.elobservador.com.uy/nacional/un-deterioro-no-tan-silencioso-las-internaciones-salud-mental-suben-30-la-pandemia-n6026391) (12 years of hospital discharge records, 4.07M rows)
  - [The country running out of children: every neighborhood and town](https://www.elobservador.com.uy/nacional/el-pais-que-se-queda-ninos-mira-como-cambia-tu-barrio-tu-localidad-y-conoce-los-26-pueblos-pequenos-n6048586) (1996, 2011 and 2023 census microdata)
  - [Where private-school students live in Montevideo](https://www.elobservador.com.uy/nacional/donde-viven-los-estudiantes-que-van-colegios-privados-el-mapa-mas-detallado-y-las-manzanas-montevideo-donde-casi-no-se-ven-tunicas-blancas-n6057017) (block-level census map)
  - [Cost of living or security? What Uruguayans see as the main problem](https://www.elobservador.com.uy/nacional/para-los-uruguayos-el-costo-vida-es-su-principal-problema-pero-situan-la-seguridad-como-el-primer-problema-del-pais-segun-encuesta-el-observador-y-academicos-udelar-n6036871) (national survey with UDELAR academics)

## Tech stack

- **Languages:** Python · TypeScript · SQL · JavaScript
- **Data & stats:** pandas · NumPy · SciPy · statsmodels · scikit-learn · PyMC · survey weighting · causal inference
- **Cloud & backend:** AWS (CDK, Lambda, Step Functions, Aurora, Cognito) · GitHub Actions · Vercel
- **AI:** RAG · vector search · Claude and OpenAI APIs
- **Frontend & viz:** React · Next.js · Vue · Leaflet · Chart.js · Astro

<sub>Guitar · Club Nacional · Pink Floyd · grand strategy games</sub>
