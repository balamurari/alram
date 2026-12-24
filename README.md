# Alram

Alram is an Expo/React Native mobile application that requires the user to blow into the device microphone to stop an alarm. The alarm will continue playing until the microphone detects enough sustained blowing.

## How It Works

1. Start the app and tap **Start**.
2. Allow microphone permission when prompted.
3. The app begins playing a looping alarm sound and starts monitoring microphone volume.
4. Blow steadily into the microphone.
5. The progress bar fills as the app detects a sufficiently loud sustained sound.
6. When the progress bar reaches 100%, the alarm stops and the app displays **Successfully Turned Off!**.

The app does not provide a manual alarm-stop button. If the microphone signal stops or drops below the detection threshold, progress decreases until the required blowing action is resumed.

## Running the App

Install dependencies:

```bash
npm install
```

Start the Expo development server:

```bash
npm start
```

Then open the app using Expo Go or run it on a supported emulator/device.

## Requirements

- A physical microphone or an emulator/device with microphone support
- Microphone permission enabled for the app
- A sufficiently quiet environment for reliable blow detection
