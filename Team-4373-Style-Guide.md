## Autonomous Commands

Autonomous command class names should end with `Auton`, preceded by a concise description of what the command does. For instance, `DriveForwardAuton` or `ShootGoalAuton` would be examples of acceptable command names.

## Teleop Commands

Unless a given subsystem has multiple commands, teleop commands should be named with the name of the subsystem followed by the word `Command`—for instance, the command for the subsystem `Intake` would be called `IntakeCommand`.

## Drivetrain Motor Configuration

Because we must inevitably configure a large number of motors in the drivetrain (often multiple times), it is necessary to maintain a clear organization of these motors. In any given series of configurations of motors, calls should follow the following order:

1. Right motors (1 then 2)
2. Left motors (1 then 2)
3. Middle motors (1 then 2)—this only applies to H-drive

This applies to the instantiation of motor variables, definitions of `set` methods (`setLeft`, `setRight`, etc.), and all other situations where multiple motors are referred to.

Right motor 1 should also be the primary motor for Talon PID configuration.

## Singletons

If a class is structured as a singleton, it should have a private constructor and an instance that is returned by a specially named method called `getInstance`. An example singleton is shown below:

``` java
public class Climber extends Subsystem {
    private static volatile Climber climber = null;

    /**
      * The getter for the Climber class.
      * @return the singleton Climber object.
      */
    public static Climber getInstance() {
        if (instance == null) {
            synchronized (Climber.class) {
                if (instance == null) {
                    instance = new Climber();
                }
            }
        }
        return instance;
    }

    private Climber() {
        // Do some setup here
    }
}
```

If you're not sure, copy the code above and alter it to fit your class.

## Git

Git is a vital part of the development workflow. As such, it is imperative that it be maintained in an orderly and logical fashion, as per the following guidelines:

- All Git commit messages must be in the present tense! This is standard Git convention, anyway. So, `Add Robot drive code` would be an acceptable Git commit message, but `Added drive code` would not.
- `master` branches should be protected (this is the responsibility of repo admins), especially on any large-scale projects, and certainly on the main robot repository. If you want to merge with `master`, submit a pull request and have a team member *thoroughly* look over your code.
    - The code review process is a vital part of ensuring that only functional code is merged into `master`. No code should ever be merged into the main branch without thorough vetting from team members and, if necessary, multiple rounds of code review.
- Code from `master` should be used at competition. If hotfixes need to be made to the code during a competition, do so in the `development` branch and deploy from that. After a competition, the final code deployed to the robot should be merged into `master` and released as a new version.
    - Proper versioning semantics must be followed. Each competition should be a new version number, while any updates to competition code (e.g., making it comply with checkstyle after the fact) should be an incremental update. All version tags should be in the format `vX.X.X`.