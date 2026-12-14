# Hidden

**React Native · Expo · TypeScript · ASP.NET Core 8 · Entity Framework Core · SQL Server**

Hidden helps people find places worth visiting and share discoveries of their own. A visitor planning a day in Istanbul can explore a neighborhood before arriving, even without sharing their location.

## Exploring a neighborhood

1. Pan the map to a neighborhood or choose the current GPS location.
2. Select a search radius of **1, 5 or 10 km** and optionally narrow the search by category and subcategory.
3. Browse up to ten nearby places, ordered by distance. Tap a marker or a result to see photos and details.

## Contributing a place

A contributor drops a pin, adds a name and description, chooses a category and attaches one to five photos. The app uses the selected map point so contributors can share a place after leaving it.

## Engineering decisions

| Design question | Approach |
| --- | --- |
| How can people browse without GPS? | The visible map area provides a search center independent of device location. |
| How do niche categories stay visible? | SQL Server applies category and distance filters before selecting the ten closest matches. |
| How are contributions attributed? | The server identifies the contributor from the signed-in session and keeps account identifiers out of public place details. |

---

This repository is a public project overview. The implementation is maintained in a separate private repository.
