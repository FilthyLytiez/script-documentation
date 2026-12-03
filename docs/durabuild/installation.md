# Installation

## Requirements

| Resource | Why |
|---|---|
| `community_bridge` | Framework, inventory, notify, target and menus |
| `ox_lib` | Progress bars and the controls panel |
| `oxmysql` | Reads Tow Scenarios company owners and employees |
| `filthy_towscenarios` | Decides who can use the trucks |
| OneSync | The A-frame, winch and tow are shared with state bags |

## Steps

1. Drop the `filthy_durabuild` folder into your resources.
2. Add `ensure filthy_durabuild` to your server cfg, after the requirements above.
3. Add the safety chains item to your inventory (see below).
4. Restart the server.

There is no SQL file to import.

## Safety chains item

The chains are an inventory item called `tow_safety_chains`. Fitting them takes one set from the player, and taking
them off gives it back.

For `ox_inventory`, copy the entry from `install/ox_inventory_items.lua` into `ox_inventory/data/items.lua`, and copy
`install/images/tow_safety_chains.png` into `ox_inventory/web/images`. For other inventories, add an item with the same
name.

Set `Config.Chains.Item = false` if you want chains without an item.

The spare tyre and battery in the spares bin are the Tow Scenarios items `spare_tire` and `replacement_battery`.

## Who can use the trucks

Owners and employees of a Tow Scenarios company. Anyone else does not see the truck options.

## Using a truck

| Point | Where | What it does |
|---|---|---|
| Winch hook | Tip of the boom | Take the winch hook, or put it back |
| Truck controls | Winch drum on the side | Stand at the controls to work the A-frame and winch |
| A-frame | The A-frame | Fit or remove the safety chains, release the vehicle |
| Spares | Rear of the bin | Take a spare item |

With `Config.Interaction = 'points'`, walk up to a point and press **E**. With `'target'`, use your target on the
point. The A-frame options also show on the towed vehicle itself.

### Towing a vehicle

1. Lower the A-frame all the way.
2. Take the winch hook from the boom tip and walk to the vehicle. The vehicle must be empty.
3. Attach the hook to the front or rear of the vehicle.
4. At the truck controls, reel in. The vehicle is pulled onto the A-frame and locks in place.
5. Raise the A-frame to lift the vehicle.
6. Fit the safety chains at the A-frame, then drive.

To drop it off, lower the A-frame all the way, remove the chains and choose **Release Vehicle**.

## Controls

At the truck controls:

| Action | Key |
|---|---|
| Raise the A-frame | Up arrow |
| Lower the A-frame | Down arrow |
| Reel in | Left arrow |
| Reel out | Right arrow |
| Leave the controls | Space |

The driver can also raise and lower the A-frame with the up and down arrows while the truck is slow. The keys are
set in `Config.Controls.Keys`.

## Troubleshooting

| Problem | What to check |
|---|---|
| No options on the truck | The player owns or works for a Tow Scenarios company |
| The truck is not recognised | The truck is ensured and its model is listed in `shared/trucks.lua` |
| Reel in does nothing | The A-frame is lowered all the way |
| Can not release the vehicle | The A-frame is lowered all the way and the safety chains are off |
| The vehicle fell off | No safety chains were fitted when the truck sped up |
| "You need a set of tow safety chains" | The player has no `tow_safety_chains` item |
| The update check says it can not reach GitHub | Your server blocks outgoing requests. The script works without it |
