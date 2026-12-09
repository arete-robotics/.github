## Robots that learn from people

First-person video of real work, labelled with 3D hands, actions and language, ready to train on.

![Six factory tasks from Egocentric-10K Actions, each labelled with both hands and a task instruction](https://arete-robotics.com/media/factories.jpg)

### ego2lerobot

Turn any first-person video into a LeRobot dataset on a laptop: hand tracking, 3D wrist actions, episode segmentation and language. Apache 2.0.

```bash
pip install git+https://github.com/arete-robotics/ego2lerobot
ego2lerobot run clip.mp4 --out my_dataset --hfov 90 --default-task "fold the towel"
```

[arete-robotics/ego2lerobot](https://github.com/arete-robotics/ego2lerobot)

### Egocentric-10K Actions

Real factory work seen through workers' eyes, labelled automatically with 3D hand poses, wrist actions and language. 1,807 episodes from 85 factories, 326k labelled frames, and a benchmark for predicting where a hand goes next.

[Open on Hugging Face](https://huggingface.co/datasets/arete-robotics/egocentric-10k-actions) · [Read the benchmark](https://huggingface.co/datasets/arete-robotics/egocentric-10k-actions#benchmark-where-will-the-hand-be-in-one-second)

### Arete Scan

Scan a room with the LiDAR on your iPhone. Export it to MuJoCo or Isaac Sim with collision shapes, ready for robots. Free on the App Store.

[Get Arete Scan](https://apps.apple.com/us/app/arete-scan/id6823256128) · [How it works](https://arete-robotics.com/scan/)

### Data you can license

Stereo head camera, RGB and depth, handheld gripper, tactile gloves and teleoperation. Tell us the setting and the hours you need, and we send matching clips.

[hello@arete-robotics.com](mailto:hello@arete-robotics.com) · [arete-robotics.com](https://arete-robotics.com)
