# LAT Flights

A one-page website for a flight research service. Someone sends in a trip, and LAT Flights finds the best option and tells them where to book it.

The background is a 3D Earth made from NASA satellite imagery, with planes flying between real cities.

## See it

Download `index.html` and open it in Chrome, Edge, Firefox or Safari. You need to be online, because the Earth images and the font load from the web.

If the Earth doesn't show up, run this in the folder and go to http://localhost:4173:

```
python -m http.server 4173
```

Things to try:

- Drag the Earth to turn it.
- Type a From and To city, then click "Ride along on your route".
- Scroll down to go from day to night.

## Good to know

- This is an early version. The flight report on the page is a made-up example.
- The request form doesn't send anything yet. It writes a message for the client to copy and text.

## Change the basics

The whole site is in `index.html`. The name, price and contact email are near the start of the first script:

```js
const BUSINESS_NAME = "LAT Flights";
const PRICE = "$30 per trip";
const CONTACT_EMAIL = "";
```

## Credits

- Satellite imagery: NASA Blue Marble and NASA GIBS
- 3D: [three.js](https://threejs.org), with extra Earth images from the three.js and [three-globe](https://github.com/vasturiano/three-globe) projects
- Font: Archivo, from Google Fonts
