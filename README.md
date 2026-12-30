# CarLauncher - Ignis Clone MVP
## Build APK
1. Install Android Studio (free)
2. Open this folder > wait for Gradle sync
3. Build > Build App Bundle(s)/APK(s) > Build APK(s)
4. APK is in app/build/outputs/apk/debug/
5. Copy to head unit, install, press Home button, choose CarLauncher > Always

## What's included
Setup wizard, personalized home, app drawer, Maps/Music shortcuts, theme picker, voice greeting, OBD screen UI.

## Next steps
- Add your car PNGs to app/src/main/res/drawable and show with Image(painterResource)
- OBD: Bluetooth SPP UUID 00001101-0000-1000-8000-00805F9B34FB, send ATZ, ATSP0, then poll 010C/010D/0105
- Music info: NotificationListenerService
- Weather: https://api.open-meteo.com/v1/forecast?latitude=..&longitude=..&current=temperature_2m
