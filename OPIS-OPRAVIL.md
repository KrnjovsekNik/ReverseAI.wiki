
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
- Slike se zajamejo z mobilnim telefonom.
- Za anotiranje smo uporabili orodje OpenCV.
- Vsaki sliki se dodajo oznake z ustreznim razredom (oseba, vozilo, ostalo in tri različne dolžine).
- Anotacije smo izvozili v obliki "CVAT for Video 1.0" in potem s pomočjo python skripte razdelili podatke na slike in oznake v .txt formatu.

---

## 2. Izdelava umetne inteligence

### 2.1 Priprava podatkov za učenje

**Namen:** Pravilno formatirati in augmentirati podatke za učenje, da bo množica podatkov čimvečja in čim bolj različna.  
**Način:**  
- Format: YOLOv8 (`data.yaml`, mape `train`, `val`, `test`)
- Augmentacija: Uporabili smo knjižnico `Albumentations` , s katero smo na sliko dodali več različnih dodatkov in učinkov, kot npr. zrcaljenje, rotacija, osvetlitev, ...


### 2.2 Treniranje osnovnega modela

**Namen:** Naučiti model zaznati ovire pri vzvratni vožnji s pomočjo učne množice.  
**Način:**  S pomočjo python skripte, katere glavni del je knjižnica `ultralytics` (YOLOv8):

```bash
yolo task=detect mode=train model=yolov8n.pt data=data.yaml epochs=50 imgsz=640
```


### 2.3 Testiranje osnovnega modela

**Namen:** Preveriti natančnost zaznavanja na novih slikah.  
**Način:**  
Naredili smo si še eno python skripto za testiranjes pomočjo `mode=test`, ocena mAP, precision, recall. Za slednje metrike se so se grafi, ki smo jih preverjali in analizirali kreirali že ob treningu.

---

### 2.4 Treniranje modela z globinsko kamero

**Namen:** Uporaba globinskih podatkov za boljšo zaznavo in oceno razdalje.  
**Način:**  
- Zajeli smo posnetke s pomočjo dveh telefonov, ki smo jih pritrdili na kos lesa in izmerili razdaljo med kamerama
- Iz posameznih posnetkov smo vzeli sliko po sliko in iz njih sestavili sivinsko sliko. Iz sivinske slike smo izračunali oddaljenost osebe.
- Model smo učili tako, da smo mu podali originalno sliko, informacije o t.i. "bounding boxu" za osebo na sliki ter razdalajo osebe.

### 2.5 Testiranje modela z globinsko kamero

**Namen:** Testiranje modela 
**Način:**  
- Za testiranje modela smo uporabili nove slike.
- Iz njih smo označili osebe in dobili t.i. "bounding box"
- Modelu smo podali novo sliko in "bounding box", model pa nam je vrnil razdaljo

---

## 3. Uporaba rezultatov

### 3.1 Izdelava 3D nosilca za telefon

**Namen:** Priterditev telefona na avto za stabilen zajem slik in posnetkov  
**Način:** Oblikovali smo modela v programu Blender in ga nato izvozili v `.stl` formatu, pripravljenemu na 3D tisk.

---

### 3.2 Zajem slike

**Namen:** Pridobiti posnetek za realno časovno obdelavo in zaznavanje posameznih ovir na slikah
**Način:**  
- Prvotna verzija je bila s pomočjo kamere na računalniku in python skripte za razdelitev posnetka na slike, ki se pošiljajo na YOLO strežnik, za osnovno testiranje 
- Nato smo s pomočjo IPWebcam zajemali slike na telefonu in jih nato pošiljali na YOLO strežnik

---

### 3.3 Obdelava slike

**Namen:** Prepoznati oviro na sliki.  
**Način:**  
- Uporaba YOLO modela za detekcijo in za določitev razdalje od objekta s pomočjo drugega modela za zaznavanje z globinsko sliko
- Vrne razred ovire in lokacijo (bounding box) ter razdaljo, vse to skupaj pa pošlje preko MQTT na uporabniški vmesnik, ki je python skripta user_interface.py

---

### 3.4 Izpis opozoril

**Namen:** Opozarjanje in informiranje uporabnika na nevarne ovire.  
**Način:**  
- Izpis: "Ovire: Oseba_blizu pri 1.9 m"
- Zvočna opozorila (pisk) ob nevarni bližini
- Pravokotnik, ki označuje oviro je z večjo bližino tudi bolj temne barve

---

### 3.5 Povezava z mobilno napravo

**Namen:** Omogočiti brezžičen zajem slik iz telefona.  
**Način:**
- Uporabili smo IP Webcam za zajem slik na telefonu
- Nato smo uporabili Termux za zagon python skripte, ki te slike pošilja preko MQTT na strežnik, kjer se slike obdelajo in pošljejo na uporabniški vmesnik

---
