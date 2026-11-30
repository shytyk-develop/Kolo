# Kolo

Kolo is a browser-based video calling application for two people. You can create a room, share a link and start a call without creating an account or installing anything.

The application uses WebRTC for video and audio communication. All media is encrypted directly in the browser using an additional end-to-end encryption layer. The encryption key is generated locally and shared through the invitation link.

<p align="center">
  <img src="screens/01-home.png" alt="Home" width="24%">
  <img src="screens/02-new-meeting.png" alt="New meeting" width="24%">
  <img src="screens/05-room-ready.png" alt="Room ready" width="24%">
  <img src="screens/09-call.png" alt="Call" width="24%">
</p>

<details>
<summary>More screenshots</summary>
<br>
<p align="center">
  <img src="screens/04-settings.png" alt="Settings" width="32%">
  <img src="screens/11-call-controls.png" alt="Call controls" width="32%">
  <img src="screens/13-call-ended.png" alt="Call ended" width="32%">
</p>
<p align="center">
  <img src="screens/14-mobile-home.png" alt="Mobile home" width="18%">
  <img src="screens/15-mobile-new-meeting.png" alt="Mobile new meeting" width="18%">
  <img src="screens/16-mobile-room-ready.png" alt="Mobile room ready" width="18%">
  <img src="screens/17-mobile-call.png" alt="Mobile call" width="18%">
</p>
</details>

## Features

- Create a room with one click.
- Invite someone using a link or a short room code.
- One-on-one video and audio calls using WebRTC.
- End-to-end encryption for audio, video and signaling.
- A ten-digit safety code to verify the connection.
- Automatic reconnection when the network changes or drops.
- Waiting room with manual participant approval.
- Optional Telegram bot for sending invitations.
- Local contact history stored in the browser.

## How it works

The frontend is built with Next.js, while the backend uses FastAPI.

When a user creates a room, the browser generates a random 256-bit encryption key. The key is stored in the URL fragment (`#`), which is never included in HTTP requests. When another person opens the invitation link, their browser reads the same key.

The backend handles room creation, participant management and signaling. Signaling is the process through which two browsers exchange the information needed to establish a WebRTC connection. This communication happens over WebSockets and is encrypted before reaching the server.

After the connection is established, audio and video travel directly between the browsers. If a direct connection is not possible, the traffic goes through a TURN relay. The media remains encrypted in both cases.

The backend uses PostgreSQL to store rooms and Redis to track active participants.

### Architecture

```mermaid
flowchart LR
    A["Browser A"] -->|"HTTPS"| V["Next.js on Vercel"]
    B["Browser B"] -->|"HTTPS"| V

    V -->|"API proxy"| API["FastAPI Backend"]

    A <-->|"Encrypted signaling · WebSocket"| API
    B <-->|"Encrypted signaling · WebSocket"| API

    API --- PG[("PostgreSQL<br/>Rooms")]
    API --- R[("Redis<br/>Active participants")]

    A <-->|"Encrypted audio and video<br/>WebRTC / TURN"| B
```

## Security

Encryption is handled on the client side. The backend never receives the room encryption key and cannot access the actual audio or video content.

Kolo uses AES-GCM to encrypt individual audio and video frames through WebRTC Insertable Streams. This adds another encryption layer on top of WebRTC's built-in encryption.

Signaling messages are also encrypted. The backend only forwards them between participants.

Each call has a ten-digit safety code generated from the cryptographic keys used by both browsers. Both participants should see the same code. They can compare it during the call to check that nobody has intercepted the connection.

There are situations where a participant joins without the original encryption key, for example, by entering a room code manually or joining through a Telegram invitation. In this case, Kolo does not establish an encrypted call automatically. The user must explicitly confirm that they want to continue, and the interface indicates that end-to-end encryption is not active.

Other security measures include:

- Short-lived join tickets.
- Rate limits for room creation and lookup.
- Strict CORS configuration.
- Content Security Policy with nonces.
- No third-party scripts.
- Temporary TURN credentials.

End-to-end encryption does not hide all connection metadata. Network observers can still see that a call is happening, its duration and the amount of transferred data. Participants can also see each other's IP addresses unless the connection uses a TURN relay through the IP-hiding option.

The client-side encryption implementation is in `frontend/src/lib/e2ee.ts`. It uses the native Web Crypto API and has no external dependencies.

## Security lab and testing

I also built a separate environment to test Kolo against different network attacks and connection failures.

The lab runs two browsers in isolated Docker networks. Their traffic passes through a router controlled by an attacker. This makes it possible to intercept traffic, modify signaling messages, attempt to guess room codes and simulate different network conditions.

The tests cover:

- Network traffic interception.
- TLS interception attempts.
- Signaling message modification.
- Room code guessing.
- Packet loss and unstable connections.
- Networks restricted to TCP port 443.
- IP address changes during an active call.

The goal is to check whether encryption remains intact and whether the application can recover from network interruptions without exposing the connection.

The project also includes automated tests for backend endpoints, signaling, rate limits, join tickets and client-side cryptography. Playwright is used to test real browser calls with simulated cameras.

## Project structure

```text
kolo/
├── frontend/   # Next.js application, WebRTC and encryption
├── backend/    # FastAPI, rooms and signaling
├── notify/     # Telegram bot
├── infra/      # Docker configuration
├── lab/        # Isolated security testing environment
├── sdk/        # Python client
└── tools/      # Helper scripts
```

## Tech stack

| Area | Technologies |
|---|---|
| Frontend | Next.js 16, React 19, TypeScript |
| Communication | WebRTC, WebSockets |
| Cryptography | Web Crypto API, AES-GCM, Insertable Streams |
| Backend | Python 3.12, FastAPI, PyJWT |
| Database | PostgreSQL, Redis |
| Notifications | aiogram |
| Infrastructure | Docker, Docker Compose |
| Testing | pytest, Node.js Test Runner, Playwright |
| Security testing | mitmproxy, tcpdump, coturn |
| Hosting | Vercel, Docker |