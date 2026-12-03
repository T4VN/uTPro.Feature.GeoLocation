> **Rendered documentation:** [docs.utpro.dev](https://docs.utpro.dev/uTPro.Feature.GeoLocation/) is the canonical, always-current home of this page.

# Configuration

All configuration lives under the `uTPro:Feature:GeoLocation` section in `appsettings.json`.
Every key is optional - the package works with default settings out of the box.

## Full example

```json
{
  "uTPro": {
    "Feature": {
      "GeoLocation": {
        "AutoSetCulture": false,
        "DatabasePath": "App_Data/GeoLocation/iplocate-country.mmdb",
        "UseCookie": true,
        "CookieName": "utpro_geo_country",
        "CookieMaxAgeDays": 30,
        "FallbackCulture": "en",
        "CustomCountryHeader": "",
        "CustomIpHeader": "",
        "EnableProviders": {
          "Cloudflare": false,
          "Akamai": false,
          "Fastly": false,
          "Vercel": false,
          "Netlify": false,
          "AwsCloudFront": false,
          "AzureFrontDoor": false
        },
        "Providers": [],
        "CultureMap": {
          "VN": "vi-VN",
          "US": "en-US",
          "JP": "ja-JP",
          "KR": "ko-KR",
          "CN": "zh-CN",
          "TW": "zh-TW",
          "FR": "fr-FR",
          "DE": "de-DE",
          "TH": "th-TH"
        }
      }
    }
  }
}
```

## Key reference

| Key | Type | Default | Description |
|---|---|---|---|
| `AutoSetCulture` | `bool` | `false` | Set `Thread.CurrentThread.CurrentCulture` and `CurrentUICulture` on every request. Compatible with Umbraco SurfaceController, ViewComponent, and API controllers. |
| `DatabasePath` | `string` | `App_Data/GeoLocation/iplocate-country.mmdb` | Path to the offline MMDB file. Relative paths are resolved from `ContentRootPath`. |
| `UseCookie` | `bool` | `true` | Store the detected country in a cookie so repeat visits skip detection. |
| `CookieName` | `string` | `utpro_geo_country` | Name of the persistence cookie. |
| `CookieMaxAgeDays` | `int` | `30` | Cookie lifetime in days. |
| `FallbackCulture` | `string` | `en` | Reserved/optional fallback culture name. `GeoLocationService` returns `null` when no country is detected; culture fallback is handled by the host application. |
| `CustomCountryHeader` | `string` | `""` | Custom header name containing a 2-letter ISO country code. Takes highest priority (before built-in providers) when set. |
| `CustomIpHeader` | `string` | `""` | Custom header name containing the client IP address. Checked before standard forwarding headers when set. |
| `EnableProviders` | `object` | all `false` | Opt-in toggles for CDN providers: `Cloudflare`, `Akamai`, `Fastly`, `Vercel`, `Netlify`, `AwsCloudFront`, `AzureFrontDoor`. `CustomHeader`, `Forwarded`, and `Offline` are always active regardless of this setting. |
| `Providers` | `string[]` | `[]` (all enabled) | Ordered list of provider names. Empty array means all enabled providers run in default priority order. Valid names: `CustomHeader`, `Cloudflare`, `Akamai`, `Fastly`, `Vercel`, `Netlify`, `AwsCloudFront`, `AzureFrontDoor`, `Forwarded`, `Offline`. |
| `CultureMap` | `Dictionary<string,string>` | `{}` | Country code to culture name overrides. Keys are ISO 3166-1 alpha-2 (uppercase). Values are .NET culture names. |

## Culture mapping behaviour

1. If the country code exists in `CultureMap`, that exact culture is used.
2. Otherwise, the system uses .NET `RegionInfo` + `CultureInfo.GetCultures()` to find the standard
   specific culture for that country (e.g. `DE` -> `de-DE`, `BR` -> `pt-BR`).
3. If no country is detected or no culture matches, `GeoLocationService` returns `null` and the host application handles fallback culture selection.

## Provider filtering

To use only Cloudflare + Offline (skipping other CDN providers):

```json
"EnableProviders": {
  "Cloudflare": true
},
"Providers": ["Cloudflare", "Forwarded", "Offline"]
```

The `Forwarded` provider is important because it resolves the real client IP for the `Offline`
provider. Always include it before `Offline` unless you're sure
`HttpContext.Connection.RemoteIpAddress` is already correct.
