# MileSquareSafe 🌊🚶‍♂️🚆

**Real-time situational awareness and flood-adaptive routing for Hoboken, New Jersey.**

*Built for the 2026 Congressional App Challenge (NJ-08).*

[Watch the 3-Minute Demo Video](https://m.youtube.com/watch?v=CvLqiXtFUvQ)

---

## Overview
Heavy rainfall can flood streets across Hoboken—the "Mile Square City"—within minutes, disrupting daily commutes and creating hazardous conditions for pedestrians, drivers, and emergency responders. **MileSquareSafe** is a native iOS application built in Swift and SwiftUI that combines live National Weather Service (NWS) alerts with crowdsourced street-level reports to help commuters navigate around active flood zones and transit delays.

## Key Features
* **Interactive Hazard Map (`MapKit`):** Displays a live visual snapshot of street conditions alongside active NWS weather status banners and color-coded pins:
  * 🔴 **Red Pins:** Verified hydrological/flood hazard markers.
  * 🟣 **Purple Pins:** Real-time, crowdsourced street flooding reports submitted by local commuters.
  * 🟠 **Orange Pins:** Real-time public transit and commuter delay alerts.
* **Flooding Dashboard:** Aggregates active NWS alerts alongside local user reports. Users can drop pins to report new flooding hazards on the spot or mark existing floodwaters as cleared.
* **Flood-Adaptive Route Calculator:** Generates candidate routes across walking, driving, and transit modes using `MKDirections`. The routing engine evaluates each route's `MKPolyline` coordinates against active flood pins using a 150-meter safety buffer and selects the most efficient dry alternative.
* **Crowdsourced Transit Delays Dashboard:** Tracks live commuter-reported delays—featuring a 3-vote community resolution threshold—to support transit-oriented commuting around Hoboken Terminal, NJ Transit Bus 126, and the Hudson-Bergen Light Rail.

## Tech Stack & Engineering Challenges
* **Language & Frameworks:** Swift, SwiftUI (`@Observable`), MapKit (`MKDirections`, `MKLocalSearch`), and `URLSession` (NWS GeoJSON API), developed in Swift Playgrounds.
* **Key Technical Hurdle:** As my first project built in Swift, managing shared state across multiple views initially prevented custom functions from passing updated hazard arrays from the interactive map to the dashboard tabs. I resolved this by centralizing state inside an `@Observable` `FloodDataManager` class injected at the root `TabView`, ensuring live user reports and NWS updates synchronize instantaneously across the map, dashboards, and routing engine.

## Future Roadmap
* **Multi-Device Cloud Sync (`CloudKit`):** Migrate local in-memory arrays to Apple `CloudKit` (`CKContainer`) with time-to-live (TTL) expiration so crowdsourced flood and delay reports sync across commuters' devices in real time.
* **GeoJSON Polygon Overlays & Precision Routing:** Parse NWS `geometry` polygons to render shaded `MapPolygon` flood zones and upgrade polyline collision detection to perpendicular segment-to-point distance math (`MKMapPoint` / `CGPath`), tightening the flood-avoidance buffer from 150 meters to 35–50 meters.
* **Live GPS & Reverse Geocoding:** Replace default Hoboken fallback coordinates with live `CLLocationManager` tracking and `CLGeocoder` reverse geocoding to auto-populate exact street addresses when dropping pins.
* **Accessibility & Regional Expansion:** Integrate `AVSpeechSynthesizer` for hands-free spoken hazard alerts during severe weather, expand coverage across Hudson County and New Jersey, and publish **MileSquareSafe** to the iOS App Store.

## Running the Project
1. Clone or download this repository.
2. Open the project in **Swift Playgrounds** (iPadOS or macOS) or import the Swift source files into an **Xcode** iOS App target (iOS 17.0+ required for `@Observable` and SwiftUI `MapKit` APIs).
3. Run the app on a simulator or physical iOS device with Location Services enabled.
