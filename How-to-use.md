You can find the Example Projects in your Unreal Editor under _OrbitCameraSystem/Content/Examples_. 
**You have to enable ViewOptions->ShowPluginContent in your content browser and then in OrbitCameraSystem Content -> OrbitCameraManager**


***


The OrbitCameraSystem contains two major components. A Orbit Camera and a Manager Pawn.

## 1. Place OrbitCameras

Place a BP_EnhancedOrbitCamera Actor into your scene. 
_either from OrbitCameraSystem/Content/EnhancedOrbitCamera or search in you Modes Tab for OrbitCamera_
_You can only position it but not Rotate or scale it !_

Now you can tweak your OrbitCamera
* Setup your CineCamera Values 
* Setup the OrbitCamera Rotation limits
   * Start by setting the inital values
   * then set you limits to the same value as inital
   * now just move the camera via the inital slider to its maximum rotation values
* Set Dolly Zoom behaviour
   * set your distance / dolly values
   * set your Focal Lenght / Zoom values
   * You can also set inital Min and Max to the same value to disable either Distance or Focal Length
* Set the Focus behaviour
   * Focus Origin will alway set the focal distance to the EnhancedOrbitCameras origin
   * AutoFocus will automatically set the focal distance to the first hit geometry


## 2. Place a CameraManager

* Simply place a BP_OrbitCameraManager_MouseInput in you Level.
  _You can also Copy The BP_OrbitCameraManager_MouseInput to your Contentfolder and exchange the inputs with your own._
* Set your default Camera
* Either set AutoPossessPlayer to Player 0 or handle Possession via your own code
* To switch between Cameras: 
    * look at the OrbitCameraSystem/Content/Examples/Widget/BPW_CameraSelection Widget for an example
    * use GetAllCameras or FindCamera to get available Cameras
    * use SelectCamera to Transition between Cameras
