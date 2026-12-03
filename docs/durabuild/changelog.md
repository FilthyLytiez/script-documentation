# Changelog

## 1.0.0

First release.

### New

* Hydraulic A-frame that moves on the server clock, so every player sees it at the same position.
* Wheel-lift towing: winch the vehicle in until its bumper sits on the A-frame rubbers, then lift it. Front and
  rear hook-ups are supported.
* Boom winch with a textured rope and winch sound, worked from the boom tip.
* Operator station on the side of the truck for the A-frame and the winch.
* Safety chains item `tow_safety_chains`. Fit the chains before driving with a vehicle on the A-frame.
* A-frame keys for the driver, and a spares bin on each truck.
* Points (walk up and press E) or your target system, chosen with `Config.Interaction`. With a target system the
  safety chain and release options also show on the towed vehicle.
* Access for Tow Scenarios company owners and employees.
* Client and server exports, and server events for towed and released vehicles.
* Update check on server start.

### Known issues

* Some addon vehicles with badly converted physics data, for example the Siyaya taxi, can jump sideways when
  hooked. GTA vehicles and correctly built addon vehicles are not affected.
