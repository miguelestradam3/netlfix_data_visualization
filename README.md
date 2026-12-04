# Netflix data analysis

## Project Overview

This project explores the Netflix titles dataset using **Python, Pandas, Seaborn, and Matplotlib**.

The main objective is to perform an Exploratory Data Analysis (EDA) to understand Netflix's content catalog, identify patterns, and discover relationships between different variables.

The analysis focuses on movies and TV Shows, their release dates, countries of production, content ratings, durations, and genres.

Seven different visualizations were developed using Jupyter Notebook to explore the dataset from multiple perspectives.

#### Top 10 countries
![alt text](countries.png "Title")

### Duration
![alt text](duration.png "Title")

### Movies vs TV show
![alt text](line.png "Title")

### Release vs Content Type
![alt text](release.png "Title")

# Netflix Data Analysis – Exploratory Data Analysis (EDA)

## Dataset

The dataset contains information about Netflix titles, including movies and TV Shows.

**Main features:**

| Column | Description |
|---|---|
| `show_id` | Unique identifier for each title |
| `type` | Content type: Movie or TV Show |
| `title` | Title of the movie or TV Show |
| `director` | Director of the title |
| `cast` | Actors and actresses |
| `country` | Country or countries associated with the title |
| `date_added` | Date the title was added to Netflix |
| `release_year` | Original release year |
| `rating` | Content rating |
| `duration` | Movie duration or number of TV Show seasons |
| `listed_in` | Genres and categories |
| `description` | Short description of the title |

## Technologies and Libraries

The project uses the following technologies:

- **Python** – Main programming language.
- **Pandas** – Data loading, cleaning, and manipulation.
- **NumPy** – Numerical operations.
- **Matplotlib** – Data visualization.
- **Seaborn** – Statistical visualization.
- **Jupyter Notebook** – Interactive analysis and documentation.

## Exploratory Data Analysis

The analysis includes seven different visualizations.

### Netflix Content Distribution

**Visualization:** Count Plot

Explores the distribution of movies and TV Shows in the dataset.

**Objectives:**
- Compare the number of movies and TV Shows.
- Identify which content type dominates Netflix's catalog.
- Understand the overall composition of the dataset.

### Netflix Content Added Per Year

**Visualization:** Line Plot

Analyzes how many titles were added to Netflix each year, separated by content type.

**Objectives:**
- Identify years with the highest number of additions.
- Compare the growth of movies and TV Shows.
- Explore changes in Netflix's content acquisition over time.

### Top Countries Producing Netflix Content

**Visualization:** Horizontal Bar Plot

Identifies the countries most frequently associated with Netflix titles.

Multiple country values are separated to analyze individual country contributions.

**Objectives:**
- Identify the countries with the largest content representation.
- Compare the international distribution of Netflix titles.
- Explore the importance of different content-producing markets.

### Content Rating Distribution by Type

**Visualization:** Heatmap

Compares the distribution of content ratings between movies and TV Shows.

**Objectives:**
- Identify the most common content ratings.
- Compare rating distributions across content types.
- Explore differences in audience classifications.

### Distribution of Netflix Movie Durations

**Visualization:** Histogram with KDE

Analyzes the duration of movies available in the dataset.

**Objectives:**
- Identify common movie durations.
- Examine the distribution of movie lengths.
- Detect unusually short or long movies.
- Calculate and visualize the median movie duration.

### Movie Duration by Content Rating

**Visualization:** Violin Plot

Explores how movie durations vary across different content ratings.

**Objectives:**
- Compare movie duration distributions.
- Identify differences between rating categories.
- Explore potential relationships between content classification and movie length.

### Most Common Netflix Genres

**Visualization:** Horizontal Bar Plot

Identifies the most frequently represented genres in Netflix's catalog.

Multiple genres are separated to analyze their individual frequencies.

**Objectives:**
- Identify the most common genres.
- Explore Netflix's content preferences.
- Understand the diversity of the catalog.

## Data Preparation

Before generating the visualizations, several preprocessing operations are performed:

- Convert `date_added` into a datetime format.
- Extract the year in which each title was added to Netflix.
- Extract numerical movie durations.
- Extract the number of seasons for TV Shows.
- Create a decade variable using `release_year`.
- Separate multiple countries and genres into individual rows when necessary.
- Handle missing values in the relevant visualizations.

These operations make the dataset easier to explore and improve the quality of the visualizations.