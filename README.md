<h1 align="center">Hi, I'm David Egbakou 👋</h1>

<p align="center">
  <b>ML Engineer in the making: forecasting, time series &amp; production ML systems</b><br>
  Engineering student in Data Science @ CY Tech · Work-study Data Scientist @ DHL
</p>

<p align="center">
  <a href="https://david-egbakou.netlify.app"><img src="https://img.shields.io/badge/Portfolio-000000?style=for-the-badge&logo=About.me&logoColor=white" alt="Portfolio"></a>
  <a href="https://linkedin.com/in/david-egbakou"><img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn"></a>
  <a href="mailto:davidegbakou@gmail.com"><img src="https://img.shields.io/badge/Email-EA4335?style=for-the-badge&logo=gmail&logoColor=white" alt="Email"></a>
</p>

---

### 🧭 About me

- 🎓 Engineering cycle in **Data Science** at **CY Tech** (France), after preparatory classes in Morocco
- 📦 Work-study at **DHL**, where I build forecasting systems that run in production
- 🔬 Researching **time series foundation models** and forecast reconciliation, and implementing **N-BEATS from scratch** in PyTorch
- 🎯 Looking for a **full-time role or an industrial PhD (CIFRE)** in Machine Learning, Forecasting or MLOps from **September 2027**
- 🌍 From Togo 🇹🇬, based in France 🇫🇷 · French / English

---

### 🏭 In production at DHL

| System | What it does | Result |
|---|---|---|
| **Forecast France** | Recursive volume forecasting for French operations | **WAPE 0.05**, in production |
| **Forecast Europe** | Hierarchical time-series forecasting across ~40 countries and ~800 agencies. DeepAR / Chronos-T5 stacked with gradient boosting | **WAPE 0.072** |

<sub>Built with Python, Dataiku, Snowflake and Power BI. Code is proprietary.</sub>

---

### 📄 Research

**Do Time Series Foundation Models Still Need Forecast Reconciliation?**<br>
A zero-shot evaluation on two hierarchies (Tourism and an M5 subsample). Two takeaways: using the median as a point forecast can badly bias aggregated totals, and once that bias is removed, post-hoc reconciliation shows no statistically established accuracy gain for the foundation models tested. It remains a cheap way to enforce coherence.<br>
[📑 Full study (PDF)](https://github.com/davekg8/tsfm-hierarchical-reconciliation/blob/main/paper/main.pdf) · [💻 Code](https://github.com/davekg8/tsfm-hierarchical-reconciliation)

---

### 🚀 Featured projects

| Project | Description | Stack |
|---|---|---|
| [**nbeats**](https://github.com/davekg8/nbeats) | A tested PyTorch implementation of N-BEATS for time-series forecasting *(in progress)* | PyTorch · pytest · nox |
| [**event-driven-ml-pipeline**](https://github.com/davekg8/event-driven-ml-pipeline) | Event-driven microservices: orders publish prediction requests to Kafka, an ML service returns purchase probabilities and scales horizontally (K instances, 6 partitions) | Python · Kafka · Docker · scikit-learn · Flask |
| [**svd-spark-mllib**](https://github.com/davekg8/svd-spark-mllib) | Distributed SVD with Spark MLlib: image compression and movie recommendation on MovieLens | PySpark · MLlib |
| [**Nim Q-Learning**](https://github.com/davekg8/ETUDE-ET-CONCEPTION-D-UN-ALGORITHME-DE-MACHINE-LEARNINGPOUR-LE-JEU-DE-NIM) | An RL agent that learns the game of Nim through self-play, compared with the known optimal strategy | Python · Q-Learning |
| [**transAudio**](https://github.com/davekg8/transAudio) | Live sermon translation for churches: one central server streams the translated audio to every listener's phone, so API cost stays fixed | Node.js · WebSockets · Gemini Live |
| [**HeartStream**](https://github.com/davekg8/HeartStream) | Real-time cardiac anomaly detection pipeline, built as an MLOps playground *(in progress)* | Python · CI/CD · APIs |
| [**mooscles**](https://github.com/davekg8/mooscles) | Fitness-challenge PWA used daily by my friends: weekly goals, scores and fines | React · TypeScript · Supabase · Netlify |

---

### 🛠️ Tech stack

**ML &amp; Data**
<br>
<img src="https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white">
<img src="https://img.shields.io/badge/PyTorch-EE4C2C?style=flat-square&logo=pytorch&logoColor=white">
<img src="https://img.shields.io/badge/scikit--learn-F7931E?style=flat-square&logo=scikitlearn&logoColor=white">
<img src="https://img.shields.io/badge/pandas-150458?style=flat-square&logo=pandas&logoColor=white">
<img src="https://img.shields.io/badge/Apache%20Spark-E25A1C?style=flat-square&logo=apachespark&logoColor=white">
<img src="https://img.shields.io/badge/SQL-4479A1?style=flat-square&logo=postgresql&logoColor=white">

**Data platforms &amp; BI**
<br>
<img src="https://img.shields.io/badge/Snowflake-29B5E8?style=flat-square&logo=snowflake&logoColor=white">
<img src="https://img.shields.io/badge/Dataiku-2AB1AC?style=flat-square&logoColor=white">
<img src="https://img.shields.io/badge/Power%20BI-F2C811?style=flat-square&logo=powerbi&logoColor=black">

**MLOps &amp; Engineering**
<br>
<img src="https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white">
<img src="https://img.shields.io/badge/Apache%20Kafka-231F20?style=flat-square&logo=apachekafka&logoColor=white">
<img src="https://img.shields.io/badge/GitHub%20Actions-2088FF?style=flat-square&logo=githubactions&logoColor=white">
<img src="https://img.shields.io/badge/Flask-000000?style=flat-square&logo=flask&logoColor=white">
<img src="https://img.shields.io/badge/Git-F05032?style=flat-square&logo=git&logoColor=white">

**Web**
<br>
<img src="https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white">
<img src="https://img.shields.io/badge/React-20232A?style=flat-square&logo=react&logoColor=61DAFB">
<img src="https://img.shields.io/badge/Node.js-339933?style=flat-square&logo=nodedotjs&logoColor=white">
<img src="https://img.shields.io/badge/Supabase-3FCF8E?style=flat-square&logo=supabase&logoColor=white">

---

### 📊 GitHub stats

<p align="center">
  <img height="165" src="https://github-readme-stats.vercel.app/api?username=davekg8&show_icons=true&hide_border=true&count_private=true" alt="GitHub stats">
  <img height="165" src="https://github-readme-stats.vercel.app/api/top-langs/?username=davekg8&layout=compact&hide_border=true" alt="Top languages">
</p>

<p align="center"><i>Forecast the next move. Build systems that hold up in production.</i></p>
