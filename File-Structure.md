---
File Structure
---


|             📂File/Directory | ✒️Description                                                                                                                                      |
| -------------------------: | ------------------------------------------------------------------------------------------------------------------------------------------------- |
|           Intersect (Core) | Shared assembly between the Client, Editor, and Server. Contains class definitions for game objects, configurations, and more.                    |
| Intersect.Client.Framework | Abstracted client code for audio playback, file management, graphic output and more. This also contains our heavily modified Gwen UI library.     |
|           Intersect.Client | The actual Intersect Client code. MonoGame inherits the Client Framework to power the engine using MonoGame DesktopGl for cross platform support. |
|           Intersect.Editor | Intersect Game Editor which is also powered by MonoGame DirectX. DirectX is required due our use of SwapChainRenderTargets.                       |
|           Intersect.Server | Intersect Server which runs as a console application. This authoritative server controls every action taken within Intersect games.               |
|           Intersect.Shared | Shared helper functions and information for all the projects above.                                                                               |
|         Intersect.Tests.\* | Unit testing for all of the projects listed above.                                                                                                |
|              Intersect.sln | Visual Studio Solution file that loads all of the aforementioned projects in Visual Studio.                                                       |