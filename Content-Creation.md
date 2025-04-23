# <img align="right" width=128, height=128 src="https://github.com/Vaei/Vigil/blob/main/Resources/Icon128.png">

> [!IMPORTANT]
> This is a guide on how to recreate the content included with Vigil already
> <br>If you have the content, you don't need this guide

## VigilScan

Create a GameplayAbility blueprint derived from `UVigilScanAbility` and add the `Vigil Scan` task to `ActivateAbility`

![UnrealEditor-Win64-DebugGame_2025-04-23_12-10-32](https://github.com/user-attachments/assets/99240eef-f524-4a7f-a872-38adb06ca9d7)

## VigilTargeting

Create a Data Asset

![2025-04-23_12-09-18](https://github.com/user-attachments/assets/967ae78d-01c5-4aa8-bad3-cbacf439f9e7)

Add the tasks: `Vigil Target Selection`, `Vigil Filter (LOS)`, and `Vigil Sort (Angle)`

![UnrealEditor_2025-04-23_12-14-35](https://github.com/user-attachments/assets/ef551388-8759-4ebd-86ef-5a73ac21827f)

> [!CAUTION]
> The order is vitally important

## VigilFilter_PawnRelationship

This is not covered.