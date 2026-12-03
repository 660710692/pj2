ระบบตรวจจับผักตบชวา (Water Hyacinth Detection System)
========================================================

เอกสารนี้อธิบายโครงสร้างโปรเจกต์ การติดตั้ง และการเริ่มใช้งานแดชบอร์ด
สำหรับตรวจจับผักตบชวาด้วย YOLO และเชื่อมต่อกล้องกับ ESP32


1. โครงสร้างโปรเจกต์
--------------------

pj2/
|-- app.py
|-- camera_manager.py
|-- detector.py
|-- detection_store.py
|-- tracker.py
|-- speed_calculator.py
|-- spray_controller.py
|-- esp32_udp.py
|-- thai_time.py
|-- config.py
|-- requirements.txt
|-- data.yaml
|-- models/
|   |-- best.pt
|   |-- best_old.pt
|   `-- best_ncnn_model/
|-- data/
|   |-- images/
|   |   |-- train/
|   |   `-- val/
|   `-- labels/
|       |-- train/
|       `-- val/
|-- templates/
|-- static/
|   `-- fonts/
|-- instance/
|-- esp32_udp_pump/
|-- tests/
|-- test_images/
|-- valid_set_images/
`-- runs/


2. รายละเอียดไฟล์และโฟลเดอร์
----------------------------

ไฟล์หลักของระบบ
  app.py
    จุดเริ่มต้นเว็บ Flask แสดงแดชบอร์ด หน้าอุปกรณ์ และหน้าตั้งค่า
    รวมถึง API สำหรับภาพสด สถิติ ควบคุมปั๊ม และส่งออกประวัติเป็น CSV

  camera_manager.py
    จัดการกล้องหลายจุด ตั้งค่ากล้อง/ESP32 และเริ่มหรือหยุดตัวตรวจจับ
    เก็บการตั้งค่าของระบบไว้ที่ instance/config.json

  detector.py
    อ่านภาพจากกล้อง เรียกโมเดล YOLO ติดตามวัตถุ บันทึกผลตรวจจับ
    และประสานการตัดสินใจพ่นกับ ESP32

  detection_store.py
    จัดเก็บสถิติและประวัติการตรวจจับ/พ่นใน SQLite

  tracker.py
    ติดตามวัตถุที่ตรวจพบและจัดการรหัสของวัตถุในแต่ละเฟรม

  speed_calculator.py
    คำนวณความเร็วจากตำแหน่งวัตถุที่ติดตาม ค่า pixels-per-meter
    เป็นค่าที่ต้องปรับเทียบกับพื้นที่ใช้งานจริง

  spray_controller.py
    ตัดสินใจว่าจะพ่นหรือไม่ โดยพิจารณาความมั่นใจ ความเร็ว และช่วงพัก

  esp32_udp.py
    ส่งคำสั่งและตรวจสอบสถานะ ESP32 ผ่าน UDP

  thai_time.py
    จัดการและแสดงเวลาไทย โดยข้อมูลเวลาในฐานข้อมูลเก็บเป็น UTC

  config.py
    ค่าตั้งค่ารุ่นเดิมของโปรเจกต์; การตั้งค่ากล้องของแอปปัจจุบันจัดการ
    ผ่านหน้าเว็บหรือ instance/config.json

  requirements.txt
    ไฟล์รายการแพ็กเกจ Python; ขณะจัดทำเอกสารไฟล์นี้ยังไม่มีรายการแพ็กเกจ
    จึงระบุคำสั่งติดตั้งแพ็กเกจหลักไว้ในหัวข้อการติดตั้ง

  data.yaml
    ระบุ path ชุดข้อมูล จำนวนคลาส และชื่อคลาสสำหรับ YOLO

  .gitignore
    ระบุไฟล์และโฟลเดอร์ที่ไม่ควรติดตามด้วย Git เช่น virtual environment
    และไฟล์ชั่วคราว

  best.pt.bak
    ไฟล์สำรองโมเดลที่อยู่ในโฟลเดอร์ราก; โมเดลที่แอปใช้โดยปริยายคือ
    models/best.pt

  !!Instruction.md
    บันทึกคำสั่ง/ข้อมูลการตั้งค่ารุ่นเดิม ควรใช้ Readme.txt นี้เป็นคู่มือ
    และอย่านำรหัสผ่านหรือข้อมูลเชื่อมต่อจริงไปเผยแพร่หรือ commit

