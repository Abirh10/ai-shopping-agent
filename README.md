# AI Shopping Assistant

A Streamlit chat app that lets you search, rate-check, and order products from
a small grocery store — by text description *or* by uploading a product photo.

## How it works

- [`shopping_agent.py`](shopping_agent.py) — the agent, built with LangChain's
  `create_agent` on Groq's `qwen/qwen3-32b`, with four tools:
  - `search_products` — keyword + price + organic filter search over a SQLite
    product catalog.
  - `get_rating` — average rating and review count for a product.
  - `checkout` — places an order and writes it to the `orders` table.
  - `describe_product_image` — sends an uploaded image to a vision model
    (`meta-llama/llama-4-scout-17b-16e-instruct`) to identify the product and
    turn it into a search query.
  - The system prompt enforces a strict **browse → rate → confirm → order**
    flow so the agent never checks out without explicit user confirmation.
- [`app.py`](app.py) — the Streamlit chat UI, plus a sidebar for "shop by
  image": upload a photo and the agent finds similar products in the store.
- [`reviews_api.py`](reviews_api.py) — aggregates ratings/review counts from the
  `reviews` table.
- [`setup_db.py`](setup_db.py) — builds `store.db` from scratch: 32 products
  across 7 categories (honey, oils, nuts, grains, tea/coffee, snacks, dairy
  alternatives) with realistic per-product reviews.
- [`store.db`](store.db) — the pre-built SQLite database (already populated —
  no setup step required, but you can rebuild it any time with `setup_db.py`).
- [`resources/`](resources) — sample product photos (`honey.png`, `oats.png`,
  `elephant.png`) you can use to try the "shop by image" feature.

## Setup

```bash
pip install -r requirements.txt
cp .env.example .env   # then fill in your GROQ_API_KEY
```

Get a free Groq API key at [console.groq.com](https://console.groq.com/keys).

## Usage

```bash
streamlit run app.py
```

Try things like:
- *"I want organic honey under $15 with 4+ rating"*
- Upload `resources/honey.png` from the sidebar and click **Find similar products**
- *"yes"* / *"order number 2"* to confirm a purchase once products are listed

To rebuild the database from scratch:

```bash
python setup_db.py
```
