# Challenge FireStorm — Reverse Android, Frida et Firebase

## 1. Introduction

Dans ce challenge, j’ai analysé une application Android nommée **FireStorm.apk**.  
L’objectif était de récupérer un mot de passe Firebase généré par une méthode cachée dans l’application, puis de l’utiliser pour se connecter à Firebase et récupérer le flag.

L’application contient une méthode appelée `Password()` dans la classe `MainActivity`. Cette méthode n’est pas appelée dans le fonctionnement normal de l’application. Pour résoudre le challenge, j’ai utilisé **Frida** afin de forcer l’exécution de cette méthode pendant que l’application tourne sur l’émulateur.

---

## 2. Objectif du challenge

L’objectif était de suivre ce processus :

```text
Installer FireStorm.apk
        ↓
Analyser l’application avec JADX
        ↓
Trouver la méthode MainActivity.Password()
        ↓
Forcer l’appel de cette méthode avec Frida
        ↓
Récupérer le mot de passe Firebase
        ↓
Créer un script Python avec Pyrebase
        ↓
S’authentifier sur Firebase
        ↓
Récupérer le flag
```

---

## 3. Environnement utilisé

| Élément | Détail |
|---|---|
| Système | Windows |
| Appareil cible | Android Emulator 5554 |
| APK | `FireStorm.apk` |
| Package | `com.pwnsec.firestorm` |
| Analyse statique | JADX GUI |
| Hooking dynamique | Frida |
| Script final | Python |
| Bibliothèque Python | Pyrebase4 |

---

## 4. Étape 1 — Installation de l’APK

J’ai commencé par ouvrir PowerShell dans le dossier `Downloads`, car le fichier `FireStorm.apk` se trouvait dans ce dossier.

Commande utilisée :

```powershell
cd .\Downloads\
adb install FireStorm.apk
```

Le résultat affiché est :

```text
Performing Streamed Install
Success
```

Cela confirme que l’APK a été installé correctement sur l’émulateur Android.

Ensuite, j’ai lancé une vérification avec Frida :

```powershell
frida-ps -U | findstr firestorm
```

Cette commande permet de vérifier si Frida peut communiquer avec l’appareil Android et si l’application FireStorm est détectable.

<img width="734" height="72" alt="etp1" src="https://github.com/user-attachments/assets/8236cf37-aaf4-4e1e-aac5-5842b5531d99" />


**Description :**  
Cette capture montre l’installation réussie de `FireStorm.apk` avec ADB, le message `Success`, la commande de vérification avec Frida, ainsi que l’application ouverte dans l’émulateur Android.

---

## 5. Étape 2 — Analyse statique avec JADX

Après l’installation de l’application, j’ai ouvert `FireStorm.apk` dans **JADX GUI** pour analyser le code source décompilé.

Pendant l’analyse, j’ai identifié :

```text
Package principal : com.pwnsec.firestorm
Classe principale : MainActivity
Méthode importante : Password()
```

La méthode `Password()` est importante car elle génère le mot de passe Firebase.  
Elle combine plusieurs chaînes stockées dans les ressources de l’application et une partie générée dynamiquement par une fonction native.

Exemple simplifié de la logique :

```java
public String Password() {
    String s1 = getString(R.string.s1);
    String s2 = getString(R.string.s2);

    String randomPart = generateRandomStrings(...);

    String finalPassword = s1 + s2 + randomPart + ...;

    return finalPassword;
}
```

Cette méthode n’est pas appelée normalement par l’application, ce qui signifie qu’il faut l’exécuter manuellement avec un outil dynamique comme Frida.

---

## 6. Étape 3 — Création du script Frida

Pour forcer l’appel de la méthode `Password()`, j’ai créé un script Frida nommé :

```text
frida_firestorm.js
```

Le script recherche une instance active de `MainActivity`, puis appelle directement la méthode `Password()`.

Script utilisé :

