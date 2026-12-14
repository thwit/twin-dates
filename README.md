# Twin dates

For any place (default: Copenhagen), shows the next date where the normal daily high temperature, and the sunset clock time, are roughly the same as today.

A static page served by GitHub Pages: just `index.html`.

- Temperature: daily maximum 1991–2020 from the Open-Meteo historical weather API (ERA5), averaged by day of year and smoothed to three annual harmonics. Cached in the browser per place.
- Sunset: NOAA solar equations, local clock time for the place's time zone.
- Place search: Open-Meteo geocoding. The URL keeps the place: `?city=…&lat=…&lon=…&tz=…`.
