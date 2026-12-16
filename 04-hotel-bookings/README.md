# 04 - Hotel Bookings: Cleaning and Exploration

A data cleaning and EDA lab. The manager needs clean data and first answers before a cancellation model is built next month. No model is trained here.

- **Data:** [Hotel booking demand (Kaggle)](https://www.kaggle.com/datasets/jessemostipak/hotel-booking-demand), 119,390 rows and 32 columns. The notebook downloads it with KaggleHub.
- **Cleaning:** inspect types, missing values and duplicates, fix each problem with a reason, keep an untouched copy of the original. Result: **118,581 rows x 31 columns**, saved as `hotels_clean.csv`. One column (`days_status_after_arrival`) was dropped because it only exists after the stay.
- **New features:** `total_nights`, `total_guests`, `total_price`, `arrival_weekday`.
- **Questions answered:** cancellation by hotel and market segment, price by month, families with kids vs. others, lead time, and correlations between numeric columns.
- **Charts:** lead time histogram, cancellation rate by hotel, average price by month, cancellation by market segment, correlation heatmap.

Files: [hotel_bookings_lab.ipynb](hotel_bookings_lab.ipynb), [hotel_documentation.docx](hotel_documentation.docx).
