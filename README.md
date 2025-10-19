## 🗓️ **Semaine de projet – Gestion d’inventaire (BTS SIO 2ᵉ année)**

### Objectif final – **Vendredi : livraison et déploiement sur le serveur de l’école**

Chaque étudiant doit livrer **son propre outil complet**, fonctionnant **en local et sur le serveur SISR**, avec :

* Une base MySQL prête à l’emploi (script SQL),
* Une interface web en PHP procédural + Bootstrap responsive,
* Une gestion complète du matériel (ajout, retrait, prêt, retour),
* Lecture de QR codes pour identifier le matériel via smartphone,
* Une documentation simple (technique + utilisateur),
* Une fiche descriptive de réalisation (Annexe 9-1B – E5 SLAM).

---

## ⚙️ Environnement technique exigé

* **Backend :** PHP 8 (procédural, sans framework)
* **Frontend :** HTML5, CSS3, Bootstrap 5 (CDN)
* **BDD :** MySQL (localhost et serveur distant)
* **QR codes :**

  * Générés avec une lib PHP (`phpqrcode` ou `endroid/qr-code`)
  * Scannables via caméra smartphone + JavaScript ou champ de lecture
* **Déploiement :** hébergement local (WAMP/XAMPP) + hébergement sur serveur SISR mutualisé (via FTP ou Git selon config)

---

## 🗓️ **Planning jour par jour**

### 🟦 **Lundi – Cadrage & mise en place technique**

**Objectif :** chacun démarre sur une base prête à coder.

**Matin**

* Présentation du projet final attendu, rappel des contraintes et livrables.
* Validation individuelle du cahier des charges (déjà bien avancé).
* Récupération et vérification des schémas de BDD (import SQL de test).

**Après-midi**

* Installation et test de l’environnement local (WAMP/XAMPP).
* Création du squelette du projet :

  * Connexion BDD (`config.php`),
  * Menu de navigation,
  * Page d’accueil,
  * Inclusion de Bootstrap.
* Import de la table `materiel` + `pret` + `admin`.
* Premier test sur localhost.

📦 **Livrables du jour :**

* Projet structuré et fonctionnel en local.
* Connexion à la BDD opérationnelle.
* Script SQL prêt.

---

### 🟩 **Mardi – Développement CRUD “Matériel” + QR codes**

**Objectif :** permettre la gestion complète du matériel.

**Matin**

* Implémenter les fonctionnalités suivantes :

  * Liste du matériel (table HTML responsive).
  * Formulaire d’ajout de matériel.
  * Modification / suppression.
* Chaque ligne = 1 QR code généré (stocké en image locale `/qrcodes/`).

**Après-midi**

* Génération automatique des QR codes à l’ajout.
* Test du scan depuis smartphone (lecture du QR → redirection vers `materiel.php?id=xx`).
* Vérification responsive.

📦 **Livrables du jour :**

* CRUD matériel complet.
* QR codes générés et fonctionnels.
* Scan opérationnel depuis smartphone (testé en local).

---

### 🟨 **Mercredi – Module “Prêts / Retours”**

**Objectif :** gérer les mouvements de matériel.

**Matin**

* Table `pret` : id, id_materiel, date_pret, date_retour, emprunteur, statut.
* Ajout d’un formulaire de saisie de prêt.
* Mise à jour du statut du matériel (disponible/emprunté).

**Après-midi**

* Saisie du retour (modif du prêt en “rendu”).
* Affichage du matériel actuellement emprunté.
* Tests de cohérence (un matériel ne peut pas être prêté deux fois).

📦 **Livrables du jour :**

* Gestion complète des prêts et retours.
* Interface claire et testée.
* Données cohérentes en BDD.

---

### 🟥 **Jeudi – Finalisation + déploiement**

**Objectif :** rendre le système stable et déployé sur le serveur SISR.

**Matin**

* Sécurisation minimale :

  * Page de login admin (identifiants en BDD).
  * Sessions PHP simples.
  * Redirection si non connecté.
* Améliorations visuelles (Bootstrap, alertes, boutons, logo école).

**Après-midi**

* Test complet de l’application.
* Déploiement sur le **serveur SISR** (avec les étudiants SISR).
* Vérification du fonctionnement via smartphone sur réseau interne.

📦 **Livrables du jour :**

* Application complète et testée.
* Version en ligne sur serveur SISR.
* Documentation technique commencée.

---

### 🟪 **Vendredi – Documentation, validation et soutenance**

**Objectif :** livrer, démontrer et documenter.

**Matin**

* Rédaction de :

  * Documentation technique (BDD, code, QR code, déploiement),
  * Guide utilisateur (procédure d’ajout, prêt, retour),
  * Fiche descriptive E5 (Annexe 9-1B),
  * Export du code source (ZIP ou GitHub).

**Après-midi**

* Soutenance individuelle :

  * Présentation du projet (5–7 min),
  * Démonstration locale ou sur serveur SISR,
  * Questions techniques.

📦 **Livrables finaux :**

* Projet fonctionnel (local + distant),
* Docs complètes,
* Fiche descriptive E5,
* Captures et scripts SQL.

