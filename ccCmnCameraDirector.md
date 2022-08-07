## class ccCmnCameraDirector (requires Utilities.h)
This class refers to the camera director object type. It can be used to change most things related to the camera system.

`static GetCamera(ccCmnCameraDirector* director, unsigned int a2)`

This function iterates through the list of cameras of the specified camera director, and gives you a pointer to the camera with the index that you want. The first parameter is a pointer to the director, the second parameter is the index of the camera that you want to get a pointer to.

`static GetActiveCamera(ccCmnCameraDirector* director)`

Gives you a pointer to the active camera of the director.

`static ChangeCamera(ccCmnCameraDirector* director, int a2, unsigned int a3)`

Sets the active camera of the director. The first parameter is the camera director, the second parameter is unknown (use 1), the third parameter is the index of the camera that you want to enable.

`static ChangeCameraImmediate(ccCmnCameraDirector* director, int a2, unsigned int a3)`

Same as above.

`static EntryCameraOperator(ccCmnCameraDirector* cameraDirector, unsigned int a2, __int64 cameraOperator)`

Sets the operator that a camera will use (such as animation camera, free camera, battle camera, etcetera). The first parameter is the camera director, the second parameter is the camera index, and the third parameter is a pointer to the camera operator object (object not implemented yet).

`static ClearAllCameraOperator(ccCmnCameraDirector* cameraDirector)`

Clears all the operators from the this director. The camera will become static.

`static GetCameraOperator(ccCmnCameraDirector* cameraDirector, unsigned int a2)`

Gives you a pointer to the operator being used by the specified camera in the director. The first parameter is the camera director, the second parameter is the camera index.