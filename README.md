# Spark

Private cloud storage on a machine you own. Spark runs on a spare laptop, an old PC or a home
server, and gives you one place for your files and media that every one of your devices can reach,
instead of copies scattered across phones, laptops and drives.

Live site: https://spark-landing-page-dusky.vercel.app (sign-in is limited to IIT Jodhpur Google
accounts, see [Sign-in](#sign-in)).

## Who it is for

- People who switch between several devices and want one central place for what they store
- Anyone with an old device sitting unused that could be a storage and media server
- Anyone who wants their files kept on hardware they control, not on a third party's cloud

## What is in it

A Next.js app is the front door. It talks to three small Node.js services, each in its own Docker
container.

```mermaid
flowchart LR
  U[Browser] --> A[Spark app<br/>Next.js, port 3000]
  A -->|Google sign-in| G[Google]
  A --> S[storage-service<br/>4001]
  A --> M[media-service<br/>4002]
  A --> D[admin-service<br/>4003]
  S --> F[(cloud files)]
  M --> V[(movies, photos, shorts)]
  D --> K[Docker on the host]
  A -.->|chat box| O[Ollama, optional]
  A -.->|contact form| E[Gmail SMTP]
```

| Part | Does |
|---|---|
| Spark app (`app/`) | The dashboard and the pages for cloud, media, admin, devices, analytics and settings |
| `storage-service` | Upload, download, preview, folders, favourites, recent files and a trash you can restore from |
| `media-service` | Streams video, photos and shorts, with seeking |
| `admin-service` | Lists, starts and stops Docker containers and reads their stats |
| Chat box | Answers questions about Spark using a model running on your own Ollama |
| Contact form | Sends a message to your Gmail through an app password |

The devices, analytics and network pages expect Prometheus, Grafana and Nginx Proxy Manager to be
running separately. They are not part of this repo's compose file.

## Run it

You need Node.js 20 or newer and Docker.

```bash
# the three services
docker compose -f server/docker-compose.yml up --build

# the app, in another terminal
cp .env.example .env.local     # then fill it in, see below
npm install
npm run dev
```

Open http://localhost:3000. Files are stored under `server/data/`.

### Environment variables

| Name | What for |
|---|---|
| `GOOGLE_CLIENT_ID`, `GOOGLE_CLIENT_SECRET` | Google OAuth credentials for sign-in |
| `NEXTAUTH_SECRET` | Random string that signs sessions, for example `openssl rand -base64 32` |
| `NEXTAUTH_URL` | The address the app is served from, for example `http://localhost:3000` |
| `NEXT_PUBLIC_MEDIA_API_URL`, `NEXT_PUBLIC_ADMIN_API_URL` | Where the browser finds the media and admin services. Optional: it defaults to this host on ports 4002 and 4003 |
| `GMAIL_USER`, `GMAIL_APP_PASSWORD`, `GMAIL_RECEIVER_EMAIL` | Contact form. The receiver defaults to `GMAIL_USER` |
| `OLLAMA_URL` | Chat box. Defaults to `http://localhost:11434` |

### Sign-in

Sign-in is Google only, and the code accepts only `@iitj.ac.in` addresses. To use Spark on your
own server, change the check in `lib/authOptions.ts` to your own domain or a list of emails.

## Limits

Read this before putting it on a network you do not fully trust.

- The three services have no sign-in of their own. The app asks you to log in, but anyone who can
  reach ports 4001 to 4003 directly can read, upload and delete files.
- `admin-service` can start and stop any container because it mounts the Docker socket. Keep it on a
  private network.
- Files are stored as they are on disk. Nothing is encrypted by Spark.
- There is no audit log.

For those reasons it suits a home or small private network today. It is not ready for sensitive
or regulated data. Putting the services behind the app's login and adding encryption are the
next steps.

## Deployment

The app deploys to Vercel from `main`. The services need to run on your own machine, so a
deployment on Vercel alone shows the interface without a working backend.
