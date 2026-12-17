# Andrea Tiberti
Senior AI Engineer | Computer Vision, Edge AI & Robotics  
Brescia, Italy  ·  +39 392 450 2377  ·  [a.tiberti31@gmail.com](mailto:a.tiberti31@gmail.com)  
[Portfolio · tibe31.github.io](https://tibe31.github.io/)  ·  [LinkedIn](https://www.linkedin.com/in/andrea-tiberti-96b191193/)  ·  [GitHub / Tibe31](https://github.com/Tibe31)  
Freelance · Open to part-time, fully remote collaborations worldwide.

## Professional summary

I’m a **Senior AI Engineer with 7+ years of experience in industrial software and applied AI**, with a strong background in software engineering and C#/.NET solution architecture.

At Imago, I leveraged my experience designing complex, high-performance industrial applications to bring deep learning into production. What started as a personal initiative and experimentation evolved into a modular, extensible AI framework that became the foundation of **every AI-based machine vision system the company has sold since 2023**.

This enabled **25+ previously unfeasible industrial applications**, opened new markets and led to the creation of a dedicated AI team, which I co-founded and technically led, defining its R&D priorities, software architecture and deployment standards.

I’m now extending my expertise into **Physical AI and robotics**, combining software engineering, computer vision and machine learning with hands-on experience in robotic manipulation, imitation learning and humanoid locomotion in simulation.

**Selected results**  
**5x average throughput** | **Up to 30x faster CPU inference** | **40+ production deployments** | **EUR 150k+ in license savings** | **mAP@50 > 0.95** after quantization | Deployment time reduced from **about two days to two hours**

## Robot learning & control

- **[Unitree R1](https://github.com/Tibe31/unitree-r1-experiments)** — Trained a PPO walking policy across 2,048 parallel environments. Masking arm observations during a scripted wave reduced falls from **10/10 to 0/10 MuJoCo trials** without retraining.
- **SO-ARM101** — Trained an ACT policy with LeRobot on about **50 demonstrations**. The physical arm picked up a 3D-printed block and placed it in a box.
- **[SO-101 Agent](https://github.com/Tibe31/so101-agent) · [SO-101 MCP](https://github.com/Tibe31/so101-mcp)** — Built a vision-language agent for simulated manipulation and a separate MCP server for direct control of the physical arm.
- **[Kinetica](https://github.com/Tibe31/kinetica)** — Built a 3D lab for inspecting locomotion policies, joint dynamics and control delays.

## Professional experience

### Imago S.r.l. | Brescia, Italy
_Computer vision software company serving industrial and biomedical manufacturing_

**Senior AI Engineer** | Jan 2024 – Present

- Defined the AI team’s technical roadmap, R&D priorities, training workflows and deployment standards. Led research on Physical AI and LLMs. Mentored two junior engineers and advised three senior engineers on inference and software performance.
- Cut inference latency from **90–100 ms to 3–4 ms per frame** on an Intel CPU, achieving **up to a 30x speedup**. Migrated from ONNX Runtime to OpenVINO with INT8 quantization and rewrote the .NET backend to compile models once, reuse inference requests and optimize image-to-tensor conversion.
- Increased average throughput **5x, from 8 to 40 FPS**, on industrial Intel CPUs, eliminating the need for GPUs in several installations. Lightweight models reached 200 FPS. Preserved **mAP@50 above 0.95** after quantization on defect detection tasks.
- Developed models from image acquisition and labeling to augmentation, training and evaluation. Built a guided CLI so engineers without ML expertise could train, validate, export and quantize models in a single workflow, cutting deployment time from about two days to two hours.
- Independently built a **Python inspection platform** and a customer-specific application for **NVIDIA Jetson Orin NX**. Integrated camera acquisition, YOLO inference with TensorRT FP16, PLC communication and a web interface. Continuous analysis ran at **~41 FPS** independently of PLC-triggered inspection cycles.
- Built **AimTraceVision**, a commercial C#/.NET application for **real-time object tracking and counting**, combining YOLO detection with the SORT algorithm.
- Served as technical lead and account manager across manufacturing and biomedical projects, coordinating customer requirements, hardware vendors, scheduling, on-site commissioning and post-sales support.

**Software Engineer** | Jun 2020 – Dec 2023

- Designed and delivered **40+ on-premises industrial systems** for 24/7 operation under strict latency and reliability requirements. Built standalone and distributed multi-station applications using modern C#/.NET, ASP.NET Core APIs and SQL databases.
- Used CPU and memory profiling, low-level C# optimization and specialized data structures to reduce allocations and processing time in real-time vision pipelines. Advised colleagues on software design and performance through code reviews and pair programming.
- Developed Imago’s first AI-based computer vision algorithms in Python, then manually ported the full pipeline to C#/.NET for production. Implemented preprocessing, inference and post-processing with native integrations for ONNX Runtime, OpenVINO and PaddleOCR.
- Designed a modular framework using SOLID principles, inheritance and polymorphism. Engineers can switch algorithms and model versions behind shared interfaces and integrate a new AI inspection with **one line of project-specific code**.
- Eliminated the need for third-party vision library licenses by integrating my framework into Imago’s production software, saving **over €150,000** across deployed systems.

### Independent contractor | Computer Vision Engineer
*Brescia, Italy · 2023 – 2024*

- Designed, built and delivered a **real-time embedded tracking and counting system** as the sole engineer. An equipment manufacturer acquired the product and adopted it across its product lines.
- Personally handled the full model lifecycle, from hardware selection and custom dataset labeling to model training and fine-tuning.
- Built an asynchronous Python core with YOLO detection (PyTorch) and SORT/DeepSORT tracking. Optimized inference with TensorRT on **NVIDIA Jetson Orin Nano**, achieving **30 FPS and 99% accuracy** in production.
- Built automatic self-diagnostics and exposed live counts and diagnostic results to PLCs over **Modbus TCP/RTU**. Added logging, automatic startup and crash recovery for unattended 24/7 operation.

### Turboden S.p.A. | Software Engineer
*Brescia, Italy · Sep 2019 – May 2020*

Developed C# automation tools and a Blazor/Azure platform for internal workflows.

## Core competencies

- **Software architecture & engineering** — Python, C#/.NET, SOLID principles, design patterns, asynchronous programming, multithreading, performance profiling and refactoring.
- **APIs & databases** — ASP.NET Core APIs, SQL, SQLite, PostgreSQL and Microsoft SQL Server.
- **Computer vision** — PyTorch, TensorFlow, OpenCV, YOLO, classification, object detection, instance segmentation, tracking, OCR, anomaly detection (PaDiM, autoencoders).
- **Robotics** — MuJoCo, mjlab, Hugging Face LeRobot, reinforcement learning (PPO), imitation learning (ACT), inverse kinematics, PD control, DDS.
- **Inference & edge AI** — ONNX Runtime, OpenVINO, TensorRT, INT8/FP16 quantization, low-latency inference on CPUs and NVIDIA Jetson devices.
- **MLOps & deployment** — Git, DVC, Docker, unit testing, Jenkins CI/CD, model versioning, custom CLI tools and deployment automation.
- **Industrial integration** — Industrial cameras, PLCs, Modbus TCP/RTU and OPC UA.

## Computer vision, multimodal AI & independent study

- **[Vision CLI](https://github.com/Tibe31/vision-cli)** — Built a command-line tool for labeling images, training and evaluating computer vision models, and exporting them for edge deployment.
- **[Argo Panopte](https://github.com/Tibe31/argo-panopte)** — Built a camera-based assistant that uses a configurable vision-language model to answer questions aloud.
- **LLMs** — Studying transformer architectures and experimenting with retrieval-augmented generation (RAG).

## Education & credentials
**MSc in Computer Engineering, 110/110 cum laude**  ·  University of Brescia  
Thesis on time-series forecasting for smart home energy management, in collaboration with Adeo and Eveilidia.  
**BSc in Computer Engineering**  ·  University of Brescia  
**Professional Engineer License**  ·  Information Engineering, Italy, 2020  
**Languages** · Italian, English (B2, self-assessed)
