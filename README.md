# BoostVoice — Architecture, Guide de Reconstruction Manuelle & Feuille de Route

BoostVoice est une plateforme d'apprentissage de l'anglais centrée sur **la voix, l'IA adaptative par niveau (A1 → C2) et la pratique sociale**.

Ce document sert de **guide complet pour comprendre l'architecture actuelle**, **reconstruire le projet manuellement** (avec **React.js + Python FastAPI**) pour apprendre et progresser, et **intégrer les améliorations professionnelles** (avatars vidéo payants comme **HeyGen, Simli ou Tavus**, vrais appels humains **WebRTC**, base de données cloud durable, et choix de **rôle model dès B1**).

---

## 1. Maquette Design HTML & CSS (0 JavaScript)

Une maquette autonome en HTML5 + CSS3 purs est disponible dans :

```text
public/maquette-base/
├── index.html   # Les 12 écrans complets (navigation CSS pure sans JS)
└── style.css    # Design system complet (variables CSS, mode clair/sombre, responsive)
```

Vous pouvez ouvrir `public/maquette-base/index.html` directement dans n'importe quel navigateur (Chrome, Firefox, Edge, Safari) sans serveur ni installation.

---

## 2. Architecture Actuelle du Projet (Prototype)

Le prototype actuel tourne en full-stack JavaScript/TypeScript :

```text
.
├── server.ts                    # Serveur Express + proxy Gemini + WebSocket /live
├── backend/
│   ├── db.ts                    # Couche SQLite native Node.js (node:sqlite) + 6 coachs A1–C2
│   └── BoostVoice.db             # Base SQLite locale (15 tables)
├── public/
│   └── maquette-base/           # Maquette HTML/CSS autonome (design de référence)
└── src/
    ├── App.tsx                  # Shell principal, navigation, mode sombre, bootstrap API
    ├── index.css                # Tailwind CSS + polices (Plus Jakarta Sans, DM Sans, JetBrains Mono)
    ├── types.ts                 # Types partagés TypeScript
    ├── data/
    │   ├── cefrLevels.ts        # Stories et épisodes initiaux par niveau
    │   └── videoCourses.ts      # 22 modules vidéo courts vérifiés & verrouillés par niveau
    ├── utils/
    │   ├── audio.ts             # Lecture audio, capture WAV, détection micro/Bluetooth, visèmes
    │   ├── liveVoiceClient.ts   # Client WebSocket audio bidirectionnel temps réel (/live)
    │   └── userPreferences.ts   # Préférences visuelles (humain/animé) & genres Divertissement
    └── components/
        ├── FeedScreen.tsx       # Flux & Écoute + Micro-podcast
        ├── StoriesStrip.tsx     # Stories vocales rapides
        ├── VideoCoursesScreen.tsx # Cours courts verrouillés + méthode 3 étapes + Divertissement
        ├── CoachScreen.tsx      # Chat IA bilingue EN/FR + Plan d'action
        ├── ReadingScreen.tsx    # Lecture à voix haute selon les hobbies
        ├── ToeflScreen.tsx      # Parcours TOEFL Studio indépendant (min. 1h/jour)
        ├── ExamScreen.tsx       # Examen du Boss CEFR (4 compétences, anti-triche)
        ├── ProctorGuard.tsx     # Détection changement d'onglet pendant l'examen
        ├── CallScreen.tsx       # Appel Coach Live (audio/vidéo) + quotas + appel pairs
        ├── CoachAvatar.tsx      # Rendu canvas 2D/3D/MetaHuman sur images pré-générées
        ├── CoachCartoon2D.tsx   # Rendu 2D animé léger
        ├── ChatScreen.tsx       # Messagerie directe & groupes avec correction native
        ├── ArenaScreen.tsx      # Battles, pitchs 60s et concours à la demande
        ├── ProfileScreen.tsx    # Photo, hobbies privés, préférences coach & divertissement
        ├── OnboardingScreen.tsx # Test vocal initial A1–C2 (30 secondes)
        ├── AccentSelectorModal.tsx # Choix d'accent (US/UK/AU/NG) dès B1+
        ├── MemberProfileModal.tsx  # Fiche publique (hobbies visibles uniquement ici)
        └── AdminScreen.tsx      # Console Super Admin (quotas, coachs, journaux d'audit)
```

