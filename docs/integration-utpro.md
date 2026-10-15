> **Rendered documentation:** [docs.utpro.dev](https://docs.utpro.dev/uTPro.Feature.GeoLocation/) is the canonical, always-current home of this page.

# Integration with uTPro Main Project

## How GeoLocation integrates with the existing localization middleware

The uTPro main project uses `RequestLocalizationOptionMiddleware` (in `uTPro.Foundation.Middleware`)
to handle multi-language URL routing and culture persistence. The GeoLocation package integrates
seamlessly without modifying that middleware's contract.

### Detection flow (with GeoLocation installed)

```
Request arrives
  â†“
[1] GeoLocation middleware runs (prePipeline via UmbracoPipelineFilter)
    â†’ Detects country from CDN headers / IP â†’ stores result in HttpContext.Items
  â†“
[2] RequestLocalizationOptionMiddleware runs
    â†’ If URL has language prefix (e.g. /vi/page) â†’ use that culture âœ“
    â†’ If root URL ("/"):
        â†’ Try .uTPro.Culture cookie â†’ if found, use it âœ“
        â†’ Try GeoLocation result from HttpContext.Items â†’ if detected, use it âœ“ (NEW)
        â†’ Fallback to site's default culture
    â†’ Set Thread.CurrentThread.CurrentCulture
    â†’ Store cookie, redirect if needed
```

### What changes in the uTPro project

1. **`nuget.config`** â€” added local source for the GeoLocation Build folder
2. **`uTPro.Feature.csproj`** â€” added `PackageReference` to `uTPro.Feature.GeoLocation`
3. **`RequestLocalizationOptionMiddleware.cs`** â€” added `GetGeoLocationCulture()` helper that reads
   the GeoLocation result from `HttpContext.Items` (duck-typed via `dynamic` to avoid a hard
   reference from Foundation â†’ Feature layer)

### Layer compliance

The integration respects uTPro's Helix layers:
- **Foundation.Middleware** does NOT reference the Feature package
- It reads via `HttpContext.Items["uTPro.GeoLocation.Result"]` using dynamic dispatch
- If the GeoLocation package is not installed, the Items key is absent and the fallback works unchanged

### Configuration

Add to `appsettings.json` of the web project:

```json
{
  "uTPro": {
    "Feature": {
      "GeoLocation": {
        "AutoSetCulture": false,
        "CultureMap": {
          "VN": "vi-VN",
          "US": "en-US",
          "JP": "ja-JP"
        }
      }
    }
  }
}
```

> **Note:** `AutoSetCulture` should remain `false` in the uTPro project because
> `RequestLocalizationOptionMiddleware` handles culture-setting itself. GeoLocation only needs
> to detect the country and provide a mapped culture â€” the existing middleware does the rest.
