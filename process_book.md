# Process book

Predicting Amsterdam Airbnb prices with location data.

---

## 6 November 2026 – Topic and proposal

**What I've worked on:** Picked a topic. I first thought about doing a bank churn project, but switched to Amsterdam Airbnb prices because the data has a location side I had never worked with. I went to find the dataset and did the proposal.

**What problems I encountered:**
- In the summary listings file, about 43% of listings have no price. 
- GitHub Classroom is deprecated, so I had to find another way to submit the proposal. I made my own repository instead.

**What I learned:**
- The missing prices are not random. Almost all of them belong to listings that cannot be booked on any day of the next year. Hence I decided that I should not fill them in, but leave those listings out and explain why.
- Inside Airbnb has two listings files. The summary one is small. The detailed one has 90 columns, including bedrooms, bathrooms and amenities.
- `neighbourhoods.csv` only holds the 22 names. The GeoJSON holds the actual shapes.

**Which resources did I use:**
- Inside Airbnb data: https://insideairbnb.com/get-the-data/
- GitHub changelog on Classroom: https://github.blog/changelog/2026-08-27-github-classroom-deprecated

---

## 15 November 2026 – Project setup

**What I've worked on:** Set up the project folder: README, requirements, process book, a notebook outline with the sections I planned, and a `data/` folder. Downloaded the Amsterdam files (scrape of 16 September 2026).

**What problems I encountered:**
- `calendar.csv` is 131 MB, which is above GitHub's limit of 100 MB per file. I don't use it, so I added it (and `reviews.csv`) to `.gitignore`.

**What I learned:**
- I decided not to use the calendar file. It holds prices per day, so using it to predict the price would be leakage.
- I decided not to use the review texts, as I was not performing text analysis. The review numbers in the listings file are enough.
- A `requirements.txt` and a README with run steps make the project reproducible for someone else.

**Which resources did I use:**
- Inside Airbnb data dictionary

---

## 20 November 2026 – Loading, exploring and cleaning the data

**What I've worked on:** Loaded the detailed listings (10,612 rows, 90 columns) and explored them with histograms, bar charts and group-bys. Cleaned the data down to 5,976 listings.

**What problems I encountered:**
- 14 columns were completely empty, and many others (URLs, IDs) are useless for a price model.
- `price` is text like "$1,234.00", so I had to strip the `$` and `,` and turn it into a number.
- `bathrooms_text` mixes the number and the type ("1.5 shared baths", "Half-bath"). I used a regular expression to get the number, set "half" to 0.5, and made a separate shared/not-shared column.
- `amenities` is a list stored as a text string. `json.loads` turns it back into a list, and I used the length (number of amenities).
- `property_type` has 59 categories, many with only a few listings. I grouped every type with fewer than 30 listings into "Other".
- Price is very skewed (skew 16.8). Some listings cost over 11,000 euros a night.

**What I learned:**
- Doing the outlier check on log(price) instead of price works much better for skewed data. The IQR rule on the normal price would have cut away many real luxury homes.
- Not every outlier should be removed. I kept the cheap ones (they are real shared rooms) and removed the 63 listings above about 1,164 euros, which look like placeholder or event prices.
- Missing review scores mean "no reviews yet", so I made a `has_reviews` flag and set `reviews_per_month` to 0. XGBoost can handle the remaining missing values itself.

**Which resources did I use:**
- pandas docs on `str.extract` and `str.replace`: https://pandas.pydata.org/docs/reference/api/pandas.Series.str.extract.html
- My notes from the course on cleaning and outliers

---

## 27 November 2026 – Location features with GeoPandas

**What I've worked on:** Loaded the neighbourhood polygons from the GeoJSON, turned the listings into points, joined each listing to its neighbourhood and computed the distance to Dam Square.

**What problems I encountered:**
- Distance in longitude/latitude is in degrees, not metres, and one degree east is not the same length as one degree north. Hence, a distance computed directly on the coordinates is wrong.

**What I learned:**
- A GeoDataFrame is a DataFrame with a geometry column. `gpd.points_from_xy` turns longitude/latitude columns into points.
- A CRS tells you what the coordinates mean. EPSG:4326 is longitude/latitude. EPSG:28992 is the Dutch grid in metres. After `to_crs(EPSG:28992)`, `.distance()` gives real metres.
- A spatial join (`gpd.sjoin` with `predicate="within"`) joins on location instead of on a key. How it works is that it finds which polygon each point is inside. All 5,976 listings landed in a neighbourhood, and the result matched Airbnb's own neighbourhood column.

**Which resources did I use:**
- GeoPandas user guide, spatial joins: https://geopandas.org/en/stable/docs/user_guide/mergingdata.html
- GeoPandas user guide, projections: https://geopandas.org/en/stable/docs/user_guide/projections.html
- EPSG:28992 on epsg.io: https://epsg.io/28992
- Shapely `force_2d`: https://shapely.readthedocs.io/en/stable/reference/shapely.force_2d.html

---

## 23 November 2026 - Interactive maps with Plotly

**What I've worked on:** Made a choropleth map of the median price per neighbourhood, a second one for entire homes only, a dot map of all entire homes, and charts of price against distance to Dam Square.

**What problems I encountered:**
- `px.choropleth_map` gave `AttributeError: module 'plotly.express' has no attribute 'choropleth_map'`. My Plotly version was too old. I upgraded to 5.24 or newer and restarted the kernel.

**What I learned:**
- Plotly needs the polygons as a GeoJSON dictionary, and `featureidkey` tells it which property links a shape to a row in my table.
- The "cheap centre" was a mix effect. About half of the listings in the centre are private rooms, against about 20% in De Pijp. With entire homes only, the centre is the most expensive area.
- Using the same colour range on both maps (`range_color`) makes them comparable.

**Which resources did I use:**
- Plotly tile choropleth maps: https://plotly.com/python/tile-county-choropleth/
- Plotly tile scatter maps: https://plotly.com/python/tile-scatter-maps/
---

## 1 December 2026 - Model: basic vs location-enhanced

**What I've worked on:** Built two feature sets (basic: 41 columns, location-enhanced: 66 columns), trained a default XGBoost model on each with 5-fold cross-validation, and compared RMSE and MAE. Then looked at feature importance and mapped the errors per neighbourhood.

**What problems I encountered:**
- To compare the two sets fairly, they need the same rows and the same folds. I used one `KFold` with a fixed seed for both and checked that the indexes are equal.
- The model trains on log(price), but the errors have to be in euros to mean something. Hence, I turn every prediction back with `np.exp` before measuring the error.

**What I learned:**
- The location features lower the RMSE from 131 to 114 euros and the MAE from 89 to 76 euros (about 13-14%), and they win in all 5 folds. The gain is much bigger than the spread between folds, so it is not luck.
- Distance to Dam Square is the most useful location feature (about 12% of the importance). The 22 neighbourhood columns add very little once distance and coordinates are there.
- The location features help most far from the centre (Noord-West, Osdorp), where the basic model has no way to know a listing is cheaper.
- Writing my own cross-validation loop showed me what `cross_validate` does in the background.

**Which resources did I use:**
- XGBoost scikit-learn API: https://xgboost.readthedocs.io/en/stable/python/sklearn_estimator.html
- scikit-learn `KFold`: https://scikit-learn.org/stable/modules/generated/sklearn.model_selection.KFold.html

