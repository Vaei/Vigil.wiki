# <img align="right" width=128, height=128 src="https://github.com/Vaei/Vigil/blob/main/Resources/Icon128.png">

> [!IMPORTANT]
> This guide provides information for driving your UI elements in relation to focus
> <br>The needs will vary wildly from project to project, so this focuses on accessing available information

The debug indicators drawn from `Vigil Draw Debug Results` uses the `Get Angle to Vigil Target` node, and if you enable `bLocatorDistance` it will also use `Get Distance to Vigil Target` node.

These nodes are available to any `FHitResult` produced by Vigil -- and only those.

You can use the `NormalizedAngle` and/or `NormalizedDistance` to scale or transition your UI. Conceptually, the design includes matching the UI scaling logic to the target selection logic. By default Vigil selects based on angle to target, therefore `NormalizedAngle` drives the debug locators by default.

![UnrealEditor_2025-04-23_12-57-46](https://github.com/user-attachments/assets/814c483e-441d-417d-a8fc-490300c33020)

You can tell whether you're updating an enemy, or ally, or interaction based on the `FocusTag` and which [Focus Channels](https://github.com/Vaei/Vigil/wiki/Focus-Channels) you defined.