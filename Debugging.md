# <img align="right" width=128, height=128 src="https://github.com/Vaei/Vigil/blob/main/Resources/Icon128.png">

# Logging

Vigil's task flow can be output to the output log using:
<br>`Log LogVigil Verbose`
<br>`Log LogVigil VeryVerbose`

[Learn how to use the output log to debug Vigil](https://youtu.be/ri1tA5_zHdI?t=142)

# Drawing Results

You can draw Vigil results to the screen using `Vigil Draw Debug Results`

![UnrealEditor_2025-04-23_12-54-26](https://github.com/user-attachments/assets/48533aeb-12cf-4d62-9041-eaa79b3bc03f)

[Learn what the indicator information means here](https://youtu.be/ri1tA5_zHdI?t=515)

# Debug Drawing

> [!TIP]
> [You can see these in action here](https://youtu.be/ri1tA5_zHdI?t=1178)
> <br>All Vigil commands are prefixed with `p.Vigil` so let auto-complete show you what is available

`p.Vigil.Selection.Debug` draws the shape, by default a Cone, that shows the traces used to find our targets

`p.Vigil.Filter.Debug` draws the trace, by default a Line, that shows the traces used to filter our Line of Sight

`p.Vigil.Scan.Debug` simply prints the last number of targeting requests sent to the targeting subsystem to the top-left corner of the screen

# Visual Logger

> [!IMPORTANT]
> Visual Logger is a powerful tool that allows us to rewind events over a timeline
> <br>Both server and client information is displayed on separate tracks in the Visual Logger
> <br>Visual Logger is the best way of detecting discrepancy between Server and Client
> <br>Any prediction issues you are encountering with Vigil should be diagnosed this way

To print Vigil data to the Visual Logger, run this very familiar yet different node `Vigil Add Visual Logger Results` from your Event `OnVigilTargetsReady`

![UnrealEditor_2025-04-23_13-09-03](https://github.com/user-attachments/assets/0f3e24ae-eb52-41b5-8c76-e7ef4aed91ef)

Open the Visual Logger:

![image](https://github.com/user-attachments/assets/b8f32bb6-0761-4ac2-bfb5-b6e41131d914)

Play-In-Editor and hit the `Start` button. Ensure the `Vigil [VV]` option is enabled or you won't see the results.

![image](https://github.com/user-attachments/assets/fcbd4ceb-c26a-4fbb-9e69-8b38647f06ab)

And now, simply play, focus on things. Notice the Visual Logger tracks filling with data. When you have enough data click `Stop`.

Now you can scrub back and forth through the Visual Logger track to see what Vigil did and when, for both the client and server.

![image](https://github.com/user-attachments/assets/f7e8b65e-8fd6-4728-a84e-9661220f5819)