ไฟล์เครื่องมือและตัวอย่าง
  train.py
    เริ่มฝึกโมเดลจากชุดข้อมูลที่ระบุใน data.yaml

  validate.py
    ประเมินโมเดลกับชุดข้อมูล validation

  infer.py
    ทดสอบ inference กับรูปภาพ วิดีโอ หรือแหล่งภาพที่ระบุ

  detect_images.py, detect_video.py
    ตัวอย่างรันตรวจจับกับรูปภาพและวิดีโอ

  detect_rtsp.py, detect_rtsp_extra.py, detect_rtsp_noscreen.py
    ตัวอย่าง/สคริปต์ทดลองตรวจจับจากกล้อง RTSP รุ่นก่อน

  opencv.py
    ตัวอย่างทดลองอ่านภาพจากกล้องด้วย OpenCV

  esp32_sender.py, iot_controller.py, send_trigger.py, tcp_test.py
    ตัวอย่างหรือเครื่องมือทดลองสื่อสารกับอุปกรณ์ IoT; ไม่ใช่จุดเริ่มต้น
    ของแดชบอร์ดหลัก

  test_pipeline.py, test_speed.py, test_spray.py,
  test_spray_cooldown.py, test_tracking.py
    สคริปต์ทดลองส่วนประกอบต่าง ๆ บางสคริปต์อาจต้องใช้โมเดล กล้อง
    หรือไฟล์วิดีโอเพิ่มเติม

โฟลเดอร์ข้อมูลและหน้าจอ
  models/
    best.pt เป็นโมเดล PyTorch ที่แอปใช้โดยปริยาย
    best_ncnn_model/ เป็นโมเดลที่ export สำหรับ NCNN
    best_old.pt เป็นไฟล์โมเดลรุ่นก่อน
    metadata.yaml, model.ncnn.bin, model.ncnn.param และ model_ncnn.py
    เป็นข้อมูลประกอบ/ไฟล์โมเดล NCNN

  data/images/train และ data/images/val
    รูปภาพชุดฝึกและชุด validation

  data/labels/train และ data/labels/val
    ป้ายกำกับวัตถุรูปแบบ YOLO และไฟล์ cache ที่เครื่องมือสร้างขึ้น

  test_images/ และ valid_set_images/
    รูปภาพตัวอย่างสำหรับทดสอบและตรวจสอบโมเดล

  templates/
    หน้า HTML ของแดชบอร์ด: base.html, index.html, admin.html,
    devices.html และ settings.html

  static/
    ไฟล์ส่วนติดต่อผู้ใช้ เช่น app.js, style.css และ static/fonts/
    ซึ่งเก็บฟอนต์ Sarabun

  instance/
    ข้อมูลเฉพาะเครื่อง เช่น config.json และ detections.sqlite3
    หลีกเลี่ยงการเผยแพร่ไฟล์เหล่านี้หากมีข้อมูลการเชื่อมต่อหรือประวัติจริง

  esp32_udp_pump/
    โปรแกรม ESP32 สำหรับรับคำสั่ง UDP และควบคุมรีเลย์/ปั๊ม

  tests/
    test_detection_store.py เป็นชุดทดสอบอัตโนมัติของ DetectionStore

  runs/
    ผลลัพธ์ที่สร้างจากการฝึกหรือ inference เช่น ภาพที่ตรวจจับแล้ว

ไฟล์ .venv/, __pycache__/ และไฟล์ cache เป็นสภาพแวดล้อมหรือไฟล์ที่สร้าง
ขึ้นระหว่างทำงาน ไม่ใช่ซอร์สโค้ดหลัก ไม่ควรคัดลอกแทนการติดตั้งใหม่


