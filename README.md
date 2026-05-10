# VisMan Flowers

Reusable 3D flower components for VisMan scenes. Includes four flower species built from ThreeJS primitives, each with bindings for color, bloom state, and stem height.

## Components

### `rose`

A classic rose with a thin stem, two leaves, and six layered petals arranged in a ring.

Bindings:
- `petalColor` — hex color for the petals. Defaults to `#CC2244`.
- `bloomState` — `"bud"` / `"half"` / `"full"`. Controls how far the petals spread outward.
- `stemHeight` — height of the stem. Defaults to `1.2`.

### `sunflower`

A tall sunflower with a thick green stem, large yellow face disc, dark brown centre, and seed dot pattern.

Bindings:
- `faceColor` — hex color for the outer face disc. Defaults to `#F5C518`.
- `centreColor` — hex color for the centre seed disc. Defaults to `#3A1E0A`.
- `stemHeight` — height of the stem. Defaults to `2.0`.
- `headTilt` — X rotation of the flower head in radians. Defaults to `0`.

### `tulip`

A smooth tulip with a thin stem, two curved leaves, and six rounded petals in a tight cup that flares open.

Bindings:
- `petalColor` — hex color for the petals. Defaults to `#FF6688`.
- `openAmount` — `0`–`1`. Flares the petals outward from closed cup to open bloom.
- `stemHeight` — height of the stem. Defaults to `1.4`.

### `lily`

An open lily with a stem, three large back petals, three smaller inner petals, and prominent stamens with sphere tips.

Bindings:
- `petalColor` — hex color for all petals. Defaults to `#FFFFFF`.
- `stamensVisible` — `true` / `false`. Shows or hides the stamen cylinders and tips.
- `stemHeight` — height of the stem. Defaults to `1.3`.

## Importing via `from`

Use `from` with a relative path in any scene:

```yaml
objects:
  - id: my-rose
    from:
      path: ../components/flowers.yaml
      name: rose
    position:
      x: 0
      y: 0
      z: 0
    bindings:
      petalColor: "#CC2244"
      bloomState: "full"
      stemHeight: 1.2
```

Or via a remote reference pointing to the published package:

```yaml
objects:
  - id: my-tulip
    from:
      githubUser: ask-q-ai
      repo: visman-flowers
      path: components/flowers.yaml
      name: tulip
    position:
      x: 2
      y: 0
      z: 0
    bindings:
      petalColor: "#FF6688"
      openAmount: 0.8
```

## Demo Scenes

- `scenes/flower-garden-demo.yaml` — a garden patch with 2 roses, 2 sunflowers, 2 tulips, and 2 lilies on a green ground plane with gentle sway animation.
- `scenes/single-flower-study-demo.yaml` — a single tulip on a light background with OPEN/CLOSED toggle and colour selector buttons.
