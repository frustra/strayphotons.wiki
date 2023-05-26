In this guide, we will build a `hello_world` scene that can be loaded, containing a room with some interactive physics objects.

### Creating a new scene

Start by creating a new empty scene file:
`assets/scenes/hello_world.json`
```json
{
    "entities": []
}
```

This can then be loaded into Stray Photons using the console command:
```
loadscene hello_world
```

Since our scene is currently empty, there will be a black screen, and the player will begin falling from wherever they were since there is no spawn point.

We can fix both of these by adding some entities to the scene. For our example, we'll add a spawn point, a physics platform to stand on, and a light so we can see.

1. Entities are defined by combining a set of components together. For the spawn point, we only need a `name` and a `transform`:
    ```json
    {
        "name": "global:spawn",
        "transform": {
            "translate": [0, 0, 0]
        }
    }
    ```

    When the player is respawned, the position of the special `global:spawn` entity is used. In this case we've set the spawn point to the origin at `[0, 0, 0]`.

2. Next to prevent the player falling, we will add a platform entity below their feet.
    This entity needs `transform`, and `physics` components, as well as a `renderable` component if we want to be able to see it:
    ```json
    {
        "name": "platform",
        "transform": {
            "scale": [10, 1, 10]
        },
        "renderable": {
            "model": "box"
        },
        "physics": {
            "shapes": {
                "model": "box"
            },
            "type": "Static"
        }
    }
    ```

    This definition loads the `box` GLTF model from the assets folder, which is a 1 meter cube centered around the origin (corners from -0.5 to 0.5).
    It is then stretched and moved to provide a fixed 10x10m platform with the top surface a `Y = 0.0`.

    Since this entity's name does not specify a scene, the current scope will be used. In this case the full entity name will be `hello_world:platform`.
    If no `name` is specified, an auto-generated name will be used instead, since all entities must have names.

3. Finally, we can add a light to the scene so that we can see the platform without a flashlight:

    ```json
    {
        "name": "light",
        "transform": {
            "rotate": [90, -1, 0, 0],
            "translate": [0, 10, 0]
        },
        "light": {
            "intensity": 100,
            "spotAngle": 35,
            "tint": [1, 0.5, 0.5]
        }
    }
    ```

    By default, lights point "forward" in the direction `[0, 0, -1]`. To point the light down at the platform, we need to rotate it around the `[1, 0, 0]` axis by 90 degrees, as shown above.

    The `light` component then defines a spotlight with a 35 degree cone angle (70 degree FOV), a brightness of 100, and a warm white color.

Once these 3 entities have been added to the scene, we can reload it with the F6 hotkey, or the `reloadscene` and `respawn` commands.

The player should spawn on a platform and be able to walk around on it.

### Adding Interactive Objects

Now for a slightly more complex example, let's add a cardboard box that can be picked up by the player:
```json
{
    "transform": {
        "rotate": [45, 0, -1, 0],
        "translate": [1, 0, -3]
    },
    "renderable": {
        "model": "cardboard-box"
    },
    "physics": {
        "mass": 1,
        "shapes": {
            "model": "cardboard-box"
        }
    },
    "physics_joints": {},
    "physics_query": {},
    "event_input": {},
    "script": {
        "onTick": "interactive_object"
    }
}
```

This entity used an auto-generated name, and will be called `hello_world:entity1`, assuming it is the first unnamed entity in the scene.

The default type for the `physics` component is "Dynamic", which means it will be affected by gravity and can be pushed around.
The weight of physics objects can be defined in 2 ways: `density`, or `mass`. The default `density` is 1000 kg/m^3, which is the density of water.
This is much too heavy for our cardboard box, and won't allow the player to lift it, so instead we can set the `mass` explicitly to 1 kg.

The cardboard box makes use of the `interactive_object` script, that receives and handles grab events from the player.
The `physics_joints`, `physics_query`, and `event_input` components are all required by the `interactive_object` script.

When the object receives a `/interact/grab` event, a physics joint is created between the player and the object, allowing it to be picked up and moved.