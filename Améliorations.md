# 📘 **Exercice avancé : Mise en œuvre de Triggers, Vues et Procédures Stockées**

### *Projet “Gestion d’inventaire” – BTS SIO 2ᵉ année (SLAM)*

### **Document à livrer – Nouvelle extension du projet**

---

## 🎯 **Objectifs pédagogiques**

À la fin de cet exercice, vous serez capables de :

* Automatiser des traitements côté SGBD pour renforcer la **cohérence et la fiabilité des données**.
* Créer et exploiter des **vues SQL** pour simplifier l’accès aux données.
* Développer et documenter des **procédures stockées** pour centraliser la logique métier dans la base.
* Fournir une **preuve de maîtrise de la gestion des données**, compétence attendue dans l’épreuve E5 SLAM (développer des fonctionnalités applicatives dans un SGBD, exploiter un langage de requêtes, assurer la cohérence des données) .

---

# 🧩 **Contexte**

Votre application d’inventaire est désormais fonctionnelle : gestion du matériel, prêts/retours, QR codes.
Vous allez maintenant **améliorer la qualité des données** et **automatiser des contrôles essentiels** directement dans MySQL.

Ces ajouts doivent être intégrés dans votre **script SQL final**, fourni avec votre dossier E5.
Vous devrez également **documenter** vos créations.

---

# 🛠️ **Travail demandé**

## 1️⃣ Création de *Triggers* (déclencheurs)

Vous devez créer **au minimum 3 triggers** utiles et cohérents avec le projet.

### ✔ Obligatoires

### **Trigger 1 — Vérification ou correction avant insertion**

Exemple d’idées (choisir une seule) :

* Empêcher l’ajout de matériel avec un nom vide.
* Forcer une date d’ajout automatique (`NOW()`).
* Normaliser une chaîne (uppercase, suppression d'espaces).

📝 *Livrable :* code SQL + explication du comportement.

---

### **Trigger 2 — Mise à jour automatique du statut**

Lorsqu’un prêt est créé :

* Mettre automatiquement à jour `materiel.statut = 'emprunté'`.

Lors d’un retour :

* Mettre automatiquement à jour `materiel.statut = 'disponible'`.

📝 *Livrable :*

* 1 trigger AFTER INSERT sur `pret`
* 1 trigger AFTER UPDATE (lorsque `date_retour` devient non NULL)
* Tests et exemples.

---

### **Trigger 3 — Journalisation dans une table `log_actions`**

Créer une table :

```sql
log_actions(id, type_action, table_cible, id_cible, date_action)
```

Un trigger doit insérer une ligne à chaque suppression de matériel.

📝 *Livrable :* code + capture de tests.

---

## 2️⃣ Création d’une ou plusieurs **Vues SQL**

Créer **au minimum 2 vues**, par exemple :

### ✔ **Vue 1 — Matériel actuellement emprunté**

Incluant : nom, emprunteur, date prêt, retard éventuel.

### ✔ **Vue 2 — Historique complet des prêts**

Jointure entre `materiel` et `pret`.

### Idées supplémentaires :

* Matériel non scanné depuis X jours
* Matériel le plus emprunté
* Taux d’utilisation

📝 *Livrable :*

* Code SQL
* Explication du rôle de chaque vue
* Exemple de SELECT sur la vue

---

## 3️⃣ Création de **Procédures Stockées**

Vous devez créer **2 procédures stockées** au minimum.

### ✔ **Procédure 1 — Créer un prêt**

Elle doit :

1. Vérifier que le matériel est disponible,
2. Insérer un prêt,
3. Mettre à jour le statut,
4. Retourner un message ou un code.

Paramètres recommandés :

```sql
(IN p_id_materiel INT, IN p_emprunteur VARCHAR(100))
```

---

### ✔ **Procédure 2 — Retourner un matériel**

Elle doit :

1. Mettre à jour la date de retour,
2. Repasser le matériel en “disponible”.

---

### Idées de procédures facultatives (bonus)

* Générer automatiquement un QR code (enregistrer le nom du fichier).
* Lister le matériel en retard.
* Supprimer un matériel sécurisé (avec archive dans `log_actions`).
* Insérer du matériel avec validation interne.

📝 *Livrable :*

* Code SQL
* Appels de test :

```sql
CALL creer_pret(3, 'Dupont');
```

* Résultats observés.

---

# 📝 **Documentation attendue**

Vous devez fournir dans un fichier PDF intégré à votre documentation E5 :

### ✔ Description claire de chaque trigger

* Rôle
* Moment d’exécution (BEFORE / AFTER, INSERT / UPDATE / DELETE)
* Justification métier
* Exemple concret

### ✔ Description de chaque vue

* Champs affichés
* Intérêt pour l’application (sécurité, simplicité, performance)
* Requête d'origine

### ✔ Description de chaque procédure stockée

* Paramètres
* Traitements réalisés
* Scénarios d’usage dans votre application PHP

### ✔ Ajout au script SQL final

Le fichier `inventaire.sql` devra comporter **toutes vos créations**, correctement ordonnées.

---

# 💡 **Intégration dans votre application PHP**

Vous devez :

* Tester vos vues dans les pages de listes.
* Tester vos procédures dans des scripts d’appel (même simples).
* Vérifier que vos triggers fonctionnent sans intervention côté PHP.
* Ajouter ces éléments dans la démonstration si cela aide votre soutenance.

Rappel :
➡ Une maîtrise correcte du SGBD est explicitement attendue dans les compétences évaluées en E5 option SLAM .

---

# 📦 **Livrables finaux**

À ajouter à votre projet :

| Livrable                  | Format              |
| ------------------------- | ------------------- |
| Triggers                  | SQL + extrait PDF   |
| Vues                      | SQL + explications  |
| Procédures stockées       | SQL + démonstration |
| Script SQL final          | `.sql`              |
| Documentation mise à jour | PDF                 |
| Captures des tests        | PNG/JPG             |

---

# 🧠 **Critères d’évaluation (extrait adapté à E5 SLAM)**

* Qualité et cohérence des traitements en base
* Capacité à automatiser et sécuriser les données
* Intégration propre dans le projet
* Tests et preuves de fonctionnement
* Qualité de la documentation
* Pertinence par rapport au besoin métier
* Conformité à l’environnement technologique attendu pour BTS SIO SLAM 
