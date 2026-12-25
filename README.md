# AIRDECK

[**Launch AIRDECK →**](https://nikhiljogesh.github.io/airdeck-demo/)

Mix three original electronic tracks in your browser with hand gestures or faders. Try **Play without camera** for instant playback, or choose **Start with hand tracking** to control the mix with a webcam.

![AIRDECK four-channel performance mixer](preview.png)

| Left hand | Right hand |
|---|---|
| Pinch to isolate vocals | Move your palm up and down to adjust bass |
| Close your fist to cut drums | Tilt your open hand to adjust reverb |
| Move your palm vertically to sweep the filter | Give a thumbs up to reset |
| Make a peace sign to loop a bar | Enable swipe navigation in Settings to switch songs |

Use **Shift + ← / →** to change songs and **E** to inspect live performance metrics. For camera access, use a recent desktop browser and grant permission when prompted.

This repository hosts the static deployment. The original tracks are synthesized on the device with Web Audio. The public build uses [MediaPipe Hand Landmarker](https://storage.googleapis.com/mediapipe-models/hand_landmarker/hand_landmarker/float16/1/hand_landmarker.task) and geometric gesture rules. Camera frames stay in your browser. Personal uploads, dataset collection and model training are available in the local development version only.

Built with Next.js, TypeScript, Canvas, Web Audio and MediaPipe. [MediaPipe license](vision/LICENSE.txt) · [Notices](vision/NOTICE.txt)
