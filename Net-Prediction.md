# <img align="right" width=128, height=128 src="https://github.com/Vaei/Vigil/blob/main/Resources/Icon128.png">

> [!IMPORTANT]
> Learn how to build Net Predicted Abilities with Net Predicted Focus Targets!
> <br>Requires Vigil Version >=1.1.0

> [!NOTE]
> Vigil is not guaranteed to be in sync between server and client beyond the initial activation of the scan ability
> <br>This is not a constraint with Vigil, but rather the Gameplay Ability System
> <br>A prediction key is only valid on the frame where the ability is activated

> [!NOTE]
> A prediction key can be regenerated -- and on the frame where that occurs -- the ability and therefore Vigil will be in sync

# Considerations

Based on limited testing, this workflow has 100% accurate results under ideal networking conditions -- albeit, with very high latency of ~300ms.

Under non-ideal networking conditions or potential edge cases, having the server and client disagree on the focus target is entirely possible.

This should be handled, but how it is handled depends on your implementation.

For example, with an interaction system that uses the predicted focus target, the interaction system itself could handle a mismatch. Either way at some point you are going to want the client to send it's current Focus Target as event data, so the server can compare it's own result with the client's, and reject the ability activation during `ShouldAbilityRespondToEvent()`, or potentially by ending the ability if there is a mismatch post-Activation.

# Example Workflow

Here is an example of a gameplay ability that prints the net predicted focus result, you can use this same workflow:

## C++

```cpp
const FOnVigilNetSyncCompleted Delegate = FOnVigilNetSyncCompleted::CreateWeakLambda(this,
	[this]
	{
		// DoStuffPostVigilSync();
	});

if (!VigilComponent->RequestVigilNetSync(this, Delegate, EVigilNetSyncType::OnlyServerWait))
{
	// EndAbilityOrSomething();
}
```

## BP

> [!TIP]
> Expand the node to change the sync type

![image](https://github.com/user-attachments/assets/9fe76f49-9a54-4042-a493-c16aea1b44be)

> [!CAUTION]
> This workflow is largely untested
> <br>Please provide feedback!!
> <br>Either `@vaei` on [Unreal Source Discord](https://discord.com/invite/unrealsource) in the `#ue5-general` channel
> <br>Or [create an Issue](https://github.com/Vaei/Vigil/issues) -- even if there is no issue and you simply want to report that it works well