
# Opis opravil

ReverseAI je sistem za prepoznavanje ovir v okolju z uporabo umetne inteligence in kamer na mobilni napravi. Sestavljen je iz treh ključnih sklopov:

1. Zajem in anotacija podatkov  
2. Treniranje in testiranje AI modelov  
3. Uporaba rezultatov z opozorilnim sistemom in mobilno integracijo

---

## 1. Zajem podatkov in anotiranje

### Namen:
Zbrati kakovostne slike ovir in jih ročno označiti za uporabo pri učenju modela.

### Način implementacije:
- Slike se zajamejo z mobilnim telefonom ali računalniško kamero.
- Za anotiranje se uporabljajo orodja kot so **LabelImg** ali **Roboflow**.
- Vsaki sliki se dodajo oznake z ustreznim razredom (npr. stol, miza, polica).
- Format anotacij: YOLO `.txt` datoteke.

---

## 2. Izdelava umetne inteligence

### 2.1 Priprava podatkov za učenje

**Namen:** Pravilno formatirati in augmentirati podatke za robustno učenje.  
**Način:**  
- Format: YOLOv8 (`data.yaml`, mape `train`, `val`, `test`)
- Augmentacija: `Albumentations` (zrcaljenje, rotacija, osvetlitev)

---

### 2.2 Treniranje osnovnega modela

**Namen:** Naučiti model zaznati ovire iz RGB slik.  
**Način:**  
Uporaba knjižnice `ultralytics` (YOLOv8):

```bash
yolo task=detect mode=train model=yolov8n.pt data=data.yaml epochs=50 imgsz=640
```

---

### 2.3 Testiranje osnovnega modela

**Namen:** Preveriti natančnost zaznavanja na nevidenih slikah.  
**Način:**  
Uporaba `mode=val` ali `mode=test`, ocena mAP, precision, recall.

---

### 2.4 Treniranje in testiranje modela z globinsko kamero

**Namen:** Uporaba globinskih podatkov za boljšo zaznavo in oceno razdalje.  
**Način:**  
- Zajem RGB+D slik (npr. Intel RealSense)
- Treniranje z dodatnimi podatkovnimi kanali
- Primerjava rezultatov z običajnim modelom

---

## 3. Uporaba rezultatov

### 3.1 Izdelava 3D nosilca za telefon

**Namen:** Fiksacija telefona za stabilen zajem slik.  
**Način:** Oblikovanje v Fusion360, izvoz `.stl`, 3D tisk.

---

### 3.2 Zajem slike

**Namen:** Pridobiti sliko za obdelavo.  
**Način:**  
- Z `OpenCV` iz lokalne kamere ali telefonske preko IPWebcam.
- Avtomatski zajem z `camera_mqtt.py`.

---

### 3.3 Obdelava slike

**Namen:** Prepoznati oviro na sliki.  
**Način:**  
- Uporaba YOLO modela za detekcijo
- Vrne razred ovire in lokacijo (bounding box)

---

### 3.4 Izpis opozoril

**Namen:** Opozarjanje uporabnika na nevarne ovire.  
**Način:**  
- Izpis: "Ovire: Stol pri 1.2 m"
- Zvočna opozorila (pisk) ob nevarni bližini
- Možnost GUI vmesnika z Python (`tkinter`, `PyQt`)

---

### 3.5 Povezava z mobilno napravo

**Namen:** Omogočiti brezžičen zajem slik iz telefona.  
**Način:**

#### Na telefonu:
- Naloži **IPWebcam** in zaženi ga v ozadju.
- Naloži **Termux**: [F-Droid Termux](https://f-droid.org/packages/com.termux/)
- Naloži `kamera.py` v mapo /Download
- Vključi **hotspot** in poveži laptop z njim

##### Prvič v Termux:
```bash
termux-setup-storage
pkg update && pkg upgrade
pkg install python
pip install paho-mqtt requests
```

##### Vsakič:
```bash
cd /storage/emulated/0/Download/
```

Zagon:
```bash
python kamera.py --broker <IP_LAPTOPA> --cam_ip <IP_WEBKAMERE> --delay <sekunde>
```

#### Na laptopu:
- Aktiviraj conda okolje:
```bash
conda activate ovire_yolo
```
- Zaženi strežnike:
```bash
cd UI/
docker-compose up --build
```
- Izvedi `ipconfig` in preberi IP laptopa
- Nato v `UI/frontend/`:
```bash
python user_interface.py
```

---
