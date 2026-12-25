# Streaming Flow Policy

This experiment uses Lerobot to describe and train policy; Robosuite to set-up environment in MuJoCo; datasets from Robomimic.

Current set-up includes a Panda robot in the `NutAssemblySquare` environment at 20 Hz. The SFP (Streaming Flow Policy) takes the robot's state and input from two 84×84 cameras to predict absolute Cartesian targets for the `OSC_POSE` controller (from the `robosuite` framework). This is a vision-based adaptation of the experiment described in the [SFP paper](https://proceedings.mlr.press/v305/jiang25a.html), where RoboMimic is evaluated using state-based inputs.

## Data Preparation

```bash
MUJOCO_GL=egl python -m examples.robosuite.prepare \
--output-root outputs/square_mh
```

By default, the converter reads a fixed revision of the [Square MH](https://huggingface.co/datasets/kevin-ys-zhang/robomimic_square_mh) dataset. For a local version, use the `--source-root /path/to/snapshot` flag; for a test conversion, use `--episodes 0 1`.

- **Observation at time step t:** Includes measured world-frame XYZ coordinates (in meters) and Euler angles (in radians), derived from the original end-effector (EEF) body quaternion. For consecutive frames, the angle representation is chosen to minimize the difference modulo 2π. The last coordinate, `gripper.open_fraction`, is a continuous gripper open fraction in [0, 1].
- **Action at time step t:** The converter clips and scales the first six components of the original command according to the `OSC_POSE` configuration. The final output is recorded as XYZ coordinates and Euler angles, unwrapped relative to the previous target. The last action coordinate is the commanded opening at the end of this control interval (0 closed, 1 open). The converter reconstructs the Panda actuator setpoint from its initial 0.5 and the recorded command direction. Each 50 ms interval contains 25 physics steps of 0.005 opening fraction, with saturation at the limits. This preserves the closing force when an object blocks the fingers.
- **Cameras.** Both cameras are rendered in robosuite with the same camera path as evaluation. At every frame the converter restores the recorded arm joints, finger joints, and square-nut pose from the low-dimensional data, then renders without stepping physics. The generated images are upright RGB uint8 at 84×84 and remain aligned with their original state and action row.
- **Episodes.** LeRobot records statistics and indices. The file `meta/robomimic.json` stores the mapping to the original episodes, along with the environment configuration.

## Training and assessment

Run from the LeRobot directory with the checkout on the Python path. Prepare the new dataset in a fresh directory before training.

```bash
export PYTHONPATH="$PWD/src${PYTHONPATH:+:$PYTHONPATH}"
python -c 'from lerobot.scripts.lerobot_train import main; main()' \
  --config_path=examples/robosuite/train_square.json \
  > "logs/sfp_square-$(date +%Y%m%d-%H%M%S).log" 2>&1

MUJOCO_GL=egl python -m examples.robosuite.evaluate \
  --dataset-root outputs/square_mh_open_fraction \
  --model outputs/sfp_square_open_fraction/checkpoints/last/pretrained_model_ema \
  --episodes 50 --max-steps 400 --seed 0 --n-action-steps 8 \
  --output outputs/eval_square.json --record-dir outputs/recordings
```

Display the window - `MUJOCO_GL=glx` and `--render`.

### Automated experiments

```bash
python -m examples.robosuite.experiment outputs/exp2 \
  --config examples/robosuite/train_square.json \
  --checkpoints 50000 100000 \
  --n-action-steps 4 6 8 \
  --integration-steps-per-action 1 2 4 \
  > /tmp/robosuite-exp2.log 2>&1
```

The script creates a new experiment directory, trains once, and evaluates every combination of the three lists. Use `last` to select the final checkpoint.
The script uses EMA weights when enabled by the training configuration.

```text
outputs/exp2/
├── train.json                         # Training configuration
├── train.log
├── training/checkpoints/              # Policy weights
├── recordings/
│   ├── eval.json
│   ├── eval.log
│   └── episodes/                      # Rollouts for playback
└── evaluations/
    ├── summary.csv
    └── 050000_actions4_integration1/
        ├── eval.json
        └── eval.log
```

Play a recorded episode with:

```bash
python -m examples.robosuite.playback outputs/exp2/recordings/episodes/episode_0000
```

## Replay

```bash
python -m examples.robosuite.replay --episode 0 --output outputs/replay_square_absolute.json
```

The replay script reconstructs absolute targets from the original data, issues a command for timestep *t*, and compares the result against the observation at *t+1*. Used to estimate the correctness of the dataset conversion.

## Recording Evaluations and Local Playback

Add `--record-dir outputs/square_rollouts` to the evaluation command. Specify a new directory.

The `episode_0000` subdirectory contains a portable binary scene file (`model.mjb`) along with its assets and XML definition, a `trace.npz` file containing arrays, and an `episode.json` file with the episode result and the MuJoCo version used.
```bash
python -m examples.robosuite.playback /path/to/episode_0000
python -m examples.robosuite.playback /path/to/episode_0000 --camera free --speed 0.5
```

By default, playback follows the simulation time using the `agentview` camera.
To use the wrist-mounted camera view, specify `--camera robot0_eye_in_hand`; to use wall-clock time, specify `--clock wall`.
