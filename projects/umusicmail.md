# UMusicMail

**Current status:** Independently built prototype. The website is at [umusicmail.com](https://umusicmail.com).

UMusicMail is a prototype I built to test ways of sending music files more securely. When someone shares an unreleased track, a plain download link can be forwarded anywhere without the sender knowing. I wanted to see how a small web app could give the sender more control over how files move around.

My main design choice was combining three layers instead of relying on just one: time-limited download links that stop working after a set window, audio watermarking so a file carries a traceable mark, and delivery tracking to record when files are sent and accessed. I also explored deploying the setup on AWS to learn how those pieces fit together in the cloud.

Building UMusicMail taught me how security features and normal user convenience pull against each other, and how to test those ideas in a working prototype.
