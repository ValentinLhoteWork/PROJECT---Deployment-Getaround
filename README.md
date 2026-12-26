# Projet deploiment Getaround

###  Live API:
https://vallho-getaround-api-hf.hf.space

### Documentation:
https://vallho-getaround-api-hf.hf.space/docs

### Predict endpoint:
POST https://vallho-getaround-api-hf.hf.space/predict

## Website Streamlit

### Overview page 

<img width="2495" height="1443" alt="overview page" src="https://github.com/user-attachments/assets/3fb53a80-c7d9-445e-9668-859a59882ec8" />

### Revenue Impact

<img width="2505" height="1337" alt="Revenue_impact" src="https://github.com/user-attachments/assets/645994c5-dde4-43c1-bbee-471a23ac2650" />


Threshold simulation

<img width="2512" height="1391" alt="Thredhold_simulation" src="https://github.com/user-attachments/assets/d49e728f-570a-4acc-8820-a95533a589fc" />

Late_checkout_analysis
<img width="2531" height="1465" alt="Late_checkout_analysis" src="https://github.com/user-attachments/assets/ebdbe836-7642-4aa2-88f9-d24ddeb251d2" />


API
<img width="2487" height="1488" alt="image" src="https://github.com/user-attachments/assets/c888d601-9555-48de-8695-a17170beb611" />






## API & Docker

### 1. API déployée sur Hugging Face

L'API FastAPI est déployée sur Hugging Face Spaces.

**Hugging Face Space :**
https://huggingface.co/spaces/ValLho/Getaround-api-hf

Pour accéder à la documentation interactive Swagger et tester l'API :

```text
https://vallho-getaround-api-hf.hf.space/docs
```

L'endpoint `/predict` permet d'envoyer les caractéristiques d'un véhicule via une requête **POST** et de récupérer la prédiction du modèle :

```text
https://vallho-getaround-api-hf.hf.space/predict
```

La documentation Swagger (`/docs`) permet notamment de tester directement une requête et d'observer la réponse du modèle.

---

### 2. Lancement de l'application avec Docker

Pour lancer l'application Streamlit localement avec Docker, **Docker Desktop doit être installé et démarré**.

Depuis le répertoire du projet, construire l'image Docker :

```bash
docker build -t getaround-streamlit .
```

La construction de l'image peut prendre quelques minutes, notamment lors de l'installation des dépendances.

Une fois l'image créée, lancer le conteneur :

```bash
docker run -p 8501:8501 getaround-streamlit
```

L'application Streamlit est ensuite accessible depuis :

```text
http://localhost:8501
```

### Commandes récapitulatives

```bash
docker build -t getaround-streamlit .
docker run -p 8501:8501 getaround-streamlit
```
