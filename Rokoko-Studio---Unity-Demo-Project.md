<h1 align="center">Rokoko Studio - Unity Demo Project</h1>

[Rokoko Studio](https://www.rokoko.com/en/products/studio) is a powerful and intuitive software for recording, visualizing and exporting motion capture.

This Demo project let's you start up a scene with a character already set up for Rokoko Studio live streaming for you to test out and learn how the Rokoko Studio Live works. 

---

## Requirements
- The minimum officially supported version of Unity is 2018.4.x LTS. Although it hasn't been tested for earlier versions, we except that all core scripts should work as we use pure C#, but not the UI functionallity.
- Rokoko Studio 1.18.0b

## Featured in this demo project
- A charecter set up for body, finger and face data streaming from Rokoko Studio
- Virtual camera setup
- Props ready to add to your tracker inside Rokoko Studio

If you want to learn more about the basics of setting up your own character for streaming from Rokoko Studio to Motion Builder, take a look at the **Rokoko Studio Live Plugin for Unity documentation**: https://github.com/Rokoko/rokoko-studio-live-unity/wiki/Rokoko-Studio-Live-Plugin-for-Unity
 
---

## Getting Started for Streaming

To stream motion capture data from Rokoko Studio to the Unity Demo project character, first open Rokoko Studio Live. 
Go to settings and click on Studio Live in the dropdown menu. Turn on streaming to Unity by enabling the plugin and enabling the default IP and port. 

 ![](https://github.com/Rokoko/rokoko-studio-live-unity/blob/rasmusRokoko-patch-1/Images/StudioLive.PNG?raw=true) ![](https://s3.amazonaws.com/cdn.freshdesk.com/data/helpdesk/attachments/production/47044136694/original/tjK0E88mJdL03uTD_ibJFjWEq815zYbUTQ.gif?1603913680)

---

## Setting up the character
(make it demo project specificc)

Drag your desired character into Unity, and change the Rig Type to Humanoid in the Inspector panel and click "apply" at the bottom.

![](https://s3.amazonaws.com/cdn.freshdesk.com/data/helpdesk/attachments/production/47044084386/original/O698WJUrM7IBqpQYK-Wj19MVncK0M5hfvg.gif?1603895835)

Drag your character into the scene view and place it in XYZ, 0,0,0.

![](https://s3.amazonaws.com/cdn.freshdesk.com/data/helpdesk/attachments/production/47044085414/original/qpuSjLYS4lrD6-DRB5XetvABXAlu5bSaPA.png?1603896136)

In the Inspector panel add the "Actor" component to your character. In the "Profile Name" parameter add the name of the Actor Profile in Rokoko Studio that you want to receive the data from. In our case it is "Demo"

![](https://s3.amazonaws.com/cdn.freshdesk.com/data/helpdesk/attachments/production/47044086079/original/GYL_aYfNcKEsg793b-dQtcngZ0tvy2omXg.png?1603896302)

Click on the "Self" button next to the Animator Parameter. 

## Face Capture

To get face capture working on your character (given that it follows the ARkit blendshape structure) add the "Face" component to the character. Set the "Mesh Renderer" to the skinned mesh of your character

![](https://s3.amazonaws.com/cdn.freshdesk.com/data/helpdesk/attachments/production/47044087994/original/oVl-MXFOKddeQXYxbpt5N6Debu_upzkIbg.png?1603896854)

Then in the "Face" parameter of the "Actor" script click on the "Self" button. You should now see it be populated with the right settings. 

This is the final configuration of our character in the inspector panel

![](https://s3.amazonaws.com/cdn.freshdesk.com/data/helpdesk/attachments/production/47044088513/original/3jFw1m7evirmKHpo9X9QGNvewCqEPYvQ2w.png?1603896991)

## Streaming the data

Go to your Hierarchy panel and create an empty gameobject and call it "Studio Manager". Add the "Studio Manager" component to the newly created gameobject. Set the "Receive Port" to the streaming port set inside of Rokoko Studio. The default is 14043

![](https://s3.amazonaws.com/cdn.freshdesk.com/data/helpdesk/attachments/production/47044090075/original/AM2di0veTxxViNaveohm8DhasxwgLdE2jg.png?1603897460)

Press play and you should now see your character moving according to the streamed data.

![](https://s3.amazonaws.com/cdn.freshdesk.com/data/helpdesk/attachments/production/47044091161/original/8BHuyR612WkG0gXMfkY2AmnFj-uxo7kYcg.gif?1603897713)

#### 3. Props and virtual camera
(make it demo project specificc)
You may add any kind of 3D object in the scene and add the __*Prop*__ script on it.
* __Prop Name__ - Update this field with the prop name of RokokStudio to override this prop with your custom one.
* __MeshRenderer__ - Here you assign your face model's __*SkinnedMeshRenderer*__


---

## Virtual Camera Setup

In Studio, connect to steamVR and add trackers. Assign one of these trackers to any prop. Now the tracker data is being streamed to Unity

Inside Unity, while in play mode, you can now see your tracker inputs in the "Trackers" section, under the Virtual Production Receiver component.

You can then create a gameObject (we use one called Tracker01 here), and set the ID you want in its "Virtual Production Tracker" component. Now this empty gameObject will follow the tracker transform, and you can then parent a camera under this empty, to create a simple Virtual Camera. 




