## build project:
	1. gradle wrapper
	2. chmod +x gradlew
	3. ./gradlew assembleDebug

## run on device
	first of everthing, you need have enabled the USB Debbugging (Depuracion por USB) in your android device
	require install adb in your PC (not in container):
		sudo apt-get install adb

	after it, check if adb can see to your device (android device):
		abd devices

	if you can't see the device so execute these steps:
		1. adb kill-server
		2. adb start-server
		3. adb devices
			3.1 unlock your device (cellphone) and allow the the popup that ask "¿Permitir depuración USB desde este equipo?"

	and then run:
		adb install app/build/outputs/apk/debug/app-debug.apk