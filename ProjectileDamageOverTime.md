###### *This is a test*
# ProjectileDamageOverTime
A custom module that goes on the root of a [Projectile](https://about:blank). Can be configured to 

## Properties:

- **DamageOverTime** : Double

The Base damage to apply per second.

<br>

- **MaxHits** : Integer

How many colliders it can damage at once, will disperse the total across all of them.

This is used by `DamageTouch` and `OverlapRadius` to spread out `DamageOverTime` across all colliders gathered.

<br>

- **DamageType** : Integer / String

A string or a numerical ID of the [DamageType](https://about:blank).

<br>

- **DamageTouch** : Boolean

Used for colliders or special trigger 'fields'.

Damage while touching (not stuck to) objects with colliders or triggers.

<br>

- **DamageStuck** : Boolean

Specifically damages the stuck parent and nothing else.

*Adds* the full damage of `DamageOverTime` to the stuck object, ignoring MaxHits and dispersion.

<br>

- **OverlapRadius** : Double

Damage objects within this radius.

This also damages colliders that this is stuck to, and is a viable alternative to `DamageStuck`, which only targets the direct parent.
It can also be used in place of `DamageTouch`, or with conjunction of.

<br>

- **OverlapOffset** : [Vector3](https://about:blank)

Offsets the overlap check's center, relative to the projectile.

<br>

### *Damage Multipliers:*
Reference:
- `1.0`: Unmodified damage
- `0.0`: Don't change health
- `-1.0`: Heal by damage amount

<br>

- **TeamMultiplier** : Double

The player (firing tech) and allies

<br>

- **SceneryMultiplier** : Double

Rocks, trees, and gems.

*WARNING: stuck projectiles may be buggy, healing may break game*

<br>

- **DetachedMultiplier** : Double

Blocks that have fallen. Can be given a 0 or negative multiplier to create salvaging projectiles

## Usage:
```jsonc
"ProjectileDamageOverTime": {
  "DamageOverTime": 100.0, // Base damage to apply per second
  "MaxHits": 32, // How many colliders it can damage at once, will disperse Damage across all of them
  "DamageType": 7, // A string or a numerical ID of the DamageType

  // DamageTouch for colliders or special trigger 'fields' that don't stick to their Target
  // DamageStuck specifically damages the stuck parent and nothing else
  // Overlap Chk can damage all targets within its field, stuck to or not

  "DamageTouch": true, // Damage while touching (not stuck to) an object. (Colliders, Triggers) (uses MaxHits / Dispersion)
  "DamageStuck": false, // Damage the object it's stuck to. (Independent of MaxHits & dispersion; adds full damage)

  "OverlapRadius": 0.5, // Damage everything within this radius (includes stuck objects) (uses MaxHits / Dispersion)
  "OverlapOffset": {"x": 0, "y": 0, "z": 0}, // Offset the overlap check's center

  // (1.0): Unmodified damage; (0.0): Deactivate multiplier; (-1.0): Heal by damage amount
  "TeamMultiplier": 0.1, // The player (firing tech) and allies
  "SceneryMultiplier": 0, // Rocks, trees, and gems. WARNING: stuck projectiles may be buggy, healing may break game
  "DetachedMultiplier": -1.0 // Blocks that have fallen, can be given mercy for salvaging projectiles
}

## Notes:
*Where the heck can I find a Github Wiki API formatter*
```