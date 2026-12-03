# Configuration

Everything you can change lives in `shared/config.lua`. Truck points are in `shared/trucks.lua`. Everything else is
protected, and edits to protected files are lost on update.

## General

| Option | Description |
|---|---|
| `Config.Debug` | Prints and draws what the script is doing. Leave `false` on a live server |
| `Config.CheckForUpdates` | Prints one line at startup with the latest version |
| `Config.Interaction` | `'points'` (walk up and press E) or `'target'` (your target system) |
| `Config.StreamDistance` | Distance at which trucks are tracked |

## Points

| Option | Description |
|---|---|
| `Config.Points.Reach` | How close you must stand to a point to use it |
| `Config.Points.AimRadius` | Looking this close to a point picks it when two are in reach |
| `Config.Points.Show` | Distance at which the point markers show |
| `Config.InteractDistance` | Distance to the truck at which options are checked |

## Target

| Option | Description |
|---|---|
| `Config.TargetDistance` | Target distance for the truck options |
| `Config.AimRadius` | How close your aim must be to a point |
| `Config.StandRadius` | Standing this close to a point also shows its options |

## A-frame

| Option | Description |
|---|---|
| `Config.AFrame.Seconds` | Seconds for a full raise or lower |
| `Config.AFrame.LoadedMin` | How far the A-frame can be raised with a vehicle on it |
| `Config.AFrame.ReleaseMin` | How far down the A-frame must be before a vehicle can be released |

## Controls

| Option | Description |
|---|---|
| `Config.Controls.Keys` | GTA control IDs for interact, raise, lower, reel in, reel out and leave |
| `Config.Controls.LeaveDistance` | Walking this far from the controls leaves them |
| `Config.Controls.Anim` | Animation while at the controls |
| `Config.Cab.Enabled` | `true` lets the driver raise and lower the A-frame |
| `Config.Cab.MaxMph` | Highest speed at which the driver can move the A-frame |

## Winch

| Option | Description |
|---|---|
| `Config.Winch.MinLength` | Shortest the line can be reeled in |
| `Config.Winch.MaxLength` | Longest the line can be let out |
| `Config.Winch.WindingSpeed` | How fast the line reels |
| `Config.Winch.MaxTruckMph` | The line unhooks if the truck moves faster than this |
| `Config.Winch.HookModel` | Prop used for the hook |

## Tow

| Option | Description |
|---|---|
| `Config.Tow.CaptureDistance` | How close the bumper must come to the A-frame to lock on |
| `Config.Tow.CaptureOpenMin` | How far down the A-frame must be to reel a vehicle on |
| `Config.Tow.BumperInset` | How far the bumper sits onto the rubbers |
| `Config.Tow.BumperRaise` | Raises the point where the bumper sits |
| `Config.Tow.BumperFallback` | Bumper height used when it can not be measured |
| `Config.Tow.MaxMass` | Heaviest vehicle that can be towed |
| `Config.Tow.MaxLength` | Longest vehicle that can be towed |
| `Config.Tow.WarnMph` | Speed warning while towing |
| `Config.Tow.BreakForce` | Strength of the tow joint |
| `Config.Tow.RefreshMs` | How often the joint is updated. `0` is every frame |
| `Config.Tow.MaintenanceMs` | How often the tow is checked |

## Safety chains

| Option | Description |
|---|---|
| `Config.Chains.Required` | `true` makes the vehicle slip off without chains |
| `Config.Chains.Item` | Item used for the chains. `false` needs no item |
| `Config.Chains.Seconds` | Time to fit or remove them |
| `Config.Chains.DropMph` | Speed at which an unchained vehicle slips off |
| `Config.Chains.Anim` | Animation while fitting them |

## Sound

| Option | Description |
|---|---|
| `Config.Sounds.Enabled` | Turns the A-frame and winch sounds on or off |
| `Config.Sounds.Range` | Distance at which players hear the truck |
| `Config.Sounds.AFrameUp` / `AFrameDown` | GTA sounds for the A-frame |
| `Config.Sounds.Winch` | Winch sound file, volume and filters |

## Spares

| Option | Description |
|---|---|
| `Config.Spares.Cooldown` | Seconds before a player can take the same item again |
| `Config.Spares.Items` | Items in the spares bin and their labels |

## Exports

Client:

| Export | Returns |
|---|---|
| `IsDurabuildTruck(entity)` | `true` if the vehicle is a Durabuild truck |
| `IsTowing(truck)` | `true` if the truck has a vehicle on the A-frame |
| `GetTowedVehicle(truck)` | The towed vehicle |
| `IsOperating()` | `true` while the player is at the truck controls |

Server:

| Export | Returns |
|---|---|
| `IsDurabuildTruck(entity)` | `true` if the vehicle is a Durabuild truck |
| `IsTowing(truck)` | `true` if the truck has a vehicle on the A-frame |
| `GetTowedVehicle(truck)` | The towed vehicle and its network ID |
| `GetTowTruck(vehicle)` | The truck towing the vehicle and its network ID |

Server events:

| Event | Arguments |
|---|---|
| `filthy_durabuild:vehicleTowed` | truck net ID, vehicle net ID, player |
| `filthy_durabuild:vehicleReleased` | truck net ID, vehicle net ID, reason (`released`, `dropped`, `lost`, `stopped`) |
