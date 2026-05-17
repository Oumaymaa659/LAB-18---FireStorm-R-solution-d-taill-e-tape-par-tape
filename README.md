# LAB 18 – FireStorm : Forcer l’exécution d’une fonction cachée avec Frida pour accéder à Firebase

**Auteur :** Oumayma Benhilal  
**Cours :** Sécurité des applications mobiles  

## Objectif du challenge
L’application Android contient une fonction de génération de mot de passe destinée à se connecter à une base de données Firebase. Cette fonction n’est jamais appelée dans le flux normal de l’application. L’objectif est de forcer son exécution via le framework **Frida**, afin d'obtenir le mot de passe, de s’authentifier sur Firebase et de récupérer le flag final.

**Niveau :** Medium  
**Techniques principales :** Reverse Android avec Jadx, hooking Java avec Frida, authentification Firebase.

## Prérequis
- L'APK de FireStorm.
- Un émulateur Android rooté ou un appareil physique avec `frida-server` fonctionnel.
- Frida et les outils associés installés sur l'ordinateur hôte.
- Jadx-GUI pour l’analyse statique du code Java/smali.
- Python 3 avec les bibliothèques d'interaction Firebase (ex: `pyrebase`, `firebase-admin` ou `requests`).

---

## Déroulement du Lab

### Étape 1 – Préparation de l’environnement

Après avoir installé l'application sur l'émulateur, on navigue dans son interface. L'application ne présente aucun comportement évident ni bouton permettant d'afficher un mot de passe ou un flag.
On s'assure que notre environnement est prêt en vérifiant la connexion avec Frida, via la liste des processus de l'appareil :

![Vérification des processus avec frida-ps](images/step1_frida_ps.png)

### Étape 2 – Analyse statique avec Jadx

On charge l'APK dans **Jadx-GUI** pour inspecter le code source décompilé. En cherchant des mots-clés comme `password`, `secret`, `Firebase` ou `generate`, on repère une méthode intéressante.
Dans l'une des classes, une méthode `Password()` construit une chaîne de caractères complexe en concaténant et en découpant (substring) plusieurs ressources textuelles (ex: `R.string.Friday_Night`, `R.string.Author`, etc.).

![Méthode Password() inutilisée dans Jadx](images/step2_jadx_code.png)

Le problème est qu'aucune trace d'appel à cette méthode (`Password()`) n'est trouvée dans le cycle de vie de l'application (comme `onCreate`).

### Étape 3 – Script Frida pour forcer l'exécution

Puisque l'application ne va pas exécuter cette fonction d'elle-même, nous allons utiliser Frida pour la contraindre.

**Explication du Script (Théorique) :**
Nous rédigeons un script JavaScript (ex: `hook.js`) qui utilise `Java.perform()` pour localiser la classe contenant la méthode `Password()`. Ensuite, nous instancions la classe en mémoire via `Java.choose()` ou en créant un nouvel objet, puis nous invoquons directement `instance.Password()` et affichons le résultat dans notre console.

**Exécution :**
En lançant notre script Frida avec l'application (`frida -U -l hook.js -f com.pwnsec.firestorm`), la méthode est contrainte de s'exécuter.
La console nous renvoie le fameux mot de passe tant convoité !

![Terminal Frida affichant le mot de passe généré](images/step3_frida_output.png)
*(Mot de passe obtenu : `C7_dotpsC7t7f_._In_i.IdttpaofoaIIdIdnndIfC`)*

### Étape 4 – Configuration Firebase extraite (strings.xml)

Pour s'authentifier sur Firebase, le mot de passe seul ne suffit pas. Nous avons besoin des identifiants du projet (API Key, Project ID, etc.).
Ces informations sont généralement stockées dans le fichier `res/values/strings.xml` de l'APK ou dans un fichier `google-services.json` généré lors de la compilation de l'application. En inspectant les ressources via apktool ou Jadx, on récupère ces identifiants pour configurer notre client.

### Étape 5 – Script Python pour l’authentification et la récupération du flag

Avec l'API Key, l'URL de la base de données et le mot de passe obtenu via Frida (et un email identifié lors de l'analyse, ex: `TK757567@pwnsec.xyz`), on écrit un script Python. En utilisant la librairie `pyrebase`, on s'authentifie pour obtenir un token (IdToken). Une fois connecté, le script requête la base de données Firebase pour télécharger le contenu caché (le flag).

## Validation

L'exécution du script Python nous permet de récupérer avec succès le Flag final du challenge :

![Terminal Python affichant le Flag récupéré](images/validation_flag.png)

**FLAG récupéré :** `PWNSEC{C0ngr4ts_Th4t_w45_4N_345y_P4$$w0rd_t0_G3t!!!_0R_!5_!t???}`

---

## Dépannage (FAQ)

- **Le script Frida ne s'exécute pas correctement :** Vérifiez que vous utilisez `Java.choose()` si la méthode dépend de l'état d'une instance existante de l'activité, ou assurez-vous d'utiliser `Java.use()` uniquement si la méthode est statique ou ne nécessite pas de contexte Android particulier.
- **Erreur "Firebase Authentication failed" / "Invalid API Key" :** Les API keys Google/Firebase changent fréquemment si l'infrastructure de l'application a été modifiée par l'auteur du challenge. Vérifiez que vous parsez correctement les strings de l'APK original.
- **Impossible d'installer pyrebase :** Sur les versions récentes de Python 3, `pyrebase` peut poser des conflits de dépendances. Utilisez l'alternative `pyrebase4` ou requêtez directement l'API REST de Firebase Auth via le module `requests`.

## Conclusion personnelle
Ce laboratoire FireStorm est un excellent exercice pour comprendre le concept d'Active Hooking. Plutôt que d'attendre passivement (comme en traçant des arguments avec Interceptor), nous avons ordonné à l'application d'exécuter un bloc de code précis (Invoking). L'intégration avec Firebase illustre parfaitement les dangers de stocker des clés de configuration et des logiques de mots de passe codées en dur, même si ces dernières sont masquées et inutilisées par le flux normal.
