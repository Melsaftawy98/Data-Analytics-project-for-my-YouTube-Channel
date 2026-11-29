# Data-Analytics-project-for-my-YouTube-Channel

# YouTube Channel Performance & Content Strategy Analytics

An end-to-end data analytics portfolio project analyzing multi-year YouTube creator performance data (**178.8K+ total views**, **2,287+ watch hours**, and **979.8K+ impressions**) to uncover content retention patterns, subscriber conversion drivers, and thumbnail CTR opportunities across gaming niches and video formats.

![Dashboard Overview](images/dashboard_overview.png)
*(Replace with a screenshot of your main Power BI dashboard)*

---

## Project Objectives
* **Diagnose Growth Drivers:** Identify which content niches (*Team Fortress 2*, *Genshin Impact*, *SFM Animations*, *Variety*) generate the highest subscriber conversion vs. top-of-funnel impressions.
* **Evaluate Format Trade-offs:** Compare **YouTube Shorts** against **Long-form videos** across Click-Through Rate (CTR) and Average Percentage Viewed.
* **Optimize Content Hooks:** Use keyword frequency and view-weighted title analysis to pinpoint high-performing topics and title structures.

---

## Tech Stack & Workflow
* **Data Extraction:** YouTube Studio Advanced Mode (Video-level CSV export)
* **Data Cleaning & Feature Engineering:** Python (`pandas`, `numpy`) in Google Colab
* **Business Intelligence & Visualization:** Microsoft Power BI Desktop (DAX, Power Query, Custom Word Cloud visual)

---

## Data Pipeline & Feature Engineering (`Python`)
Raw YouTube Studio exports contain summary rows, unpublished/unlisted test clips, and mixed content eras. In Google Colab, I built a reproducible ETL script (`youtube_cleaning.ipynb`) to:
1. **Sanitize & Filter:** Removed summary rows, standardized column headers, and flagged unpublished/unlisted clips (`Publish_Date` null check) so raw project exports do not skew public KPIs.
2. **Format Classification:** Engineered a `Format` dimension distinguishing modern **YouTube Shorts** (`#shorts` tag or `<=60s` post-2021), **Legacy Clips (`<=60s`)**, and **Long-form** videos.
3. **NLP Keyword Niche Tagging:** Classified titles into distinct content categories (*Team Fortress 2*, *Genshin Impact*, *Animation / SFM*, *Corpse Party*, *Minecraft*, *Unturned*, and *Variety*).
4. **Custom KPI Engineering:** Calculated **Subscribers Gained per 1K Views** and **Views per 1K Impressions**, alongside weighted DAX measures in Power BI (`Weighted CTR %`) to prevent low-view outliers from distorting channel averages.

---

## Key Analytical Insights
* **Legacy Niche Loyalty vs. Modern Reach:** *Team Fortress 2* comedy and montage videos drove the channel's highest subscriber conversion—led by *"Meet the BAD demoman"* (**25,307 views**, **45 subscribers gained**, **9.21% CTR**) and *"DKD destroys a trash talker #5"* (**4,520 views**, **37 subscribers gained**).
* **High Top-of-Funnel Reach in Genshin Endgame Content:** *Genshin Impact* Spiral Abyss and Stygian Onslaught guides generated substantial impression volume (e.g., **50.5K** and **45.3K** impressions on top clears), presenting a high-leverage opportunity to boost total views through thumbnail A/B testing.
* **Shorts Looping Retention vs. Thumbnail CTR:** YouTube Shorts consistently achieved **100%–280%+ Average Percentage Viewed** due to replay loops, while exhibiting lower thumbnail CTRs because discovery occurs primarily via the Shorts feed rather than browse thumbnails.

---

## Dashboard Features (`Power BI`)
* **Interactive Filter Sidebar:** Slice dynamically by **Content Niche**, **Video Format** (*Long-form*, *Short*, *Legacy Clip*), and **Publish Year**.
* **Executive KPI Cards:** Tracks Total Views, Watch Time (Hours), Net Subscribers, and Impression-Weighted CTR %.
* **Title Keyword Word Cloud:** Visualizes top-performing title hooks weighted by total views.
* **Multi-Page Deep Dive:** Includes performance breakdowns across content eras, video duration buckets, and CTR-vs-retention quadrant comparisons.

![Filtered Niche View](images/dashboard_filtered.png)
*(Optional: Add a second screenshot showing the dashboard filtered to a specific game niche)*

---

## Repository Structure
```text
├── data/
│   └── youtube_cleaned_for_powerbi.csv   # Cleaned & feature-engineered dataset
├── notebooks/
│   └── youtube_cleaning.ipynb            # Google Colab Python ETL script
├── dashboard/
│   └── youtube_analytics.pbix            # Interactive Power BI report file
├── images/
│   ├── dashboard_overview.png            # Main dashboard screenshot
│   └── dashboard_filtered.png            # Filtered view screenshot
└── README.md
```

---

## Actionable Recommendations
1. **A/B Test Thumbnails on High-Impression Guides:** Focus thumbnail redesigns on *Genshin Impact* endgame clears receiving 10K+ impressions with sub-4% CTR to convert existing browse reach into clicks.
2. **Bridge Shorts & Long-Form Funnels:** Pair high-retention Shorts clips (120%+ viewed) with related long-form guides using YouTube's "Related Video" link to convert passive Shorts viewers into long-term subscribers.
3. **Double Down on Proven Title Hooks:** Replicate high-performing title structures (*"No Meta / Solo Clear"*, character nuke showcases, and comedic highlight montages) identified in the view-weighted Word Cloud.
