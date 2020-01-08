(Copied from the summer 2018 Slack post. For examples, look at the [`RooSegway`](https://github.com/Roobotics-FRC/RooSegway) repo, especially the `dual-pid` branch.)

## PID Loop Indices

Each TalonSRX can have two PID loops—loop 0 and loop 1 (map them in `RobotMap` to `SPEED_PID_IDX` and `HEADING_PID_IDX`). Whenever you see one of those `pidIdx`/`slotIdx` style parameters, you can pass a PID loop index to specify which PID loop you're targeting.

## Remote Feedback Sensors

`configSelectedFeedbackSensor` sets the feedback sensor (using an enum value) for a given `TalonSRX`. However, to make that sensor accessible to another Talon, you must `configRemoteFeedbackFilter` on the second sensor (i.e., the one that doesn't have that sensor attached) passing in the first Talon's ID (or a Pigeon's ID—more on that in a second) as the first parameter. You may have only two remote sensors per Talon: `REMOTE_SENSOR_0` and `REMOTE_SENSOR_1` in `RobotMap` (define these constants to map to 0 and 1, even though it might seem redundant). We've used  `REMOTE_SENSOR_0` as the speed sensor—it will contain a sum/difference (you use the syntax shown here and set the remote sensor to the `SensorSum` feedback device) of the two QuadEncoders (the left is given the QuadEncoder as its primary feedback sensor, while the right accesses that encoder, does the summation stuff, and then uses the summed remote sensor as its device—presumably that's the one we want to use in PID—all of this is shown at that same link, as well as here).

## Pigeons

A Pigeon is an IMU (read: sensor device that's like a gyro on steroids) that calculates yaw, pitch, roll, and such. Our Pigeon is in the gadgeteer configuration—be careful, most of the documentation online shows Pigeons that are connected to the CAN chain; ours is not: it is connected via a gadgeteer cable to the TalonSRX itself. That means that instantiating our Pigeon means passing the instance of the TalonSRX itself to which the Pigeon is connected to the Pigeon constructor (I've done this already). Pigeons are accessed as remote sensors—think of them as being kind of like ephemeral, floating sensors, even though they're connected to a TalonSRX. See how I've called `configRemoteFeedbackFilter` for our Pigeon in `Drivetrain` for an example. The Pigeon will live on Remote Sensor 1 and be used in the heading PID loop.