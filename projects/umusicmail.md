# UMusicMail

**Current status:** Independently built prototype. The website is at [umusicmail.com](https://umusicmail.com).

When record labels send out unreleased songs, an ordinary download link can be forwarded without the label knowing. I built UMusicMail as an independent prototype and a possible alternative to StudioCDN. I wanted to see how a label could share unreleased tracks and have more control over who can download them.

My main design choice was combining three layers instead of relying on just one: time-limited download links that stop working after a set window, audio watermarking so a file carries a traceable mark, and delivery tracking to record when files are sent and accessed. I also explored deploying the setup on AWS to learn how those pieces fit together in the cloud.

Building UMusicMail taught me how security features and normal user convenience pull against each other, and how to test those ideas in a working prototype.
