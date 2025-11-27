Ocean Policy Patent Trend Scraper
1. Problem

There is no low-cost automated tool that tracks new patent filings related to ocean governance, marine technology, conservation, climate adaptation, blue economy systems, or marine infrastructure.
The available tools are proprietary and expensive, leaving policymakers, researchers, and early-stage founders blind to emerging technical signals.

2. Why This Matters

Ocean policy shifts follow technology shifts. If you cannot see the patents early, you cannot forecast regulatory change, investment priorities, or industry direction.
A simple scraper gives you a view of where innovation is actually happening instead of relying on guesswork.

3. First Principles

Strip the problem down to the bare mechanics.

Patent databases publish public HTML pages.

HTML can be fetched.

Text can be parsed.

Parsed data can be saved.

Saved data can be analyzed.

Trends emerge from repeated runs over time.

These are your only reliable components. Anything outside this is wishful thinking.

4. Brutal Constraints

List what limits you so you cannot lie to yourself.

No paid APIs.

Brave browser only, but scraping does not require a browser if HTML is accessible.

No machine learning until you have stable structured data.

Patent sites use inconsistent HTML layouts.

Some pages block aggressive scraping.

You have limited coding experience, so the architecture must be simple and strict.

5. Scope (V1 Only)

Define the smallest version that produces real value. No feature creep.

V1 provides:

A script that fetches one Google Patents search page for "ocean policy" and similar keywords.

Extracts title, link, publication date.

Saves to a CSV.

Runs manually.

No pagination.

No automation.

If it does more than this, you are sabotaging yourself.

6. Components You Must Build
You must build:

A scraper.py file that fetches one URL.

A parser.py that extracts structured fields.

A CSV writer.

A config file for search terms.

You are NOT building:

A full dashboard.

Auto-trend detection.

Instant ML insights.

Cloud deployment.

Anything requiring login or heavy infrastructure.

Earn those later.

7. Step by Step Roadmap (Senku Style)
Step 1: Fetch One Page

Goal: Prove you can retrieve HTML.

Hardcode one Google Patents query.

Print the raw HTML.

Success: The terminal shows HTML, not errors.

Step 2: Extract One Title

Goal: Prove you can parse one piece of information.

Identify the HTML tag containing the first patent title.

Print it.

Success: One clean title printed.

Step 3: Extract All Titles

Goal: Parse repeated elements.

Use a loop.

Handle missing tags gracefully.

Success: A list of several patent titles.

Step 4: Add Links

Goal: Turn it into real usable data.

Extract each patent’s link.

Combine title + link.

Success: Pairs printed without crashes.

Step 5: Add Publication Date

Goal: Build a data record.

Extract one consistent date field.

Combine title + link + date.

Success: All three fields appear for each entry.

Step 6: Save to CSV

Goal: Produce your first real artifact.

Use pandas.

Save to /data/raw/.

Success: CSV opens cleanly in Excel.

Step 7: Externalize Search Terms

Goal: Stop hardcoding.

Add config.json.

Store a list like ["ocean policy", "marine energy", "coastal engineering"].

Load terms inside the script.

Success: You can change keywords without touching code.

Step 8: One-Command Run

Goal: Make the scraper a repeatable tool.

Add a run.py file that calls the scraper.

One command: python run.py.

Success: End to end run without manual edits.

8. Version Roadmap
V1: Minimal Scraper (Required)

Single search page.

Three fields.

CSV output.

V2: Pagination

Detect and follow next-page links.

Append results.

V3: Multi-Keyword

Loop through config keyword list.

Save separate files.

V4: Basic Trend Analysis

Count occurrences of terms by year.

Produce simple bar charts.

V5: Visualization

Daily or weekly runs.

Folder for plots.

Export PNGs showing trend directions.

V6: Full Local Dashboard

Streamlit web interface.

Search, view, filter patents.

V7: Advanced Insights

NLP clustering.

Topic detection.

Emerging technology prediction.

Stop at V1 until it works cleanly.

9. Risks and Realistic Blockers

These are the things guaranteed to break if you ignore them.

Google Patents changes page structure often.

Repeated rapid scraping may get blocked.

Pagination structure varies across queries.

HTML parsing breaks on missing tags.

Some patents have incomplete metadata.

Running this on massive datasets requires batching.

You cannot fix what you refuse to acknowledge.

10. Success Criteria

You are done with V1 only when:

Running the script produces a CSV with at least 20 valid patents.

Title, link, and date are filled in at least 90 percent of rows.

No crashes.

One new keyword can be tested within five minutes by editing config.json.

You can rerun the scraper tomorrow with zero changes.

If you cannot hit all of these, you are not ready for V2.

11. Folder Structure
/ocean-policy-patent-scraper
    /src
        scraper.py
        parser.py
        run.py
    /data
        raw/
        processed/
    config.json
    requirements.txt
    README.md

12. Requirements
requests
beautifulsoup4
pandas

13. License

MIT License.
