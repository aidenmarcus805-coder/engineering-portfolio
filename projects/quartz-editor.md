# Quartz Editor

**Current status:** In development. The project website is at [quartzeditor.com](https://quartzeditor.com), and the source code is private.

I'm building Quartz Editor as a Premiere Pro assistant for people cutting footage from events, sports, family moments, and weddings. The goal is to analyze footage on your computer so it can help sort clips and suggest rough edits. You decide what makes the final cut.

Helping film weddings and seeing how the footage came together in the edit gave me the idea for Quartz Editor. I built the initial Premiere Pro prototype with TypeScript, Node.js, and Python and explored checks for sync, beats, and sharpness.

A key design choice is separating the code that makes suggestions from the code that checks and applies changes. It is like a helper writing notes on paper instead of grabbing the mouse and changing the timeline right away. Splitting those jobs makes it easier to check what a change will do before it touches a real project.

Quartz Editor is still in development, so I am actively testing and refining how these parts work together.
