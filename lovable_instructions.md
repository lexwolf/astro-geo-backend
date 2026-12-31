# StarSigns web app — Instructions for Lovable

Build a responsive Italian-language web frontend for StarSigns using the existing AstroGeo backend. Provide two flows: “Trova il tuo segno” and “Lettura di oggi”. Use the backend for the astronomical calculation and the reading generation.

## API connection

Use `https://lupoegatta.site/astrogeo` as the configurable API base URL. Both flows were verified on this host over HTTPS. The Hetzner deployment was verified at `http://2.28.54.187/astrogeo`. Use the HTTPS host for direct browser requests. If production CORS prevents requests from the deployed frontend origin, use a same-origin server-side proxy and keep the upstream URL fixed in configuration. Send requests as JSON and check HTTP status before displaying results. No API key is required by the backend handler.

## Find the sign at birth

- Ask for two fields only: **Data di nascita** and **Luogo di nascita** (city or town, with region or country when helpful). Send the chosen calendar date as `YYYY-MM-DD` without converting it through UTC.
- POST to `/v1/astrogeo` with `Content-Type: application/json` and a body like `{"city":"Messina, Italy","date":"2000-12-10","time":"12:00"}`. The time is noon **local to the birthplace**, interpreted by the backend. Do not ask for birth time or timezone.
- Display `astro.sun.constellation` as the Sun constellation at birth. Show `place.display_name` so users can verify that the backend resolved the intended place. Explain the assumption near the result: “Il calcolo usa le 12:00 locali. Nei giorni in cui il Sole cambia costellazione, l’ora di nascita può cambiare il risultato.”
- Display the API value `Ophiucus` as **Ofiuco** in Italian. Keep the original value for the reading request. Offer “Leggi la lettura di oggi” using that value.

## Today's reading

- The only input is the **sign**. Offer a standalone selector and preselect the resulting sign when the user comes from the birth lookup. Include all 13 options. Display Italian names and use these API values for standalone selection: `aries`, `taurus`, `gemini`, `cancer`, `leo`, `virgo`, `libra`, `scorpio`, `ophiuchus`, `sagittarius`, `capricorn`, `aquarius`, `pisces`. Both `Ophiucus` and `Ophiuchus` are accepted. Handle any unsupported birth result with a clear message and leave the standalone selector available.
- On request, derive today's date from the device's **local calendar** and format it as `YYYY-MM-DD`. Do not derive it from a UTC ISO timestamp. POST to `/daily-reading` with JSON like `{"sign":"Ophiucus","date":"2026-06-17","time":"12:00","language":"it"}`, using the actual current date in the app. Omit `city`. The backend interprets the fixed noon time as UTC for this generic, city-free reading.
- Render `daily_reading.text` as plain text and include an Italian entertainment notice, “Testo generato per intrattenimento.” Each request may generate different text.
- Show a loading state during generation and disable duplicate clicks while the request is in flight. Handle validation errors, place lookup failures, network failures, and `503 DAILY_READING_UNAVAILABLE` with a clear message and a retry or correction path. Keep birth inputs in the current screen state and avoid putting them in URLs or analytics.

## Acceptance checks

1. The birth form asks only for date and place. The Messina example above displays Ofiuco and the noon assumption.
2. The reading action passes the birth response's exact `Ophiucus` value to the reading endpoint and displays a live result.
3. Selecting a sign directly generates an Italian reading for the device's current calendar day without birth data, location, or a date picker.
4. Test both actions from the actual published frontend origin. Verify loading, invalid place, and unavailable-reading states.
