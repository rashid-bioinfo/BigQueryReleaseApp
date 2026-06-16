# BigQuery Release Notes Tracker & Tweet Composer

A premium web application built using Python Flask, vanilla HTML5, CSS3, and JavaScript that tracks BigQuery release notes and provides an interactive dashboard with filtering, search, and a direct Tweet composer tool.

## Key Features

1. **Live XML Feed Fetcher & Parser**: Automatically scrapes, parses, and formats the official BigQuery Release Notes Atom Feed (`https://docs.cloud.google.com/feeds/bigquery-release-notes.xml`) in real-time.
2. **In-Memory Caching**: Caches feed contents for 10 minutes (or on-demand bypass) to avoid repetitive external requests, providing sub-millisecond response times.
3. **Sub-Item Release Splitting**: Intelligently separates combined daily release logs (e.g. standard daily logs with multiple h3 headings) into individual update cards sorted by release categories.
4. **Client-Side Live Filtering**: Filter instantly by update types (`Feature`, `Changed`, `Issue`, `Deprecated`) and search updates using real-time keywords.
5. **Interactive Tweet Composer (X Intent)**: Opens a premium modal to draft, customize, and preview tweets of any release. Includes:
   - Automated message styling (appends date, category tags, and direct source link).
   - Smart character limits: Twitter's URL-shortening behavior is simulated, counting all URLs as 23 characters to match X.com's actual limit.
   - Dynamic UI indicators (turns amber/red as you approach/exceed limits).
6. **Quick Share Tools**: Single-click actions to copy the plain text, copy the direct release note anchor link, or visit the official source.
7. **Premium Glassmorphic Aesthetics**: Sleek dark-mode user experience utilizing radial glowing gradients, backdrop-filters, custom animations, custom scrollbars, and high-quality inline SVG icons.

---

## Technical Stack

* **Backend**: Python 3 (Flask, Requests, BeautifulSoup4)
* **Frontend**: HTML5, Vanilla CSS3 (Custom design system), Vanilla JavaScript (ES6)

---

## Getting Started

### Prerequisites

* Python 3.10+ installed on your system.

### Installation & Run

1. Clone or navigate to the workspace directory:
   ```bash
   cd bq-releases-notes
   ```

2. Create a virtual environment and install dependencies:
   ```bash
   python3 -m venv .venv
   source .venv/bin/activate  # On macOS/Linux
   pip install flask requests beautifulsoup4
   ```

3. Run the Flask application:
   ```bash
   python app.py
   ```

4. Open your browser and navigate to:
   [http://localhost:5000](http://localhost:5000)

---

## Codebase Architecture

```
├── app.py                  # Flask Application Server (Feed retrieval, parsing, & caching)
├── templates/
│   └── index.html          # Main Web Interface structure & Modals
└── static/
    ├── css/
    │   └── style.css       # Visual Design System (Tokens, Glassmorphism, Animations)
    └── js/
        └── app.js          # App state, Event handling, client filters, & Tweet composer
```

* **[app.py](file:///Users/rashid/31_upskillingAgenticAI/1_5dayAIAgentsIntensiveVibeCodingCourseWithGoogle/agy-cli-projects/bq-releases-notes/app.py)**: Retreives the Atom feed, extracts `<entry>` blocks, and uses `BeautifulSoup` to split `content` tags by `<h3>` headings. Returns structured JSON containing specific ID, Date, Update Type, HTML Content, Plain Text, and Anchor URL.
* **[style.css](file:///Users/rashid/31_upskillingAgenticAI/1_5dayAIAgentsIntensiveVibeCodingCourseWithGoogle/agy-cli-projects/bq-releases-notes/static/css/style.css)**: Implements CSS variable-based styling, layout cards, skeletons for shimmer loading states, and full responsive queries for mobile.
* **[app.js](file:///Users/rashid/31_upskillingAgenticAI/1_5dayAIAgentsIntensiveVibeCodingCourseWithGoogle/agy-cli-projects/bq-releases-notes/static/js/app.js)**: Orchestrates DOM events, updates character counts, and interfaces with the Web Intent API for X.
