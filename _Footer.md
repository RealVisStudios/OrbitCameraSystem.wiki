# Updates:

## v1.2.4
- Fixed SetAbsoluteCameraValues not working while camera is active
- Fixed an issue with Camera rotation clamping
- Added Current and target camera value display
- Fixed Select Camera by name for runtime applications, introduced CameraID

## v1.2.3
- exposing ComplexTracing Bool

## v1.2.2:
- Fixed an issue with Tick was initially enabled for all OrbitCameras actors
- Exposed TraceObjects to Array
- Renamed ETransitionState Enum + Value + Added Redirectors

## v1.2.1:
- fixed setLocation and PanInput 

## v1.2.0:
- Implemented Inital Roll
- Implemented Focus Offset
- Fixed Smoothtransition when OrbitCamera Actor has Yaw rotation as well
- Removed LockActorRotation
- Removed FindCamera, just use GetCameraByName or GetCamerasByTags
- changed Camera Material
- Set default InitialPitch
- Fixed Preview Selections not working when Camera was already saved with the level

## v1.1.1:
- Fixed RotateCamera() bug where Yaw input would also pitch the camera

## 1.1.0

- Fixed descriptions for a couple of functions and values
- refactored Orbit Camera Component hierarchy. To have a cleaner setup which fixes some conceptional issues
- Cameras Orbit Root Position is now decoupled form actor, so you can attach and move it with other objects
- fixed some smooth transition bugs

## v1.0.1
- Preview Values are now reset when deselecting the camera
