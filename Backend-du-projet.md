# Description : 

* Schéma global du projet : frontend, backend, OCR, base de données PostgreSQL sur GCP.

* Organisation des dossiers et fichiers principaux.

![image](https://github.com/user-attachments/assets/27a0adf6-6aa6-47a5-8fcc-efbc17c57fbc) 

### API & Routers 
  
![image](https://github.com/user-attachments/assets/ff716e03-acab-4bb7-9b1b-b1a0633b063f)

### Authentication 

![image](https://github.com/user-attachments/assets/ad4331cd-eaa5-40e7-bf4f-7c3b1da14c4a)

### Database (Test folder & Utils just for testing purposes -- migrations for updating tables)

![image](https://github.com/user-attachments/assets/1e94a499-3459-46cc-8bcf-9b02d98d8440)

### OCR

![image](https://github.com/user-attachments/assets/8e020572-8ea1-45c9-b1c4-2bdfe8a8fd38)

* Description succincte des interactions entre composants.

##  Base de données PostgreSQL (Google Cloud) :
 
* Structure et schéma des tables (users, tickets, articles, marques).

* Instructions de connexion à la base de données PostgreSQL hébergée sur Google Cloud Platform (GCP).

* Scripts d'initialisation et de migration (setup_db.py, insert_ocr_data.py, etc.).

## Authentification (Signup & Login) : 

* Principe d'authentification par JWT (JSON Web Tokens).

* Explication des endpoints /signup et /login implémentés avec FastAPI.

* Méthode de sécurisation des mots de passe (hashage bcrypt).

## Processus OCR des tickets :
 
* Utilisation de PaddleOCR pour la reconnaissance optique des tickets de caisse.

* Utilisation de l’API Mistral AI pour structurer les données extraites en JSON clair.

* Description des endpoints OCR (/ocr) dans l'API.

## Insertion des données OCR en base : 

* Processus clair d'insertion automatique des données extraites vers PostgreSQL.

* Association des données des tickets aux utilisateurs connectés (user_id).

* Gestion des erreurs et conflits dans les insertions.

## Consultation des données utilisateur : 

* Endpoint permettant aux utilisateurs de visualiser leurs tickets enregistrés (/mytickets).

* Explication de la récupération des données personnalisées selon le user_id JWT.

## API Backend (FastAPI) : 

* Liste complète des endpoints disponibles et leurs fonctions.

* Documentation claire et exemples d'utilisation via Swagger UI (FastAPI /docs).

* Pratiques recommandées (sécurité, performances, bonnes pratiques API REST).