### Architecture polymorphique des 6 Coachs IA (A1 → C2)

Chaque utilisateur est lié à **un coach personnel** qui hérite d'un archétype CEFR fixe :

| Niveau | Coach (Boss) | Personnalité par défaut | Objectif pédagogique |
| :--- | :--- | :--- | :--- |
| **A1** | Maya · Guide A1 | Bienveillante & Posée | Phrases très courtes, présent simple, aide FR généreuse |
| **A2** | Maya · Mentor A2 | Dynamique & Sociale | Passé simple, routines, voyages, corrections douces |
| **B1** | Liam · Coach B1 | Dynamique & Sociale | Conversation naturelle, phrasal verbs, argumentation |
| **B2** | Elena · Stratège B2 | Socratique & Rigoureuse | Nuances, collocations, précision syntaxique |
| **C1** | Marcus · Directeur C1 | Business & Stratégique | Registre professionnel, implicite, persuasion |
| **C2** | Victoria · Maître C2 | Socratique & Rigoureuse | Rhétorique, humour subtil, précision quasi native |

### Schéma de base de données (15 tables)

1. `level_ai_archetypes` : les 6 archétypes A1 → C2.
2. `users` : profil, niveau verrouillé, XP, compétences (L/S/R/W), quotas vidéo/audio, accent préféré.
3. `user_coaches` : coach personnel assigné à chaque utilisateur (+ override Super Admin).
4. `direct_messages` : messagerie directe entre apprenants (texte + vocal + traduction + correction native).
5. `chat_groups`, `group_members`, `group_messages` : groupes de pratique.
6. `exam_attempts` : historique des examens du Boss (4 épreuves + verdict).
7. `exercise_attempts` : tentatives notées (cours vidéo, TOEFL, lecture).
8. `toefl_plans` : plan quotidien indépendant du niveau CEFR.
9. `battles`, `battle_entries` : défis, pitchs et concours communautaires.
10. `call_recordings` : journal des consentements mutuels d'enregistrement.
11. `notifications` : alertes utilisateur.
12. `audit_logs` : traçabilité complète des actions (horodatée à la milliseconde).

### Flux de sécurité essentiel

```text
[Navigateur React]  ──(HTTP / WebSocket)──▶  [Serveur Backend]  ──(Clé API secrète)──▶  [Gemini / HeyGen / YouTube]
```

**Règle d'or** : aucune clé API privée (`GEMINI_API_KEY`, `HEYGEN_API_KEY`, etc.) ne doit jamais être placée dans le code React côté navigateur.

---

## 3. Quel Stack Choisir pour Apprendre & Reconstruire Manuellement ?

### Verdict honnête : **React.js + Python (FastAPI) + PostgreSQL** est le meilleur choix pour apprendre !

| Critère | React.js + Python (FastAPI) ⭐ Recommandé | React.js + Node.js (Express/TS) |
| :--- | :--- | :--- |
| **Progression personnelle** | Excellente : Python est roi pour l'IA, l'audio, les LLM et les APIs | Excellente : un seul langage (JS/TS) front & back |
| **Écosystème IA / Audio** | Natif (`google-genai`, `faster-whisper`, `pydantic`, `numpy`) | Bon (`@google/genai`, `ws`) |
| **Clarté du code backend** | Très lisible avec FastAPI + validation automatique Pydantic | Flexible mais demande plus de discipline |
| **Documentation auto** | Swagger `/docs` généré automatiquement dès la 1ère route | À configurer manuellement |
| **Hébergement** | Facile (Railway, Render, Fly.io, Cloud Run) | Très facile (Render, Fly.io, Cloud Run) |

### Structure cible recommandée pour votre projet manuel

