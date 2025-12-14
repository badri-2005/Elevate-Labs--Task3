# Internship Task 3 – SQL Data Extraction and Analysis

## Objective
To use SQL queries to extract, filter, sort, and analyze data from a relational database, demonstrating practical understanding of core SQL operations such as selection, filtering, ordering, and aggregation.

## Database Overview

- **Database Name:** spotify_db
- **Table Name:** spotify_tracks
- **Total Records:** 21

### Table Structure

| Column Name | Description |
| :--- | :--- |
| id | Unique identifier for each track |
| track_name | Name of the song |
| artist | Artist or band name |
| album | Album name |
| popularity | Popularity score of the track |
| duration_ms | Track duration (in minutes) |

## Task Execution & Queries

### 1. Database Selection and Table Verification
```sql
USE spotify_db;
SHOW TABLES;
SELECT * FROM spotify_tracks;
```

**📸 Output Screenshot:**

![Output Screenshot](1.png)

### 2. Filtering Data (Popularity > 50)
```sql
SELECT *
FROM spotify_tracks
WHERE popularity > 50;
```

**📸 Filtered Records Screenshot:**

![Filtered Records Screenshot](1.png)

### 3. Sorting Data
**a) Sort by Popularity (Ascending)**
```sql
SELECT *
FROM spotify_tracks
ORDER BY popularity;
```

**b) Sort by Popularity (Descending)**
```sql
SELECT *
FROM spotify_tracks
ORDER BY popularity DESC;
```

**📸 Sorted Results Screenshot:**

![Sorted Results Screenshot](2.png)

### 4. Aggregate Functions
**a) Total Number of Tracks**
```sql
SELECT COUNT(*) AS total_tracks
FROM spotify_tracks;
```

**Result:**
Total tracks = 21

**b) Average Track Duration**
```sql
SELECT AVG(duration_ms) AS avg_duration
FROM spotify_tracks;
```

**Result:**
Average duration ≈ 3.97 minutes

**c) Error Handling – Invalid Column**
```sql
SELECT SUM(streams)
FROM spotify_tracks;
```

**Error Encountered:**
Unknown column 'streams' in 'field list'

**Explanation:**
The streams column does not exist in the table schema. This highlights the importance of verifying table structure before applying aggregate functions.

## Key Learnings

- Database selection and table inspection
- Filtering records using WHERE
- Sorting results using ORDER BY ASC/DESC
- Using aggregate functions (COUNT, AVG)
- Understanding and resolving SQL errors
- Practical exposure to real-world data analysis using SQL

## Tools Used

 - **Database:** MySQL
 - **Query Interface:** MySQL Command Line Client

## Conclusion

This task strengthened my practical SQL skills by working with a real dataset. I gained hands-on experience in data extraction, analysis, sorting, and aggregation while understanding schema validation and error handling in SQL queries.

