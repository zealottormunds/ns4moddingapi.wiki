## class ccCmnCamera (requires Utilities.h)
This class refers to the common camera object. It can be used to change the position/rotation of the camera, the field of view, and more.

**Members:**
* __int64 m_vtable: virtual table of the object
* float m_fov: field of view of the camera
* float m_internalPosX: internal position x
* float m_internalPosY: internal position y
* float m_internalPosZ: internal position z
* Vector3 m_position: actual position of the camera
* Vector3 m_look: actual look point of the camera
* float m_tilt_unk: unknown value, related to tilt
* Vector3 m_tilt: unknown values, related to culling and tilt

**Static Functions:**
* `static Init(ccCmnCamera* camera)`

It initializes a new camera object in the specified memory block. This function is not usually needed.

* `static SetCameraPosNew(ccCmnCamera* camera, Vector3* pos)`

It sets the position of the camera to the specified Vector3. The first parameter is a pointer to a ccCmnCamera object. The second parameter is a pointer to a Vector3 object.

* `static SetCameraLookAtPosNew(ccCmnCamera* camera, Vector3* pos)`

It sets the position that the camera will look towards, to the specified Vector3. The first parameter is a pointer to a ccCmnCamera object. The second parameter is a pointer to a Vector3 object.

* `static Update(ccCmnCamera* camera)`

In certain scenes of the game, the game won't render the new position of the camera unless you call this function every frame. The first parameter is a pointer to a ccCmnCamera object.