```text
BoostVoice-manual/
├── backend/                     # Python + FastAPI
│   ├── app/
│   │   ├── main.py              # Point d'entrée FastAPI + CORS + routes WebSocket
│   │   ├── config.py            # Variables d'environnement (.env)
│   │   ├── database.py          # Connexion PostgreSQL (ou SQLite en local)
│   │   ├── models.py            # Tables SQLAlchemy
│   │   ├── schemas.py           # Validation Pydantic
│   │   ├── coaches.py           # Classes polymorphiques BaseLevelAI -> A1..C2
│   │   ├── auth.py              # JWT / hachage mot de passe (bcrypt)
│   │   ├── routers/
│   │   │   ├── auth.py
│   │   │   ├── coach.py
│   │   │   ├── courses.py
│   │   │   ├── exams.py
│   │   │   ├── chat.py
│   │   │   └── avatar.py        # Intégration future HeyGen / Simli / Tavus
│   │   └── services/
│   │       ├── gemini_service.py
│   │       ├── youtube_service.py
│   │       └── avatar_service.py
│   ├── requirements.txt
│   └── .env.example
└── frontend/                    # React.js + Vite + Tailwind CSS
    ├── src/
    │   ├── api/client.ts        # Fonctions fetch() vers FastAPI
    │   ├── pages/               # 1 page = 1 écran de la maquette HTML/CSS
    │   ├── components/          # Boutons, cartes, lecteur vidéo, audio
    │   └── main.tsx
    └── package.json
```

---

## 4. Guide Pas à Pas pour Construire BoostVoice Manuellement

### Étape 1 — Créer le backend Python (FastAPI)

```bash
mkdir -p BoostVoice-manual/backend/app
cd BoostVoice-manual/backend
python3 -m venv .venv
source .venv/bin/activate   # Windows: .venv\Scripts\activate
pip install fastapi uvicorn sqlalchemy pydantic python-dotenv google-genai websockets httpx python-jose passlib[bcrypt]
pip freeze > requirements.txt
```

Exemple minimal `app/main.py` :

```python
from fastapi import FastAPI
from fastapi.middleware.cors import CORSMiddleware

app = FastAPI(title="BoostVoice API")

app.add_middleware(
    CORSMiddleware,
    allow_origins=["http://localhost:5173"],
    allow_credentials=True,
    allow_methods=["*"],
    allow_headers=["*"],
)

@app.get("/api/health")
def health():
    return {"ok": True}
```

Lancer le backend :

```bash
uvicorn app.main:app --reload --port 8000
```

Ouvrez `http://localhost:8000/docs` pour tester vos routes dans l'interface interactive automatique.

### Étape 2 — Modéliser la base de données (SQLite en dev → PostgreSQL en prod)

Commencez avec SQLite (`sqlite:///./BoostVoice.db`) pour apprendre sans friction, puis changez une seule variable d'environnement (`DATABASE_URL=postgresql://...`) avec **Supabase** ou **Neon** pour passer en production durable avec **Alembic** pour les migrations.

### Étape 3 — Implémenter les 6 Coachs IA polymorphiques (`app/coaches.py`)

```python
from abc import ABC, abstractmethod

class BaseLevelAI(ABC):
    level: str
    boss_name: str

    @abstractmethod
    def pedagogy(self) -> str: ...

    def build_prompt(self, interests: list[str], role_model_style: str = "") -> str:
        parts = [
            f"You are {self.boss_name}, a BoostVoice coach for CEFR {self.level}.",
            f"Rules: {self.pedagogy()}",
        ]
        if interests:
            parts.append(f"Learner interests: {', '.join(interests)}.")
        if role_model_style:
            parts.append(f"Communication style inspiration: {role_model_style}.")
        return "\n".join(parts)

class A2LevelAI(BaseLevelAI):
    level = "A2"
    boss_name = "Maya · Mentor A2"
    def pedagogy(self) -> str:
        return "Short connected sentences, past simple practice, gentle French tips."
```

### Étape 4 — Créer le frontend React.js (Vite + Tailwind CSS)

