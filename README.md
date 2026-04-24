# bw-hack

## Setup

```bash
python -m venv .venv
# Windows
.venv\Scripts\activate
# macOS / Linux
source .venv/bin/activate

pip install -r requirements.txt
```

Copy `.env.example` to `.env` and fill in any required values.

## Project layout

```
bw-hack/
├── src/            # source code
├── tests/          # tests
├── requirements.txt
├── .env.example
└── README.md
```

## Running

```bash
python -m src
```
