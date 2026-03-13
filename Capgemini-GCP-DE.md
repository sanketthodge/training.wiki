# Lab 1: Cloud Storage

export BUCKET_NAME=sanket-capgemini

echo $BUCKET_NAME

gsutil ls gs://$BUCKET_NAME

gsutil cp a.txt gs://$BUCKET_NAME

gsutil acl get gs://$BUCKET_NAME/a.txt 

gsutil acl set private gs://$BUCKET_NAME/a.txt

gsutil acl get gs://$BUCKET_NAME/a.txt

gsutil acl ch -u AllUsers:R gs://$BUCKET_NAME/a.txt

gsutil acl get gs://$BUCKET_NAME/a.txt

gsutil lifecycle get gs://$BUCKET_NAME

nano life.json

{
    "rule":
    [
        {
                "action": {"type": "Delete"},
                "condition": {"age": 31}
        }
    ]
}

gsutil lifecycle set life.json gs://$BUCKET_NAME

gsutil lifecycle get gs://$BUCKET_NAME

gsutil versioning get gs://$BUCKET_NAME

gsutil versioning set on gs://$BUCKET_NAME

gsutil versioning get gs://$BUCKET_NAME

gcloud storage cp -v a.txt gs://$BUCKET_NAME

gcloud storage ls -a gs://$BUCKET_NAME/a.txt

nano life2.json

#For setting 3 version in lifecycle

{
  "rule": [
	{
  	"action": { "type": "Delete" },
  	"condition": { "isLive": false, "numNewerVersions": 3 }
	}
  ]
}

gsutil lifecycle set life2.json gs://$BUCKET_NAME

# Lab 2: Cloud Storage Assignment

Complete below assignment Objective using CLI:
1. Create bucket which enables versioning, storage class as standard and enforce
uniform access bucket list
2. Set lifecycle to set storage class to nearline after 30 days is live is true. And keep
only 3 versions of the files.
3. Delete the bucket once done.

gcloud storage buckets create gs://$BUCKET_NAME --default-storage-class=STANDARD
--location=US --uniform-bucket-level-access


gsutil versioning set on gs://$BUCKET_NAME

{
"rule": [
{
"action": {
"type": "SetStorageClass",
"storageClass": "NEARLINE"
},
"condition": {
"age": 30
}
},
{
"action": {"type": "Delete"},
"condition": {

"numNewerVersions": 3,
"isLive": false
}
}
]
}

# Lab 3: Federated Queries
Create Spreadsheet > with 3 columns - similar to one below

https://docs.google.com/spreadsheets/d/1tQ024y8BZvuRjBhxQ3FLUp0gyPeqeA1KkFCLlUYbMe0/edit?usp=sharing

Create table in BQ - select Google Drive - Spreadsheet - 
Create table > Drive > Spreadsheet > add columns names > adv > 1 row as header > create

select * from `sankettraining-0.sanket_capgemini.language`

# Lab 4: DLP API
https://cloud.google.com/dlp/demo/#!/ 

# Lab 5: Loading Data to BQ

Create table in BQ > Load from local > run query in BQ

SELECT
  *
FROM
  sanketkpmg.2018trips
ORDER BY
  fare_amount DESC
LIMIT  5

bq load \
--source_format=CSV \
--autodetect \
--noreplace  \
sanket.2018trips \
gs://sanket-kpmg-de/nyc_tlc_yellow_trips_2018_subset_1.csv

CREATE TABLE
  sanketkpmg.january_trips AS
SELECT
  *
FROM
  sanketkpmg.2018trips
WHERE
  EXTRACT(Month
  FROM
	pickup_datetime)=1;

# Lab 6: BQ Assignment

Objective 1: Analyze weather data from the `bigquery-public-data.ghcn_d.ghcnd_2015` dataset to find the average temperature for each station.

SELECT
 id,
 AVG(value / 10) AS avg_temperature
FROM
 `bigquery-public-data.ghcn_d.ghcnd_2015`
WHERE
 element = 'TAVG'
GROUP BY
 id
ORDER BY
 avg_temperature DESC
LIMIT 10;

