> **Rendered documentation:** [docs.utpro.dev](https://docs.utpro.dev/uTPro.Feature.GeoLocation/) is the canonical, always-current home of this page.

# Getting Started

## 1. Install

```bash
dotnet add package uTPro.Feature.GeoLocation
```

Services and providers register automatically via Umbraco composers.

## 2. Register the middleware

Add `app.UseGeoLocationDetection()` in `Program.cs` before `app.UseUmbraco()` (and before any localization middleware):

```csharp
using uTPro.Feature.GeoLocation.Extensions;

app.UseGeoLocationDetection();
```

On each request, the middleware detects the visitor's country and stores the result in `HttpContext.Items`.

If no CDN headers are available, the offline MMDB database is used as a fallback. The default
database ships with the NuGet package at `App_Data/GeoLocation/iplocate-country.mmdb`.

## 3. Access the result

### From a SurfaceController or RenderController

```csharp
using uTPro.Feature.GeoLocation.Extensions;

public class MySurfaceController : SurfaceController
{
    public IActionResult Index()
    {
        var geo = HttpContext.GetGeoLocation();
        
        if (geo?.IsDetected == true)
        {
            ViewBag.Country = geo.CountryCode;   // "VN"
            ViewBag.Culture = geo.Culture?.Name;  // "vi-VN"
            ViewBag.Provider = geo.Provider;      // "Cloudflare"
        }

        return CurrentUmbracoPage();
    }
}
```

### From a ViewComponent

```csharp
using uTPro.Feature.GeoLocation.Extensions;

public class LanguageSwitcherViewComponent : ViewComponent
{
    public IViewComponentResult Invoke()
    {
        var countryCode = HttpContext.GetGeoCountryCode(); // "US"
        // Use countryCode to highlight the detected language in a switcher UI.
        return View(countryCode);
    }
}
```

### Inject IGeoLocationService directly

```csharp
using uTPro.Feature.GeoLocation.Services;

public class MyApiController : ControllerBase
{
    private readonly IGeoLocationService _geo;

    public MyApiController(IGeoLocationService geo) => _geo = geo;

    [HttpGet("/api/my/locale")]
    public IActionResult GetLocale()
    {
        var code = _geo.GetCountryCode(HttpContext);       // Raw: "JP"
        var culture = _geo.MapToCulture(code ?? "US");     // CultureInfo("ja-JP")
        return Ok(new { code, culture = culture?.Name });
    }
}
```

## 4. Configure (optional)

Add to `appsettings.json`:

```json
{
  "uTPro": {
    "Feature": {
      "GeoLocation": {
        "AutoSetCulture": true,
        "CultureMap": {
          "VN": "vi-VN",
          "US": "en-US"
        }
      }
    }
  }
}
```

Set `AutoSetCulture: true` to have the middleware automatically set the thread culture for the
entire Umbraco request pipeline. This affects `SurfaceController`, `ViewComponent`, `ApiController`,
and Razor views.

## 5. Detection chain

Providers run in this order (first non-null wins):

| Priority | Provider | Source |
|---|---|---|
| 1 | `CustomHeader` | Header configured via `CustomCountryHeader` (active when set) |
| 10 | `Cloudflare` | `CF-IPCountry` header (opt-in via `EnableProviders:Cloudflare`) |
| 12 | `Akamai` | `X-Akamai-Edgescape` header (opt-in via `EnableProviders:Akamai`) |
| 14 | `Fastly` | `X-Geo-Country` or `Fastly-Client-Country` header (opt-in via `EnableProviders:Fastly`) |
| 16 | `Vercel` | `X-Vercel-IP-Country` header (opt-in via `EnableProviders:Vercel`) |
| 18 | `Netlify` | `X-Country` header (opt-in via `EnableProviders:Netlify`) |
| 20 | `AwsCloudFront` | `CloudFront-Viewer-Country` header (opt-in via `EnableProviders:AwsCloudFront`) |
| 30 | `AzureFrontDoor` | `X-Azure-ClientIP-Country` or `X-Azure-Geo-Country` header (opt-in via `EnableProviders:AzureFrontDoor`) |
| 40 | `Forwarded` | Resolves real client IP from `CustomIpHeader` or proxy headers (`X-Forwarded-For`, `X-Real-IP`, `CF-Connecting-IP`, `True-Client-IP`) |
| 100 | `Offline` | Looks up IP in local `.mmdb` database |
