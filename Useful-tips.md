# Run DevMenu
* **Device**
    * Using adb:
        * Send directly the input event using ```adb -s model:device shell input keyevent 82``` .
        To get the model of your device, you can use ```adb devices -l```
* **Emulator**
    * You can use CTRL + M to show it.
# Debugging
There are several ways to debug React Native but, in terms of productivity, [vscode-react-native](https://github.com/Microsoft/vscode-react-native) is one of the most interesting.
Just install the extension on your editor and you are ready to go!