Objective 2: Analyze the Citibike trip data to find the average trip duration for each day of the week using the `bigquery-public-data.new_york_citibike.citibike_trips` dataset.

SELECT
 EXTRACT(DAYOFWEEK FROM starttime) AS day_of_week,
 AVG(tripduration / 60) AS avg_trip_duration_minutes
FROM
 `bigquery-public-data.new_york_citibike.citibike_trips`
GROUP BY
 day_of_week
ORDER BY
 day_of_week;

Objective 3: Combine Citibike trip data and station data to find the top 5 stations with the longest average trip durations.

SELECT t.start_station_name, s.name AS station_name, AVG(t.tripduration)/60.0 AS avg_trip_duration
FROM `bigquery-public-data.new_york_citibike.citibike_trips` t
JOIN `bigquery-public-data.new_york_citibike.citibike_stations` s ON t.start_station_name = s.name
GROUP BY station_name, s.short_name, t.start_station_name
ORDER BY avg_trip_duration DESC
LIMIT 5;

# Lab 7: BQ Partioning

SELECT DISTINCT
  fullVisitorId,
  date,
  city,
  pageTitle
FROM `data-to-insights.ecommerce.all_sessions_raw`
WHERE date = '20170708'
LIMIT 5;

SELECT DISTINCT
  fullVisitorId,
  date,
  city,
  pageTitle
FROM `data-to-insights.ecommerce.all_sessions_raw`
WHERE date = '20180708'
LIMIT 5;

CREATE OR REPLACE TABLE sanket_capgemini.partition_by_day
PARTITION BY date_formatted
OPTIONS(
   description="a table partitioned by date"
) AS
SELECT DISTINCT
PARSE_DATE("%Y%m%d", date) AS date_formatted,
fullvisitorId
FROM `data-to-insights.ecommerce.all_sessions_raw`;

SELECT *
FROM `sanket_capgemini.partition_by_day`
WHERE date_formatted = '2016-08-01';

SELECT *
FROM `sanket_capgemini.partition_by_day`
WHERE date_formatted = '2018-07-08';

# Lab 8: BQ CLI Load Assignment

Step 1: Load Data
Create a table named: YOURNAME_pageviews
Dataset name: name given by you

Source file: gs://cloud-samples-data/third-party/wikimedia/pageviews/[pageviews-20190410-140000.gz](http://pageviews-20190410-140000.gz/)

Schema: wiki,title,requests:integer,zero:integer

bq load \
  --source_format CSV \
  --field_delimiter " " \
  --allow_jagged_rows \
  --quote "" \
  --max_bad_records 3 \
sankettraining-0:sanket_capgemini.pageviews_20190410_140000 \
  gs://cloud-samples-data/third-party/wikimedia/pageviews/pageviews-20190410-140000.gz \
  wiki,title,requests:integer,zero:integer


Step 2: Analyze Total Wikimedia Views (2–3 PM, April 10, 2019)
Write and execute a SQL query in BigQuery to compute the total number of pageviews during this time window.

bq query --use_legacy_sql=false "
SELECT SUM(requests) AS total_pageviews
FROM \`sankettraining-0.sanket_capgemini.pageviews_20190410_140000\`"


Step 3: Analyze English Language Wikipedia Views Find how many views came from the English version of Wikipedia.

bq query --use_legacy_sql=false "
SELECT SUM(requests) AS english_pageviews
FROM \`sankettraining-0.sanket_capgemini.pageviews_20190410_140000\`
WHERE wiki = 'en' "


Step 4: Find Trending Titles Matching a Pattern List English Wikipedia pages whose titles match the pattern *“Red.t” (e.g., “Reddit”) and order them by popularity.

bq query --use_legacy_sql=false "
SELECT title, requests
FROM \`sankettraining-0.sanket_capgemini.pageviews_20190410_140000\`
WHERE wiki = 'en'
  AND REGEXP_CONTAINS(title, r'^Red.t')
ORDER BY requests DESC
"

Step 5: Clean Up Remove the dataset after completing the assignment to avoid unnecessary storage costs

bq rm -f -t sankettraining-0:sanket_capgemini.pageviews_20190410_140000