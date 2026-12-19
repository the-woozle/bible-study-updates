# Bible Study app updates

This is where the Bible Study app looks for new versions of itself. You don't need to download anything from here. The app checks on its own and tells you when a new version is ready.

Each release has two files:

* `app-N.html.gz` is the app's page: the screens, the built in Bibles, and the study notes.
* `update.txt` says which version is newest, what its fingerprint is, and what changed. It is signed, and the app refuses anything that isn't signed by the right key or doesn't match its fingerprint.

There are no API keys, passwords, notes, highlights, or personal information in these files. Anyone who uses the app enters their own key on their own phone, and it stays there.

## Where the information comes from

The app repacks these sources. The same credits are in the app under Settings.

* Bible texts: Berean Standard Bible (public domain), King James Version, American Standard Version, Young's Literal Translation, and New Heart English Bible, by way of [scrollmapper/bible_databases](https://github.com/scrollmapper/bible_databases)
* Hebrew, Greek, grammar, and dictionary data: [STEPBible.org](https://github.com/STEPBible/STEPBible-Data) and Tyndale House, Cambridge, CC BY 4.0, trimmed and repacked
* People, places, and events: [Theographic Bible Metadata](https://github.com/robertrouse/theographic-bible-metadata), CC BY SA 4.0, shortened. The shortened data is shared under the same license.
* Who is speaking: [MACULA Quotation and Speaker Data](https://github.com/Clear-Bible/speaker-quotations), Clear Bible, CC BY 4.0, and Glyssen, SIL and Faith Comes By Hearing, MIT
* Related passages: [OpenBible.info](https://www.openbible.info/labs/cross-references/), CC BY
* Map shapes: [Natural Earth](https://www.naturalearthdata.com), public domain

The background notes, timeline, and summaries of disagreements were written by Claude, an AI, and have not been checked by a scholar.
