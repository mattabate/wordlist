
# Wordlist for Puzzle Construction

**[► Download my Wordlist (TXT)](https://raw.githubusercontent.com/mattabate/wordlist/refs/heads/main/quickstart/matts_wordlist.txt)**

**[► Watch the Demo Video (YouTube)](https://www.youtube.com/watch?v=MpOs1ztzAgw)**

**[► Fill a Grid With It (Crossword Builder)](https://github.com/mattabate/crossword_builder)**

Welcome to my **Puzzle Constructor Wordlist** repository! This project provides a curated collection of words to aid you in creating crossword puzzles and other word-based games. Here you'll find: 

- a free-to-use scored wordlist of [~410,000 words](https://raw.githubusercontent.com/mattabate/wordlist/refs/heads/main/quickstart/matts_wordlist.txt), where the word scores were generated using an [AI / ML model](#1-aiml-scoring-algorithm),
- the ~60,000 words I have sorted by hand: [~35,000 approved](quickstart/sorted_words/approved.json) and [~25,000 rejected](quickstart/sorted_words/rejected.json),
- [every word I have collected](quickstart/all_words), ~630,000 of them, rated or not, with the wordlists each one came from, and
- a set of scripts for training your own AI scoring model (using examples of words you like and dislike).

A technical description and quickstart guide are provided below.  Email me with questions: mabate13@gmail.com.

## Table of Contents

1. [AI/ML Scoring Algorithm](#1-aiml-scoring-algorithm)
2. [Quickstart](#2-quickstart)
3. [License & Credits](#3-license--credits)

## 1. AI/ML Scoring Algorithm

![Training Diagram](wordlist/public/training_diagram.svg)
*Figure 1: Scoring Approach — Words and clues are converted to vectors using an embedding model. An SVM is trained to separate liked words (vectors) from disliked words (vectors), and final word scores are generated from this SVM.*

For [my wordlist](https://raw.githubusercontent.com/mattabate/wordlist/refs/heads/main/quickstart/matts_wordlist.txt), I started with ~600,000 words, collected from [3 major free-to-use wordlists](#credits). 
I manually labeled ~42,000 words  (`approved` or `disliked`) to train the SVM. The final wordlist was selected by distilling the initial 600,000 to the words that were either top scoring or had previously been approved.

I have kept sorting by hand since then. The lists in [`quickstart/sorted_words`](quickstart/sorted_words) now hold ~60,000 labels (last updated December 2026), and every word I rejected is removed from the scored list, which leaves ~410,000 words.

The full collection is in [`quickstart/all_words`](quickstart/all_words), one file per letter and one line per word, with its status (`approved`, `rejected` or `unrated`), its score if it is in the scored list, and its sources (named in [`quickstart/sources.json`](quickstart/sources.json)). Slurs are left out.

## 2. Quickstart

In this quickstart guide, you'll train your own scoring model and create a scored wordlist.

![Project Overview](wordlist/public/project_overview.svg)
*Figure 2: Project Overview*

### 2.1 Clone and Install Dependencies

Clone the repo and enter the project directory:

```bash
git clone git@github.com:mattabate/wordlist.git
cd wordlist
```

Initialize and install project dependencies with:

```bash
poetry init
poetry install
```

### 2.2 Set Up Environment  

First, copy `.env.template` to `.env`

```bash
cp .env.template .env
```

For now, you only need to add your OpenAI API key

```ini
SQLITE_DB_FILE=wordlist.db
EMB_MODEL=text-embedding-3-small
CLUES_SOURCE=wordlist/lib/clues.template.py
OPENAI_API_KEY=your-api-key-here
```

> _Note: By default, this project uses OpenAI’s `text-embedding-3-small` model._

Next, in the root directory, copy `search_config.template.yml` to `search_config.yml`.

```bash
cp search_config.template.yml search_config.yml
```
 > If you're interested in learning what the parameters in this file corespond to, and how to edit them to get a better scoring algorithm, ask ChatGPT - with the file and nothing else, it give's a pretty good desctiption.


Finally, if you want to include clues in your database, you'll need to configure a clue source.  Right now, `wordlist/lib/clues.template.py` contains a placeholder function:  

```python
def fetch_clues(word: str) -> str | None:
    """
    Given a word, return a str containing one or more clues for that word.

    Example:
    fetch_clues("Cat") -> "- Mouse catcher\n- Word with house or hobie\n- Certain sailboat, for short"
    """
    return None
```

Since `fetch_clues` returns `None`, no clues will be added to your database or used in training unless you define your own function.  

To add custom clues:  

1. Copy `clues.template.py` to `clues.py`:  

   ```bash
   cp wordlist/lib/clues.template.py wordlist/lib/clues.py
   ```

2. Modify `clues.py` to implement your own `fetch_clues` function.  
3. Update `CLUES_SOURCE` in `.env` to point to `wordlist/lib/clues.py`.  

This lets you integrate custom clues into your training process.

### 2.3 Create the Wordlist Database

Set up the SQLite database by running:

```bash
poetry run python3 scripts/create_db.py
```

This creates a `wordlist.db` file with key tables such as:

- **words** – stores each word, its clues, and status (`approved`, `rejected`, or `unchecked`).
- **sources** – records details about each word source.
- **word_model_score** – logs scores from various models.

### 2.4 Add a New Wordlist Source


To import words from a new wordlist (in Crossword Constructor TXT format) to your database, follow these steps:

1. **Create a Folder**: In the `sources/` directory, create a folder for the wordlist you'd like to incorporate (e.g., `sources/matts_wordlist/`).
2. **Add Files**:  
   - Place your scored wordlist TXT file into this folder.
   - Create a `config.yaml` with:
     ```yaml
     name: "matts_wordlist"
     url: "https://github.com/mattabate/wordlist"
     file_path: "sources/matts_wordlist/matts_wordlist.txt"
     ```
3. **Import to Database**:  
   Run the following command to add the words (and their scores) to the database:
   ```bash
   poetry run python3 scripts/add_wordlist.py --input matts_wordlist
   ```

*Repeat these steps for each additional wordlist source you want to add.*

> **Note:** As a starting example, I've provided my personal wordlist in the `quickstart/matts_wordlist.txt`. For additional resources and wordlists, consider the following:
> - [Chris's Jones Wordlist](https://github.com/christophsjones/crossword-wordlist)
> - [Spread the Word(list)](https://www.spreadthewordlist.com/)
> - [Peter Broda's Wordlist](https://peterbroda.me/crosswords/wordlist/)

### 2.5 Manually Sort Words

Refine your wordlist by manually approving or rejecting words. This curated data is essential for training your model.

![Sorting Tool](wordlist/public/api_sort.png)

- **Input File**:  
  The tool uses `inputs/manually_sort_words.json` for its word queue. If the file or `inputs/` directory doesn’t exist, it will be created automatically on the first run. The file should contain a json list 
  
  ```
  [
      "MATT", 
      "MATTE", 
      "MATTRESSPADS", 
      ...
  ]
  ```
  
- **Run the Tool**:  
  Launch the sorting interface with:
  ```bash
  poetry run python3 scripts/manually_sort_words.py
  ```
  
- **Interface Features**:  
  The application displays one word (with clues) at a time. You can:
  - **Accept** a word.
  - **Reject** a word.
  - **Pass** if unsure.
  - **Google** the word for more context.
  - **Undo** a rejection if needed.

### 2.6 Train the SVM Model

Once you've sorted your words, train an SVM model using your approved and rejected words. This model will help score the words based on your preferences.

Run the training script with:

```bash
poetry run python3 scripts/train_svm.py
```

The script will:
- Load approved and rejected words from the database.
- Train an SVM model and display its score and training duration.
- Prompt you to save the model as a pickle file in the `models/` directory (with metadata recorded in the database).

### 2.7 Generate Scored Wordlist

After training your model, score the words in your database using:

```bash
poetry run python3 scripts/score_words.py --model <model_id>
```

This command computes scores for your words based on the trained model and saves them to the database. Run this step once per model to generate the final wordlist (in Crossword Constructor format).


### 2.8 Additional Scripts

For every word in the database without clues, try to find clues:
```bash
poetry run python3 scripts/update_clues.py
```

Make a histogram showing the distribution of scores in my wordlist
```bash
poetry run python3 scripts/wordscore_histogram.py --input <scores_json_path>
```

## 3. License & Credits

### License

This project is distributed under a [Creative Commons Attribution-NonCommercial-ShareAlike 4.0 International License](https://creativecommons.org/licenses/by-nc-sa/4.0/). In short, you are free to:

- **Share** — copy and redistribute the material.
- **Adapt** — remix, transform, and build upon the material.

*Under the conditions that you:*

1. **Give Attribution** – Credit the original source.
2. **Use Non-Commercially** – No commercial use allowed.
3. **ShareAlike** – Distribute modifications under the same license.

### Credits

- **Community Wordlists**:  My personal wordlist borrows words from numerous excellent community wordlists, including:
  - [Chris's Jones Wordlist](https://github.com/christophsjones/crossword-wordlist)
  - [Spread the Word(list)](https://www.spreadthewordlist.com/)
  - [Peter Broda's Wordlist](https://peterbroda.me/crosswords/wordlist/)

- **Contributors**: Thank you to everyone who has contributed suggestions, code, and feedback.  In particular
  - **John Kugelman**, who reached out with his [wordlist](https://github.com/jkugelman/crossword/blob/main/wordlists/jkugelman-wordlist.txt)  and [clues](https://github.com/jkugelman/crossword/blob/main/wordlists/jkugelman-clues.txt) to incorporate.
