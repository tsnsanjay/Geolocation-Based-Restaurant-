This project is a Restaurant Finder & Recommendation System built using Python, Geopy, and Machine Learning. It integrates external geolocation and map APIs to fetch restaurants near a user’s location (based on pincode) and applies ML models for prediction and recommendation.
🔑 Key Features:
Geolocation Lookup with Caching:
Converts user-provided pincode into latitude/longitude using Nominatim (OpenStreetMap).
Implements caching (pincode_cache.pkl) to avoid redundant API calls and improve performance.
Restaurant Data Fetching (OSM + Overpass API):
Retrieves restaurants near the user’s location within a given radius (default: 5 km).
Extracts restaurant name, distance, and simulates features such as rating, price level, and popularity.
Data Preprocessing:
Cleans and prepares restaurant datasets for further analysis or training ML models.
Machine Learning Integration:
Supports multiple regression models:
KNN Regressor
Random Forest Regressor
Gradient Boosting Regressor
AdaBoost Regressor
ExtraTrees Regressor
Models can be trained, tested, and evaluated using MAE, RMSE, and R² Score.
Error Handling & Reliability
Handles geocoder timeouts and service errors gracefully.
Implements Overpass API error handling for reliable data retrieval.
Extensibility:
Can be extended to real restaurant datasets with actual ratings, pricing, and reviews.
Suitable as a base for restaurant recommendation engines or location-based analytics projects
