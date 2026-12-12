# RideNow 🚕

A ride-booking iOS app built with Swift, UIKit, MapKit and Firebase. Riders request trips on a live map, and drivers view and accept them. Inspired by Uber.

<p align="center">
  <img src="https://user-images.githubusercontent.com/50784573/105034607-11cdd700-5a9d-11eb-9193-716f06837119.jpg" alt="RideNow app screenshots"/>
</p>

## Features

**Riders**
- Search for a destination and see the route on the map
- Request or cancel a ride
- See nearby drivers in real time
- Save home and work locations

**Drivers**
- Receive ride requests as they arrive
- Accept a trip and get directions to the rider
- Manage pickup and drop-off

## Tech Stack

- Swift, UIKit
- MapKit, Core Location
- Firebase Authentication and Realtime Database
- GeoFire for location queries
- CocoaPods

## Getting Started

1. Clone the repository.
2. Create a project in the [Firebase Console](https://console.firebase.google.com) and download `GoogleService-Info.plist`.
3. Replace the existing `GoogleService-Info.plist` with yours.
4. Install the dependencies:
   ```
   pod install
   ```
5. Open `uber-clone.xcworkspace` in Xcode and run the app.
