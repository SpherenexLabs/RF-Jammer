# Location Tracking & Boundary Alert Features

## Overview
Enhanced the Wild Animal Tracking system with real-time GPS location tracking, boundary detection, and motion-based alerts.

## New Features Added

### 1. **Current Location Tracking** 📍
- Uses browser's Geolocation API to fetch real-time GPS coordinates
- High-accuracy positioning with continuous location updates
- Displays latitude, longitude, and accuracy information
- Works on any device with GPS/location services

### 2. **Base Location Setup** 🎯
- Automatically sets the initial location as the "base" or "home" location
- This represents the starting point or safe zone for the animal
- **Reset Base Location** button allows updating the base to current position
- Base coordinates are displayed on the dashboard

### 3. **5km Boundary Monitoring** 📏
- Configurable boundary radius (set to 5km by default)
- Real-time calculation of distance from base location using Haversine formula
- Visual progress bar showing distance relative to boundary
- Displays remaining distance to boundary

### 4. **Motion Detection** 🏃
- Integrates with existing motion sensor data (`motion_mps2`)
- Detects if animal is moving (threshold: 0.5 m/s²)
- Shows motion status: "Moving" or "Stationary"
- Tracks acceleration (if motion is increasing)

### 5. **Intelligent Alert System** ⚠️

#### Alert Levels:
1. **Safe Zone** (0-4.5km) - Green
   - Normal monitoring
   - No alerts

2. **Warning Zone** (4.5-5km) - Orange
   - Alert: "⚠️ Approaching boundary!"
   - Shows remaining distance
   - If animal is moving: plays warning sound
   - If accelerating: enhanced alerts

3. **Critical Zone** (>5km) - Red
   - Alert: "🚨 BOUNDARY CROSSED!"
   - Plays critical alert sound
   - Visual pulsing animation
   - Displays exact distance beyond boundary

### 6. **Audio Alerts** 🔊
- Warning sound (600Hz) when approaching boundary while moving
- Critical alert sound (800Hz) when boundary is crossed
- Automatic audio alerts based on motion + distance combination

### 7. **Visual Indicators**
- **Color-coded cards**: Green (safe), Orange (warning), Red (critical)
- **Animated effects**: 
  - Pulsing animation for critical alerts
  - Moving indicator animation when animal is in motion
  - Progress bar with color transitions
- **Real-time updates**: All data refreshes automatically

## How It Works

### Distance Calculation
Uses the **Haversine formula** to calculate the great-circle distance between two GPS coordinates:
```
Distance = 2 × R × arcsin(√(sin²(Δlat/2) + cos(lat1) × cos(lat2) × sin²(Δlon/2)))
```
Where R = 6371 km (Earth's radius)

### Motion-Based Alerting
```javascript
// Motion threshold
isMoving = motion_mps2 > 0.5

// Alert priority
if (distance >= 5km) → CRITICAL ALERT
else if (distance >= 4.5km AND isMoving) → WARNING ALERT
else if (distance >= 4.5km) → CAUTION NOTICE
```

### Location Tracking Flow
1. Request location permission from browser
2. Get initial position → Set as base location
3. Start continuous position watch
4. Calculate distance from base on each update
5. Check motion sensor data from Firebase
6. Trigger appropriate alerts based on distance + motion

## Configuration Options

You can customize these values in the code:

```javascript
const BOUNDARY_RADIUS = 5;        // Main boundary in km
const WARNING_DISTANCE = 4.5;     // Warning threshold in km
const motionThreshold = 0.5;      // Motion detection in m/s²
```

## UI Components

### Location Cards Display:
1. **Base Location Card** - Shows home coordinates with reset button
2. **Current Location Card** - Real-time GPS coordinates and accuracy
3. **Distance Card** - Distance from base with progress bar
4. **Motion Card** - Current motion status and acceleration value

### Alert Banner:
- Appears above the dashboard when approaching/crossing boundary
- Color changes based on severity
- Shows action required: OBSERVE, MONITOR, or IMMEDIATE

## Browser Requirements

- Modern browser with Geolocation API support
- HTTPS connection (required for location access)
- User must grant location permission

## Use Cases

1. **Wildlife Conservation**: Track endangered animals and alert when leaving protected areas
2. **Livestock Management**: Monitor farm animals and prevent straying
3. **Pet Tracking**: Keep pets within safe boundaries
4. **Research**: Study animal movement patterns with boundary analysis

## Testing

To test the features:
1. Grant location permission when prompted
2. The current location will be set as base
3. Click "Reset to Current" to change base location
4. Simulate movement by walking with device
5. Alerts will trigger based on distance and motion

## Future Enhancements

Possible improvements:
- Custom boundary shapes (polygons instead of circles)
- Historical location tracking with map visualization
- Multiple boundary zones with different alert levels
- SMS/Email notifications for critical alerts
- Integration with Google Maps API for visual mapping
- Battery optimization for mobile devices
- Offline location caching

## Notes

⚠️ **Important**: Location tracking requires:
- Active GPS/location services on device
- Internet connection for initial page load
- Battery consideration for continuous tracking
- Privacy considerations for data handling

---

## API Key Note
The Google Maps API key in the code (`AIzaSyA5ReIwel6soo1uIWWRvAIdIubZQKnbjfc`) should be:
1. Secured with domain restrictions
2. Not exposed in public repositories
3. Stored in environment variables (.env file)

Consider moving it to a `.env` file:
```
VITE_GOOGLE_MAPS_API_KEY=your_api_key_here
```
