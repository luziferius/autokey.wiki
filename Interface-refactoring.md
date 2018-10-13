# Current state
Currently, the interface lives in [`interface.py`](https://github.com/luziferius/autokey/blob/master/lib/autokey/interface.py). There are the `XRecordInterface` and `AtSpiInterface` classes, both being small classes subclassing the large `XInterfaceBase`. The classes contain about 1000 lines of code, and the one class in use manages keyboard input, keyboard output, hotkey management and clipboard management.
This approach ties autokey to X11.
# Goal
I plan on replacing this with a single `Interface` class that uses the [Strategy pattern](https://en.wikipedia.org/wiki/Strategy_pattern) to select the appropriate runtime behaviour based on user preferences and available system interfaces. Decouple the internals from X11 and encapsulate the current X11 interface implementation in replaceable classes.

## 1. Isolate the public interface
Isolate the public interface of `XRecordInterface`, `AtSpiInterface` and `XInterfaceBase`. The public interface consists of all methods  that are used by outside code.
Write an `Interface` stub class that defines all such methods as simple stubs.

## 2. Define interfaces for each system access kind
These interfaces will be defined in the form of an abstract class for each system access kind.
Those kinds are:
- [ ] - Hotkey management (registering, de-registering global hotkeys in the system)
- [ ] - Clipboard management (reading and writing to the clipboard). I already factored the GUI toolkit abstraction part out, which should be mostly re-usable.
- [ ] - Keyboard input (reading keystrokes)
- [ ] - Keyboard output (programmatically sending keystrokes)
- [ ] - Mouse input (reading position, reacting on clicks)
- [ ] - Mouse output (moving/warping the cursor, emitting mouse clicks)
- [ ] - Reading some other system state, like the active window / application

### Include description fields for GUI display purposes
Include `name`, `tooltip`, `whats_this` fields to the abstract interface. These are to be implemented by concrete implementations and should contain a user friendly description of how the implementation does what it is supposed to do. The GUI can then just iterate over all results and populate itself directly from the provided meta-data.

### Include a boolean returning `is_usable` method
Each interface implementation has this method. It tries to determine if the interface class is usable with the current system configuration. E.g. the X11 interface should return False, thus indicating that it can’t be used, if autokey runs on Wayland. It can be used to 'grey-out' or hide unusable interfaces in the GUI.

## 2. Write a new Interface class
Extend the stub `Interface` by adding interface fields for each access kind, that allow setting a concrete behaviour.
Implement the public interface by delegating to the internal behaviour classes.

## 3. Implement the interfaces for X11
Implement the four interfaces for X11. This can be done by re-using the current implementation. Move all function into their respective behaviour classes.
Then delete the old classes.

## 4. GUI work
Add options to the settings windows that allow the user to mix and match their preferred interfaces.

