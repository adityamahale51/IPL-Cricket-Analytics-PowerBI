# IPL Analysis (2008–2025) – Interactive Power BI Dashboard

![Power BI](https://img.shields.io/badge/BI-Power%20BI-yellow)
![Power Query](https://img.shields.io/badge/ETL-Power%20Query%20(M)-green)
![DAX](https://img.shields.io/badge/Analytics-DAX-blue)

## 1. Project Overview
An interactive **Power BI Business Intelligence dashboard** analyzing **18 seasons of the Indian Premier League (IPL 2008–2025)**. Designed with a dynamic season-selection engine, the report enables cricket analysts and fans to explore season champions, runner-up teams, tournament milestones, Orange & Purple Cap winners, boundary leaders, and complete team standings from a single unified view.

---

## 2. Tools & Techniques Used
- **Power Query (ETL & Data Preparation):**
  - Cleaned and merged ball-by-ball and match-level IPL datasets across seasons (2008–2025).
  - Standardized historical franchise names (e.g., mapping *Delhi Daredevils* to *Delhi Capitals* and *Kings XI Punjab* to *Punjab Kings*) for consistent multi-season tracking.
  - Integrated dynamic image URLs for team logos and player headshots.
- **Data Modeling:**
  - Built a relational Star Schema connecting `Matches`, `Deliveries`, `Teams`, and `Players` dimension tables via `Season` and `Team_ID` keys.
- **DAX (Data Analysis Expressions):**
  - Created dynamic measures for **Total Matches**, **Total 6s**, **Total 4s**, **Centuries (100s)**, **Half-Centuries (50s)**, and **Total Venues**.
  - Built top-performer ranking measures using `TOPN` and `CALCULATE` to dynamically display the **Season Winner**, **Runner-Up**, **Orange Cap Holder**, **Purple Cap Holder**, **Most Fours**, and **Most Sixes** leaders for any selected season.
  - Computed **Points Table** metrics (`Played`, `Won`, `Lost`, `No Result`, `Tie`, and `Total Points`).

---

## 3. Key Dashboard Features
- **Dynamic Season Slicer (2008–2025):** Selecting any season automatically updates team logos, champion/runner-up banners, player portraits, KPI cards, and the points table (e.g., *IPL 2008: Rajasthan Royals [Winner] vs. Chennai Super Kings [Runner-Up], 58 Matches, 623 Sixes, 1,703 Fours*).
- **Tournament KPI Strip:** Instant visibility into **Total 6s**, **Total 4s**, **Total Matches**, **Total Teams**, **Centuries**, **Half-Centuries**, and **Total Venues**.
- **Individual Award & Boundary Cards:** Dedicated visual cards with player photos and team affiliations for **Orange Cap**, **Purple Cap**, **Top Fours**, and **Top Sixes**.
- **Interactive Points Table:** Team-by-team standings with franchise logos, matches played (`Pld`), `Won`, `Lost`, `NR`, `Tie`, and `Total Points`.

---

## 4. Dashboard Preview
![IPL Analysis Dashboard](ipl_dashboard_preview.png)

---

## 5. Repository Structure
```text
IPL-Cricket-Analytics-PowerBI/
├── IPL_Analysis_2008_2025.pbix      # Interactive Power BI report
├── ipl_matches_and_deliveries.csv   # Cleaned IPL dataset (2008–2025)
├── ipl_dashboard_preview.png        # High-resolution dashboard screenshot
└── README.md                        # Project documentation