3. สิ่งที่ต้องเตรียม
--------------------

  - Python 3 และ pip
  - ไฟล์โมเดล models/best.pt
  - กล้องที่เข้าถึงได้ผ่าน RTSP หรือกล้อง USB
  - หากต้องการควบคุมปั๊ม: ESP32 ที่แฟลชโปรแกรมจาก
    esp32_udp_pump/esp32_udp_pump.ino และเชื่อมต่อเครือข่ายเดียวกับเครื่องรัน
  - ตรวจสอบการต่อรีเลย์/ปั๊มและความปลอดภัยของพื้นที่ก่อนเปิดใช้งานจริง


4. ติดตั้ง
----------

เปิด Terminal ที่โฟลเดอร์รากของโปรเจกต์ แล้วสร้าง virtual environment:

  python3 -m venv .venv

เปิดใช้งานบน Linux/macOS:

  source .venv/bin/activate

บน Windows PowerShell:

  .venv\Scripts\Activate.ps1

อัปเกรด pip และติดตั้งแพ็กเกจที่ใช้โดยเว็บแอป:

  python -m pip install --upgrade pip
  python -m pip install Flask opencv-python ultralytics numpy

Ultralytics จะติดตั้งไลบรารีที่จำเป็นต่อโมเดลเพิ่มเติม หากติดตั้งบน
Raspberry Pi ให้ตรวจสอบความเข้ากันได้ของ PyTorch/Ultralytics กับระบบปฏิบัติการ
และสถาปัตยกรรมของเครื่อง


5. ตั้งค่าก่อนเริ่มใช้งาน
------------------------

1) ตั้งค่ากล้องจากหน้า “อุปกรณ์” ในเว็บ โดยระบุชื่อจุดติดตั้งและ URL ของกล้อง
   (หรือหมายเลขกล้อง USB เช่น 0) หากใช้ RTSP ให้ใส่ URL ที่เข้าถึงได้จาก
   เครื่องรันแอป

2) ถ้าต้องการสั่งปั๊ม ให้ตั้งค่า ESP32 ในหน้า “อุปกรณ์” และตั้งค่า Wi-Fi
   ในไฟล์ esp32_udp_pump/esp32_udp_pump.ino ก่อนอัปโหลดลงบอร์ด
   จากนั้นใช้ IP ที่บอร์ดได้รับบนเครือข่ายเดียวกัน

3) ปรับค่าการตรวจจับและการพ่นในหน้า “ตั้งค่า” ให้เหมาะกับพื้นที่จริง
   ก่อนเริ่มทดสอบ ให้ปิดการพ่นอัตโนมัติหรือถอดโหลดปั๊มไว้ก่อน

อย่าบันทึกรหัสผ่าน Wi-Fi, กล้อง หรือข้อมูลลับลงในซอร์สโค้ด/เอกสารที่แชร์
และอย่า commit ไฟล์ instance ที่มีข้อมูลการเชื่อมต่อจริง


6. เริ่มใช้งาน
--------------

ตรวจสอบว่าอยู่ที่โฟลเดอร์รากของโปรเจกต์ เปิด virtual environment แล้วรัน:

  python app.py

เปิดเบราว์เซอร์ไปที่:

  http://127.0.0.1:5000

หากเปิดจากอุปกรณ์อื่นในเครือข่าย ให้ใช้ IP ของเครื่องที่รันแอปแทน
127.0.0.1 และตรวจสอบการตั้งค่า firewall

หยุดเซิร์ฟเวอร์ด้วย Ctrl+C

แอปใช้ models/best.pt เป็นค่าเริ่มต้น หากต้องการเลือกโมเดลอื่นให้ตั้ง
ตัวแปร MODEL_PATH ก่อนเริ่มแอป เช่น:

  MODEL_PATH=models/best.pt python app.py


7. ทดสอบและเครื่องมือเพิ่มเติม
------------------------------

รันทดสอบอัตโนมัติในโฟลเดอร์ tests:

  python -m unittest discover -s tests

ตัวอย่าง inference จากโฟลเดอร์ภาพ:

  python infer.py --weights models/best.pt --source test_images --save

ดูตัวเลือกการฝึกหรือประเมินโมเดล:

  python train.py --help
  python validate.py --help

ผล inference/ฝึกอาจถูกบันทึกไว้ใต้ runs/
