# 🖼️ AI Text-to-Image Generator with Tkinter GUI

This project is a **local text-to-image and image-to-image generator** built in **Python** using [Hugging Face Diffusers](https://huggingface.co/docs/diffusers/index) and the **Stable Diffusion** framework.  
It provides a **Tkinter-based desktop GUI** that allows users to generate AI images from text prompts, or modify existing images (img2img), with full control over GPU/CPU execution.

---

## 🚀 Features

- **Text-to-Image (txt2img)**: Enter a natural language prompt, generate an image (default 512×512).  
- **Image-to-Image (img2img)**: Upload a base image, refine it with a new prompt.  
- **Tkinter GUI**: Dark-themed Python desktop application with buttons for prompt entry, image preview, save, and path copy.  
- **GPU Acceleration**: Runs with CUDA if an NVIDIA GPU is available, falling back to CPU otherwise.  
- **Threaded Image Generation**: Uses Python `threading` to keep the GUI responsive during inference.  
- **Output Management**: Automatically saves generated images with unique filenames into an `output/` folder.  
- **Extensible Pipelines**: Easily switch between different Hugging Face models by updating the model path.

---

## 🛠️ Tech Stack

- **Language:** Python 3.10+  
- **GUI Framework:** Tkinter  
- **Deep Learning Framework:** PyTorch + CUDA (for NVIDIA GPU acceleration)  
- **Generative Model:** Stable Diffusion (via Hugging Face Diffusers)  
- **Key Libraries:**
  - `torch`, `torchvision`
  - `diffusers`
  - `transformers`
  - `safetensors`
  - `accelerate`
  - `Pillow`
  - `flask` (optional, for serving as a web API if extended)

---

## 📂 Project Structure

```
text-to-image-generator/
│
├── app.py                   # Tkinter GUI application
├── requirements_final.txt    # Frozen dependencies (pip freeze)
├── README.md                 # Project documentation
├── .gitignore                # Ignored files (models, venv, outputs)
├── output/                   # Generated images (auto-created)
└── assets/
    └── screenshots/          # Example screenshots for demo
```

---

## ⚡ Installation & Setup

1. **Clone the Repository**
   ```bash
   git clone https://github.com/YOUR-USERNAME/text-to-image-generator.git
   cd text-to-image-generator
   ```

2. **Create Virtual Environment**
   ```bash
   python -m venv .venv
   .venv\Scripts\activate   # Windows
   ```

3. **Install Dependencies**
   ```bash
   pip install -r requirements_final.txt
   ```

4. **Download the Model (Not Included)**
   - Download `realisticVisionV60B1_v51HyperVAE.safetensors` from [CivitAI](https://civitai.com/) or HuggingFace.  
   - Place it in the project root (`text-to-image-generator/`).

---

## ▶️ Usage

Run the application:

```bash
.venv\Scripts\activate
python app.py
```

- Enter a text prompt in the GUI.  
- Optionally, upload a base image.  
- Click **Generate Image** → Image is previewed & saved in `output/`.  
- Use **Download** to save it elsewhere or **Copy Path** for easy access.

---

## 📸 Screenshots

| Prompt | Output |
|--------|---------|
| `"3 friends sitting at the beach watching a sunset"` | ![screenshot1](assets/screenshots/screenshot1.png) |
| `"Cyberpunk city skyline at night"` | ![screenshot2](assets/screenshots/screenshot2.png) |

---

## 🧩 How It Works (Under the Hood)

1. **Model Loading**  
   - Uses `StableDiffusionPipeline.from_single_file()` to load `.safetensors` weights.  
   - Model weights are loaded into GPU memory if CUDA is detected (`device="cuda"`).  

2. **Inference Loop**  
   - Each generation runs for **50 diffusion steps** (configurable).  
   - Progress is shown in the PowerShell terminal.  

3. **Threaded Execution**  
   - `threading.Thread` is used so the GUI doesn’t freeze during heavy inference.  
   - After generation, results are sent back to the main Tkinter loop via `app.after()`.  

4. **Output Management**  
   - Each image is saved with a UUID-based filename in `output/`.  
   - Preview is resized to 256×256 for GUI display.

---

## 🔮 Future Enhancements

- Add **web-based interface** with Flask or FastAPI.  
- Support **LoRA and ControlNet models**.  
- Add **customizable parameters** (steps, guidance scale, resolution) in the GUI.  
- Batch generation & prompt history.  
- Convert into a standalone **desktop app (PyInstaller)**.

---

## 📜 License

MIT License © 2025 — Uzair Teli  
Feel free to fork, modify, and use for your own projects.

---

## 🤝 Acknowledgments

- [Hugging Face Diffusers](https://github.com/huggingface/diffusers)  
- [Realistic Vision Model (CivitAI)](https://civitai.com/models/4201/realistic-vision)  
- [Project Worlds Tutorial](https://projectworlds.com/build-your-own-text-to-image-generator-using-python-and-ai/)
