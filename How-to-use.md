You can find the Example Projects in your Unreal Editor under _OrbitCameraSystem/Content/Examples_. 
**To see the Content of the OrbitCameraSystem you have to enable ViewOptions->ShowPluginContent in your content browser. This can be done by clicking on the "eye" symbol in your contentbrowser and check the "Show Plugin Content" check box.**


***


The OrbitCameraSystem contains two major components. A Orbit Camera and a Manager Pawn.
## 1. Place OrbitCameras

Place a BP_EnhancedOrbitCamera Actor into your scene. 
_either from OrbitCameraSystem/Content/EnhancedOrbitCamera or search in you Modes Tab for OrbitCamera_

Now you can tweak your OrbitCamera
* Setup your CineCamera Values 
* Setup the OrbitCamera Rotation limits (Initial, Min and Max)
   * _You can Choose the Limit you want to Preview by the Dropdownbox of each section_
* Set Distance/Dolly and Zoom behaviour
   * set your distance / dolly values
   * set your Focal Lenght / Zoom values
   *_ You can also set inital Min and Max to the same value to disable either Distance or Focal Length_
* Set the Focus behaviour
   * Focus Origin will always set the focal distance to the EnhancedOrbitCameras origin
   * AutoFocus will automatically set the focal distance to the first hit geometry


## 2. Place a CameraManager

* Simply place a BP_OrbitCameraManager_MouseInput in you Level.
  _You can also Copy The BP_OrbitCameraManager_MouseInput to your Contentfolder and exchange the inputs with your own._
* Set your default Camera
* Set AutoPossessPlayer to Player 0 if you want to handle activation automatically

## 3. Your Runtime Code
_You can have a look at .../Plugins/OrbitCameraSystem/Content/Examples/Widget/BPW_CameraSelection for an implementation example_

* AutoPossess the BP_OrbitCameraManager you are using, or handle possession in your code
* Use FindCamera or GetAllCameras of BP_OrbitCameraManager to get a reference to an Orbit Camera
* Use SelelectCamera of BP_OrbitCameraManager
   * _You can choose how you want to transition from your current OrbitCamera to the Selected one_