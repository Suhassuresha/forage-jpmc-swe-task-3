# JPMC Software Engineering Virtual Experience — Task 3

React and TypeScript exercise that streams simulated quotes, calculates the midpoint for two stocks, derives their price ratio, and visualizes the ratio with upper and lower reference bounds in FINOS Perspective.

## Run locally

Requirements: Node.js, npm, Python 3, and pip.

Install the front-end dependencies from the repository root:

```bash
git clone https://github.com/Suhassuresha/forage-jpmc-swe-task-3.git
cd forage-jpmc-swe-task-3
npm install
```

Install the datafeed dependency:

```bash
python -m venv .venv
source .venv/bin/activate  # Windows: .venv\Scripts\activate
pip install -r datafeed/requirements.txt
```

Start the quote feed in one terminal:

```bash
cd datafeed
python server3.py
```

From the repository root in a second terminal:

```bash
npm start
```

The browser app expects the feed at `http://localhost:8080/query`. Leave both processes running while viewing the stream.

## Project structure

- `src/App.tsx` — starts the quote stream.
- `src/DataManipulator.ts` — calculates midpoints, ratio, timestamp, and ±5% bounds.
- `src/Graph.tsx` — writes derived rows to a FINOS Perspective table and renders a line view.
- `datafeed/server3.py` — serves generated sample quotes.

This is a Forage learning exercise with synthetic data. It is not a live trading system or investment tool.
