# Scripting References
The framework contains a set of functions from the game that you can use in your code. Most of these functions are included in the "Utilities.h" header file, each with their own class, but there are some specific functions that contain their own separate header file. You can find the documentation for classes below, each with their member functions.

## class Utilities (requires Utilities.h)
This class contains general utilities.

`void Nop(__int64 address, int bytes)`

This function fills a specific address of the exe with 0x90 bytes (no operation). The first parameter is the target address, and the second parameter is the number of bytes that you want filled with 0x90s.

`DWORD ChangeProtect(__int64 address, int bytes, int pageProtection)`

Certain pieces of memory in the exe are protected and in read-only mode. This function changes the protection of an address so you can perform write operations in it. The first parameter is the target address, the second parameter is the number of bytes that you want to change the protection for, and the third parameter is the new protection type (such as PAGE_EXECUTE_READWRITE, PAGE_EXECUTE_READ, etcetera).

`bool IsDebugVersion()`

It checks whether you are using the debug version of the game.

## class ccCmnCamera (requires Utilities.h)
This class refers to the common camera object. It can be used to change the position/rotation of the camera, the field of view, and more.

`static Init(ccCmnCamera* camera)`

It initializes a new camera object in the specified memory block. This function is not usually needed.

`static SetCameraPosNew(ccCmnCamera* camera, Vector3* pos)`

It sets the position of the camera to the specified Vector3. The first parameter is a pointer to a ccCmnCamera object. The second parameter is a pointer to a Vector3 object.

`static SetCameraLookAtPosNew(ccCmnCamera* camera, Vector3* pos)`

It sets the position that the camera will look towards, to the specified Vector3. The first parameter is a pointer to a ccCmnCamera object. The second parameter is a pointer to a Vector3 object.

`static Update(ccCmnCamera* camera)`

In certain scenes of the game, the game won't render the new position of the camera unless you call this function every frame. The first parameter is a pointer to a ccCmnCamera object.

## class ccCmnCameraDirector (requires Utilities.h)
This class refers to the camera director object type. It can be used to change most things related to the camera system.

`static GetCamera()`