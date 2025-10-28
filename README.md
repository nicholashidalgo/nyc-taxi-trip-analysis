# NYC Taxi Trip Analysis

This project analyzes NYC Yellow Taxi trip data to demonstrate **data cleaning, exploratory analysis, feature engineering, and business insights**.  
It highlights the ability to work with messy real‑world data, engineer meaningful features, and communicate findings in a recruiter‑ready format.

---

## 1. Data Cleaning
- Standardized column names (lowercase, underscores).
- Converted pickup/dropoff times to datetime.
- Removed duplicates and validated schema (18 columns).
- Confirmed no missing values (except `congestion_surcharge`, which was dropped).

---

## 2. Exploratory Data Analysis (EDA)

### Trip Distance Distribution
Most trips are short: the median is ~2 miles, with 75% under 3.6 miles.  
Outliers up to 50+ miles likely represent airport runs or edge cases.

![Trip Distance Histogram](images/trip_distance.png)

### Fare Amount Distribution
Median fare is ~$8, with most trips under $15.  
A long tail exists up to $200, which may include airport or negotiated fares.

![Fare Amount Histogram](images/fare_amount.png)

### Tip Amount Distribution
Tips cluster at low values, but average ~18% of fare.  
This suggests variability in customer tipping behavior.

![Tip Amount Histogram](images/tip_amount.png)

### Payment Type Breakdown
Credit cards dominate (~70%), followed by cash.  
This highlights strong digital adoption but continued relevance of cash.

![Payment Type Bar Chart](images/payment_type.png)

---

## 3. Feature Engineering
- **trip_duration**: minutes between pickup and dropoff.  
- **fare_per_mile**: fare normalized by distance.  
- **tip_percentage**: tip relative to fare.  

These features provide business‑friendly metrics for modeling and insights.

---

## 4. Insights
- NYC taxi rides are dominated by short, low‑fare trips.  
- Credit cards are the primary payment method, with cash still relevant.  
- Tips average ~18% but vary widely, offering potential for customer behavior modeling.  

---

## 5. Next Steps

### Predictive Modeling
- **Goal**: Estimate taxi fares in advance to support pricing transparency and customer trust.  
- **Action**: Build a regression model using trip distance, duration, passenger count, and rate code as predictors.  

### Customer Segmentation
- **Goal**: Identify common trip patterns (short urban hops, airport runs, long‑distance rides).  
- **Action**: Apply clustering (e.g., K‑Means) on trip distance, duration, and pickup/dropoff zones.  

### Behavioral Insights
- **Goal**: Understand tipping behavior to inform driver training and incentive programs.  
- **Action**: Compare tip percentages across vendors, payment types, and rate codes.  

### Operational Optimization
- **Goal**: Highlight inefficiencies and opportunities for revenue growth.  
- **Action**: Analyze outliers (e.g., zero‑fare trips, extreme distances) to detect errors, fraud, or special cases.  

---
├── notebooks/        # Jupyter notebooks with analysis
├── data/             # Raw and cleaned datasets
├── images/           # Exported plots for README
└── README.md         # Project summary (this file)

---

##  Key Takeaway
This project demonstrates the ability to:
- Clean and validate real‑world data.  
- Engineer features that connect technical detail to business value.  
- Communicate insights in a clear, executive‑ready format.  

Skills shown: **Python, Pandas, Data Cleaning, EDA, Feature Engineering, Storytelling**

##  Repository Structure
