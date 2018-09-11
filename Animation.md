# Animation

## Most important aspects of animations
* triggers for start, stop, pause, continue
* length of animation or group of animations
* synchronization
* adaptability to different objects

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