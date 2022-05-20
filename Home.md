# Welcome to the Quest 2 tinkering wiki! UPDATE - There's no point in doing this, lmao

Here i will try to explain how to make Virtual Desktop output the signal in Quest 2's native resolution.
But first, this is why i think that this *should* work - here's a 5 minute read:
https://gamergen.com/tutoriels/quest-games-optimizer-optimize-your-games-and-your-headset-natively-325448-1
It appears that due to lack of rendering power standalone apps are not able to output the image in full Quest 2's resolution and Virtual Desktop appears to be a victim to it too.
Setting panel output back to native resolution seems to be the solution for that problem.
For better quality use HEVK codec, for better latency - H.264.

The guide itself:
1. Open SideQuest.
2. Click on "Run ADB Commands":
![Sidequest-0](https://user-images.githubusercontent.com/105891835/169418540-84a4be92-dcc3-4535-956f-6cc64e2f921e.png)
3. Click on "Manage".
![SQ1 5](https://user-images.githubusercontent.com/105891835/169418596-d429e547-8468-4ce1-8822-2ec895ff73e3.png)
4. Here, click "Add New":
![sidequest-1](https://user-images.githubusercontent.com/105891835/169418662-b2b5041f-00a7-4a4c-be43-44b6f1a1f182.png)
5. Add two new commands for fast executing:

First one - 

adb shell setprop debug.oculus.textureWidth 1832

Second one - 

adb shell setprop debug.oculus.textureHeight 1920

6. Apply the first one BEFORE the second one:
![sq2](https://user-images.githubusercontent.com/105891835/169419837-989388bd-ec4d-4fc8-bfc9-16099058fee5.png)

7. Remember, that you need to run these commands each time you power up your quest.

8. Enjoy and please report if you DO see or not the improvement in clarity, i hope it's not snake oil.
You should expect performance hit from this when using Virtual Desktop, but still the performance will sill be better, then using AirLink with 3664 encode width in OculusDebugTool (Assuming you're using 5408x2736 resolution in Oculus App, and by the way, on high (or ultra, i don't remember) settings Virtual Desktop will switch to this resolution too)
