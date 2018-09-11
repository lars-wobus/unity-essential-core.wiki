# Animation

## Most important aspects of animations
* triggers for start, stop, pause, continue
* length of animation or group of animations
* synchronization
* adaptability to different objects

## Messaging
* Events to trigger start, stop, etc. can be triggered from any gameobject, but having multiple triggers for the same event makes debugging much more difficult
* Events triggered during the animations is bad, because changing the animation time manually means skipping event triggers, introducing inconsistent states. Using time spans for mutable values is more reliable.
* State machines can improve handling complex animations. But simultaneously they can also make complex animations even more difficult. States should only control start, stop, pause, continue and the execution of synced animations. Statemachines to control transitions between animations can grow rapidly. Creating one state for each possible combination of animations is bad. Custom scripts to sync animations will help to reduce the amount of possible states within Statemachines.

## Playable vs Animation System
```diff
+ Playable can be used for animation, audio, scripting
- Animation System can only be used for animations.
Either way, writing an extension is required.

+ Dynamical - Creation/Modification/Blending at runtime
- Graphs created at runtime can only be observed at runtime with the PlayableGraph Visualizer

+ Programmable => Easier to write Unit tests
- Graphical notation not as intuitive as the notation from the Animation System

+ Resource Files could allow controlling animation blending from the outside
```

## Further Reading
* [Playables](https://docs.unity3d.com/Manual/Playables.html)
* [PlayableGraph Visualizer](https://github.com/UnityTech/graph-visualizer)