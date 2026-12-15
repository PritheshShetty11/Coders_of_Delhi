# CodeBook – Python Data Science Challenge

A hands-on Python project completed as part of the **Coders of Delhi Data Science Challenge**.

The challenge involved working with a fictional social media platform, CodeBook, using a dataset containing user information, friend connections, and liked pages.

I worked through the challenge using core Python concepts, focusing on JSON data handling, data cleaning, data exploration, and implementing basic recommendation algorithms without using external data science libraries.

## Project Tasks

### 1. Data Loading & Exploration

Started by loading the CodeBook dataset from a JSON file (`codebook_data.json`).

- Used Python's `json` module to read structured data.
- Explored the dataset containing users, friends, and liked pages.
- Accessed user information using dictionaries and lists.
- Displayed user details, connections, and available pages.

### 2. Data Cleaning & Structuring

Worked with an inconsistent dataset and implemented cleaning operations to improve data quality.

| Data issue | Implementation |
|---|---|
| Missing user names | Removed users with empty names |
| Duplicate friends | Removed repeated friend IDs |
| Inactive users | Removed users with no friends and no liked pages |
| Duplicate pages | Removed duplicate pages based on page IDs |

The cleaned dataset was saved separately as `cleaned_codebook_data.json`.

### 3. People You May Know

Implemented a friend recommendation feature using mutual connections.

**Implementation approach:**
- Created a mapping of users and their friends using dictionaries and sets.
- Retrieved the direct friends of a given user.
- Explored the connections of those friends.
- Excluded the current user and existing friends from recommendations.
- Counted mutual connections for each potential friend.
- Sorted recommendations based on mutual friend counts.

This helped me understand how social networks can use connection data to suggest potential friendships.

### 4. Pages You Might Like

Implemented a basic **Collaborative Filtering** approach to recommend pages based on shared interests.

**Implementation approach:**
- Created a mapping between users and their liked pages.
- Used set intersection to identify common interests between users.
- Identified pages liked by similar users but not by the current user.
- Calculated recommendation scores based on the number of shared pages.
- Ranked suggested pages based on their scores.

The recommendation logic uses the idea that users who like similar pages may be interested in other pages liked by each other.

## Technologies & Python Concepts

| Technology / Concept | Application |
|---|---|
| Python | Core implementation |
| JSON | Reading and writing dataset files |
| Lists & Dictionaries | Storing and organizing data |
| Sets | Finding common elements and removing duplicates |
| Loops & Conditions | Processing user and page records |
| Functions | Structuring reusable operations |
| List Comprehensions | Filtering and cleaning data |
| Sorting | Ranking recommendations |

**Libraries used:** Python's built-in `json` module. No Pandas, NumPy, or external data science libraries were used.

## Key Takeaways

Through this challenge, I got practical experience with:

- Loading and working with structured JSON data.
- Identifying and handling inconsistencies in datasets.
- Using Python data structures for data manipulation.
- Applying set operations to find mutual connections and common interests.
- Understanding the basic working logic of recommendation systems.
- Implementing data processing operations using core Python rather than relying on external libraries.

The most interesting part was building the recommendation logic from scratch and understanding how mutual connections and shared interests can be used to generate suggestions.
