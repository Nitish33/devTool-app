# Device list

Device list for React Native development: simulators, emulators and phones.

Every iOS simulator, Android emulator and paired phone in one list. Click the device button at the top of the **Sidekito** window to open it.

<p align="center"><img src="../features/images/device-picker.webp" alt="The device list with arrows pointing to the tabs, running devices, pinned devices, notes, and the pin, start, stop and refresh buttons" width="900"></p>

> [!TIP]
> **Add a note** to note down which build is on a device. It's handy when two branches have different native changes. Click **Add note** beside the device, type, and press **Enter**.

Don't see your phone? Pair an iPhone in Xcode (**Devices and Simulators**), or use **Connect a phone over Wi-Fi** on the **Android** tab.

## Change device settings

Set up the device the way a test needs, without digging through its Settings app. Open **Device** under **Device** in the sidebar.

<p align="center"><img src="../features/images/device-settings-tool.webp" alt="The Device tool with arrows pointing to theme, text size, status bar time and location mocking" width="900"></p>

- On **Android** you also get display size, navigation mode (gestures or 3 buttons), date and time, and the 24-hour clock

## Reset or edit app data

Further down the **Device** tool, test a first launch or change what the app has saved, without reinstalling it.

<p align="center"><img src="../features/images/device-app-data.webp" alt="The App data, Cookies and AsyncStorage sections with arrows pointing to their actions" width="900"></p>

- **Clear cache** keeps the app's data and sign-in. **Clear data** starts it as if just installed
- **Reset the keychain too** removes saved sign-ins, for every app on that simulator
- **Cookies** and **AsyncStorage** can be added, edited or deleted. The app restarts to pick up the change

[← All tools](../../README.md#nb-all)
