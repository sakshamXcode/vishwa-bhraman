<img src=".github/banner.webp" alt="Vishwa Bhraman: a map of where you have been" width="100%">

# Vishwa Bhraman

**A map of everywhere you have been.** Click a place, note the date and what you remember, and it stays on your map. *Vishwa bhraman* means "travelling the world".

## What is inside

- A real map you can click. The page finds the city and the country of that point by itself
- Your trips as a list of cities or of countries
- The place you are looking at is part of the web address, so you can go back or share it
- "Use your position" jumps to where you are now

## How it works

A click on the map becomes a memory with a name.

<a href=".github/flow.svg"><picture><source media="(max-width: 600px)" srcset=".github/flow-phone.svg"><img src=".github/flow.svg" width="100%" alt="How Vishwa Bhraman works: Click the map, then Into the address, then Which city is it, then Date and notes, then Your trips, then Pins and lists"></picture></a>

<details><summary>The same steps in words, with the files that do them</summary>

1. **Click the map.** Leaflet and OpenStreetMap. <sub>you</sub> [`Map.jsx`](src/components/Map.jsx)
2. **Into the address.** ?lat and ?lng, so you can share it. <sub>Router</sub> [`useUrlPosition.js`](src/hooks/useUrlPosition.js)
3. **Which city is it?** A free service names the place. <sub>Web API</sub> [`Form.jsx`](src/components/Form.jsx)
4. **Date and notes.** What you want to remember. <sub>you</sub> [`Form.jsx`](src/components/Form.jsx)
5. **Your trips.** Context and reducer, until a reload. <sub>data</sub> [`CitiesContext.jsx`](src/contexts/CitiesContext.jsx)
6. **Pins and lists.** By city or by country. <sub>screen</sub> [`CityList.jsx`](src/components/CityList.jsx)

</details>

## Built with

React, React Router, Leaflet with OpenStreetMap, Context with a reducer, CSS Modules. Pages load only when they are opened.

## Run it

```bash
git clone https://github.com/sakshamXcode/vishwa-bhraman.git
cd vishwa-bhraman
npm install
npm run dev
```

The sign-in is a demo with a fixed user, and trips are kept in memory, so they are gone after a reload.

A practice project from [Jonas Schmedtmann's React course](https://www.udemy.com/course/the-ultimate-react-course/), built to learn routing, maps and context.

---

More of my projects, and a small toy version of me that dances: **[sakshamxcode.github.io](https://sakshamxcode.github.io)**
