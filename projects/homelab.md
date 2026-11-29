# Homelab

**Current status:** Ongoing personal setup. I keep network and access details private.

My homelab is a repurposed Intel NUC mini-computer running Ubuntu and Docker. Instead of letting an older computer sit in a closet, I use it to run my own deployments, a PostgreSQL database, and internal services for my projects.

A key design choice was running services inside Docker containers instead of installing everything directly onto Ubuntu. Containers act like separate boxes for each program, which makes it much easier to update one service or restart it without breaking the others.

I also rely on monitoring and a battery backup. Monitoring lets me spot when a service stops working or runs low on resources before a small problem turns into a bigger one. A battery backup gives the computer time to stay on through a brief power blink or shut down cleanly during an outage, which helps protect the database from getting corrupted.

Running this small server has been a practical way to learn how software behaves after you deploy it.
