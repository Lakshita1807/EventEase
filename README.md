<div align="center">

# EventEase

**Explore upcoming events with reusable Blazor components.**

![C#](https://img.shields.io/badge/C%23-512BD4?style=flat-square)
![Blazor](https://img.shields.io/badge/Blazor-512BD4?style=flat-square)
![Bootstrap](https://img.shields.io/badge/Bootstrap-7952B3?style=flat-square)
![Status](https://img.shields.io/badge/Status-Learning%20prototype-blue?style=flat-square)

[Project documentation](https://lakshita1807.github.io/EventEase/) • [Features](#features) • [Run locally](#getting-started) • [Project structure](#project-structure) • [Security](#security)

</div>

> **Demo status:** GitHub Pages hosts the project documentation, not the runnable Blazor app. Follow the local setup below to try it.

## Overview

EventEase is an ASP.NET Core Blazor learning project that demonstrates a component-based event listing interface using sample event data. It explores reusable Razor components, parameter binding, routing, server-side rendering and responsive styling.

## Features

| Feature | Description |
| --- | --- |
| Upcoming events | Browse sample event names, dates and locations at `/events`. |
| Reusable event cards | Display event data with a consistent, Bootstrap-styled layout. |
| Component-based architecture | Separate event models, components and shared layouts. |
| Blazor starter pages | Explore counter and weather examples alongside the event listing. |

## Tech stack

- **Language:** C#
- **Framework:** ASP.NET Core Blazor / .NET 9 (original coursework target)
- **UI:** Razor components and bundled Bootstrap 5.3.3
- **Data:** In-memory sample events; no external API or database required

## Getting started

The existing project targets .NET 9, which is no longer supported. Use the project locally for coursework only; migrate to a supported release such as .NET 10 LTS before any public deployment. See Microsoft's [support policy](https://dotnet.microsoft.com/en-us/platform/support/policy/dotnet-core).

```bash
git clone https://github.com/Lakshita1807/EventEase.git
cd EventEase
dotnet restore EventEaseApp/EventEaseApp.csproj
dotnet build EventEaseApp/EventEaseApp.csproj
dotnet run --project EventEaseApp/EventEaseApp.csproj
```

Open the localhost address printed in your terminal, then visit `/events` to browse the sample events. No credentials, API keys or database setup are required.

## Project structure

```text
EventEase/
├── EventEaseApp/
│   ├── Components/             # Layout, routes and starter pages
│   ├── EventCard.razor          # Reusable event card
│   ├── EventList.razor          # Sample event listing
│   ├── event.cs                # Event data model
│   ├── Program.cs              # Application and middleware setup
│   ├── wwwroot/                # CSS, Bootstrap and static assets
│   └── EventEaseApp.csproj      # Project configuration
└── co4.sln                     # Visual Studio solution
```

## Security

The application uses ASP.NET Core HTTPS redirection and antiforgery middleware, with HSTS enabled outside development. It has no user authentication, registration or persistent storage. Keep real personal data and credentials out of the sample event list.

Before deployment, upgrade to a supported .NET release, validate security headers and host configuration, and review bundled Bootstrap assets. Follow [SECURITY.md](SECURITY.md) to report vulnerabilities privately.

## Limitations

The events are illustrative; no production booking, authentication, database, or event details route is implemented. The card's details link is a placeholder. This repository is an educational prototype, not a booking service.

---

**Author:** Lakshita Jain
