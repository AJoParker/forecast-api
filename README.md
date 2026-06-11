# WebApplication1

Hi! 👋 You've found my .NET 10 sandbox. There's not much here yet — this is the stock `dotnet new webapi` scaffold with a single weather forecast endpoint, and I'm keeping it around as a place to poke at the new bits of .NET 10 without ceremony.

So: please don't read this expecting a product. It's a playground.

## What's in the box

- One minimal API endpoint: `GET /weatherforecast` — returns five days of charmingly random weather.
- OpenAPI document served at `/openapi/v1.json` (Dev only).
- A Scalar API reference UI at `/scalar/v1` (also Dev only) — much prettier than Swagger, fight me.
- That's the whole tour. Thank you for coming.

## Running it

```bash
dotnet run                          # http  → http://localhost:5141
dotnet run --launch-profile https   # https → https://localhost:7051
```

Or, if you'd rather Docker:

```bash
docker build -t webapplication1 .
docker run --rm -p 8080:8080 -e ASPNETCORE_ENVIRONMENT=Development webapplication1
```

(The `ASPNETCORE_ENVIRONMENT=Development` override is how you get the OpenAPI and Scalar endpoints in the container — they're gated to Development.)

## Tech

- .NET 10 (`net10.0`)
- ASP.NET Core minimal APIs
- `Microsoft.AspNetCore.OpenApi` for the doc
- `Scalar.AspNetCore` for the UI
- `Swashbuckle.AspNetCore` is in the csproj but not wired up — leftover from when I was deciding between it and Scalar. Scalar won.

## Status

Active, but only in the "I'll mess with it when I feel like it" sense. No roadmap, no issues, no promises. If it accidentally turns into something real, I'll update this README. Until then, weather forecast endpoint it is.
