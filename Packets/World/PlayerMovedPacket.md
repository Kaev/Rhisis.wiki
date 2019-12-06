[[Packets|Packets]] / [[World|World]] / [[PlayerMovedPacket|PlayerMovedPacket]]
## Packet Structure
Type | Name | Summary
--- | --- | ---
Vector3<float, float, float> | BeginPosition | Gets the BeginPosition.
Vector3<float, float, float> | DestinationPosition | Gets the DestinationPosition.
float | Angle | Gets the Angle.
uint | State | Gets the object state (MovingFlag).
uint | StateFlag | Gets the state flag. (Motion flag)
uint | Motion | Gets the motion.
int | MotionEx | Gets the motion ex.
int | Loop | Gets the loop.
uint | MotionOption | Gets the motion option.
long | TickCount | Gets the tick count.
