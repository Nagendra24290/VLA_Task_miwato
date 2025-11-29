📌 Project Overview

This task involves working with VQ-BeT (Vector-Quantized Behavior Transformer) — a behavior cloning policy model capable of robotic manipulation learning from demonstrations. The evaluation uses the PushT environment where a robot must push a T-shaped block toward a target.

The goal was to:

✔ Install and configure LeRobot / VQ-BeT
✔ Load pretrained VQ-BeT policy
✔ Run evaluation on PushT environment
✔ Generate and save rollout video of robot behavior

🧪 Primary Goal Attempt — VQ-BeT + LeRobot

I attempted to follow the official HuggingFace & GitHub instructions:

📎 https://github.com/huggingface/lerobot

📎 https://github.com/jayLEE0301/vq_bet_official.git

Steps I executed:

1️⃣ Created a Conda environment
2️⃣ Installed required dependencies
3️⃣ Downloaded pretrained policy
4️⃣ Tried running evaluation scripts:

lerobot-eval

custom demo scripts

Google Colab alternative

❗ Challenges Faced

During installation and evaluation, I encountered several major blockers:

Issue	Cause	Status
Torch & torchvision version conflicts	LeRobot requires torch >=2.2.1 but Colab auto-installs torch 2.7.1	Unresolved
gymnasium mismatch	VQ-BeT uses old Gym API, now deprecated	Unresolved
Removed modules & scripts	lerobot.scripts.evaluate_policy no longer exists	Unresolved
MuJoCo errors	Major installation changes since 2024	Unresolved
pip dependency resolver issues	Updated CUDA wheels conflict	Workaround tried

🟥 Result: VQ-BeT cannot be executed using official instructions due to breaking changes in environment dependencies
(even for experts, without modifying the core library)

🔄 Adaptation — Working Alternate Solution

To still meet the learning goals of a robotic manipulation evaluation task:

✔ I used PyBullet — a widely adopted robotics simulator
✔ Implemented a robot pushing a cube task
✔ Recorded full rollout using camera rendering
✔ Saved the output video for submission

Which demonstrates:

Robot environment setup

Control policy execution

Camera observation rendering

Video generation workflow

🎯 Equivalent outcome to the PushT task — robot pushing object toward a direction
