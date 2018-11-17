This mini-project is used to show an example of how external data can be acquired and used in a Augmented Reality Application.

The Meteorology Board consists in a small window frame.
 
When the user interacts using the [Main Agent](https://github.com/BlueDi/Beginner-Vuforia/wiki/Main-Agent), the application will make a [API](https://en.wikipedia.org/wiki/Application_programming_interface) request to the [Open Weather Maps](https://openweathermap.org/) service using the current device [GPS](https://en.wikipedia.org/wiki/Global_Positioning_System) coordinates. When the current meteorology data is received, the application will parse the information and display an appropriate 3D model animated representing the current climate conditions. 

The 3D objects where modeled using [Unity Primitives](https://docs.unity3d.com/Manual/PrimitiveObjects.html) and [CreateCone](http://wiki.unity3d.com/index.php/CreateCone).

Two single specific weathers use, also, a [Moon external asset](https://free3d.com/3d-model/moon-17150.html). 

Also, for the snow model, [External Christmas Assets](https://assetstore.unity.com/packages/3d/props/free-christmas-assets-low-poly-13102) from the [Unity Asset Store](https://assetstore.unity.com/) were used. 

There are 10 different weather conditions possible, therefore, 10 different 3D models exist, each representing one. 

The user can press the “Next Meteo” button in order to see the other 3D models.

When the user interacts again, the appropriate 3D model will be displayed for the current weather condition.