Most of OF Core is similar but there are some key differences:

## ofxMath
Classic Math files were removed from Core and moved to an addon in the case they are needed.
All Core functionality was ported to use plain glm.
```
ofMatrix3x3.cpp
ofMatrix3x3.h
ofMatrix4x4.cpp
ofMatrix4x4.h
ofPoint.h
ofQuaternion.cpp
ofQuaternion.h
ofVec2f.cpp
ofVec2f.h
ofVec3f.h
ofVec4f.cpp
ofVec4f.h
ofVectorMath.h
ofxMath.h
```

## GLFW
redesigned GLFW with lots of simplification. one of them is, ofWindowSettings now is one object only, independent of window modality.
GLFW handles well a screen spanning multiple monitors, detecting montors size and positioning.

## GLM
GLM_FORCE_CTOR_INIT removed, all vars initialized correctly
and GLM experimental extensions reduced to the minimum.

## Core
there is a structure (ofCoreInternal) to help organize things that have to be in memory during OF execution.
it helps keeping the core functionality more readable and avoid some deep shared pointers passing from lots of different functions (incrementing and decrementing count multiple times per frame)

