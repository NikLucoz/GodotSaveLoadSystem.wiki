The **SaveLoadSystem** plugin is a utility class designed to simplify saving game data in the Godot Engine. It manages a list of nodes that implement a save_to_file() method and provides an easy-to-use interface for triggering and handling save operations. <br>The plugin also allows switching between multiple save files, making it ideal for managing different game states, save slots, or profiles.
<br>No need to instantiate the class, the plugin create an Autoload for you, simply call the function by using the the node SaveLoadSystem.

### Features
* **Centralized Save System**: Manage all saveable nodes in one place.
* **Dynamic Savefile Management**: Switch between different savefile numbers to support multiple game slots.
* **Automatic Node Filtering**: Filters out null nodes before saving to prevent errors.
* **Signal Emissions**: Provides signals to hook into various points of the save process:

  * save_triggered: Emitted right before saving starts.
  * savefile_number_changed: Emitted when the active savefile number changes.
  * save_done: Emitted when saving is successfully completed.
  * save_error(err: Error): Emitted when an error occurs during the save process.
* **File Encryption Ready**: Uses an instance of FileManager that supports encrypted saves (with an encryption key).