```bash
cd ..
npm create vite@latest frontend -- --template react-ts
cd frontend
npm install lucide-react
npm install tailwindcss @tailwindcss/vite
npm run dev
```

Reconstruisez ensuite **écran par écran** en vous appuyant sur `public/maquette-base/index.html` :
1. Shell (Sidebar + Topbar + Mode Clair/Sombre).
2. Authentification réelle (Inscription / Connexion JWT).
3. Test vocal initial (calibrage A1–C2).
4. **Cours courts verrouillés sur le niveau** + méthode 3 étapes (Écouter → Comprendre & répéter → Dire avec ses mots en alternant micro / écrit).
5. **Coach IA écrit + audio** (API REST simple avant de passer au WebSocket !).
6. **Appel audio temps réel** via WebSocket (`FastAPI @app.websocket("/live")`).
7. Messagerie directe, groupes, examens, TOEFL Studio et console Admin.

### Étape 5 — Brancher Gemini côté serveur (`app/services/gemini_service.py`)

Gardez toujours la clé `GEMINI_API_KEY` dans `backend/.env` (jamais committée sur Git !) :

```env
GEMINI_API_KEY=votre_cle_secrete
DATABASE_URL=sqlite:///./BoostVoice.db
JWT_SECRET=une_chaine_aleatoire_longue
```

### Étape 6 — Intégrer YouTube (cours verrouillés + divertissement)

- **Cours par niveau** : maintenez une liste **curée et vérifiée manuellement** (embeddable, courte durée 2–18 min, strictement taguée `A1`, `A2`, `B1`, `B2`, `C1`, `C2`) afin qu'un `A1` ne tombe jamais sur du contenu `A2`.
- **Divertissement dynamique** : utilisez **YouTube Data API v3** côté backend (avec cache de 10–30 minutes pour économiser le quota quotidien gratuit de 10 000 unités).

### Étape 7 — Audio moderne dans le navigateur

Remplacez progressivement `ScriptProcessorNode` (ancien API navigateur exécuté sur le thread principal) par **`AudioWorklet`** (thread audio dédié → zéro coupure et meilleure stabilité sur casques Bluetooth).

### Étape 8 — Déploiement durable

- **Frontend** : Vercel, Netlify ou Cloudflare Pages.
- **Backend FastAPI** : Railway, Render, Fly.io ou Google Cloud Run.
- **Base de données** : PostgreSQL hébergé (Supabase / Neon / Cloud SQL).

---

## 5. Limites Actuelles du Prototype & Comment les Dépasser

Soyons 100 % transparents sur ce que le prototype actuel **ne fait pas** et comment chaque limite se résout dans un vrai produit.

