# CrewNotice

**Current status:** In development.

CrewNotice is a tablet app I am developing for filling out agricultural forms. Out in the field, internet service can drop out or barely work at all. If a form app needs a steady connection just to open a page or save an answer, people can lose their work or get stuck waiting.

My core design choice was making the app offline-first using a local SQLite database right on the tablet. SQLite stores the form data on the device itself, so someone can open a form, type in entries, and save them even when there is no signal. Another important choice was building the interface in both English and Spanish from the start, rather than treating a second language as an afterthought.

Submitted forms are locked against further edits. I tested filling out forms on a Samsung tablet with a stylus.

Because CrewNotice is still in development, I am focused on making local storage and bilingual screens clear and reliable before thinking about deployment.
