<img src=".github/banner.webp" alt="Vishwa Bhraman: a map of where you have been" width="100%">

# Vishwa Bhraman

**A map of everywhere you have been.** Click a place, note the date and what you remember, and it stays on your map. *Vishwa bhraman* means "travelling the world".

## What is inside

- A real map you can click. The page finds the city and the country of that point by itself
- Your trips as a list of cities or of countries
- The place you are looking at is part of the web address, so you can go back or share it
- "Use your position" jumps to where you are now

## See it at work

<picture><source media="(max-width: 600px) and (prefers-reduced-motion: reduce)" srcset=".github/film-phone-still.webp"><source media="(prefers-reduced-motion: reduce)" srcset=".github/film-still.webp"><source media="(max-width: 600px)" srcset=".github/film-phone.webp"><img src=".github/film.webp" width="100%" alt="Vishwa Bhraman. What: A travel diary on a map. Click a place, write down what you want to remember, and find it again by city or country. Why: Photos end up in a phone nobody scrolls through. A map shows where it happened. How: 1. Your trips, on one map. Every place you saved is a pin and a line in the list. 2. Click where you were. The app asks a free service which city that is. 3. Write down what you want to remember. Date, notes, done. The trip joins your list."></picture>

## Who it is for

<picture><source media="(max-width: 600px)" srcset=".github/use-phone.svg"><img src=".github/use.svg" width="100%" alt="Who it is for. Somebody who travels and forgets the name of that one café. Two people planning a trip who send each other a place as a link. A React developer who wants to see a map and the address bar work together."></picture>

## How it works

A click on the map becomes a memory with a name.

<picture><source media="(max-width: 600px)" srcset=".github/flow-phone.svg"><img src=".github/flow.svg" width="100%" alt="How Vishwa Bhraman works: Click the map, then Into the address, then Which city is it, then Date and notes, then Your trips, then Pins and lists. One example, A night in Rome: 1. A click on the map. 2. ?lat=41.9&lng=12.5 is in the address now. 3. A free service says: Rome, Italy. 4. “Gelato at midnight, next to the Pantheon.” 5. The trip is in your list. 6. A new pin on the map, and Italy in the list of countries."></picture>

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
