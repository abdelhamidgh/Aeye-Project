Hello Abdel-Hamid! It’s great to see your work on the **Aeye** project. As the AI Engineer, you handled the most technically complex part of the system—the real-time detection model.

Based on your role in the documentation, here is a clean, professional, and concise `README.md` for your GitHub profile.

---

# Aeye: AI-Powered Real-Time Violence Detection

**Aeye** is an intelligent surveillance system designed to enhance public safety by detecting violence or law-breaking behavior in real-time. As the **Lead AI Engineer** for this project, I was responsible for the end-to-end development of the computer vision pipeline, from dataset curation to model optimization and backend integration.

## 🧠 My Role: AI Engineer

My primary focus was building a high-performance detection engine that could bridge the gap between traditional CNN speed and Transformer accuracy.

### Key Technical Contributions:

* 
**Model Architecture**: Implemented **YOLOv12x**, an attention-centric real-time object detector.


* 
**Layer Optimization**: Managed a complex architecture of **488 layers** and **59 million parameters**.


* 
**Advanced Modules**: Utilized **Area Attention (A2)** to focus on weapon details and **R-ELAN** to stabilize learning during training.


* 
**Performance Tuning**: Optimized the system for **NVIDIA A100 GPUs**, achieving an ultra-fast inference speed of **5.0ms per image (~170 FPS)**.



## 📊 Model Performance

The model was trained on the Roboflow Weapon Detection dataset (guns, knives, and masked individuals).

| Metric | Value |
| --- | --- |
| **mAP50 (Overall)** | <br>**85.7%** 

 |
| **Precision** | <br>**0.842** 

 |
| **Recall** | <br>**0.793** 

 |

* 
**Knives**: 91.0% mAP (Excellent detection of sharp features).


* 
**Guns**: 84.1% mAP (High accuracy for security deployment).



## 🛠️ Tech Stack

* 
**Language**: Python 3.12 


* 
**Framework**: Ultralytics YOLO 


* 
**Libraries**: Albumentations (Data Augmentation), AdamW (Optimizer) 


* 
**Infrastructure**: NVIDIA A100 GPU 



## 🚀 Installation (AI Module)

1. 
**Prepare Environment**: Ensure Python 3.12 and CUDA-enabled drivers are installed.


2. 
**Model Deployment**: Load the trained YOLOv12x weights into the backend service.


3. 
**Real-Time Feed**: Connect the model to live camera streams for immediate inference.



---

**Developed by:** Abdel-Hamid Ghannam 

Would you like me to create a more detailed technical blog post based on your training loss functions like **Box Loss** and **DFL**?
