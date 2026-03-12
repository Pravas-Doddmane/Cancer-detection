## Cancer Stage Prediction – Run Guide

This project has two parts:
- **Backend**: Python (PyTorch + FastAPI) for training and serving the model.
- **Frontend**: React (Vite + Tailwind) UI for uploading images and viewing predictions + Grad‑CAM heatmaps.

Follow these steps in order.

### 1. Backend setup and training

1. **Open a terminal in the backend folder**
   ```bash
   cd "c:\Users\prava\python\mini project\Backend"
   ```

2. **(Optional) Create and activate a virtual environment**
   ```bash
   python -m venv venv
   venv\Scripts\activate
   ```

3. **Install Python dependencies**
   ```bash
   pip install -r requirements.txt
   ```

4. **Place the dataset**
   - Put your BreakHis‑style dataset under:
     ```text
     Backend/data/dataset_cancer_v1/dataset_cancer_v1/classificacao_multiclasse/400X/<class_name>/*.png
     ```
   - You will pass `Backend/data` as `--data_dir` when training.

5. **Train the model (one‑time, or when you want to retrain)**
   ```bash
   python main.py ^
     --mode train ^
     --data_dir "c:\Users\prava\python\mini project\Backend\data" ^
     --magnification 400X ^
     --batch_size 32 ^
     --num_epochs 50 ^
     --results_dir "results"
   ```
   - This creates a timestamped `results/run_.../checkpoints` folder with `best_model.pth`.

6. **Prepare the model for the API**
   - Copy your best checkpoint into `Backend/models/best_model.pth`:
     ```bash
     copy "results\run_YYYYMMDD_HHMMSS\checkpoints\best_model.pth" "models\best_model.pth"
     ```
   - Or set an explicit path via the `MODEL_CHECKPOINT_PATH` environment variable.

7. **Start the backend API server**
   ```bash
   # still inside Backend, with venv active
   set MODEL_CHECKPOINT_PATH=C:\Users\prava\python\mini project\Backend\models\best_model.pth
   uvicorn api:app --host 0.0.0.0 --port 8000 --reload
   ```
   - Check it in a browser: open `http://localhost:8000/health` and confirm `"status": "ok"`.

### 2. Frontend (React) setup

1. **Open another terminal in the frontend folder**
   ```bash
   cd "c:\Users\prava\python\mini project\frontend"
   ```

2. **Install Node dependencies**
   ```bash
   npm install
   ```

3. **Configure the backend URL**
   ```bash
   copy .env.example .env
   ```
   - Open `.env` and make sure:
     ```text
     VITE_API_BASE_URL=http://localhost:8000
     ```

4. **Run the React dev server**
   ```bash
   npm run dev
   ```
   - Open the URL shown in the terminal (e.g. `http://localhost:5173`).

### 3. Using the full system

1. Make sure the **backend** (FastAPI with Uvicorn) is running.
2. Open the **frontend** in your browser.
3. In the UI:
   - Upload a histopathology image (PNG/JPG).
   - Click **“Run prediction”**.
4. The app will:
   - Send the image to the backend.
   - Backend runs the trained model and Grad‑CAM.
   - Frontend displays:
     - Predicted **cancer stage**.
     - Predicted **progression risk**.
     - **Grad‑CAM heatmap** highlighting important tumor regions.
