# <img align="right" width=128, height=128 src="https://github.com/Vaei/Vigil/blob/main/Resources/Icon128.png">

> [!IMPORTANT]
> Filtering is the Second Phase of Vigil's Targeting
> <br>This processes the results of the Selection to determine if we want to get rid of them

> [!NOTE]
> Vigil is built on top of the Gameplay Targeting System
> <br>[Learn about the Gameplay Targeting System](https://dev.epicgames.com/documentation/en-us/unreal-engine/gameplay-targeting-system-in-unreal-engine) to learn how to build more advanced Vigil Tasks

Vigil includes a LOS (Line-of-Sight) filter. If we don't have LOS, we remove the option so that it is not available as a focus target for Vigil.

There are many options to customize. Experiment with the options and read the tooltips to learn more about them.

To build different filters, preview the included `VigilFilter_PawnRelationship` Blueprint, or subclass it to create your own Pawn vs. Pawn filter. [Watch the video to learn how.](https://youtu.be/ri1tA5_zHdI?t=879)

> [!WARNING]
> You can have multiple filter tasks! Tasks are processed in order
> <br>Returning `true` from a filter means that Vigil will exclude it as an option

> [!TIP]
> You can edit data assets during PIE to see your changes in realtime