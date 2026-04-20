Star Wars Survey Analysis: Cleaning and Visualization
This project explores a survey dataset from 1,186 Star Wars fans, collected by FiveThirtyEight. The goal is to clean a complex survey format to determine which Star Wars film is the most popular and how viewership habits differ across demographic segments.

📌 Project Overview
The project uses Python (Pandas, NumPy, Matplotlib) to transform raw, messy survey data into actionable insights. It specifically looks at rankings, viewership counts, and gender-based differences in opinion across the first six films of the franchise.

❓ The Problem
Survey data, especially those with checkboxes and ranking systems, often arrive in a format that is difficult to analyze:

Inconsistent Labels: "Yes/No" answers are stored as strings rather than booleans.

Complex Headers: Checkbox questions (e.g., "Which films have you seen?") result in very long, redundant column names.

Implicit Data: A checked box might be represented by the movie title string, while an unchecked box is a NaN (null value).

Non-Numeric Ranks: Rankings are often stored as strings, preventing mathematical calculations like "mean" or "median."

✅ The Solution & Implementation
The project implements a systematic data wrangling and visualization pipeline:

Data Mapping & Boolean Conversion: * Used dictionaries and the .map() method to convert "Yes/No" responses and checkbox strings into True/False boolean values.

This allows for easier counting and filtering.

Schema Cleanup: * Renamed cryptic or long column titles to clean, standardized names (e.g., seen_1, ranking_4) to improve code readability.

Type Transformation: * Converted ranking columns from strings to float types to enable aggregation.

Statistical Aggregation: * Calculated the mean ranking for each movie (identifying The Empire Strikes Back as the fan favorite).

Summed viewership data to identify which movie has been seen by the most respondents.

Comparative Visualization: * Built bar charts using Matplotlib to compare findings across different groups, specifically breaking down results by Gender.

⚠️ Biases & Limitations
There are several areas where bias or data limitations are present and not yet fully addressed:

Non-Response Bias: The survey includes many respondents who have not seen all (or any) of the films. Excluding these participants or filling their ranks with averages could skew the "true" popularity of the films among "hardcore" vs "casual" fans.

Binary Gender Bias: The current analysis only segments data into "Male" and "Female" based on the dataset's limitations, failing to account for non-binary or other gender identities.

Character Favorability Bias: While character favorability data exists in the raw file, it is highly subjective and contains many neutral "Neither favorably nor unfavorably" responses which can dilute the sentiment analysis if not weighted correctly.

🛠 Tools Used
Language: Python 3

Libraries: Pandas, NumPy, Matplotlib

📈 Key Insights from the Data
Top Film: Episode V: The Empire Strikes Back consistently receives the best (lowest) average ranking.

Viewership: The original trilogy generally has higher viewership than the prequel trilogy.

Gender Split: Men and women generally agree on the best and worst films, though viewership counts vary significantly for specific episodes.
