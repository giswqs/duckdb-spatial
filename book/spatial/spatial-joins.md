---
jupytext:
  text_representation:
    extension: .md
    format_name: myst
    format_version: 0.13
    jupytext_version: 1.19.1
kernelspec:
  display_name: Python 3
  language: python
  name: python3
---

[![image](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/giswqs/duckdb-spatial/blob/main/book/spatial/spatial-joins.ipynb)
[![image](https://mybinder.org/badge_logo.svg)](https://mybinder.org/v2/gh/giswqs/duckdb-spatial/main?urlpath=lab/tree/book/spatial/spatial-joins.ipynb)

# Advanced Spatial Joins

## Introduction

## Learning Objectives

## Sample Datasets

## Installation

```{code-cell} ipython3
# %pip install duckdb leafmap
```

## Library Import and Configuration

```{code-cell} ipython3
import duckdb
import leafmap
```

```{code-cell} ipython3
url = "https://data.gishub.org/duckdb/nyc_data.db.zip"
leafmap.download_file(url, unzip=True)
```

## Connecting to DuckDB

```{code-cell} ipython3
con = duckdb.connect("nyc_data.db")
```

### Loading the Spatial Extension

```{code-cell} ipython3
con.install_extension("spatial")
con.load_extension("spatial")
```

### Exploring the Database Contents

```{code-cell} ipython3
con.sql("SHOW TABLES;")
```

## Intersection Joins

### Examining the Input Tables

```{code-cell} ipython3
con.sql("SELECT * FROM nyc_neighborhoods LIMIT 5;")
```

```{code-cell} ipython3
con.sql("SELECT * FROM nyc_subway_stations LIMIT 5;")
```

### Performing a Basic Spatial Join

```{code-cell} ipython3
con.sql(
    """
SELECT
  subways.name AS subway_name,
  neighborhoods.name AS neighborhood_name,
  neighborhoods.boroname AS borough
FROM nyc_neighborhoods AS neighborhoods
JOIN nyc_subway_stations AS subways
ON ST_Intersects(neighborhoods.geom, subways.geom)
WHERE subways.NAME = 'Broad St';
"""
)
```

### Scaling to All Features

```{code-cell} ipython3
con.sql(
    """
SELECT
  subways.name AS subway_name,
  neighborhoods.name AS neighborhood_name,
  neighborhoods.boroname AS borough
FROM nyc_neighborhoods AS neighborhoods
JOIN nyc_subway_stations AS subways
ON ST_Intersects(neighborhoods.geom, subways.geom)
"""
)
```

### Combining Spatial and Attribute Filters

```{code-cell} ipython3
con.sql(
    """
SELECT DISTINCT COLOR FROM nyc_subway_stations;
"""
)
```

```{code-cell} ipython3
con.sql(
    """
SELECT
  subways.name AS subway_name,
  neighborhoods.name AS neighborhood_name,
  neighborhoods.boroname AS borough
FROM nyc_neighborhoods AS neighborhoods
JOIN nyc_subway_stations AS subways
ON ST_Intersects(neighborhoods.geom, subways.geom)
WHERE subways.color = 'RED';
"""
)
```

### Pattern Summary for Point-in-Polygon Joins

## Distance Within Joins

### Understanding ST_DWithin Syntax

### Analyzing Demographics Near Transit: A Case Study

```{code-cell} ipython3
con.sql("FROM nyc_census_blocks LIMIT 5")
```

```{code-cell} ipython3
con.sql(
    """
SELECT
  100.0 * Sum(popn_white) / Sum(popn_total) AS white_pct,
  100.0 * Sum(popn_black) / Sum(popn_total) AS black_pct,
  Sum(popn_total) AS popn_total
FROM nyc_census_blocks;
"""
)
```

```{code-cell} ipython3
con.sql(
    """
SELECT DISTINCT routes FROM nyc_subway_stations;
"""
)
```

```{code-cell} ipython3
con.sql(
    """
SELECT DISTINCT routes
FROM nyc_subway_stations AS subways
WHERE strpos(subways.routes,'A') > 0;
"""
)
```

```{code-cell} ipython3
con.sql(
    """
SELECT
  100.0 * Sum(popn_white) / Sum(popn_total) AS white_pct,
  100.0 * Sum(popn_black) / Sum(popn_total) AS black_pct,
  Sum(popn_total) AS popn_total
FROM nyc_census_blocks AS census
JOIN nyc_subway_stations AS subways
ON ST_DWithin(census.geom, subways.geom, 200)
WHERE strpos(subways.routes,'A') > 0;
"""
)
```

## Advanced Join

```{code-cell} ipython3
con.sql(
    """
CREATE OR REPLACE TABLE subway_lines ( route char(1) );
INSERT INTO subway_lines (route) VALUES
  ('A'),('B'),('C'),('D'),('E'),('F'),('G'),
  ('J'),('L'),('M'),('N'),('Q'),('R'),('S'),
  ('Z'),('1'),('2'),('3'),('4'),('5'),('6'),
  ('7');
"""
)
```

```{code-cell} ipython3
con.sql(
    """
SELECT
  lines.route,
  100.0 * Sum(popn_white) / Sum(popn_total) AS white_pct,
  100.0 * Sum(popn_black) / Sum(popn_total) AS black_pct,
  Sum(popn_total) AS popn_total
FROM nyc_census_blocks AS census
JOIN nyc_subway_stations AS subways
ON ST_DWithin(census.geom, subways.geom, 200)
JOIN subway_lines AS lines
ON strpos(subways.routes, lines.route) > 0
GROUP BY lines.route
ORDER BY black_pct DESC;
"""
)
```

## Coordinate System Transformations

### Transforming Geographic to Projected Coordinates

```{code-cell} ipython3
url = "https://data.gishub.org/duckdb/cities.parquet"
con.sql(f"SELECT * FROM '{url}'")
```

### Applying the Transformation

```{code-cell} ipython3
con.sql(
    f"""
SELECT * EXCLUDE geometry, ST_Transform(geometry, 'EPSG:4326', 'EPSG:5070', true) AS geometry FROM '{url}'
"""
)
```

### When and How to Use ST_Transform

Before transforming a dataset, look for its coordinate reference system (CRS) in the publisher's metadata or format specification. Plain CSV usually has no CRS metadata of its own. Column names and coordinate ranges help you check an interpretation, but cannot establish the CRS. In [RFC 7946 GeoJSON](https://www.rfc-editor.org/rfc/rfc7946#section-4), positions are longitude, latitude in WGS 84 decimal degrees.

[Bordeaux Métropole's bicycle-parking export](https://datahub.bordeaux-metropole.fr/explore/dataset/st_station_velo_p/) has both a `Geo Point` text field and a `Geo Shape` GeoJSON field. In this [dated CSV snapshot](https://spreadsheettoapp.ai/examples/bordeaux-bike-parking/source.csv), the text field puts latitude first. Compare it against the two axes of the GeoJSON geometry before choosing how to construct your points. The example uses the Spatial extension loaded above.

```{code-cell} ipython3
from pathlib import Path
from tempfile import TemporaryDirectory
from urllib.request import urlretrieve

snapshot_url = "https://spreadsheettoapp.ai/examples/bordeaux-bike-parking/source.csv"

with TemporaryDirectory() as temp_dir:
    snapshot = Path(temp_dir) / "bordeaux-bike-parking.csv"
    urlretrieve(snapshot_url, snapshot)
    counts = con.execute(
        """
        WITH points AS (
            SELECT
                CAST(split_part("Geo Point", ',', 1) AS DOUBLE) AS latitude,
                CAST(split_part("Geo Point", ',', 2) AS DOUBLE) AS longitude,
                ST_GeomFromGeoJSON("Geo Shape") AS geom
            FROM read_csv(?, delim=';', header=true)
        )
        SELECT count(*) AS rows_checked,
               count(*) FILTER (
                   WHERE ST_X(geom) = longitude AND ST_Y(geom) = latitude
               ) AS longitude_latitude_matches,
               count(*) FILTER (
                   WHERE ST_X(geom) = latitude AND ST_Y(geom) = longitude
               ) AS latitude_longitude_matches
        FROM points
        """,
        [str(snapshot)],
    ).fetchone()

print(counts)
```

The result is `(224, 224, 0)`: all 224 records agree with the GeoJSON geometry after putting longitude first. Both numbers fall in legal longitude and latitude ranges here, so a range check alone would miss the swap. To construct a point from the text field, use `ST_Point(longitude, latitude)`. When transforming those points with `ST_Transform`, specify their source CRS and pass `always_xy := true` so the geographic input is read as longitude (x) and latitude (y).

### Practical Transformation Example in Joins

```{code-cell} ipython3
con.sql(
    """
-- Join web-sourced cities (EPSG:4326) with local NYC neighborhoods (EPSG:26918)
SELECT
  cities.name AS city_name,
  neighborhoods.name AS neighborhood_name
FROM nyc_neighborhoods AS neighborhoods
JOIN (
  SELECT name, ST_Transform(geometry, 'EPSG:4326', 'EPSG:26918', true) AS geom
  FROM read_parquet('cities.parquet')
) AS cities
ON ST_Intersects(neighborhoods.geom, cities.geom);
"""
)
```

## Spatial Relationship Functions Reference

### Core Spatial Predicates

### Choosing the Right Predicate

## Key Takeaways

## Exercises

### Exercise 1: Basic Point-in-Polygon Containment Join

```{code-cell} ipython3

```

### Exercise 2: Distance-Based Proximity Join with Aggregation

```{code-cell} ipython3

```

### Exercise 3: Finding Nearest Features with Distance Calculation

```{code-cell} ipython3

```

### Exercise 4: Multi-Table Join with Complex Filtering

```{code-cell} ipython3

```

### Exercise 5: Performance Analysis with Filtering Strategies

```{code-cell} ipython3

```

### Exercise 6: Demographic Analysis Across Multiple Transit Lines

```{code-cell} ipython3

```

### Exercise 7: Coordinate System Transformation Practice

```{code-cell} ipython3

```

### Exercise 8: Transit Accessibility Scoring

```{code-cell} ipython3

```