```javascript
Java.perform(function() {

    function getPassword() {
        console.log("[*] Recherche des instances de MainActivity...");

        Java.choose('com.pwnsec.firestorm.MainActivity', {

            onMatch: function(instance) {
                console.log("[+] Instance trouvée : " + instance);

                try {
                    var pass = instance.Password();
                    console.log("[+] Mot de passe Firebase : " + pass);
                } catch (e) {
                    console.log("[-] Erreur : " + e);
                }
            },

            onComplete: function() {
                console.log("[*] Terminé.");
            }
        });
    }

    console.log("[*] Script chargé...");
    setTimeout(getPassword, 3000);
});
```

### Explication du script

| Élément | Description |
|---|---|
| `Java.perform()` | Initialise l’environnement Java de Frida |
| `Java.choose()` | Recherche une instance vivante de `MainActivity` |
| `onMatch()` | S’exécute lorsqu’une instance est trouvée |
| `instance.Password()` | Appelle manuellement la méthode cachée |
| `setTimeout()` | Attend quelques secondes avant d’exécuter le hook |

Le délai est nécessaire pour laisser le temps à l’application de démarrer et de charger ses composants.

---

## 7. Étape 4 — Exécution du script Frida

J’ai exécuté le script avec la commande suivante :

```powershell
frida -U -f com.pwnsec.firestorm -l frida_firestorm.js
```

Cette commande lance l’application FireStorm et injecte le script Frida.

Résultat obtenu :

```text
Connected to Android Emulator 5554
Spawned `com.pwnsec.firestorm`
[*] Script chargé...
[*] Recherche des instances de MainActivity...
[+] Instance trouvée : com.pwnsec.firestorm.MainActivity@...
[+] Mot de passe Firebase : [mot_de_passe]
[*] Terminé.
```

Le mot de passe affiché par Frida est ensuite utilisé dans le script Python pour se connecter à Firebase.

<img width="215" height="376" alt="etp2" src="https://github.com/user-attachments/assets/f968ba80-aebd-4cfc-916e-eb975694358d" />


**Description :**  
Cette capture montre l’exécution de Frida, le chargement du script, la détection de l’instance `MainActivity` et l’affichage du mot de passe Firebase généré.

---

<img width="655" height="259" alt="etp2p2" src="https://github.com/user-attachments/assets/924d2b68-a432-4caf-870d-da42eaab61e1" />


**Description :**  
Cette capture confirme le résultat obtenu avec Frida. On voit que la méthode `Password()` a été appelée avec succès et que le mot de passe Firebase a été affiché dans le terminal.

---

## 8. Étape 5 — Installation de Pyrebase4

Après avoir récupéré le mot de passe avec Frida, j’ai préparé l’environnement Python pour me connecter à Firebase.

J’ai installé la bibliothèque `pyrebase4` avec la commande :

```powershell
pip install pyrebase4
```

Cette bibliothèque permet de gérer l’authentification Firebase et l’accès à Firebase Realtime Database depuis Python.

<img width="655" height="259" alt="etp3p2" src="https://github.com/user-attachments/assets/cb973855-e5bf-4bc2-83ce-0726dd46644e" />

**Description :**  
Cette capture montre l’installation de `pyrebase4` et de ses dépendances Python dans PowerShell.

---

## 9. Étape 6 — Création du script Python

J’ai créé un fichier Python nommé :

```text
get_flag.py
```

Ce script utilise la configuration Firebase trouvée dans l’APK et le mot de passe obtenu avec Frida.

Structure du script :

```python
import pyrebase

config = {
    "apiKey": "AIzaSyAXs...",
    "authDomain": "firestorm-9d3db.firebaseapp.com",
    "databaseURL": "https://firestorm-9d3db-default-rtdb.firebaseio.com",
    "storageBucket": "firestorm-9d3db.appspot.com"
}

firebase = pyrebase.initialize_app(config)
auth = firebase.auth()

email = "TK757567@pwnsec.xyz"
password = "MOT_DE_PASSE_OBTENU_AVEC_FRIDA"

user = auth.sign_in_with_email_and_password(email, password)

db = firebase.database()
flag = db.get(user['idToken'])

print(flag.val())
```

### Rôle du script

