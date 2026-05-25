# LAB13 – Bypass de la Détection de Root Android avec Objections

## Objectif

L’objectif de ce laboratoire est d’installer et configurer Frida et Objection afin d’effectuer des tests de runtime instrumentation Android, de bypass de root detection et d’analyse des appels natifs.

---

# 1. Preuve d’installation et de connexion

## Vérifications réalisées

Les outils suivants ont été correctement installés et testés :

* Python 3.14
* pip
* adb
* Frida 17.9.1
* Objection 1.12.4

## Commandes utilisées

```powershell
python --version
pip --version
adb devices
frida --version
objection version
```
<img width="451" height="244" alt="image" src="https://github.com/user-attachments/assets/e691f3b3-19a2-49d0-9ecc-bb829ff70472" />

## Résultat

L’émulateur Android  a été correctement détecté :

```powershell
emulator-5554 device
```
Le serveur Frida a ensuite été démarré avec :

```powershell
adb shell "/data/local/tmp/frida-server -l 0.0.0.0"
```
<img width="581" height="112" alt="image" src="https://github.com/user-attachments/assets/2107cc3b-f541-4f6b-a54e-3727ccfdfa13" />
<img width="973" height="388" alt="Capture d&#39;écran 2026-05-25 205519" src="https://github.com/user-attachments/assets/0b28666c-a976-47c7-aa32-cf66abecbdfd" />

Puis les ports Frida ont été forwardés :

```powershell
adb forward tcp:27042 tcp:27042
adb forward tcp:27043 tcp:27043
```

Enfin, les processus Android ont été listés avec :

```powershell
frida-ps -Uai
```
<img width="919" height="1021" alt="Capture d&#39;écran 2026-05-25 192814" src="https://github.com/user-attachments/assets/78eee71f-d8ac-40da-99fd-085c5961b424" />

---

# 2.  telechargement et Démarrage et visibilité Objection

<img width="942" height="302" alt="Capture d&#39;écran 2026-05-25 190903" src="https://github.com/user-attachments/assets/084d1007-7f68-4752-aa42-59c2da05c9f7" />
<img width="610" height="113" alt="Capture d&#39;écran 2026-05-25 191027" src="https://github.com/user-attachments/assets/39a3af46-972a-441a-8a78-eca94de70000" />


L’application cible utilisée est :

```text
com.kimchangyoun.rootbeerFresh.sample
```
<img width="955" height="199" alt="Capture d&#39;écran 2026-05-25 204106" src="https://github.com/user-attachments/assets/54dfc14d-dafa-4f41-be8d-9569bbe49d9c" />
<img width="880" height="146" alt="Capture d&#39;écran 2026-05-25 204153" src="https://github.com/user-attachments/assets/50e590a2-eebf-47ee-9aa5-7135ece750e8" />

Connexion Objection :

```powershell
objection -g com.kimchangyoun.rootbeerFresh.sample explore
```
<img width="955" height="874" alt="image" src="https://github.com/user-attachments/assets/d628fc8f-7620-4800-ac7d-4931b323fdc5" />

Résultat obtenu :

```text
com.kimchangyoun.rootbeerFresh.sample (run) on (Android: 11) [usb] #
```

Cela confirme :

* le fonctionnement de Frida,
* la connexion USB,
* l’attachement runtime via Objection.

---

# 3. Bypass Java avec Objection

## Avant instrumentation

L’application RootBeerFresh détecte le root et affiche :

```text
ROOTED
```
<img width="426" height="729" alt="Capture d&#39;écran 2026-05-25 204728" src="https://github.com/user-attachments/assets/4b01b39d-0166-476f-9724-97227e7570ea" />

## Activation du bypass

Commande exécutée :

```text
android root disable
```

Résultat :

```text
Registering job ... root-detection-disable
```
<img width="350" height="125" alt="image" src="https://github.com/user-attachments/assets/55ae9f6f-e1e2-434f-bca7-09bf1793f927" />

Des hooks runtime ont été installés afin de neutraliser :

* File.exists()
* Runtime.exec()
* Build.TAGS
* certaines méthodes RootBeer Java.

## Logs observés

Exemple :

```text
File existence check for /system/bin/su detected, marking as false.
```

Cela prouve que les vérifications Java de root ont été interceptées dynamiquement.

## Observation

Malgré les hooks Java, certains checks natifs restent actifs et l’application continue d’afficher ROOTED. Cela montre les limites du bypass Java générique d’Objection.

---

# 4. Bonus – Analyse native avec frida-trace

Afin d’identifier les checks natifs C/C++, l’outil frida-trace a été utilisé.

Commande exécutée :

```powershell
frida-trace -U -n "RootbeerFresh" -i open -i access -i stat -i openat
```

Résultat :

```text
Started tracing 4 functions
```

Les appels natifs suivants ont été interceptés :

```text
access()
```

<img width="1396" height="275" alt="Capture d&#39;écran 2026-05-25 210030" src="https://github.com/user-attachments/assets/8c109af0-406f-4b38-bba4-80a2fb2f9cc8" />

Cela démontre que l’application utilise également des vérifications natives libc pour détecter le root.

---

# Conclusion

Ce laboratoire a permis de :

* installer et configurer Frida et Objection,
* réaliser un bypass Java runtime,
* observer les limitations des hooks Java,
* analyser les vérifications natives Android,
* utiliser frida-trace pour tracer les appels libc.

Les tests ont confirmé que les applications modernes utilisent souvent une combinaison de checks Java et natifs pour détecter le root et l’instrumentation runtime.
