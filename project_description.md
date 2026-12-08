# Project description: Predicting Amsterdam Airbnb prices with location data

## Research question

Can location features (neighbourhood, distance to the city centre) improve nightly price predictions for Amsterdam Airbnb listings, compared with basic listing features?

The goal is to measure how much location adds once you already know the listing's type, size, reviews and host. I trained the same model twice, without and with location features, and compare the errors.

## Data

All data comes from Inside Airbnb (https://insideairbnb.com/get-the-data/), Amsterdam, scrape of 16 September 2026. I used two files in two formats:

- **Detailed listings (CSV):** 10,612 listings with 90 columns, such as price, room type, number of guests, bedrooms, bathrooms, amenities, reviews, host details and coordinates.
- **Neighbourhood boundaries (GeoJSON):** the shapes of Amsterdam's 22 neighbourhoods, as polygons in longitude/latitude.


## Method

### 1. Cleaning

- **Missing prices** 43% of the listings had no price. 92% of these cannot be booked on any day of the next year, so they are mostly inactive listings. Filling in a price would be guessing, so I only modelled listings with a price.
- **Text to numbers** Price was stored as text ("$1,234.00"). The bathroom column mixed a number and a type ("1.5 shared baths"), so I split it into a number and a shared/not-shared flag. Amenities were a list stored as text, which I turned into a count.
- **Categories** Property type had 59 categories, many with only a few listings. I grouped the types with fewer than 30 listings into "Other".
- **Outliers** Price is very skewed, with some listings above 11,000 euros a night. I applied the IQR rule to log(price) instead of price, which kept real luxury homes. I removed the 63 listings above about 1,164 euros, which look like placeholder or event prices, and kept the cheap ones, which are real shared rooms.

This left 5,976 listings.

### 2. Location features with GeoPandas

- I turned the latitude and longitude columns into point geometries.
- A **spatial join** placed every listing inside its neighbourhood polygon, and all listings matched a neighbourhood.
- To measure the **distance to Dam Square**, I first reprojected the points from longitude/latitude (EPSG:4326) to the Dutch grid (EPSG:28992), which is in metres.

### 3. Exploring location with Plotly

I made interactive maps and charts: the median price per neighbourhood, the same map for entire homes only, a dot map of all entire homes, and price against distance to Dam Square.

The first map showed something surprising: the city centre looked cheaper than De Pijp and Oud-West. The reason is the mix of listings. About half of the listings in the centre are private rooms, against about 20% in De Pijp. With entire homes only, the centre is the most expensive area, and prices fall the further you go from Dam Square. 

### 4. Model

I compared two feature sets on the same rows and the same folds:

- **Basic (41 columns):** listing, review and host features, without any location.
- **Location-enhanced (66 columns):** basic + neighbourhood + distance to Dam Square + latitude and longitude.

I used one default XGBoost regressor with no tuning, to compare feature sets. The model predicts log(price), and each prediction is turned back into euros before measuring the error. I used 5-fold cross-validation with a fixed seed and measured RMSE and MAE in euros.

## Results

| Feature set | RMSE (euros) | MAE (euros) |
|---|---|---|
| Basic | 130.9 | 88.7 |
| Location-enhanced | 114.0 | 76.0 |

- Location features lowered the RMSE by 13% and the MAE by 14%.
- The location-enhanced model won in all 5 folds. The gain (about 17 euros RMSE) is much bigger than the spread between folds (about 4 euros).
- **Distance to Dam Square** was the most useful location feature, with about 12% of the model's importance. The 22 neighbourhood columns together added only about 1%.
- On the error map, the gain was largest far from the centre. In Noord-West the error almost halved (97 to 51 euros), while in the centre it dropped by only about 10-15 euros.

## Conclusion

Location features improve the price predictions, by about 13-14%. The Distance to the city centre is the biggest factor. Still, the type and size of the listing explain most of the price: whether it is an entire home was the single most important feature.

## Limitations

- Only listings with a price were modelled, so the results say nothing about inactive listings.
- Each price is a single quote for one date, and the dates differ per listing, so seasonal effects add noise.
- The most expensive listings (above about 1,164 euros) were removed.
- Inside Airbnb moves each listing by up to about 150 metres for privacy, so the distances are slightly off.
- Travel time or distance to a station might work better than straight-line distance.
- The errors are still large (MAE of 76 euros on a median price of 284 euros), so the model is useful for comparing features, not for setting real prices.

## Libraries used

- geopandas (with shapely and pyproj) for the spatial data, and plotly for the interactive maps and charts.
- pandas and numpy for cleaning, matplotlib for quick plots, and xgboost and scikit-learn for the model and cross-validation.