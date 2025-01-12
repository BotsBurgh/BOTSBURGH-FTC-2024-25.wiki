# What are encoders?

Encoders are sensors that can report the position of a motor. Most FTC motors have internal encoders that are built-in, but external encoders also exist.

Most, if not all, FTC encoders are [incremental](https://en.wikipedia.org/wiki/Incremental_encoder). This means that they do not remember their position when they lose power, forcing them to be [homed / calibrated](https://en.wikipedia.org/wiki/Incremental_encoder#Homing) before use. In practice this means that all mechanism that depend on encoders on a robot need to be started from the same position each time before they are powered on (such as lowering linear slides completely, starting claws in the same configuration).