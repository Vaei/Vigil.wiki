# <img align="right" width=128, height=128 src="https://github.com/Vaei/Vigil/blob/main/Resources/Icon128.png">

> [!IMPORTANT]
> [Watch the Video](https://studio.youtube.com/video/ri1tA5_zHdI/edit)
> <br>There is no substitute for watching the video, but here's a recap...

1. [Install Vigil](https://github.com/Vaei/Vigil/wiki/How-to-Use)
1. Optionally create blueprint from `UVigilComponent`
1. Add Vigil Component to your PlayerController
1. Assign targeting data to the component
1. Add an abilitysystem and `GiveAbility` (do not activate) on Event `Possessed`
1. Optionally change the ability's `NetExecutionPolicy` from `LocalPredicted` to `LocalOnly` if you don't want it to run on server
1. Use `log logvigil verbose` and `log logvigil veryverbose` for [debugging](https://github.com/Vaei/Vigil/wiki/Debugging)
1. In Event `ReceiveControllerChanged` use `FindVigilComponentForController` and bind to `OnVigilTargetsReady` and `OnVigilFocusChanged`
1. From `OnVigilTargetsReady` call `VigilDrawDebugResults`
1. Add Trace Channel called Interaction, default to Ignore (based on the video, your project might want something different)
1. Duplicate `VigilTargeting` and assign the new Interaction channel to `Collision Channel` for `Vigil Target Selection`
1. Change your Vigil Component to use your duplicated targeting data
1. Make sure your objects overlap the Interaction channel

> [!NOTE]
> Seriously, watch the video, these are basically cliff notes and miss tons of stuff