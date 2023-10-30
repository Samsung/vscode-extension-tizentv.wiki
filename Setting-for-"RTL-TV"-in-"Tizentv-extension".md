## RTL TV(Remote Test Lab for TV)
[Remote Test Lab](https://developer.samsung.com/remotetestlab/devices/117/tv) for TV to test and verify Tizen TV App on a real device.

## Pre Condition
Connect to RTL TV using SDB(Smart Development Bridge)
![sdb](https://github.com/Samsung/vscode-extension-tizentv/assets/1733182/c9d550c4-cb68-4c93-87a2-27d544ce776f)

## Setting in VS Code
### Add "tizentv.portForward" to "settings.json"
> - Short cut: ctrl + ,
> - Command Palette: "Preferences: Open User Settings (JSON)"

- Open settings.json

![image-2023-10-24_15-59-59](https://github.com/Samsung/vscode-extension-tizentv/assets/1733182/e3e0185c-e1aa-48a8-bcc2-50e9bd71352d)

- Add "tizentv.portForward"

![image-2023-10-24_16-9-4](https://github.com/Samsung/vscode-extension-tizentv/assets/1733182/c8b2fff0-7eda-44ef-ba22-5b06712661b0)

### Select a "RTL TV Target Device Address"

- Run "Tizen TV: Set Target Device Address" command
> Command Palette: "Tizen TV: Set Target Device Address"

![image-2023-10-24_16-12-59](https://github.com/Samsung/vscode-extension-tizentv/assets/1733182/fe3d67fd-2279-4cd7-ba1d-6caaacd528e4)

- Select "RTL TV" among the SDB connected devices
> Please note that, If RTL TV is connected in advance, It will be shown to the list.

![image-2023-10-24_16-14-20](https://github.com/Samsung/vscode-extension-tizentv/assets/1733182/cb6058c4-48c9-4c9a-a014-4d0b98648fc0)

### Launch/Debug a "Web App" to the "RTL TV"
> Please note that, It's the same as the way to launch a web app to "Tizen TV Device".

- Build Signed Package

![image-2023-10-24_16-18-37](https://github.com/Samsung/vscode-extension-tizentv/assets/1733182/68c4565d-dd38-4ee4-9895-35ba7fae16d6)

- Launch / Debug Application

![image-2023-10-24_16-19-8](https://github.com/Samsung/vscode-extension-tizentv/assets/1733182/0d5817f5-7997-4c89-9219-261392b28897)

- Debug On TV

![image-2023-10-24_16-19-41](https://github.com/Samsung/vscode-extension-tizentv/assets/1733182/056d8d92-ec3a-4572-8267-9812e40401fa)

### Launched Web App on RTL TV with a web inspector
![rtl](https://github.com/Samsung/vscode-extension-tizentv/assets/1733182/c139615a-8074-45d7-a01f-ff50fd9a18f2)
