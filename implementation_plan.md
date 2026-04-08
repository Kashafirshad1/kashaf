# Bilingual Lexicon Application - Implementation Plan

## Goal Description
Develop a web-based Bilingual Lexicon application for Shahmukhi Punjabi. It will take Shahmukhi text as input (file upload or direct paste) and display lexical findings including Urdu meaning, English meaning, Part of Speech (POS), Semantic Category, word frequency, and multiple meanings (if any). The project will use a pipeline-based modular structure and provide download options for the results.

## Proposed Changes

### Core Structure
The project will use Python (Flask) for the backend to handle the text processing and modular pipelines, and vanilla HTML/CSS/JS for the frontend.

#### [NEW] Backend Main Entry (file:///C:/Users/mian/.gemini/antigravity/scratch/bilingual_lexicon/app.py)
* Initialize Flask application
* Define endpoints for single word lookup, bulk text processing, and file handling
* Integrate all independent modules for a complete data flow

#### [NEW] Database Management (file:///C:/Users/mian/.gemini/antigravity/scratch/bilingual_lexicon/modules/database_management.py)
* Initialize connection to SQLite or JSON data source (`data/lexicon.json`)
* Functions to query the lexicon for meanings, POS, and semantic categories

#### [NEW] Input & Corpus Processing (file:///C:/Users/mian/.gemini/antigravity/scratch/bilingual_lexicon/modules/input_processing.py)
* Functions to extract text from file uploads (.txt, .docx) or raw text input
* Tokenization and Shahmukhi character normalization/cleaning

#### [NEW] Frequency Computation (file:///C:/Users/mian/.gemini/antigravity/scratch/bilingual_lexicon/modules/frequency_computation.py)
* Count word occurrences across the provided text corpus

#### [NEW] Lexical Mapping (file:///C:/Users/mian/.gemini/antigravity/scratch/bilingual_lexicon/modules/lexical_mapping.py)
* Map Shahmukhi tokens to their corresponding Urdu and English meanings
* Handle ambiguity (fetching multiple meanings if available)

#### [NEW] Linguistic Analysis (file:///C:/Users/mian/.gemini/antigravity/scratch/bilingual_lexicon/modules/linguistic_analysis.py)
* Assign Part of Speech (POS) tags
* Assign Semantic Categories

#### [NEW] Output Generation (file:///C:/Users/mian/.gemini/antigravity/scratch/bilingual_lexicon/modules/output_generation.py)
* Format the aggregated data into a structured format for the API Response
* Provide functions to generate downloadable Text or Word documents

#### [NEW] Data Repository (file:///C:/Users/mian/.gemini/antigravity/scratch/bilingual_lexicon/data/lexicon.json)
* A sample dataset containing mappings from Shahmukhi to Urdu/English with linguistic metadata

### Frontend Structure

#### [NEW] Web UI (file:///C:/Users/mian/.gemini/antigravity/scratch/bilingual_lexicon/static/index.html)
* Simple, clean UI with Shahmukhi input textbox, file upload option, search button, results display section, and download buttons.

#### [NEW] Styling (file:///C:/Users/mian/.gemini/antigravity/scratch/bilingual_lexicon/static/styles.css)
* Modern CSS aesthetic (e.g., glassmorphism, clean typography, responsive layout)

#### [NEW] Client Logic (file:///C:/Users/mian/.gemini/antigravity/scratch/bilingual_lexicon/static/app.js)
* Handle form submissions, fetch data from the backend API, render data in a table, and trigger file downloads.

## Verification Plan

### Automated Tests
* We will write a small python test script `test_modules.py` to test each backend module independently before integration.

### Manual Verification
* Run the Flask app with `python app.py` and open the local development URL.
* Test Scenario 1: Copy-paste Shahmukhi text, click search, and verify the displayed table for Urdu/English mappings, POS, frequency, and semantic category.
* Test Scenario 2: Upload a `.txt` file with Shahmukhi text and verify the table.
* Test Scenario 3: Test downloading the Output in Text and Word format and open the downloaded files to ensure formatting is correct.
