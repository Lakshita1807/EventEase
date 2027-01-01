# Security policy

EventEase is a learning prototype. It is not intended to process real user information or support production event bookings.

## Supported versions

The project now targets .NET 10 LTS. Keep the SDK and runtime updated throughout the [Microsoft support lifecycle](https://dotnet.microsoft.com/en-us/platform/support/policy/dotnet-core), and review bundled Bootstrap assets before deployment.

## Reporting a vulnerability

If the repository provides private vulnerability reporting, use **Security → Report a vulnerability**. Otherwise, contact the repository owner privately through their published contact information. Do not publish secret values, exploitation details or personal data in public issues.

Include a description, affected code or version, safely reproducible steps, and the potential impact. Never include real credentials or sensitive data.

## Safe development

- Keep certificates, private keys, passwords, API tokens and local configuration out of Git.
- Use .NET user secrets during local development and a managed secret store for deployed applications.
- Retain HTTPS redirection, production HSTS, antiforgery protection, and the configured defensive response headers.
- Use development exception details only on a private development machine.
- Run `dotnet list EventEaseApp/EventEaseApp.csproj package --vulnerable --include-transitive` after restoring dependencies. This does not audit the vendored Bootstrap files; review those separately.
- Remove generated build outputs from Git's index and allow `.gitignore` to prevent them from being reintroduced.
