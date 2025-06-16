# Navodila za postavitev okolja in zagon projekta ReverseAI

## Vzpostavitev brezžičnega delovanja

### Priprava mape in Git
  1. Najprej pripravimo mapo tako, da v terminalu zaženemo naslednja dva ukaza:

    mkdir ReverseAI
    cd ReverseAI

  2. Kopiramo mapo z: 

    git clone https://github.com/KrnjovsekNik/ReverseAI.git

### Vzpostavitev Docker
  1. Potrebno si je naložiti aplikacijo Docker Desktop na naslednji povezavi: https://www.docker.com/products/docker-desktop/
  2. Pred zagonom aplikacije mora biti slednja aplikacija obvezno odprta

### Vzpostavitev okolja Python za zagon Python skript

Potrebno si je naložiti okolje Anaconda (povezava: https://www.anaconda.com/download) ali katero drugo okolje za zagon python skript. Primer urejanja okolja in namestitev knjižnic za Anaconda:

      conda create -n ovire_yolo python=3.10 -y
      conda activate ovire_yolo
      pip install ultralytics opencv-python notebook albumentations chardet charset_normalizer

### Na telefon je potrebno naložiti:
  1. Aplikacijo IPWebcam
  2. Termux, povezava: https://f-droid.org/packages/com.termux/
  3. Python skripto kamera.py (shrani v /Download)

### Zagon
  1. Zaženi IPWebcam in pritisni na gumb "Start server", da bo kamera delovala v ozadju
  2. Zaženi Mobilno dostopno točko na telefonu in se nanjo poveži na računalniku
  3. Zaženi Termux terminal in izvedi naslednje klice: 

    - samo ob prvem zagonu:

      termux-setup-storage
      pkg update && pkg upgrade
      pkg install python
      pip install paho-mqtt requests

    - ob vsakem zagon:

      cd /storage/emulated/0/Download/

  4. Na računalniku odpri "Anaconda prompt" in zaženi:

     `conda activate ovire_yolo`

  5. Zdaj na računalniku v datoteki UI zaženes:

     `docker-compose up --build`

  da zaženes MQTT strežnik in strežnik za YOLO obdelavo
  6. Na računalniku odpreš navadem terminal (CMD) in z ukazom `ipconfig` preveriš svoj svoj IP
  7. Potem odpreš nov anaconda prompt, zaženeš:
 
     conda activate ovire_yolo

     cd UI

     cd frontend

     python user_interface.py

  8. Pogledaš še v IPWebcam in preveriš IP kamere, ki je izpisan na zaslonu
  9. Nato v Termux terminalu zaženeš 

  `python kamera.py --broker IP RAČUNALNIKA --cam_ip IP IN PREHOD (PORT) TELEFONA --delay ŠTEVILKA SEKUND MED VSAKO SLIKO`

 v tem ukazu argumente zapisane z velikimi črkami nadomestiš z ustreznimi podatki
