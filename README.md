# Analyse d’une application Android avec Drozer

## Informations générales

* **Réalisé par :** Ibtissam EL BEKKALI
* **Environnement :** Android Emulator
* **Identifiant de l’émulateur :** `emulator-5554`
* **Version Android visible dans Drozer :** Android 9
* **Outil utilisé :** Drozer
* **Version de Drozer :** `3.1.0`
* **Application analysée :** OWASP UnCrackable Level 1
* **Package analysé :** `owasp.mstg.uncrackable1`

> Ce laboratoire a été réalisé uniquement dans un environnement Android contrôlé et sur une application pédagogique. Aucune application de production, aucune donnée réelle et aucun système non autorisé n’ont été utilisés.

---

## 1. Objectif du laboratoire

L’objectif de ce laboratoire était de préparer Drozer et de réaliser une première analyse de la surface exposée d’une application Android pédagogique.

Les actions réalisées étaient les suivantes :

1. vérifier la détection de l’émulateur avec ADB ;
2. installer l’agent Drozer ;
3. installer l’application OWASP UnCrackable Level 1 ;
4. configurer le port forwarding ;
5. lancer Drozer Agent ;
6. connecter la console Drozer à l’émulateur ;
7. récupérer les informations générales du package ;
8. identifier une activité exportée et sa protection.

Cette version du laboratoire est limitée à une analyse défensive et non intrusive.

---

## 2. Préparation de l’environnement Android

J’ai commencé par vérifier que l’émulateur était correctement détecté par ADB.

Commande exécutée :

```powershell
adb devices
```

Résultat obtenu :

```text
List of devices attached
emulator-5554    device
```

L’état `device` confirme que la communication entre le PC et l’émulateur fonctionnait correctement.

J’ai ensuite installé Drozer Agent :

```powershell
adb install drozer-agent.apk
```

Puis l’application pédagogique :

```powershell
adb install UnCrackable-Level1.apk
```

Les deux installations ont retourné :

```text
Success
```

![Installation des APK et configuration ADB](01_adb_installation_forwarding.png)

---

## 3. Configuration du port forwarding

Drozer utilise le port `31415` pour permettre à la console du PC de communiquer avec l’agent Android.

La redirection a été configurée avec :

```powershell
adb forward tcp:31415 tcp:31415
```

La configuration a ensuite été vérifiée avec :

```powershell
adb forward --list
```

Résultat :

```text
emulator-5554 tcp:31415 tcp:31415
```

Cette ligne confirme que le port local `31415` était redirigé vers le port `31415` de l’émulateur.

---

## 4. Lancement de Drozer Agent

Après son installation, j’ai lancé l’application Drozer Agent dans l’émulateur.

![Drozer Agent lancé dans l’émulateur](02_drozer_agent.png)

La capture montre que l’application était correctement installée et accessible depuis l’environnement Android.

La connexion obtenue par la suite depuis la console Drozer confirme que l’agent et son serveur embarqué étaient opérationnels pendant le test.

---

## 5. Connexion à la console Drozer

Depuis PowerShell, j’ai lancé la console avec :

```powershell
drozer console connect
```

Drozer a détecté l’émulateur :

```text
Google AOSP on IA Emulator 9
```

La console a ensuite affiché :

```text
drozer Console (v3.1.0)
```

ainsi que l’invite :

```text
dz>
```

![Connexion de la console Drozer](03_drozer_console_connection.png)

La connexion confirme que :

* l’émulateur était accessible ;
* le port forwarding fonctionnait ;
* Drozer Agent répondait ;
* la console pouvait exécuter des modules.

---

## 6. Vérification des commandes disponibles

La commande suivante a été testée :

```text
device
```

Drozer a retourné :

```text
Unknown syntax: device
```

Cette syntaxe directe n’était donc pas prise en charge par la version utilisée.

La commande suivante a ensuite été exécutée :

```text
list
```

Elle a affiché plusieurs modules disponibles, notamment :

```text
app.activity.forintent
app.activity.info
app.activity.start
app.broadcast.info
app.broadcast.send
```

Cela confirme que la console était fonctionnelle malgré l’erreur de syntaxe rencontrée avec `device`.

---

## 7. Informations générales sur le package

J’ai récupéré les informations de l’application avec une commande Drozer de type :

```text
run app.package.info -a owasp.mstg.uncrackable1
```

![Informations du package Android](04_package_info.png)

---

## 8. Identification d’une activité exportée

J’ai ensuite exécuté :

```text
run app.activity.info -a owasp.mstg.uncrackable1
```

Drozer a affiché l’activité suivante :

```text
sg.vantagepoint.uncrackable1.MainActivity
```

avec :

```text
Permission: null
```

![Activité exportée identifiée par Drozer](/05_activity_info.png)


## 9. Analyse du risque potentiel

### Composant observé

```text
sg.vantagepoint.uncrackable1.MainActivity
```

### État observé

* activité listée comme exportée par Drozer ;
* aucune permission spécifique visible ;
* application pédagogique ;
* aucune exploitation réalisée.

### Risque potentiel

Une activité exportée sans permission peut être accessible depuis une autre application.

Selon son rôle, cela peut permettre :

* l’ouverture directe d’un écran ;
* le contournement d’un parcours normal de navigation ;
* l’envoi de données externes par Intent ;
* l’accès à une fonctionnalité qui devait rester interne.

Dans ce cas précis, aucune tentative de lancement externe ou de contournement n’a été effectuée.

### Niveau estimé

```text
Information / À confirmer
```

La présence d’une activité exportée n’est pas automatiquement une vulnérabilité, particulièrement lorsqu’il s’agit de l’activité principale de l’application.

---

## 10. Recommandations

Pour les composants Android exportés, les recommandations générales sont les suivantes :

1. utiliser `android:exported="false"` lorsqu’aucun accès externe n’est nécessaire ;
2. protéger les composants sensibles avec une permission adaptée ;
3. valider les données contenues dans les Intents reçus ;
4. éviter de placer des opérations sensibles directement dans une activité exportée ;
5. vérifier que l’activité principale n’expose pas de fonctions internes sans authentification ;
6. documenter les composants volontairement exportés.

Exemple de protection pour une activité interne :

```xml
<activity
    android:name=".InternalActivity"
    android:exported="false" />
```

Si un accès externe est nécessaire, une permission de niveau `signature` peut être utilisée selon le contexte de l’application.

---

## Conclusion

Ce laboratoire m’a permis de mettre en place Drozer sur un émulateur Android et de valider la communication entre la console et l’agent.

J’ai installé Drozer Agent et OWASP UnCrackable Level 1, configuré le port `31415`, puis connecté Drozer à l’émulateur.

L’analyse a permis d’identifier le package :

```text
owasp.mstg.uncrackable1
```

ainsi qu’une activité exportée :

```text
sg.vantagepoint.uncrackable1.MainActivity
```

Drozer n’a affiché aucune permission spécifique pour cette activité.

Cette observation constitue un risque potentiel à contextualiser, mais aucune exploitation et aucune vulnérabilité confirmée ne sont présentées dans ce rapport.

**Laboratoire réalisé par Ibtissam EL BEKKALI.**
