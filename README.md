# Along-the-way

A road trip weather planner in a single static `index.html`, with no framework and no build step.

## Google Maps setup

Paste your key into the constant at the top of the script in `index.html`:

```js
const GOOGLE_MAPS_API_KEY = "PASTE_KEY_HERE";
```

In the Google Cloud console, enable these three APIs for that key:

1. **Maps JavaScript API**: draws the map
2. **Places API (New)**: From/To autocomplete and the town names along the route
3. **Routes API**: driving route, distance and duration with traffic (`Route.computeRoutes`)

Restrict the key to your site's HTTP referrers (for example `https://your-domain.com/*`), because it can be seen in the page source.

The weather comes from [Open-Meteo](https://open-meteo.com/), which doesn't need a key.

If the key is missing, gets rejected, or the scripts fail to load, the page switches to the simulated map with demo weather and shows a "Demo mode" banner.
