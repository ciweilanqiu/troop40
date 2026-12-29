# Troop 40 Website

The website for Troop 40, Rockville Centre, NY. It's plain HTML, CSS and JavaScript, hosted free on GitHub Pages.  This site can be accessed at: [https://www.rvc-troop40.com](https://www.rvc-troop40.com).

Only members of the Troop 40 RVC organization can make changes to this repo and website.

## Adding events and photos

Events, photos and the home page slideshow are managed with **[Pages CMS](https://app.pagescms.org)**, a free website that gives you simple forms instead of code. Every save updates the live site about a minute later.

To contribute, you will need a free GitHub account.  The admin will need to add your name to the GitHub organization.

Once you have been added, to create an event:

1. Go to **https://app.pagescms.org** and sign in with GitHub.
2. Open the **troop40** repo.

**Add an upcoming event:** **Events** > **Add an entry**. Fill in the name, type, date, times, location and details, then **Save**.
- Leave *Start time* blank for all-day events such as campouts.
- Fill in *Last day* only for multi-day trips.
- The event appears on the Calendar page, on the home page's "Coming Up" list, and in the calendar families subscribe to.

**After an event:** open it again, upload **Photos** and write a short **Recap**, then **Save**. Once the event's date has passed it moves to the **Past Events** page automatically, with its photos as a slideshow. The first photo is the cover: it is the one shown in the "What We Do" strip on the home page.

**Change the home page slideshow:** **Home page slideshow** > add or remove photos > **Save**. Wide (landscape) photos look best.

Photos can come straight from a phone. On each save, the site automatically shrinks large photos and removes their hidden location (GPS) data.

**Youth Protection:** use first names only, and post photos only of scouts whose parents have given permission.

## Developers

This section is for changing the site itself: its pages, layout, styling or code. You don't need any of it to add events and photos.

### How it works

The core website uses html, css, and javascript to render the site.  A python script, build.py, turns the various files into a readable website.

**Edited by developers:**

These files are managed and edited by developers

```
index.html, events.html, past-events.html, about.html, join.html, contact-us.html
                          The pages. The header and footer are copied in each one, so change them all.
css/styles.css            All styling (colors are at the top)
js/main.js                Calendar, event cards, galleries, slideshow, mobile menu
js/fx.js                  Visual effects (scroll fades, sparks, Scout Law popups)
.pages.yml                The Pages CMS forms. Field names must match build.py and main.js.
scripts/build.py          Turns content/ into the files the site reads
.github/workflows/deploy.yml   Runs the build and publishes on every push to main
```

**Edited by content creators**

We are using Pages CMS for semi-technical users to create events on the site.

Pages CMS and the site's code never touch the same files. When someone saves in Pages CMS, it writes a small data file to `content/` (and photos to `images/uploads/`) and commits it to GitHub. That commit starts a GitHub workflow that runs `scripts/build.py`. The script turns the content files into the data the pages read, shrinks photos, builds the calendar feed, and publishes the site. The HTML pages have no events written into them; JavaScript loads them from those data files when the page opens.

**Written by Pages CMS** (edit through the CMS, not by hand):

```
content/events/*.json     One file per event
content/slideshow.json    Home page slideshow photos
images/uploads/           Uploaded photos
```

**Created by the build** (not saved in the repo): `data/events.json`, `data/slideshow.json`, `calendar.ics` (the calendar families subscribe to), `data/ics/` (one "add to calendar" file per event) and `images/thumbs/` (small gallery copies of photos). You need to run the build before previewing, or the home page and Past Events will be empty.

### Preview on your computer

Use this to see your changes before they go live.

**One-time setup.** The build needs Python 3.10 or newer; this project uses 3.12, the same as the GitHub workflow. [uv](https://docs.astral.sh/uv/) installs it for this project only, without touching the Python that comes with your computer.

1. Install uv: `brew install uv` (Mac) or `winget install astral-sh.uv` (Windows).
2. In a terminal, in the project folder, run:
   ```
   uv venv
   uv pip install -r requirements.txt
   ```
   uv reads `.python-version` and downloads Python 3.12 if needed. The `.venv/` folder it creates stays on your computer and is not saved in the repo.
3. In VS Code: **Cmd+Shift+P** (Mac) or **Ctrl+Shift+P** (Windows) > **Python: Select Interpreter** > pick the one marked `.venv`.

**Each time you preview:**

1. Build the data files: `uv run python scripts/build.py`
2. Start a local web server: `uv run python -m http.server 8000` (leave it running; open a second terminal for anything else).
3. Open **http://localhost:8000** in your browser. Refresh after each change; press **Ctrl+C** in the server's terminal to stop it.

Instead of steps 2 and 3 you can install the **Live Server** extension in VS Code (by Ritwick Dey), then right-click `index.html` > **Open with Live Server**. It reloads the page on every save.

**Don't open `index.html` straight from disk** (double-clicking it, or "Open in Integrated Browser"). Browsers block the page from loading its data files that way, so the home page shows a plain green banner and placeholder cards instead of photos and events. The address must start with `http://`, not `file://`.

**Pull before you edit locally.** Pages CMS saves straight to GitHub, so in VS Code click **Sync Changes** before making your own edits.