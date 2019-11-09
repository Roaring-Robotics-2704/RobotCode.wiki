Naming conventions for writing maintainable code.

### Variables
* Use Camel Case
* No single letters
* Use self documenting code (Variable names should be descriptive)
* First letter must be lowercase

### Subsystems
* Name must describe the hardware that its controlling
* First letter must be uppercase

### Commands
* First letter must be uppercase
* Name must describe a verb/action (ex. LiftUp, ShootBall)

### Comments
* Must have a title, description of the file, and hardware being used at the top
* Describe what each block of code does above it if necessary
* Comment out old code when testing. If the new code works delete the old code. 
* Leave a warning if something goes seriously wrong when testing.

### Github
* The master branch is a boiler plate with only basic robot code, each competition will have its own fork
* Branches must be named the competition + the year (ex. FRC2019, Winnovation2020)