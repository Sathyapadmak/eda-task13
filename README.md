# 🏨 Hotel Bookings — Data Cleaning, Feature Engineering & Outlier Detection


## 📌 Project Overview
This project performs data cleaning, feature engineering, cancellation analysis, and outlier detection on the **Hotel Bookings dataset** (`hotel_bookings.csv`). The goal is to handle missing values, create stay-duration and guest-count features, compare cancellation rates between hotel types, and detect outliers in booking lead time and average daily rate.

---

## 📂 Dataset Summary
* **Source:** `hotel_bookings.csv`
* **Notebook:** `task13.ipynb`

### 🔑 Key Columns
| Feature | Description |
| :--- | :--- |
| `hotel` | Hotel type (e.g., City Hotel / Resort Hotel) |
| `is_canceled` | Booking cancellation indicator (1 = canceled, 0 = not canceled) |
| `lead_time` | Number of days between booking and arrival |
| `adr` | Average daily rate |
| `stays_in_week_nights` / `stays_in_weekend_nights` | Number of week nights and weekend nights booked |
| `adults` / `children` / `babies` | Number of guests in each category |
| `country` / `agent` / `company` | Guest country, booking agent ID, and company ID |

---

## 🛠️ Data Cleaning & Feature Engineering
The following steps were applied in `task13.ipynb`:

1. **🔍 Data Inspection:**
   * Viewed the first rows with `head()`.
   * Checked data types, shape, and summary statistics using `info()`, `shape`, and `describe()`.
2. **🧹 Missing Value Handling:**
   * Missing values in `country`, `agent`, and `company` are filled with `'Unknown'`.
   * Missing values in `children` are filled with `0`.
3. **🛏️ Total Stay (`total_stay`):**
   * Calculated as `stays_in_week_nights + stays_in_weekend_nights`.
4. **👨‍👩‍👧 Total Guests (`total_guests`):**
   * Calculated as `adults + children + babies`.

---

## 📊 Cancellation Analysis
Grouped the data by `hotel` and calculated the **cancellation percentage** (mean of `is_canceled` × 100) for each hotel type. The result is displayed as a table with the columns `Hotel Type` and `Cancellation Percentage`.

---

## 🔎 Outlier Detection
A reusable function `detect_outliers(data, column)` was defined using the **IQR method**:

| Step | Rule |
| :--- | :--- |
| **IQR** | `Q3 − Q1` |
| **Lower Bound** | `Q1 − 1.5 × IQR` |
| **Upper Bound** | `Q3 + 1.5 × IQR` |
| **Outlier** | Any value below the lower bound or above the upper bound |

The function prints Q1, Q3, IQR, both bounds, and the number of outliers. It was applied to:
* `lead_time`
* `adr`

---

## 🚀 How to Run the Notebook
1. Clone this repository or open `task13.ipynb` in **Google Colab** / **Jupyter Notebook**.
2. Ensure the dataset `/content/hotel_bookings.csv` is uploaded to your working directory.
3. Install the required dependencies if running locally:
   ```bash
   pip install pandas numpy matplotlib seaborn
   ```
4. Run all cells in order to see the cleaned data, new features, cancellation rates, and outlier summaries.
