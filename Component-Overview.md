Entities are defined by combining a variety of components. These components define information such as position, rendering settings, physics properties, etc... This information is then used by various systems inside Stray Photons to simulate and render the world.

Component definitions can be found in the [src/core/ecs/components/ Directory](https://github.com/frustra/strayphotons/tree/master/src/core/ecs/components)

## General Components

### `name` Component

### `animation` Component
### `event_bindings` Component
### `event_input` Component
### `scene_connection` Component
### `script` Component
### `signal_bindings` Component
### `signal_output` Component
### `sound` Component
### `transform` Component

## Rendering Components

### `gui` Component
### `laser_line` Component
### `light_sensor` Component
### `light` Component
### `optic` Component
### `renderable` Component
### `screen` Component
### `view` Component
### `voxel_area` Component
### `xr_view` Component

## Physics Components

### `character_controller` Component
### `laser_emitter` Component
### `laser_sensor` Component
### `optic` Component (again)
### `physics` Component
### `physics_joints` Component
### `physics_query` Component
### `trigger_area` Component
### `trigger_group` Component

## Internal Components

### SceneInfo Component

### SceneProperties Component

## Global Components

Global Components are not attached to a specific entity, and instead there can be up to 1 global instance of each global component.

### ActiveScene Component

### FocusLock Component

### Signals Component
