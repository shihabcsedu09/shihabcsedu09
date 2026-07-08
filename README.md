<div align="center">

<img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=600&size=22&pause=800&color=7AA2F7&center=true&vCenter=true&width=680&height=58&lines=%3E+visitor+detected...;%3E+ranking+70+repos+by+relevance+to+you...;%3E+cold-start+solved+%E2%9C%A8;%3E+here's+what+you+might+like+%E2%86%93" alt="recommender booting up" />

# `shihab.recommends(you)`

**A recommendation engine that happens to be a person.**
<br/>
<sub>Data Engineer @ Cefalo · builds the “you might also like” for a Nordic media group</sub>

<a href="https://twitter.com/shihabrahman09"><img src="https://img.shields.io/badge/X-@shihabrahman09-0f1117?style=flat-square&logo=x&logoColor=white" /></a>
<a href="mailto:shihab.csedu09@gmail.com"><img src="https://img.shields.io/badge/feedback-explicit_signal-EA4335?style=flat-square&logo=gmail&logoColor=white" /></a>
<img src="https://img.shields.io/badge/serving_from-Dhaka_·_UTC+6-2ea44f?style=flat-square&logo=googlemaps&logoColor=white" />
<img src="https://komarev.com/ghpvc/?username=shihabcsedu09&style=flat-square&color=7aa2f7&label=impressions" />

</div>

---

> [!TIP]
> You just triggered an **implicit signal** (you clicked). The model scored you as a `high-intent visitor` and generated the feed below. No cookies, no consent banner — just vibes and vectors.

## 🎬 Ranked for you

> `GET /recommendations?for=you&model=shihab-v4&freshness=high`

| # | recommended item | match | because… |
|:-:|:--|:--:|:--|
| 1 | **Recommendation Systems** — ranking, CF, freshness decay, cold-start | `98%` | you're literally inside one right now |
| 2 | **Data pipelines** — Airflow → BigQuery → Memorystore | `95%` | trending in your region (Nordic media) |
| 3 | **GCP + Terraform** — infra as code, cost-aware SQL | `91%` | frequently deployed together |
| 4 | **FastAPI & backend services** | `88%` | because you once liked microservices |
| 5 | **Java** — the origin story ☕ | `82%` | a classic. still holds up. |

<details>
<summary><b>🧠 why these? (expand the ranking explanation)</b></summary>

<br/>

```python
score = popularity(item) * affinity(you, item) * freshness(item)

# signals the model actually used on you:
#  ├─ recent work weighted higher  → data/recsys floats to the top
#  ├─ "opened profile" event        → strong intent, skip the cold-start prior
#  └─ dwell time on this section    → congrats, you're now training data 🙂
```

No black boxes here — I document my models. The reasons above are real interests,
the match scores are (lovingly) made up.

</details>

## 🧊 First time here? (cold-start fallback)

No history on you yet — so here's the popularity prior:

- 🎓 **CSE, University of Dhaka** — where `commit #1` compiled
- 💼 **Engineer @ Cefalo**, shipping personalization & data platforms for **DN Media Group (NHST)**
- 🧩 Started in **Java · Spring · microservices · cloud**, then fell for **data**
- 🕰️ On GitHub since **2012** and still deploying on Fridays (responsibly)

## ⚙️ Feature vector `x⃗`

<div align="center">

`languages` &nbsp;
![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![SQL](https://img.shields.io/badge/SQL-4479A1?style=flat-square&logo=postgresql&logoColor=white)
![Java](https://img.shields.io/badge/Java-ED8B00?style=flat-square&logo=openjdk&logoColor=white)
![JS](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=black)

`data & cloud` &nbsp;
![GCP](https://img.shields.io/badge/GCP-4285F4?style=flat-square&logo=googlecloud&logoColor=white)
![BigQuery](https://img.shields.io/badge/BigQuery-669DF6?style=flat-square&logo=googlebigquery&logoColor=white)
![dbt](https://img.shields.io/badge/dbt-FF694B?style=flat-square&logo=dbt&logoColor=white)
![Redis](https://img.shields.io/badge/Memorystore-DC382D?style=flat-square&logo=redis&logoColor=white)

`orchestration & serving` &nbsp;
![Airflow](https://img.shields.io/badge/Airflow-017CEE?style=flat-square&logo=apacheairflow&logoColor=white)
![Terraform](https://img.shields.io/badge/Terraform-7B42BC?style=flat-square&logo=terraform&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white)

</div>

## 🗺️ Training data `//` how the model learned

```text
2012  ● first commit
      │
Java ─┼─▶ Spring ─▶ Microservices ─▶ Cloud / Backend
      │
Data ─┼─▶ Airflow · BigQuery · dbt · GCP
      │
Rec  ─┴─▶ ranking · collaborative filtering · cold-start   ◀── you are here
```

## 📈 Online metrics `//` auto-refreshing, like a good model should

<div align="center">

<img height="160" src="https://github-readme-stats.vercel.app/api?username=shihabcsedu09&show_icons=true&count_private=true&hide_border=true&theme=tokyonight&icon_color=7aa2f7&title_color=7aa2f7" />
<img height="160" src="https://github-readme-stats.vercel.app/api/top-langs/?username=shihabcsedu09&layout=compact&langs_count=8&hide_border=true&theme=tokyonight&title_color=7aa2f7" />

<img src="https://github-readme-streak-stats.herokuapp.com/?user=shihabcsedu09&hide_border=true&theme=tokyonight&stroke=7aa2f7&ring=7aa2f7&fire=7aa2f7" />

</div>

---

<div align="center">

> [!NOTE]
> **Send feedback.** A `⭐` is a strong positive signal, a `follow` is even better, and an email is *explicit ground truth*. The model updates nightly.

<sub>`-- prod wisdom: the best recommendation is the one you didn't know you needed. (and always filter on the partition.)`</sub>

</div>
