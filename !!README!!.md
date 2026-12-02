cd ~/WaterHyacinth

# Wifi Setup ()
TP-Link_93F6   # Wifi name
59403227        # Wifi password

# esp32 ip (Code มี auto get ip อยู่แล้ว)
192.168.1.100 

# Always active venv before running
source venv/bin/activate

# Start command 
MODEL_PATH=models/best_ncnn_model python app.py

# Setup
# Create virtual environment
python -m venv .venv

# Activate it
source .venv/bin/activate

# Upgrade pip
python -m pip install --upgrade pip

# Install Flask
python -m pip install Flask
python -m pip install opencv-python
python -m pip install ultralytics numpy pillow
# Other Installation if above not work
python -m pip uninstall opencv-python -y
python -m pip install opencv-python-headless