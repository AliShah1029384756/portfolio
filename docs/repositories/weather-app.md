# Weather App

## Canonical identity

- **Repository:** [AliShah1029384756/weather-app](https://github.com/AliShah1029384756/weather-app)
- **Live preview:** [HTML Preview](https://htmlpreview.github.io/?https://github.com/AliShah1029384756/weather-app/blob/main/index.html)
- **Project type:** Browser-based frontend application with external API integration
- **Primary domain:** Weather information / API learning
- **Role:** Supporting project demonstrating asynchronous API requests and dynamic data rendering.

## Purpose

Search for current weather conditions by city using OpenWeatherMap and display key readings in a browser UI.

## Verified implementation

Source inspected: `index.html`, `app.js`, and `style.css`.

- City lookup through Search button or Enter key.
- OpenWeatherMap Current Weather endpoint.
- Main temperature in Celsius with a local Fahrenheit conversion toggle.
- City name, country code, weather description and emoji icon mapping.
- Feels-like temperature, humidity, wind speed and visibility.
- Visibility converted from metres to kilometres; missing/falsy visibility displays N/A.
- Handles missing API key, 404, 401, other HTTP errors and network exceptions.
- Weather card hidden when an error is shown.
- Animated weather-card entrance.
- API setup notice in the interface.

**API key status:** The committed `API_KEY` is an empty string. A user-supplied key is required for live requests.

## Technology and architecture

| Layer | Verified technology |
|---|---|
| Markup | HTML5 |
| Styling | CSS3; external stylesheet and embedded page-level styles |
| Logic | Vanilla JavaScript |
| HTTP / async | Fetch API, async/await |
| External data | OpenWeatherMap Current Weather API |
| Typography | Google Fonts: Syne and Inter |

No framework, backend, database, authentication, package manifest, build system, automated test suite or CI/CD configuration was found. No IDE/editor is identified.

```text
City input
   ↓
Fetch current weather (metric units)
   ↓
HTTP / network error handling
   ↓
Read JSON response
   ↓
Render current conditions and details
   ↓
Convert main temperature locally when unit changes
```

## API data mapping

- `name`, `sys.country`: location.
- `weather[0].icon`, `weather[0].description`: condition icon and text.
- `main.temp`: main temperature.
- `main.feels_like`: feels-like temperature.
- `main.humidity`: humidity percentage.
- `wind.speed`: wind speed in m/s.
- `visibility`: visibility converted to km.

## Quality observations and risks

Static source findings; runtime behavior has not been reproduced:

1. **Credential exposure:** A key embedded in frontend JavaScript is visible to visitors. Never commit a personal unrestricted key to a public repository. A public production version needs a protected proxy or an appropriately restricted public-key arrangement.
2. **Current key is blank:** Live API calls intentionally stop with a setup error until a user adds a key.
3. **Incomplete unit toggle:** Only main temperature switches to Fahrenheit. Feels-like remains °C and wind remains m/s.
4. **Setup notice:** The API notice is not hidden by the success rendering path and may remain visible after weather loads.
5. **No loading state:** Pending requests have no explicit progress UI.
6. **Request race:** Concurrent searches are not cancelled or sequenced; an earlier slow response may overwrite a later result.
7. **Input validation:** Empty input is silently ignored.
8. **Limited scope:** Current conditions only; no forecast, geolocation, saved locations or search history.
9. **Accessibility/mobile:** Labels, live announcements, keyboard/screen-reader interaction and real-device responsive behavior need testing.
10. **No automated tests:** Conversion, API mapping, failures and concurrent requests are not covered by a test suite.

## Provisional evaluation

| Dimension | Assessment |
|---|---|
| Technical complexity | Beginner to lower-intermediate frontend/API integration |
| Feature scope | Useful current-weather lookup with several details |
| Completion | Core request/render/error path implemented; configured-key live operation not verified |
| UX | Clear weather card, search and basic error states |
| Reliability | Missing loading and request sequencing; key configuration required |
| Security | Public client-side key exposure risk if configured and committed |
| Documentation | README expanded and verified against source |
| Portfolio readiness | Supporting project; not a flagship |

**Portfolio position:** Supporting project. It demonstrates Fetch API, async/await, JSON parsing, HTTP error handling, DOM rendering and basic unit conversion. Do not describe it as a forecast application or a production-secure weather service.

No numerical score or final ranking is assigned. Complexity, completion, quality and portfolio readiness remain separate measures.

## Recommended next steps

1. Keep personal API credentials out of public source and commits.
2. Add loading feedback and request cancellation/sequencing.
3. Make all displayed units consistent with the selected system.
4. Fix setup-notice visibility after successful configuration.
5. Add accessible validation and result announcements.
6. Add automated tests for conversions, response mapping and error cases.

## Evidence and status

- README expanded after inspecting all three application source files.
- README read-back verified after commit.
- No application source code was changed.
- No live API, runtime, mobile or accessibility test is claimed.
- No license file was identified; unrestricted reuse should not be assumed.

**Documentation status:** README expanded and verified.  
**Audit status:** Static source review complete; live API/mobile/accessibility QA pending.  
**Classification:** Supporting project.
