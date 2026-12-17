# The Hotel Kyiv · MVC Showcase

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)

An ASP.NET Core demo site for a hotel concept. The landing page presents stays, guest experiences, payment visuals and a desktop-app preview. The search field is a visual element, and there are no booking, payment or inventory services.

## Run locally

Install the .NET 8 SDK and run these commands from the repository root.

```sh
dotnet restore HotelWebsite.csproj
dotnet run --project HotelWebsite.csproj
```

Open the local URL printed by the application. Run `dotnet build HotelWebsite.csproj` to compile without serving the site. The repository also includes a [multi-stage Dockerfile](Dockerfile) based on the .NET 8 SDK and ASP.NET runtime. Its runtime configuration expects a platform-provided `PORT`.

## Project structure

| Path | Role |
| --- | --- |
| [Program.cs](Program.cs) | Configures MVC services, static files and the default route. |
| [Controllers/HomeController.cs](Controllers/HomeController.cs) | Serves the home, privacy and error views. |
| [Views/Home](Views/Home/) and [Views/Shared](Views/Shared/) | Razor views and layout. |
| [wwwroot](wwwroot/) | Site styles, scripts, images and video. |

This is a presentation demo. Hotel and payment copy is illustrative. The repository has no dedicated application test suite. Bundled libraries retain their own license files.

## Related project

The separate [Hotel Kyiv portal](https://github.com/andrew-berezovskyi/web-for-hotel-management-system-software) uses Astro and provides an inquiry form and a Windows installer download. It has its own codebase and deployment configuration.

## License

Andrew Berezovskyi's original ASP.NET Core MVC code and associated documentation are available under the [MIT License](LICENSE). The grant does not cover the bundled libraries, media, remote 3D content, fonts, or brand assets. See [Third-party notices](THIRD_PARTY_NOTICES.md).
