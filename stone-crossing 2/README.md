# Stone Crossing

A standalone two-player online board game. The website and multiplayer server use only built-in Node.js modules, with no package dependencies or API keys.

## Run locally

Install Node.js 20 or newer. Extract this folder, open a terminal in it, then run:

```
npm start
```

Open http://localhost:3000. Open a private/incognito window for a second guest session. To play across devices on the same network, use the host computer's LAN IP and allow the port through its firewall.

## Publish online

Deploy this entire folder (not just the public folder) to a Node.js web service that supports a persistent process, such as Render or Railway. Set the start command to `npm start`, use Node 20+, and let the host assign the PORT environment variable. Enable HTTPS. The service's public HTTPS URL is the link to share with friends or place on your portfolio. Do not deploy as a static-only website; matchmaking, move validation and room locking require the server. A Dockerfile is included for container hosts. A Render configuration is included for a single web service. Hosting may require an account or payment; no hosting account has been connected, and this package has not been published.

## Rules and decisions

The six-by-six board uses mirrored W1–W18 and B1–B18 identifiers. Each side begins with six stones; White starts after a server-generated fair coin toss. One orthogonal adjacent empty position per move; no jumps, diagonals, captures or shared positions. First to move all six stones to the opposite base wins. Default 30 seconds per move; 5–600 second custom time allowed. Timeout and resignation lose; mutual draw, blocked draw, rematches and reconnecting to the same guest seat are supported. Turn deadlines continue on disconnect; a disconnected player forfeits after 60 seconds unless the turn clock expires first. Room state is private to its two seats. Guests use local browser storage for a random session token. No personal contact information or chat is requested.

## Scope and limitations

Single-process in-memory server; matches and sessions reset on restart or redeployment. Run one instance only. For durable games and horizontal scaling, add persistent shared storage and distributed concurrency controls before a large public launch. Clients synchronize via authenticated polling at roughly 850 ms intervals; clocks use server deadlines. Network latency may delay display updates but not server validation. Waiting rooms expire after two minutes without activity; completed rooms expire after one hour. This is a working MVP, not a security-audited production platform. Test your actual deployed public URL on separate devices before sharing broadly.

## Tests

`npm test` runs game rule and HTTP integration tests. No dependencies are needed.
