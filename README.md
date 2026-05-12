# Support Ticket Classification & Prioritization System

## 🚀 Project Overview
In a fast-paced business environment, manually sorting through customer support tickets is slow and prone to human error. This project implements a **Machine Learning decision-support system** that automatically:
1. **Categorizes** tickets (e.g., Technical Issue, Billing, Account Query).
2. **Prioritizes** tickets (High, Medium, Low) based on urgency and content.

This automation reduces response time, ensures critical issues are handled first, and helps support teams scale efficiently.

## 🛠️ Tech Stack
- **Language:** Python 3.11
- **Libraries:** 
  - `Scikit-Learn` (Multi-output Random Forest Classification)
  - `NLTK` (Text cleaning and Lemmatization)
  - `Pandas` (Data manipulation)
  - `Regex` (Text preprocessing)

## 📊 How It Works
The system follows a classic NLP (Natural Language Processing) pipeline:

1. **Text Preprocessing:** Raw ticket descriptions are cleaned by removing special characters, converting to lowercase, and removing "stop words" (common words like 'the', 'is').
2. **Lemmatization:** Words are reduced to their root form (e.g., "charging" becomes "charge") to help the model understand intent.
3. **Vectorization (TF-IDF):** The cleaned text is converted into numerical features using *Term Frequency-Inverse Document Frequency*, which highlights the most meaningful words.
4. **Multi-Output Modeling:** A `Random Forest Classifier` is wrapped in a `MultiOutputClassifier` to predict two distinct labels (Category and Priority) simultaneously from a single input.

## 📈 Key Features
- **Automated Triage:** Instantly routes tickets to the correct department.
- **Urgency Detection:** High-priority keywords trigger "High" status for immediate action.
- **Scalability:** Capable of processing thousands of tickets in seconds.

## 💻 Installation & Usage
1. Clone the repository:
   ```bash
   git clone [https://github.com/FiraolTegenu/Support-Ticket-ML-Classification.git](https://github.com/FiraolTegenu/Support-Ticket-ML-Classification.git)
