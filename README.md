# Product Q&A with web scraping, RAG and GPT-3.5 Turbo

Answers product questions stored in MySQL. For each unanswered question the script scrapes the product's page and asks GPT-3.5 Turbo to answer from that page only, then writes the answer back to the table.

This is the simpler of two versions. [The Llama 3 version](https://github.com/saisuseelmohan2003/Automated-Question-Answering-System-Using-Web-Scraping-RAG-and-Llama-3-with-Ollama) adds question screening against five rejection rules and runs the model locally on Ollama.

## How it works

1. **Read.** Select every row of `questions_table` whose `answers` column is NULL (columns used: `urls`, `questions`, `product_type`, `answers`).
2. **Retrieve.** Scrape the row's product page with requests and BeautifulSoup: title, features, key features, description, product information and specifications.
3. **Answer.** Send the scraped context and the question to GPT-3.5 Turbo (up to 150 tokens), with a system instruction to answer only relevant questions. Off-topic questions get "I can't answer".
4. **Write.** Update the row's `answers` column and commit. Rows whose scrape or answer fails are skipped and stay unanswered for the next run.

## Tech stack

| Part | Tool |
|---|---|
| Language | Python 3 |
| Answers | OpenAI Chat Completions, GPT-3.5 Turbo (pre-1.0 SDK) |
| Scraping | requests, BeautifulSoup |
| Storage | MySQL (`mysql-connector-python`) |

## Run it

1. Install the packages. The script uses the pre-1.0 OpenAI SDK (`openai.ChatCompletion`), so pin it:

   ```bash
   pip install "openai<1.0" requests beautifulsoup4 mysql-connector-python
   ```

2. Create `questions_table` with at least the columns `urls`, `questions`, `product_type` and `answers`, and load your questions with `answers` left NULL (rows holding an empty string are skipped, because the script selects `answers IS NULL`).
3. In `Final Code for github.py`, fill in the five MySQL settings and the OpenAI API key. `MYSQL_PORT` defaults to `3306`.
4. Run `python "Final Code for github.py"`.

## Results and limits

- Status: the first version; the Llama 3 build adds screening and runs the model locally.
- Retrieval is the live product page, not a vector index.
- The scraper's selectors match JioMart product-page markup as of 2024.
- It relies on the legacy OpenAI SDK; moving to the v1 client means replacing `openai.ChatCompletion.create` with `client.chat.completions.create`.
- No evaluation numbers for this version.

Author: [Sai Suseel Mohan Saride](https://github.com/saisuseelmohan2003) · [Portfolio](https://saisuseelmohan2003.github.io)
