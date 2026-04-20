Aniwatch-export-fix
Now export all your aniwatch old anime effortlessly A browser-based tool that parses your AniWatch "Continue Watching" history pages, looks up the correct MyAnimeList IDs via the Jikan API, and exports a standard XML file you can import directly into MyAnimeList or AniList. No account needed. No backend. Runs entirely in your browser.

How it works AniWatch uses its own internal IDs for anime entries. MyAnimeList and AniList use different IDs. This tool bridges the gap by taking your watch history HTML, extracting anime titles, querying the free Jikan API (a MAL wrapper) to find the correct MAL IDs, and packaging everything into a valid XML export file.

Step 1 — Save your AniWatch pages

Log into your AniWatch account and go to your profile Click Continue Watching In your browser, press Ctrl+S (Windows/Linux) or Cmd+S (Mac) In the save dialog, set the format to Webpage, HTML Only (not "Complete" — you only need the HTML file, not the assets) Save the file somewhere easy to find If your watch history spans multiple pages (page 2, page 3, etc.), repeat this for each page — navigate to the next page and save each one separately

Step 2 — Upload to the tool

Open the tool Drag and drop all your saved HTML files onto the upload zone, or click the zone to browse and select them (hold Ctrl/Cmd to select multiple files at once) The tool will parse each page and show you a preview of all detected anime, with duplicates across pages merged automatically Check the detected list looks right before proceeding

Step 3 — Look up MAL IDs

Click Look up MAL IDs The tool queries the Jikan API for each title one at a time (with a small delay to respect rate limits) Watch the progress — a green dot means the ID was found, amber means it wasn't found automatically When the lookup finishes, any titles that couldn't be matched will appear in a Manual IDs needed section



Step 4 — Download and import

Type a filename in the output box (default is animelist) Click Download — this saves animelist.xml (or whatever you named it)

Importing to MyAnimeList

Go to your MAL profile Navigate to Import/Export (under Profile settings) Choose Import Anime List Upload the .xml file MAL will add all entries with status set to "Completed"

Importing to AniList

Go to Settings on AniList Click Import Select MyAnimeList XML as the import type Upload the .xml file

Notes

All entries are exported with status Completed, score 0, and times watched 1 — you can edit these on MAL/AniList after importing If an anime couldn't be found and you leave its ID field blank, the tool falls back to a placeholder ID — check those entries manually after importing The Jikan API has a rate limit of roughly 3 requests per second; the tool paces requests automatically so you shouldn't hit it No data is sent anywhere except the Jikan API (api.jikan.moe) for title lookups — your HTML files stay in your browser