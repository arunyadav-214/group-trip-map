# Group Trip Mode

A feature concept for maps apps such as Google Maps and Apple Maps. Friends who travel to the same place in different vehicles see each other on one shared map, with each vehicle's ETA and an alert when someone falls behind or takes a wrong turn.

**Live demo:** https://arunyadav-214.github.io/group-trip-map/

## The problem

On road trips, friends often split up into two or three cars, or some ride motorbikes. Today each person has to share their location with each other person one at a time, and the group still ends up calling each other to ask where everyone is. When one car misses a turn, the others often find out late.

## Features in the prototype

- **One shared trip map** with every vehicle in the group
- **One named icon per vehicle** (car, van, motorbike, bus or truck)
- **Group list** with each vehicle's ETA, miles left and minutes behind the leader
- **"Lost the group" alert** when a vehicle leaves the route or falls behind by more than a set number of minutes (adjustable from 5 to 30)
- **Back-on-route and caught-up alerts**
- **Auto-stop:** location sharing ends for the whole group when everyone arrives
- Add and remove friends, pause, restart and change the simulation speed

## Try it

1. Open the live demo and press **Start trip**.
2. Press **Wrong turn** next to a friend to trigger the alert.
3. Move the slider to change when the alert fires.
4. Add a friend and pick their vehicle.

The vehicles, speeds and map are simulated. The map is a schematic of a trip from Jacksonville, Alabama to Atlanta, Georgia, not to scale.

## Privacy by design

- Locations are shared only during the trip and only with people who joined it.
- Anyone can leave at any time, and sharing stops right away.
- Sharing ends automatically on arrival, so no one is tracked after the trip.

## How a real version could be built

| Part | What it does |
| --- | --- |
| Phone app | Reads GPS every few seconds, with the user's permission, and shows the group map |
| Trip service | A small backend, such as Firebase or a WebSocket server, sends each position to everyone in the trip |
| Route check | Compares each vehicle with the route and the leader, and decides when to alert |
| Notifications | Sends the "lost the group," "back on route" and "arrived" alerts |

## Run locally

It's a single HTML file with no build step. Open `index.html` in a browser, or serve the folder:

```
python3 -m http.server 8000
```

Then go to http://localhost:8000.

## Tech

HTML, CSS, JavaScript and SVG, with no frameworks or dependencies.

## Author

Arun Kumar Yadav, Computer Science student at Jacksonville State University
[arun7.com.np](https://arun7.com.np) · [github.com/arunyadav-214](https://github.com/arunyadav-214)
