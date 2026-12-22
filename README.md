WanderStay — Live Nearby Hotel & Directions Finder
WanderStay is a single-file, responsive web app (tourist_hotel_finder.html) built for travelers to discover nearby hotels from their live GPS location or any destination worldwide, inspect photo galleries and amenities, view clustered maps, and follow real-time turn-by-turn directions in their preferred language.
Key Features
    • Live GPS Tracking & Dynamic Path Guidance: Live Track is enabled by default using navigator.geolocation.watchPosition to keep your position and route updated automatically as you move. Inside each stay's details modal, a "From this point, go:" banner highlights your immediate next turn, and a Next Point → button lets you step along the route to test live recalculation anytime.
    • Global Search & Curated Presets: Search any city, street, or landmark worldwide via OpenStreetMap Nominatim, or jump directly to 7 built-in destinations:
        ◦ Pakistan: Township / Johar Town (Lahore), Islamabad, Karachi, and Murree Hills
        ◦ International: Dubai (UAE), Istanbul (Turkey), and Madrid (Spain)
    • 28 Curated Stays + Live Worldwide Discovery: Includes 28 pre-loaded stays with nightly rates (toggle between PKR and USD), guest scores, reviews, check-in hours, phone numbers, and amenities, paired with live Overpass API scanning for additional nearby accommodations.
    • Automatic Facility Sync & Change Detection: Checks live OpenStreetMap amenity tags (internet_access, air_conditioning, opening_hours, parking, restaurant, wheelchair, swimming_pool, breakfast) immediately on load, every 60 seconds in the background, and whenever a stay modal is opened. Changes from the previous snapshot are flagged with an Updated badge on cards and detail modals, and unmapped listings honestly show Confirm at front desk.
    • Decluttered, Tourist-Friendly Map: Built with Leaflet and Leaflet.markercluster over keyless Esri ArcGIS World Street Map tiles (softened for readability):
        ◦ Overlapping stays group into clean numbered cluster circles.
        ◦ Priced stays display compact white price pills; unpriced nearby spots appear as compact green hotel icons.
        ◦ Includes Fit All and My Pin controls plus a color legend below the map.
    • In-Page Photo Gallery, Route Map & Saved Comparison: Clicking any card or map pin opens a 2-column modal with a 3-photo thumbnail gallery, stay info, Drive / Walk toggle, embedded route map, and step-by-step OSRM directions. Tap the heart icon on any card to compare saved stays side by side.
    • Typical Nightly Rates Chart: Switch from Explore Map to Typical Rates to view a Chart.js line chart of 3-star, 4-star, and 5-star average nightly rates in Lahore (Dec 14–20).
    • Multilingual Global Support & Script Consistency:
        ◦ Opens with a searchable Choose Your Language modal covering 76 global language codes (with full UI and turn-by-turn translation dictionaries for 28 languages, including right-to-left layout support for Arabic, Urdu, Persian, Hebrew, and related scripts).
        ◦ Supports Auto (Local) mode based on country code via Nominatim.
        ◦ Automatically transliterates Urdu street names (e.g., کالج روڈ → College Road) into Latin script whenever a non-Urdu/Arabic-script language such as English or Spanish is selected.
Quick Start
No build step, backend server, or package installation is required.
    1. Open tourist_hotel_finder.html in any modern desktop or mobile browser (Chrome, Edge, Safari, or Firefox).
    2. Choose your preferred language from the welcome prompt (or click the 🌐 button / language dropdown anytime to change it).
    3. Allow location access when prompted so Live Track and Near Me can center on your current coordinates, or pick a destination preset / search any place globally.
    4. Click any hotel card or map pin to view its photo gallery, facilities, and live turn-by-turn route.
External Services & Libraries Used
All assets and live APIs load directly in the browser over HTTPS with no API keys required:
Purpose	Library / Service
UI Styling & Icons	Tailwind CSS (3.4.17), Lucide (0.460.0)
Maps & Clustering	Leaflet (1.9.4), Leaflet.markercluster (1.5.3), Esri ArcGIS World Street Map tiles
Market Rate Chart	Chart.js (4.4.1)
Geocoding & Language Detection	OpenStreetMap Nominatim API
Live Nearby Hotels & Amenities	OpenStreetMap Overpass API
Turn-by-Turn Routing	OSRM Public Routing API (driving and foot profiles)
Live Local Weather	Open-Meteo API

Architecture & Browser Storage
    • Single-File Distribution: All HTML, CSS, JavaScript, curated hotel records, and embedded stay photos (base64 data URIs) are bundled inside tourist_hotel_finder.html.
    • Client-Side Persistence (localStorage):
        ◦ wanderstay_lang — remembers your selected language preference (auto or language code).
        ◦ stayradar_saved — stores the IDs of your favorited stays for side-by-side comparison.
Notes & Known Limitations
    • Live Amenities Scope: Automatic facility updates rely on OpenStreetMap tags edited by community mappers (Wi-Fi, AC, 24/7 hours, parking, restaurant, wheelchair access, pool, breakfast). Real-time room availability, dynamic pricing, and private facility closures require a commercial booking or places API key.
    • Browser Geolocation: Continuous GPS tracking requires browser location permission on HTTPS or localhost. When unavailable or denied, use the Next Point → button inside any stay's directions panel to simulate moving along the route.
    • Rate Limits: Public Nominatim, Overpass, and OSRM endpoints are shared services; if a live request is temporarily throttled, WanderStay falls back cleanly to cached curated data and straight-line distance/time estimates.