| Limite actuelle | Pourquoi ? | Solution professionnelle à intégrer |
| :--- | :--- | :--- |
| **Avatar vidéo = images fixes animées** (pas de vraie vidéo humaine temps réel) | Générer un visage fluide en 30fps exige des GPU dédiés | API d'avatar temps réel (**HeyGen Interactive Avatar / LiveAvatar**, **Simli**, ou **Tavus**) |
| **Appels entre apprenants non WebRTC** | Pas de serveur relais audio/vidéo P2P/SFU | **LiveKit**, **Daily.co** ou **Agora** (WebRTC + serveurs TURN) |
| **SQLite local** (peut être réinitialisé au redémarrage d'un conteneur publié) | Système de fichiers éphémère en cloud | **PostgreSQL hébergé** (Supabase / Neon) ou **Firebase Firestore** |
| **Pas de vraie authentification sécurisée** (sélecteur de compte de démo) | Mode démonstration rapide | **JWT + bcrypt** en FastAPI, ou **Firebase Auth / Supabase Auth / Clerk** |
| **Voix limitées & latence réseau** | Voix pré-construites Gemini Live + saut proxy serveur | Voix spécialisées (**ElevenLabs** / **Cartesia**) ou routage WebRTC temps réel |
| **Rôle model = pas de clonage de célébrités** | Droits à l'image / voix + garde-fous IA | Modéliser uniquement le **style, ton, rythme et vocabulaire** dès **B1+** |

---

## 6. Guide d'Intégration des APIs Payantes d'Avatar Vidéo (HeyGen, Simli, Tavus)

> ⚠️ **Stratégie coût** : ne branchez ces APIs qu'après avoir validé que vos utilisateurs restent et paient. Comme elles sont facturées **à la minute de streaming vidéo**, **gardez impérativement des quotas stricts côté serveur** (ex. 5 min/semaine gratuit, puis abonnement).

### Comparatif rapide

| Service | Points forts | Cas d'usage idéal | Facturation typique |
| :--- | :--- | :--- | :--- |
| **HeyGen (Interactive Avatar / LiveAvatar)** | Très réaliste, SDK WebRTC officiel, large choix d'avatars | Coaching vidéo premium avec visage humain naturel | Crédits / minute de session active |
| **Simli** | Très faible latence, conçu pour recevoir un flux audio PCM (idéal avec Gemini Live / ElevenLabs) | Coach vocal temps réel où le son vient de **votre** IA | À la minute de rendu vidéo |
| **Tavus (CVI)** | Conversation vidéo très expressive et personnalisable | Scénarios d'entretien, examens oraux immersifs | À la minute / forfait mensuel |

### Architecture sécurisée (identique pour les 3 services)

```text
1. [React] clique sur "Appeler mon coach vidéo"
        │
        ▼
2. [React] ──POST /api/avatar/session──▶ [FastAPI]
        │                                    ├─ Vérifie l'authentification (JWT)
        │                                    ├─ Vérifie le QUOTA vidéo restant en BDD
        │                                    ├─ Déduit/réserve la session en BDD
        │                                    ├─ Appelle l'API HeyGen/Simli/Tavus avec la CLÉ SECRÈTE
        │                                    └─ Retourne un TOKEN TEMPORAIRE au navigateur
        ▼
3. [React] ouvre le flux vidéo WebRTC directement avec HeyGen/Simli/Tavus via ce token
        │
        ▼
4. À chaque tour de parole :
   - Audio utilisateur ──▶ Transcription / Gemini Live ──▶ Réponse texte/audio
   - L'avatar lit le texte/audio avec mouvements de lèvres & micro-expressions fluides !
        │
        ▼
5. Fin d'appel : [React] ou webhook serveur ferme la session et enregistre la durée réelle.
```

### Exemple concret d'intégration backend FastAPI (`app/routers/avatar.py`)

```python
import os
import httpx
from fastapi import APIRouter, HTTPException, Depends

router = APIRouter(prefix="/api/avatar", tags=["avatar"])

@router.post("/session")
async def create_avatar_session(user_id: str):
    # 1. Vérifier le quota vidéo en base de données (obligatoire avant de payer la minute !)
    # if user.video_minutes_remaining <= 0:
    #     raise HTTPException(status_code=403, detail="Quota vidéo épuisé.")

    provider = os.getenv("AVATAR_PROVIDER", "none")

    if provider == "heygen":
        api_key = os.getenv("HEYGEN_API_KEY")
        if not api_key:
            raise HTTPException(status_code=500, detail="HEYGEN_API_KEY manquante")
        # Appelez l'endpoint officiel de création de token éphémère HeyGen
        # puis retournez UNIQUEMENT le token temporaire (jamais la clé API !)
        async with httpx.AsyncClient(timeout=15.0) as client:
            resp = await client.post(
                "https://api.heygen.com/v1/streaming.create_token",
                headers={"x-api-key": api_key},
            )
            resp.raise_for_status()
            return {"provider": "heygen", "token": resp.json()["data"]["token"]}

    if provider == "simli":
        api_key = os.getenv("SIMLI_API_KEY")
        if not api_key:
            raise HTTPException(status_code=500, detail="SIMLI_API_KEY manquante")
        # Retourner une session/token éphémère Simli et envoyer le flux PCM 16kHz depuis le client
        return {"provider": "simli", "status": "configure_simli_endpoint"}

    if provider == "tavus":
        api_key = os.getenv("TAVUS_API_KEY")
        if not api_key:
            raise HTTPException(status_code=500, detail="TAVUS_API_KEY manquante")
        # Créer une conversation CVI côté serveur et retourner l'URL WebRTC de session
        return {"provider": "tavus", "status": "configure_tavus_endpoint"}

    # Mode gratuit par défaut : avatar léger intégré (images animées / 2D)
    return {"provider": "local_canvas"}
```

> **Note importante** : avant d'écrire le code final pour HeyGen, Simli ou Tavus, consultez toujours la documentation officielle à jour du fournisseur choisi (les URLs d'API et noms de SDK évoluent régulièrement).

