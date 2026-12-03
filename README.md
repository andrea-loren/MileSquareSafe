# MileSquareSafe 🌊🚶‍♂️🚆

**Real-time situational awareness and flood-adaptive routing for Hoboken, New Jersey.**

*Built for the 2026 Congressional App Challenge (NJ-08).*

[Watch the 3-Minute Demo Video](https://m.youtube.com/watch?v=CvLqiXtFUvQ)

---

## Overview
Heavy rainfall can flood streets across Hoboken—the "Mile Square City"—within minutes, disrupting daily commutes and creating hazardous conditions for pedestrians, drivers, and emergency responders. **MileSquareSafe** is a native iOS application built in Swift and SwiftUI that combines official hydrological alerts with crowdsourced street-level reports to help users navigate around active flood zones and transit delays.

## Key Features
* **Interactive Hazard Map (`MapKit`):** Displays a live visual snapshot of street conditions using color-coded pins:
  * 🔴 **Red Pins:** Nationally verified flooding alerts from NOAA.
  * 🟣 **Purple Pins:** Real-time, crowdsourced street flooding reports submitted by local users.
  * 🟠 **Orange Pins:** Real-time public transit and commuter delay alerts.
* **Flooding Dashboard:** Aggregates active NOAA feeds alongside local user reports. Users can submit new flooding hazards on the spot or mark existing floodwaters as cleared.
* **Flood-Adaptive Route Calculator:** Allows users to drop start and end pins to generate safe polyline routes. The routing engine evaluates potential paths against active flood pins and selects the most efficient route that avoids flooded intersections.
* **Crowdsourced Transit Delays Dashboard:** Tracks live commuter-reported delays (with resolution verification) to support transit-oriented commuting around Hoboken Terminal, NJ Transit Bus 126, and the Hudson-Bergen Light Rail.

## Tech Stack & Engineering Challenges
* **Language & Frameworks:** Swift, SwiftUI, MapKit (developed in Swift Playgrounds).
* **Key Technical Hurdle:** As my first project built in Swift, managing shared state across multiple views initially prevented custom functions from passing updated hazard arrays from the interactive map to the dashboard views. I resolved this by tracing state variables systematically and restructuring data bindings so live user reports sync immediately across the map, dashboards, and routing logic.

## Future Roadmap
* Expand geographic coverage across all of Hudson County.
* Refine UI/UX and add text-to-speech accessibility for hands-free navigation during severe weather.
* Publish **MileSquareSafe** on the iOS App Store.
