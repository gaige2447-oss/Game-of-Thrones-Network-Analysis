# Game of Thrones Network Analysis

## Overview

This project applies network analysis and graph theory to explore relationships between characters throughout the five books of *A Song of Ice and Fire* by George R.R. Martin.

Using character co-occurrence data, the project constructs networks to investigate character relationships, identify influential characters, visualize connections, and uncover communities within the story.

The analysis examines individual books as well as the combined five-book dataset to explore how character relationships and network structures evolve throughout the series.

## Dataset

The dataset contains character co-occurrence information from all five books.

Two characters are considered connected when their names appear within 15 words of one another in the text.

- Each character represents a **node** in the network.
- Each co-occurrence relationship represents an **edge**.
- Edge weights represent the frequency of co-occurrence between two characters.

The combined dataset contains 2,823 character connections.

## Methodology

### 1. Data Preparation and Descriptive Analysis

- Imported character co-occurrence datasets for all five books.
- Combined individual datasets into a single DataFrame.
- Aggregated repeated character relationships by summing their co-occurrence weights.
- Examined dataset structure, descriptive statistics, and connection frequencies.

### 2. Network Construction

Used NetworkX to construct undirected weighted graphs representing character relationships.

Created separate networks for:
- Book 1
- Book 2
- Book 3
- Book 4
- Book 5
- All five books combined

### 3. Centrality Measures

Calculated several network centrality measures to identify influential characters and understand their positions within the network.

- **Degree Centrality:** Measures how connected a character is to other characters.
- **Eigenvector Centrality:** Measures a character's influence based on the importance of their connections.
- **Betweenness Centrality:** Identifies characters that act as bridges between different parts of the network.

Also calculated the number of unique connections for each character.

### 4. Interactive Network Visualization

Used Plotly to create interactive network graphs illustrating character relationships.

- Visualized the complete character network.
- Filtered visualizations to focus on the top 50 most connected characters.
- Examined individual book networks to identify changes in character importance.
- Used node connections to explore the structure of the character network.

### 5. Character Importance Over Time

Compared degree centrality across all five books to investigate how the importance of major characters changes throughout the series.

Tracked characters including:
- Eddard Stark
- Tyrion Lannister
- Jon Snow
- Jaime Lannister
- Cersei Lannister
- Sansa Stark
- Arya Stark

### 6. Community Detection Using Louvain

Applied the Louvain community detection algorithm to identify groups of closely connected characters.

- Used modularity-based community detection.
- Identified 14 distinct communities in the combined network.
- Visualized communities using different colors.
- Examined groups of characters with strong connections, including the Night's Watch, the Dothraki, and major Westerosi houses.

## Results and Findings

The analysis identified several interesting patterns across the five books:

- **Tyrion Lannister** had the highest overall degree centrality in the combined network.
- **Jon Snow** had the highest betweenness centrality, suggesting an important bridging role between different character groups.
- **Eddard Stark** was the most connected character in the first book.
- **Jaime Lannister** became the most connected character in the fourth book.
- **Jon Snow and Daenerys** were among the most connected characters in the fifth book.
- The Louvain algorithm identified 14 communities within the combined character network.

These findings illustrate how network analysis can reveal relationships, character importance, and community structures that may not be immediately obvious from the underlying text.

## Technologies Used

- Python
- Pandas
- NumPy
- NetworkX
- Scikit-learn
- Matplotlib
- Seaborn
- Plotly
- Python-Louvain
- Colorlover
- Google Colab

## Key Takeaways

- Applied graph theory to a real-world text-based dataset.
- Built and analyzed weighted, undirected networks.
- Implemented multiple network centrality measures.
- Created interactive network visualizations using Plotly.
- Applied Louvain community detection to identify character groups.
- Compared network structures and character importance across multiple books.
- Explored how relationships and influence change throughout a series.

## Project Context

This project was completed as part of an applied data science case study focused on network analysis, graph theory, and data visualization.

It demonstrates how computational methods can be used to investigate relationships and discover hidden structures within complex datasets.
