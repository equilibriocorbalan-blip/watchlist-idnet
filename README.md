# ID reader .NET — Entrance watchlist alert

Flags anyone on a small watchlist at an entrance. This repo is the ID reader .NET version (C#).

Each capture is checked against a short list; a hit alerts security rather than blocking the door.

Biometrics are handled by the FaceOnLive engine; this repo is mostly glue around it.

## Build and run

1. Start the document service on port 8082.
2. Run `dotnet run` and open the address the console shows.
3. Use flat, evenly lit photos of documents when you test.

## Files

- `Check.csproj`
- `Program.cs`
- `frontend/index.html`
- `frontend/styles.css`
- `frontend/app.js`

## Worth knowing

The document service returns raw JSON, not a wrapper. Check `errorCode` first.

## See also

A fuller orchestrated version (doc scan, match, liveness) is at https://github.com/faceonlive/idv-agent.

Rough edges are mine; let me know and I'll patch them.
