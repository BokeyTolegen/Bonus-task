# Asian Population → Kafka Pipeline
This project collects population data of Asian countries from Wikipedia, cleans it, and sends each record into an Apache Kafka topic.

Made by: **23B031262** - **Bokey Tolegen**

## What the script does
1. Scrapes the Wikipedia table:  
   https://en.wikipedia.org/wiki/List_of_Asian_countries_by_population  
2. Cleans and normalizes the data (numbers, percentages, formatting).
3. Shows a preview of the processed dataset.
4. Sends each country as a JSON message into Kafka.
5. Saves the final dataset to:
   - `cleaned_data.csv`
   - `cleaned_data.json`

