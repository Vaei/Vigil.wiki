# <img align="right" width=128, height=128 src="https://github.com/Vaei/Vigil/blob/main/Resources/Icon128.png">

Vigil is not guaranteed to be in sync between server and client beyond the initial activation of the ability. This is not a constraint with Vigil, but rather the Gameplay Ability System. A prediction key is only valid on the frame where the ability is activated.

However, a prediction key can be regenerated, and on the frame where that occurs, the ability and therefore Vigil will be in sync.

You can request Vigil resyncs itself and respond to the request like so:

![UnrealEditor_2025-04-23_12-38-32](https://github.com/user-attachments/assets/4688ea4b-62b5-4268-a09c-3cfbe560f9da)

What you do following the Unbind Event node should be predicted.

> [!CAUTION]
> This workflow is largely untested
> <br>Please provide feedback!!
> <br>Either `@vaei` on [Unreal Source Discord](https://discord.com/invite/unrealsource) in the `#ue5-general` channel
> <br>Or [create an Issue](https://github.com/Vaei/Vigil/issues) -- even if there is no issue and you simply want to report that it works well