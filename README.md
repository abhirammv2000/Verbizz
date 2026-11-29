# Verbizz: business recommendations over gRPC

Verbizz recommends local businesses. A user signs up with the categories they like and their city, and the app lists the ten closest matches in that city. A Flask frontend talks to a Python gRPC backend, PostgreSQL stores users and businesses, Redis caches recommendations for an hour, and Kafka carries preference changes from the frontend to a backend consumer.

## Table of Contents
- [Project Overview](#project-overview)
- [How it works](#how-it-works)
- [Technologies Used](#technologies-used)
- [System Architecture](#system-architecture)
- [Installation](#installation)
  - [Backend Setup](#backend-setup)
  - [Frontend Setup](#frontend-setup)
- [Data Directory](#data-directory)
- [Usage](#usage)
- [Possible next steps](#possible-next-steps)

## Project Overview
A user registers with an email, password, a few categories and a city, then sees recommendations and can change their preferences later.

## How it works
- **Recommendations:** the backend keeps only businesses in the user's city, turns the user's categories and each business's category text into TF-IDF vectors, and ranks businesses by cosine similarity. The top 10 are returned.
- **Caching:** results are stored in Redis under the categories and city for one hour, so a repeat request skips the ranking.
- **Preference updates over Kafka:** when a user changes their preferences, the frontend publishes a message to Kafka and a consumer in the backend refreshes the cached recommendations.
- **Storage:** PostgreSQL holds user profiles and the business table.
- **Deployment files:** there are Kubernetes manifests for each service, untested (see Known Limitations).

## Technologies Used
### Backend
- Python with **gRPC** (business logic and API services)
- **PostgreSQL** (database)
- **Redis** (caching)
- **Apache Kafka** (messaging)
- **Kubernetes** and **Docker** (container orchestration)

### Frontend
- **Flask** (web application)
- HTML/CSS/JavaScript with Bootstrap for responsive design

### Other Tools
- Python `logging` for debugging
- `backend/client.py`, a manual script that calls the gRPC services (there is no automated test suite yet)

## System Architecture
![System Architecture](Images/sys_arch.jpeg)

## Application Screenshots

### Register
New users enter an email, password, name, categories and city.

![Register](Images/register.png)

### Login
![Login](Images/login.png)

### Recommendations
The ten best matches for the user's categories in their city.

![Recommendations](Images/recommend.png)

### Update preferences
Changing categories or city changes the recommendations.

![Update Preferences](Images/update_pref.png)
## Installation

### Quick start with Docker Compose
This starts PostgreSQL (with the business data loaded), Redis, Kafka, the gRPC backend and the Flask frontend. You only need Docker.

```bash
git clone https://github.com/abhirammv2000/Verbizz.git
cd Verbizz
cp .env.example .env        # then edit .env and set the three secrets
docker compose up --build
```

Open http://localhost:5000, register with a few categories (for example `Gyms`) and a city that is in the data (for example `Austin`), and you should see recommendations. The first start loads about 11,000 businesses into PostgreSQL, so it takes a little longer. `docker compose down -v` removes the database volume.

### Running the pieces by hand
Use this if you want to run the Python code outside Docker. You then need PostgreSQL (with the `cube` and `earthdistance` extensions), Redis and Kafka running yourself. Copy `backend/.env.example` to `backend/.env` and adjust the hosts.

#### Prerequisites
- Python 3.9+
- PostgreSQL
- Redis
- Kafka
- Docker and Kubernetes (for containerization and orchestration)

### Backend Setup
1. Clone the repository:
   ```bash
   git clone https://github.com/abhirammv2000/Verbizz.git
   ```
2. Navigate to the `backend` directory:
    ```bash
    cd backend
    ```
3. Create and activate a virtual environment:
    ```bash
    python3 -m venv .venv
    source .venv/bin/activate
    ```
4. Install dependencies:
    ```bash
    pip install -r requirements.txt
    ```
5. Start the backend server:
    ```bash
    python server.py
    ```

### Frontend Setup
1. Navigate to the `frontend` directory:
    ```bash
    cd frontend
    ```
2. Create and activate a virtual environment:
    ```bash
    python3 -m venv .venv
    source .venv/bin/activate
    ```
3. Install dependencies:
    ```bash
    pip install -r requirements.txt
    ```
4. Start the Flask app:
    ```bash
    flask run
    ```
## Data Directory

The three files in `data/`:

- `final_cleaned_data.csv`: the cleaned business data. `backend/db/init.sql` loads it into PostgreSQL.
- `full_data.pkl`: the same data as a pickled DataFrame, which the gRPC server loads at startup and recommends from.
- `tfidf_vectorizer.pkl`: the fitted TF-IDF vectorizer for the category text, also loaded at startup.

If you change the data, refit the vectorizer too, or the vectors will not match.

## Usage
1. Navigate to the frontend URL (default: `http://127.0.0.1:5000`).
2. Register or log in to your account.
3. Update your preferences (categories and city).
4. View personalized recommendations based on your preferences.

## Known Limitations
- **Login tokens are not checked.** `LoginUser` returns a JWT, but no RPC verifies it. The frontend keeps the user in a signed Flask session instead.
- **Database errors are swallowed.** `backend/db/db.py` prints the error and returns `None`, so for example registering an email that already exists reports success without inserting anything. It also shares one connection and cursor across the gRPC worker threads.
- **The "new business" Kafka path does nothing.** `AddBusiness` publishes to `new-business-data`, but nothing starts the consumer in `backend/consumers/business_consumer.py`. Recommendations come from the pickled dataset in `data/`, not from the PostgreSQL `Business` table, so a newly added business is not recommended.
- **Recommendations use category text only.** Ratings, review counts and price do not affect the ranking.
- **The Kubernetes files are not tested.** `postgres-deployment.yaml` mounts a `hostPath` from the original author's machine, and the image in `grpc-server-deployment.yaml` is `dkiran760/grpc-server`. `deploy-all.sh` now creates the secrets from environment variables (`POSTGRES_PASSWORD`, `JWT_SECRET_KEY`), but it has not been run against a cluster. `clean-k8s.sh` deletes everything in the current namespace, so check your `kubectl` context before running it.
- **Old secrets are still in git history.** Earlier commits contain a committed `.env` and a Postgres password. Treat those values as exposed and do not reuse them.

## Possible next steps
- Use ratings, review counts and price in the ranking, not just category text.
- Recommend from the PostgreSQL table instead of the pickle, so new businesses show up.
- Verify the JWT on each call and add automated tests.

---
For questions or contributions, contact Kiran Devihosur at kirandevihosur74@gmail.com.
