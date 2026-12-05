
# Global Airbnb Performance Dashboard

An interactive **Power BI dashboard** that shows how Airbnb listings grew, peaked and changed across 10 global cities, and how guests rate their stays. It covers the full life of the platform, from its introduction to the COVID-19 slowdown, and compares cities on listings, reviews, prices and ratings.

**Tools:** Power BI Desktop
**Dataset:** [add your data source here], 279,712 listings, 10 cities, 182.02K hosts, 144 property types, 5.37M reviews

---

## Dashboard preview

| Overview | Ratings |
|---|---|
| ![Overview](/images/Overview.png) | ![Ratings](/images/Rating.png) |

---

## What is in this repository

| File | Description |
|---|---|
| `[your file name].pbix` | The Power BI dashboard (2 pages) |
| `Insights.md` | Short summary of the insights found |
| `images/` | Dashboard screenshots |
| README.md | Project overview |

---

## Business questions

- How did Airbnb's listings grow over time, and when did growth slow down?
- Which room types and cities have the most listings and reviews?
- How do prices differ by room type?
- How do cities compare on guest ratings (accuracy, cleanliness, communication, value)?
- How many listings come from Super Hosts?

---

## Dashboard pages

**1. Overview**
- KPI cards: Listings (279,712), Cities (10), Hosts (182.02K), Property Types (144), Reviews (5.37M)
- Timeline of total and new listings by room type (private room, entire place, hotel room, shared room)
- Platform life stages marked on the chart: Introduction, Growth, Maturity, Decline, Reinvention and COVID-19
- A short written summary of the growth story, and a button that opens the Ratings page

**2. Ratings**
- Listings by city, split into Super Host and non-Super Host listings, with a cumulative % line
- Average price by room type
- Ratings by city for Accuracy, Cleanliness, Communication and Value, shown as a colour-coded table
- Buttons to switch between **Overall rating** and **Detailed rating**

---

## Key insights

- The dataset covers **279,712 listings** from **182.02K hosts** across **10 cities**, with **5.37M reviews**.
- New listings peaked in **2015**. Growth slowed in **2016 and 2017** (partly because of tighter local regulations), returned from **2018**, and was halted by **COVID-19**.
- **Entire places** are by far the most common listing type, followed by private rooms. Hotel rooms and shared rooms are a very small share.
- **Paris, New York City and Sydney** together account for almost half of all listings and 59% of reviews. Paris has the most listings and reviews of any city.
- Most listings in every city come from non-Super Hosts.
- Average price is highest for **hotel rooms ($800.21)**, then entire places ($673.35), shared rooms ($579.92) and private rooms ($462.44).
- Average ratings are high everywhere: **Communication 9.7** and Accuracy 9.6 are the best, while **Cleanliness and Value are lowest at 9.3**.
- **Mexico City** scores highest across all four rating types, and **Istanbul and Hong Kong** score lowest.

---

## Approach

1. Loaded the Airbnb listing, host, review and rating data into Power BI.
2. Built KPI cards for listings, cities, hosts, property types and reviews.
3. Built a timeline of listings by room type and marked the platform's life stages on it.
4. Built a ratings page comparing cities on listings, Super Host share, prices and rating scores.
5. Added buttons for navigation and for switching between overall and detailed ratings.

---

## Skills demonstrated

Power BI dashboard design, data visualization, data storytelling, KPI design, interactive navigation and business insight writing.

---

## How to open the dashboard

1. Download the `.pbix` file from this repository.
2. Open it in **Power BI Desktop** (free from Microsoft).
3. Use the buttons on each page to move around and change the ratings detail level.

---

## Author

**Omkar Ashok Jelugadekar**
[GitHub](https://github.com/Omkar-ln) | [LinkedIn](https://www.linkedin.com/in/omkarjelugadekar/)
