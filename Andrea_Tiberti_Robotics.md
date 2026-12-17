# Andrea Tiberti
Senior Software & AI Engineer | Industrial Computer Vision, Edge AI & Robotics  
Brescia, Italy  ·  +39 392 450 2377  ·  [a.tiberti31@gmail.com](mailto:a.tiberti31@gmail.com)  
[Portfolio · tibe31.github.io](https://tibe31.github.io/)  ·  [LinkedIn](https://www.linkedin.com/in/andrea-tiberti-96b191193/)  ·  [GitHub / Tibe31](https://github.com/Tibe31)  
**Available from January 2027** for part-time, fully remote freelance work worldwide.

## Professional summary

I’m a **senior software engineer** with 7+ years of experience in industrial automation and applied AI. While designing real-time C#/.NET systems at Imago, I began experimenting with deep learning to solve inspection tasks beyond the reach of classical machine vision. I turned those experiments into the framework behind **every AI vision application at Imago**, opening new markets and enabling **25+ industrial applications**.

I co-founded the AI team, set its technical direction and lead projects from customer requirements through commissioning. My current focus is **Physical AI**. I’ve trained a physical robot arm to pick and place objects and a simulated humanoid to walk.

**Selected results**  
**40+** production systems · **€150k+** in licensing costs avoided · **Up to 30×** faster CPU inference · Deployment preparation cut from **about two days to two hours**

## Robotics & physical AI

- **[Unitree R1 experiments](https://github.com/Tibe31/unitree-r1-experiments)** — Trained a PPO locomotion policy in 2,048 parallel environments and integrated it into a 24-joint MuJoCo controller. Masking arm observations during a scripted wave reduced falls from **10/10 to 0/10 simulated trials** across standing and walking tests, without retraining.
- **[Kinetica](https://github.com/Tibe31/kinetica)** — Built an interactive Python and Three.js lab to inspect MuJoCo joint dynamics, test control delays and compare teacher and student policies across 24 learning modules.
- **SO-ARM101 hardware** — Trained an ACT policy with LeRobot on about **50 demonstrations**. The physical arm picked up a 3D-printed block and placed it in a box. Built [so101-mcp](https://github.com/Tibe31/so101-mcp) for separate, direct control with calibration-based joint limits.
- **[SO-101 Agent](https://github.com/Tibe31/so101-agent)** — Built a vision-language agent that uses two cameras and inverse kinematics to manipulate objects in MuJoCo from natural-language instructions.

## Professional experience

### Imago S.r.l. | Brescia, Italy

**Senior AI Engineer** | Jan 2024 – Present

- Set R&D priorities, software architecture and deployment standards for the AI team. Led research on physical AI and LLMs. Mentored two junior engineers and advised three senior engineers on inference and .NET performance.
- Cut YOLO latency from **90–100 ms to 3–4 ms per frame** on an Intel CPU. Rewrote the .NET backend around OpenVINO INT8, compiling models once, reusing inference requests and optimizing image-to-tensor conversion.
- Increased average throughput from **8 to 40 FPS** on industrial CPUs, eliminating GPUs in several installations. Lightweight models reached 200 FPS. Preserved **mAP@50 above 0.95** after quantization on defect detection tasks.
- Developed models from image acquisition and labeling to augmentation, training and evaluation. Built a guided CLI so engineers without ML expertise could train, validate, export and quantize models in a single workflow.
- Built an **NVIDIA Jetson Orin NX** inspection system with YOLO and TensorRT FP16. Separated continuous analysis at approximately 41 FPS from PLC-triggered inspection windows and issued reject signals before publishing results.
- Developed **AimTraceVision**, a commercial C#/.NET product combining YOLO detection and SORT tracking for real-time counting.
- Served as technical lead and account manager across manufacturing and biomedical projects, coordinating customer requirements, hardware vendors, scheduling, on-site commissioning and post-sales support.

**Software Engineer** | Jun 2020 – Dec 2023

- Designed and delivered **40+ industrial systems** for 24/7 operation, from standalone applications to distributed, multi-station systems. Used the latest .NET releases and wrote modular C# code that other engineers could maintain and extend.
- Developed Imago’s first deep learning vision algorithms in Python and brought preprocessing, inference and postprocessing into .NET using ONNX Runtime, OpenVINO and PaddleOCR.
- Designed a modular framework using SOLID principles, inheritance and polymorphism. Imago adopted it as its AI vision standard in 2023. Engineers can now integrate an inspection with **one line of project-specific code**.
- Replaced a licensed third-party vision library with the framework I developed, saving **over €150,000 in license fees** across deployed systems.

### Independent contractor | Computer Vision Engineer
*Brescia, Italy · 2023 – 2024*

- Designed, tested and delivered an embedded counting system as the sole engineer. An equipment manufacturer acquired the product and adopted it across its product lines.
- Selected the camera, labeled the dataset and fine-tuned YOLO. Achieved **30 FPS on NVIDIA Jetson Orin Nano** using asynchronous Python, SORT/DeepSORT and TensorRT.
- Served counts to PLCs over Modbus TCP/RTU and implemented logging, automatic startup and crash recovery for unattended 24/7 operation.

### Turboden S.p.A. | Software Engineer
*Brescia, Italy · Sep 2019 – May 2020*

Developed C# automation tools and a Blazor/Azure platform for internal workflows.

## Core competencies

- **Software engineering** — Python, C#, .NET, ASP.NET Core, SQL, distributed systems, concurrency, memory optimization.
- **Computer vision** — PyTorch, TensorFlow, OpenCV, YOLO, classification, object detection, instance segmentation, tracking, OCR, anomaly detection (PaDiM, autoencoders).
- **Robotics** — MuJoCo, mjlab, LeRobot, PPO, imitation learning (ACT), inverse kinematics, PD control, DDS.
- **Edge AI & MLOps** — ONNX Runtime, OpenVINO, TensorRT, INT8/FP16, Jetson, Git, DVC, Docker, CI/CD, model versioning, Modbus, OPC UA.

## Computer vision & multimodal AI projects

- **[Vision CLI](https://github.com/Tibe31/vision-cli)** — Built a command-line tool for labeling images, training and evaluating computer vision models, and exporting them for edge deployment.
- **[Argo Panopte](https://github.com/Tibe31/argo-panopte)** — Built a camera-based assistant that uses a configurable vision-language model to answer questions aloud.

## Education & credentials
**MSc in Computer Engineering, 110/110 cum laude**  ·  University of Brescia  
Thesis on time-series forecasting for smart home energy management, in collaboration with Adeo and Eveilidia.  
**BSc in Computer Engineering**  ·  University of Brescia  
**Professional Engineer License**  ·  Information Engineering, Italy, 2020  
**Languages** · Italian, English (B2, self-assessed)