| Partie | Rôle |
|---|---|
| `config` | Contient la configuration Firebase |
| `firebase.auth()` | Prépare l’authentification |
| `email` | Email trouvé dans l’APK |
| `password` | Mot de passe récupéré avec Frida |
| `sign_in_with_email_and_password()` | Connexion à Firebase |
| `firebase.database()` | Accès à Realtime Database |
| `db.get(user['idToken'])` | Lecture de la base avec le token |
| `print(flag.val())` | Affichage du flag |

<img width="603" height="384" alt="etp5p1" src="https://github.com/user-attachments/assets/04ec4468-2c4c-4a64-aa05-58d8c03e3598" />

**Description :**  
Cette capture montre le fichier `get_flag.py` ouvert dans VS Code. On voit la configuration Firebase, l’email utilisé et la variable `password` à remplacer par le mot de passe obtenu avec Frida.

---

<img width="539" height="380" alt="etp5p2" src="https://github.com/user-attachments/assets/db3e59c4-423c-4e40-abf4-b4d4f144ff01" />

**Description :**  
Cette capture montre une vue complémentaire du script Python utilisé pour s’authentifier sur Firebase et récupérer la valeur présente dans la base de données.

---

## 10. Étape 7 — Récupération du flag

Après avoir remplacé :

```python
password = "MOT_DE_PASSE_OBTENU_AVEC_FRIDA"
```

par le mot de passe généré par Frida, j’ai exécuté le script :

```powershell
python get_flag.py
```

Si l’authentification Firebase réussit, le script récupère le flag depuis Firebase Realtime Database.

Résultat attendu :

```text
Connexion réussie.
FLAG récupéré :
PWNSEC{...}
```

Flag attendu :

```text
PWNSEC{C0ngr4ts_Th4t_w45_4N_345y_P4$$w0rd_t0_G3t!!!0R!5_!t???}
```

---

## 11. Résumé des étapes réalisées

| Étape | Travail réalisé | Résultat |
|---|---|---|
| 1 | Installation de `FireStorm.apk` | Installation réussie |
| 2 | Analyse avec JADX | Méthode `Password()` identifiée |
| 3 | Création du script Frida | Script prêt |
| 4 | Exécution avec Frida | Mot de passe Firebase récupéré |
| 5 | Installation de Pyrebase4 | Environnement Python prêt |
| 6 | Création de `get_flag.py` | Script Firebase créé |
| 7 | Exécution du script Python | Flag récupéré |

---

## 12. Liste des screenshots

| Screenshot | Description |
|---|---|
| `etp1.png` | Installation de l’APK et vérification avec Frida |
| `etp2.png` | Exécution de Frida et récupération du mot de passe |
| `etp2p2.png` | Confirmation de l’extraction du mot de passe |
| `etp3p2.png` | Installation de Pyrebase4 |
| `etp5p1.png` | Script Python `get_flag.py` dans VS Code |
| `etp5p2.png` | Détail complémentaire du script Python |

---

## 13. Analyse de sécurité

Ce challenge montre qu’un secret ne doit jamais être généré ou stocké dans une application cliente Android.

Même si une méthode sensible n’est pas appelée directement, elle reste présente dans le code et peut être exécutée avec Frida.

### Risques identifiés

| Risque | Explication |
|---|---|
| Mot de passe généré côté client | Il peut être récupéré par reverse engineering |
| Méthode sensible présente dans l’APK | Elle peut être appelée avec Frida |
| Configuration Firebase visible | Les informations Firebase sont extractibles depuis l’APK |
| Fonction native utilisée | Elle complique l’analyse mais ne protège pas réellement le secret |
| Authentification faible | L’accès dépend d’un mot de passe récupérable |

---



---

## 14. Conclusion

Ce challenge m’a permis de comprendre comment combiner analyse statique et analyse dynamique sur une application Android.

Avec JADX, j’ai identifié la méthode `Password()` et les informations Firebase.  
Avec Frida, j’ai forcé l’exécution de cette méthode afin de récupérer le mot de passe généré.  
Avec Python et Pyrebase4, j’ai utilisé ce mot de passe pour m’authentifier sur Firebase et récupérer le flag.

La principale leçon de sécurité est qu’un secret ne doit jamais se trouver dans une application cliente Android, même s’il est caché dans une méthode non appelée ou partiellement généré par une librairie native.
