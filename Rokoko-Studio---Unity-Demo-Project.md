<h1 align="center">Rokoko Studio - Unity Demo Project</h1>

[Rokoko Studio](https://www.rokoko.com/en/products/studio) is a powerful and intuitive software for recording, visualizing and exporting motion capture.

This Demo project let's you start up a scene with a character already set up for Rokoko Studio live streaming for you to test out and learn how the Rokoko Studio Live works. 

---

## Requirements
- Unity 2020 1.8f1
- Rokoko Studio 1.18.0b

## Featured in this demo project
- A charecter set up for body, finger and face data streaming from Rokoko Studio
- Virtual camera setup
- Props ready to add to your tracker inside Rokoko Studio

If you want to learn more about the basics of setting up your own character for streaming from Rokoko Studio to Motion Builder, take a look at the **Rokoko Studio Live Plugin for Unity documentation**: https://github.com/Rokoko/rokoko-studio-live-unity/wiki/Rokoko-Studio-Live-Plugin-for-Unity
 
---

## Getting Started for Streaming

when you open the project navigate to **Assets --> Scenes** and open the **Theater Scene**

Then you need to get the plugin from the Unity Store:
https://assetstore.unity.com/packages/tools/animation/rokoko-live-98045

Now open the Package Manager in Unity, then download and import the plugin. 

![](https://github.com/Rokoko/Unity-Demo-Project/blob/rasmus-patch-1/Images/PliginInstall.PNG?raw=true)

Inside Rokoko Studio, turn on the unity streaming and make sure the port is set to **14043**.

 ![](https://github.com/Rokoko/rokoko-studio-live-unity/blob/rasmusRokoko-patch-1/Images/StudioLive.PNG?raw=true) ![](https://s3.amazonaws.com/cdn.freshdesk.com/data/helpdesk/attachments/production/47044136694/original/tjK0E88mJdL03uTD_ibJFjWEq815zYbUTQ.gif?1603913680)

Then insert the Rokoko Actor Name from Studio into the MimeCharacter **Actor Script**

![](https://github.com/Rokoko/Unity-Demo-Project/blob/rasmus-patch-1/Images/ActorNameStudio.PNG?raw=true) ![](https://github.com/Rokoko/Unity-Demo-Project/blob/rasmus-patch-1/Images/ActorName.PNG?raw=true)

Now when you click play, Rokoko Studio will stream body and face data to the Mime character. 

![](https://github.com/Rokoko/Unity-Demo-Project/blob/rasmus-patch-1/Images/streaming.PNG?raw=true)

---

### Props and virtual camera

You may add any kind of 3D object in the scene and add the __*Prop*__ script on it.

In the **Prop Name** field, type in the prop name from RokokStudio to override this prop with your custom one.

![](https://github.com/Rokoko/Unity-Demo-Project/blob/rasmus-patch-1/Images/Prop.PNG?raw=true)

This 3d object will now follow the tracker transform, and you can then parent a camera under this empty, to create a simple Virtual Camera. 