### Bonnes pratiques indispensables avant de brancher une API vidéo payante

1. **Toujours imposer une durée maximale par session** (ex. `max_duration = 180` secondes) pour éviter qu'un onglet oublié brûle votre budget.
2. **Ne jamais exposer `HEYGEN_API_KEY` / `SIMLI_API_KEY` / `TAVUS_API_KEY` côté React**.
3. **Prévoir un fallback automatique** : si le quota est épuisé ou si l'API externe échoue, basculer automatiquement sur le **mode audio pur** (qui reste 10x moins cher et suffisant pour apprendre).
4. **Garder l'avatar vidéo comme option Premium** (abonnement payant couvrant le coût/minute + marge).

---

## 7. Intégration de Vrais Appels Humains (WebRTC via LiveKit)

Pour permettre à deux vrais apprenants (ex. Daniel en A2 et Sophia en C1) de se parler en audio/vidéo depuis deux téléphones différents :

1. Créer un projet sur **LiveKit Cloud** (ou auto-héberger LiveKit).
2. Côté **FastAPI**, générer un **JWT de salle** (`livekit-api`) autorisant uniquement `user_id` à rejoindre `room_id`.
3. Côté **React**, utiliser `@livekit/components-react` pour afficher la caméra, le micro et le bouton raccrocher.
4. Optionnel : ajouter un **agent IA discret** dans la salle (LiveKit Agents en Python) si la case *"Intégrer le Coach IA"* est cochée !

---

## 8. Concevoir la Fonction « Rôle Model » (Recommandée dès B1+)

- **Pourquoi B1+ et pas A2 ?** En A2, l'apprenant consolide encore le passé simple et les sons de base ; essayer d'imiter un orateur natif rapide risque de le décourager. En **A2**, proposez plutôt un **thème/objectif** (quotidien, voyage, tech, sport). En **B1+**, au même moment que le choix d'accent (US/UK/AU/NG), proposez un **style de rôle model**.
- **Ce qui est faisable & légal** : définir un **archétype de style** (ex. *Présentateur tech clair et dynamique*, *Oratrice business calme et structurée*, *Coach sportif motivant*, *Conteuse chaleureuse*), avec vocabulaire cible, rythme de phrase et expressions idiomatiques ajoutés au `system_prompt`.
- **Ce qu'il faut éviter** : cloner la vraie voix ou le visage d'une célébrité sans autorisation écrite (risques juridiques et blocages des APIs).

---

## 9. Feuille de Route Conseillée (Apprendre sans s'épuiser)

1. **V1 (MVP rentable — 100 % gratuit ou très bas coût)**
   - React + FastAPI + PostgreSQL + Auth JWT.
   - Test vocal initial + Cours courts verrouillés par niveau + Méthode 3 étapes.
   - Coach IA **audio en direct** (sans avatar vidéo coûteux).
2. **V2 (Rétention & Social)**
   - Vrais appels humains via **LiveKit**.
   - Choix du **style de rôle model dès B1+**.
   - Divertissement filtré par goût avec résumé oral/écrit.
3. **V3 (Offre Premium payante)**
   - Intégration **HeyGen / Simli / Tavus** derrière des quotas payants stricts.
   - Suivi détaillé de progression & certification TOEFL dédiée.

---

Bon apprentissage et belle construction de BoostVoice ! 🚀
