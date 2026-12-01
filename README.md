# Vehicle speed estimation test bench

Live site: https://okiejoedev.github.io/vehicle-speed-testbench/

Browser test bench and results page for the master's research **"Enhanced Real-Time Deep Learning Framework for Robust Speed Estimation of Surrounding Vehicles in Autonomous Driving"** by Dahunsi Idris Olanrewaju.

- **`index.html` – test bench.** Load any dashcam or roadside video. The page runs YOLO11 detection (ONNX Runtime Web, in the browser), ByteTrack-style tracking, inverse perspective mapping, ego-motion compensation and the confidence-aware Kalman refinement used in the thesis, and overlays each vehicle's ID and estimated speed. Enter a vehicle's true speed to see the error. Videos never leave the device.
- **`results.html` – thesis results.** Measured results on the KITTI Tracking benchmark (test sequences 9, 14, 15, 18): detection, tracking, speed accuracy, robustness, runtime, ablation and statistics.

## Notes

- The bundled detector is the COCO-pretrained YOLO11n (car, motorcycle, bus, truck). A YOLO11 ONNX export of the KITTI fine-tuned model can be loaded with **Use my own .onnx**.
- Speeds depend on the calibration: camera height, horizontal field of view, horizon line and the camera's own speed.
- Browser inference runs on the CPU (WebAssembly), so it is slower than the 60 FPS measured on a Tesla T4 GPU in the thesis.

Built with [ONNX Runtime Web](https://onnxruntime.ai) 1.31.1 and [Ultralytics YOLO11](https://docs.ultralytics.com). KITTI data © Geiger, Lenz & Urtasun (2012), academic licence.
