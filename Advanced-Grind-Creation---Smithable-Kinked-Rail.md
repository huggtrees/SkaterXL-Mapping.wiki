In Blender:
1) Select your rail and copy it (I used Crtl C, Crtl V because I want a separate copy not a duplicated instance).
2) Enter Edit Mode (TAB) and select the faces of the legs.
3) With all of the legs selected, separate the legs by pressing P and selection.
![](https://cdn.discordapp.com/attachments/858394217566306355/858423679066308628/screenshot_2021-06-26.png)
4) Repeat step 3 but for each section of the rail.



5) Now you are left with five separate objects: the three grindable portions, the legs, and the entire rail.

I normally don't rename shit in my projects, but in this case it will be very helpful.
Now, in Unity.....
This will be a second... I've gotta do the screenshots.
BRB
6) Select just the legs, give them a regular mesh collider (non-convex) and turn off the mesh renderer by unchecking it in the inspector.
7) Select your three grindable selections. Add mesh colliders to all three. Check the convex box in the inspector.

8) You want all these three mesh colliders on one single object and that one object only. It can be an Empty Gameobject if you want, but I like to place them all on the first grind section. Rick click them in the inspect, copy, then right click again and remove component. Then one your target object right click in inspector and paste component as new.

9) Repeat step 8 until you have the three grinding meshes on one single object.
10) Spline this object with the 3 convex mesh colliders. Straight to that object, not a child.
11) Turn off mesh renderer for your grind collissions and add a material to the whole rail object.
IMPORTANT: Do not add a mesh collider to your whole rail object. Your whole rail object is just for visuals.
