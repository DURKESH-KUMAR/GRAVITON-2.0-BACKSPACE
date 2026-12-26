# GRAVITON 2.0: Human Pose Estimation

> Real-time human pose detection with OpenCV and a pre-trained OpenPose model, by team BACKSPACE.

A hackathon entry for GRAVITON 2.0. The program finds body keypoints in a webcam feed, video or image and draws the skeleton on top.

## Files

- `openpose.py` - pose estimation program
- `test.py` - variant of the same program
- `sample1.py` - notebook snippet, not runnable by itself
- `graph_opt.pb` - pre-trained TensorFlow model

## Getting started

```bash
git clone https://github.com/DURKESH-KUMAR/GRAVITON-2.0-BACKSPACE.git
cd GRAVITON-2.0-BACKSPACE
```

```bash
pip install opencv-python numpy
python openpose.py
```
The webcam is used by default. Options:

| Option | Meaning |
| --- | --- |
| `--input` | Path to an image or video |
| `--thr` | Confidence threshold (default 0.2) |
| `--width`, `--height` | Size the input is resized to |

## License

Apache License 2.0. See `LICENSE`.

## Author

**Durkesh Kumar S** - [GitHub](https://github.com/DURKESH-KUMAR) | [LinkedIn](https://www.linkedin.com/in/durkeshkumar)
