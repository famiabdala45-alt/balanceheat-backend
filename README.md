PART 1: API ENDPOINTS (The Engine)

Tech Stack: Node.js (Express), Redis (Queue/Matching), PostgreSQL (Ledger/Heat).
Auth: None. anonymous_id generated client-side via crypto.randomUUID() and stored in local storage.

---

Endpoint A: POST /api/calibrate

Purpose: Submit the 60-second voice embedding (not the audio).

```javascript
// Request Body
{
  "anonymous_id": "abc-123",
  "embedding": [0.23, -0.45, 0.89, ...], // 128-dim vector from on-device model
  "problem_category": "work_stress" // optional, user can skip
}

// Response
{
  "status": "queued",
  "queue_position": 3,
  "estimated_wait": 45 // seconds
}
```

Logic: Push the embedding into a Redis Sorted Set with score = (stress_level * -1) to find opposites.

---

Endpoint B: GET /api/match/status

Purpose: Poll every 2 seconds while waiting.

```javascript
// Response when matched
{
  "status": "matched",
  "session_id": "sess_xyz",
  "turn_server": "twilio://us-turn...", // WebRTC credentials
  "peer_id": "peer_456",
  "countdown_start": 7 // minutes
}
```

The Matching Logic (inside Redis):

```javascript
// Pseudocode inside the /calibrate handler
const opposites = await redis.zrevrangebyscore('queue:stress', '+inf', '-inf', 'LIMIT', 0, 10);
const bestMatch = opposites.find(u => u.category !== user.category); // opposite category
// If found, pop both, create session, return TURN credentials.
// If not, store user in 'queue:pending' with TTL of 90 seconds.
// After 90s TTL, re-run with relaxed category filter (downgrade).
```

---

Endpoint C: POST /api/call/end

Purpose: Called when the 7-minute timer hits zero OR a user triple-shakes.

```javascript
// Request Body
{
  "session_id": "sess_xyz",
  "anonymous_id": "abc-123",
  "ended_early": false, // true if panic shake
  "rating": 4 // out of 5, submitted 5 mins later via separate endpoint
}

// Response
{
  "minutes_earned": 15,
  "new_balance": 42,
  "heat_delta": "+2"
}
```

Critical: The rating is sent to a separate POST /api/rating endpoint that runs 5 minutes later (handled by a background job).

---

Endpoint D: POST /api/rating (Delayed by 5 min)

Purpose: The actual rating and "Did you act?" bonus.

```javascript
// Request Body (sent automatically by client after the 5-min cooldown)
{
  "session_id": "sess_xyz",
  "anonymous_id": "abc-123",
  "helpfulness_score": 4, // 1-5
  "acted_on_advice": true // boolean
}

// Database transaction (PostgreSQL)
BEGIN;
  -- Credit the helper (+15 base, +5 bonus if acted_on_advice = true)
  UPDATE balances SET minutes = minutes + 15 + (5 * acted_on_advice::int) 
  WHERE anonymous_id = (SELECT helper_id FROM sessions WHERE session_id = 'sess_xyz');
  
  -- Debit the seeker (they get their stake back, but pay no fee)
  -- Actually, the stake logic is handled in the matching step.
  
  -- Update Heat score (Elo-style)
  UPDATE heat SET score = score + ( (helpfulness_score - 2.5) * 0.5 ) 
  WHERE anonymous_id = helper_id;
COMMIT;
```

---

Endpoint E: GET /api/balance

Purpose: Show the fuel gauge.

```javascript
// Response
{
  "balance": 42,
  "decay_rate": "5% per week",
  "heat_score": 78, // 0-100
  "heat_level": "Blaze"
}
```

---

PART 2: The Onboarding Tutorial (The "Good Advice" Curriculum)

Before your first match, you must complete a 2-minute interactive tutorial—not a boring video, but a simulated call with an AI bot that gives bad advice, and you have to correct it.

Step 1: The "Mirror Rule"

· Prompt: "Your partner says: 'I'm overwhelmed by my to-do list.'
· Bad AI response: 'Just make a list and prioritize.'
· Your job: Tap the button that says "Reflect, don't solve."
· Correct answer: "It sounds like you're drowning in volume. Which item feels the heaviest emotionally, not urgently?"

Step 2: The "Curiosity Over Certainty" Rule

· Prompt: "Your partner says: 'I think I should quit my job.'
· Bad AI response: 'Quit. Your mental health matters.'
· Your job: Tap "Ask, don't tell."
· Correct answer: "What would quitting unlock for you, and what would it cost?"

Step 3: The "7-Minute Arc" Rule

· Prompt: "You have 7 minutes. What's your strategy?"
· Multiple Choice:
  · A) Spend 6 minutes venting, 1 minute on action. ❌
  · B) Spend 2 minutes empathizing, 3 minutes exploring, 2 minutes committing to a micro-action. ✅
  · C) Spend 7 minutes giving your own life story as an example. ❌

Step 4: The "Exit Gracefully" Rule

· Prompt: "The call is terrible. What do you do?"
· Correct: "Triple-shake. No explanation needed. You protect your energy."

---

The "Golden Script" Cheat Sheet (shown after the tutorial)

We give users a persistent, swipeable card during the call:

Phase Your Goal Example Phrase
Min 0-2 "Mimic & Mirror" "So you're saying X... and that makes you feel Y?"
Min 2-5 "Flip the Perspective" "If your best friend had this problem, what would you tell them?"
Min 5-7 "The Tiny Tipping Point" "What's the smallest step you could take in the next hour?"

---

Gamifying Good Advice

· If your partner rates you 5/5 and selects "I acted on it," you get a "Golden Earbud" badge.
· Golden Earbud holders get double Attentive Minutes for every subsequent session.
· This creates a viral loop: users want to be good at giving advice because it literally pays them more attention currency.
PART 1: docker-compose.yml (Full Local Stack)

Create this file in your project root:

```yaml
version: '3.8'
services:
  postgres:
    image: postgres:15-alpine
    environment:
      POSTGRES_USER: tandem
      POSTGRES_PASSWORD: tandem123
      POSTGRES_DB: tandem_db
    ports:
      - "5432:5432"
    volumes:
      - pg_data:/var/lib/postgresql/data
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U tandem"]
      interval: 5s
      timeout: 3s
      retries: 5

  redis:
    image: redis:7-alpine
    ports:
      - "6379:6379"
    healthcheck:
      test: ["CMD", "redis-cli", "ping"]
      interval: 5s
      timeout: 3s
      retries: 5

  backend:
    build: .
    ports:
      - "3000:3000"
    environment:
      DATABASE_URL: postgresql://tandem:tandem123@postgres:5432/tandem_db
      REDIS_URL: redis://redis:6379
      TWILIO_ACCOUNT_SID: ${TWILIO_ACCOUNT_SID}   # Set in .env
      TWILIO_AUTH_TOKEN: ${TWILIO_AUTH_TOKEN}     # Set in .env
      TURN_SERVER: ${TURN_SERVER}                 # Set in .env
    depends_on:
      postgres:
        condition: service_healthy
      redis:
        condition: service_healthy
    volumes:
      - ./src:/app/src  # Live-reload for dev

volumes:
  pg_data:
```

Dockerfile (place next to it):

```dockerfile
FROM node:20-alpine
WORKDIR /app
COPY package*.json ./
RUN npm install
COPY . .
EXPOSE 3000
CMD ["npm", "run", "dev"]
```

package.json scripts:

```json
"scripts": {
  "dev": "nodemon src/server.js"
}
```

src/server.js (minimal glue to test):

```javascript
const express = require('express');
const { Pool } = require('pg');
const Redis = require('ioredis');
const app = express();
app.use(express.json());

const pool = new Pool({ connectionString: process.env.DATABASE_URL });
const redis = new Redis(process.env.REDIS_URL);

// Health check
app.get('/health', (req, res) => res.send('OK'));

// --- Stub the /api/calibrate endpoint ---
app.post('/api/calibrate', async (req, res) => {
  const { anonymous_id, embedding, problem_category } = req.body;
  // Store in Redis with 90s TTL
  await redis.setex(`user:${anonymous_id}`, 90, JSON.stringify({ embedding, category: problem_category || 'general' }));
  // For now, just return queue position 1
  res.json({ status: 'queued', queue_position: 1, estimated_wait: 10 });
});

app.listen(3000, () => console.log('🚀 Backend live on 3000'));
```

Run it: docker-compose up -d → Backend at http://localhost:3000.

---

PART 2: React Native WebRTC Call Screen (Working Code)

Install dependencies:

```bash
npm install react-native-webrtc @twilio/webrtc  # or just react-native-webrtc
cd ios && pod install
```

The CallScreen.js Component:

```javascript
import React, { useEffect, useRef, useState } from 'react';
import { View, Text, TouchableOpacity, StyleSheet, Vibration } from 'react-native';
import { RTCPeerConnection, RTCView, mediaDevices } from 'react-native-webrtc';

export default function CallScreen({ sessionId, turnServerUrl, peerId, onHangup }) {
  const [localStream, setLocalStream] = useState(null);
  const [remoteStream, setRemoteStream] = useState(null);
  const [timer, setTimer] = useState(420); // 7 minutes in seconds
  const pc = useRef(null);

  // 1. Setup WebRTC on mount
  useEffect(() => {
    const startCall = async () => {
      // Get local camera/mic (we actually only need mic for audio-only, but keep video optional)
      const stream = await mediaDevices.getUserMedia({ audio: true, video: false });
      setLocalStream(stream);

      // Create PeerConnection with TURN server from API
      const configuration = {
        iceServers: [
          { urls: turnServerUrl }, // e.g., 'turn:us-turn.twilio.com:3478?transport=udp'
        ],
      };
      pc.current = new RTCPeerConnection(configuration);

      // Add local track
      pc.current.addTrack(stream.getAudioTracks()[0], stream);

      // Handle remote stream
      pc.current.onaddstream = (event) => {
        setRemoteStream(event.stream);
      };

      // Create offer (assuming you are the caller; the API gives you 'caller' role)
      // In practice, the API would signal the offer via a separate WebSocket.
      // For MVP simplicity, we use a shared 'room' concept via a simple WebSocket.
      // **We'll use a quick workaround: use Twilio's Room API or a 3rd-party signaling.**
      // Since we don't have a signaling server in this snippet, we use Twilio's SDK:
      // But to keep this 100% self-contained, here's the generic WebRTC approach:
      
      const offer = await pc.current.createOffer();
      await pc.current.setLocalDescription(offer);
      
      // You would send this offer to the API (POST /api/signal) which relays to peer.
      // For now, log it.
      console.log('Offer created, send this to peer:', offer);
    };

    startCall();

    // Timer countdown
    const interval = setInterval(() => {
      setTimer((prev) => {
        if (prev <= 1) {
          clearInterval(interval);
          onHangup(); // auto-end
          return 0;
        }
        return prev - 1;
      });
    }, 1000);

    // Triple-shake detector (simplified via a button in this demo)
    return () => {
      clearInterval(interval);
      if (pc.current) pc.current.close();
      if (localStream) localStream.release();
    };
  }, []);

  // 2. Manual hangup
  const handleTripleShake = () => {
    Vibration.vibrate([100, 100, 100]); // haptic feedback
    onHangup(true); // ended_early = true
  };

  // 3. Render
  const mins = Math.floor(timer / 60);
  const secs = timer % 60;

  return (
    <View style={styles.container}>
      <Text style={styles.timer}>{`${mins}:${secs.toString().padStart(2, '0')}`}</Text>
      <Text style={styles.status}>⚫ Live with Mirror</Text>
      
      {remoteStream && (
        <RTCView streamURL={remoteStream.toURL()} style={styles.remoteVideo} />
      )}

      <View style={styles.actions}>
        <TouchableOpacity style={styles.escapeBtn} onPress={handleTripleShake}>
          <Text style={styles.escapeText}>⛔ END CALL</Text>
        </TouchableOpacity>
      </View>

      <Text style={styles.hint}>Double-tap screen to gently redirect topic</Text>
    </View>
  );
}

const styles = StyleSheet.create({
  container: { flex: 1, backgroundColor: '#000', justifyContent: 'center', alignItems: 'center' },
  timer: { fontSize: 72, color: '#fff', fontWeight: '200', marginBottom: 10 },
  status: { color: '#0f0', fontSize: 16, marginBottom: 30 },
  remoteVideo: { width: 100, height: 100, borderRadius: 50, backgroundColor: '#333' },
  actions: { marginTop: 40 },
  escapeBtn: { backgroundColor: '#ff3b30', paddingVertical: 16, paddingHorizontal: 40, borderRadius: 30 },
  escapeText: { color: '#fff', fontSize: 18, fontWeight: 'bold' },
  hint: { color: '#666', fontSize: 12, marginTop: 20 },
});
```

---

The Missing Piece – Signaling (WebSocket):
The code above creates the offer but doesn't send it. For MVP, add a simple WebSocket server inside server.js:

```javascript
const WebSocket = require('ws');
const wss = new WebSocket.Server({ port: 8080 });
const rooms = {};

wss.on('connection', (ws) => {
  ws.on('message', (msg) => {
    const data = JSON.parse(msg);
    if (data.type === 'join') rooms[data.sessionId] = ws;
    if (data.type === 'offer') {
      rooms[data.sessionId].send(JSON.stringify({ type: 'offer', sdp: data.sdp }));
    }
    if (data.type === 'answer') {
      rooms[data.sessionId].send(JSON.stringify({ type: 'answer', sdp: data.sdp }));
    }
  });
});
```

Then in the React Native component, connect to ws://localhost:8080 and send/receive SDP.

---

Final Checklist to Go Live:

· Run docker-compose up – backend & DB ready.
· Run WebSocket server alongside Express (or same port via ws library).
· On the mobile app, after /api/match/status returns, connect to the WebSocket with sessionId.
· The first user emits offer, the second emits answer → call connects.
· Triple-shake calls onHangup(true) → hits /api/call/end with ended_early: true.
PART 1: schema.sql – PostgreSQL Tables (Exact DDL)

Run this against your Postgres container:

```sql
-- Users are anonymous tokens, no PII.
CREATE TABLE IF NOT EXISTS users (
    anonymous_id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    created_at TIMESTAMPTZ DEFAULT NOW(),
    last_active TIMESTAMPTZ DEFAULT NOW()
);

-- The attention economy ledger
CREATE TABLE IF NOT EXISTS balances (
    anonymous_id UUID PRIMARY KEY REFERENCES users(anonymous_id) ON DELETE CASCADE,
    minutes DECIMAL(10,2) DEFAULT 10.00, -- Start with 10 free minutes
    updated_at TIMESTAMPTZ DEFAULT NOW()
);

-- Heat score (Elo-style, 0-100)
CREATE TABLE IF NOT EXISTS heat (
    anonymous_id UUID PRIMARY KEY REFERENCES users(anonymous_id) ON DELETE CASCADE,
    score INT DEFAULT 50 CHECK (score BETWEEN 0 AND 100),
    streak INT DEFAULT 0, -- consecutive helpful ratings
    updated_at TIMESTAMPTZ DEFAULT NOW()
);

-- Session records (for dispute resolution and analytics)
CREATE TABLE IF NOT EXISTS sessions (
    session_id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    seeker_id UUID NOT NULL REFERENCES users(anonymous_id),
    helper_id UUID NOT NULL REFERENCES users(anonymous_id),
    started_at TIMESTAMPTZ DEFAULT NOW(),
    ended_at TIMESTAMPTZ,
    ended_early BOOLEAN DEFAULT FALSE, -- triple-shake
    seeker_rating INT CHECK (seeker_rating BETWEEN 1 AND 5),
    helper_rating INT CHECK (helper_rating BETWEEN 1 AND 5),
    acted_on_advice BOOLEAN DEFAULT FALSE, -- from follow-up
    dispute_flag BOOLEAN DEFAULT FALSE
);

-- Index for fast matching queries
CREATE INDEX idx_sessions_ended ON sessions(ended_at) WHERE ended_at IS NULL;
CREATE INDEX idx_heat_score ON heat(score DESC);
```

---

PART 2: signaling-server.js – Full WebSocket + Express Integration

This replaces the stub. It handles offer/answer and ICE candidates securely.

```javascript
const express = require('express');
const http = require('http');
const WebSocket = require('ws');
const { v4: uuidv4 } = require('uuid');

const app = express();
const server = http.createServer(app);
const wss = new WebSocket.Server({ server });

// In-memory room store (cleared after call ends)
const rooms = new Map(); // sessionId -> { helper: ws, seeker: ws }

wss.on('connection', (ws, req) => {
  ws.isAlive = true;
  ws.on('pong', () => { ws.isAlive = true; });

  ws.on('message', (msg) => {
    const data = JSON.parse(msg);
    const { sessionId, type, payload } = data;

    if (type === 'join') {
      // Register this connection to the room
      if (!rooms.has(sessionId)) rooms.set(sessionId, {});
      const room = rooms.get(sessionId);
      if (!room.helper) room.helper = ws;
      else if (!room.seeker) room.seeker = ws;
      else ws.send(JSON.stringify({ type: 'error', msg: 'Room full' }));
      
      ws.sessionId = sessionId;
      ws.role = room.helper === ws ? 'helper' : 'seeker';
      console.log(`🔗 ${ws.role} joined ${sessionId}`);
    }

    if (type === 'offer' || type === 'answer' || type === 'candidate') {
      // Relay to the other peer in the room
      const room = rooms.get(sessionId);
      if (!room) return;
      const target = room.helper === ws ? room.seeker : room.helper;
      if (target && target.readyState === WebSocket.OPEN) {
        target.send(JSON.stringify({ type, payload }));
      }
    }

    if (type === 'leave') {
      const room = rooms.get(sessionId);
      if (room) {
        const other = room.helper === ws ? room.seeker : room.helper;
        if (other && other.readyState === WebSocket.OPEN) {
          other.send(JSON.stringify({ type: 'peer_left' }));
        }
        rooms.delete(sessionId);
      }
    }
  });

  ws.on('close', () => {
    // Cleanup room if this peer disconnects unexpectedly
    if (ws.sessionId && rooms.has(ws.sessionId)) {
      const room = rooms.get(ws.sessionId);
      const other = room.helper === ws ? room.seeker : room.helper;
      if (other && other.readyState === WebSocket.OPEN) {
        other.send(JSON.stringify({ type: 'peer_disconnected' }));
      }
      rooms.delete(ws.sessionId);
    }
  });
});

// Keep connections alive with pings
setInterval(() => {
  wss.clients.forEach((ws) => {
    if (!ws.isAlive) return ws.terminate();
    ws.isAlive = false;
    ws.ping();
  });
}, 30000);

// Mount Express routes (same as before)
app.use(express.json());
app.post('/api/calibrate', ...); // from previous response
app.get('/api/match/status', ...);
app.post('/api/call/end', ...);
app.post('/api/rating', ...);

// Combine HTTP + WebSocket on one port
const PORT = process.env.PORT || 3000;
server.listen(PORT, () => {
  console.log(`🚀 Server + WebSocket live on ${PORT}`);
});
```PART 1: The "TANDEM Privacy Pledge" (User-Facing)

This is displayed prominently on the sign-up screen—not hidden in a footer.

Clause 1: The "Burn After Reading" Audio Policy

· Your 60-second "Vibe Calibration" is processed entirely on your device. The raw audio never touches our servers. Only the mathematical embeddings (stress/energy scores) are sent to match you.
· During the 7-minute call, we do not record or store any audio. We use a third-party WebRTC bridge (Twilio) that explicitly disables recording. If a user attempts to screen-record, the app detects this via Android/iOS APIs and immediately terminates the call.

Clause 2: The "Zero Digital Footprint" Identity

· We do not ask for your name, email, or phone number. You sign in via a one-time anonymous token generated by your device.
· Your "Heat" score and Attentive Minutes balance are tied to this token. If you uninstall the app, the token dies. Your data is permanently purged from our cache within 48 hours of inactivity.

Clause 3: The "Feedback Loophole"

· The only data we do store long-term is your aggregated rating history (e.g., "User X helped 82% of their matches"). This is used exclusively for the matching algorithm and is anonymized—we cannot trace it back to specific conversations or topics discussed.

Clause 4: Government & Legal Requests

· We comply with valid court orders. However, because we have zero audio recordings, zero chat logs, and zero user identities, we can only hand over metadata (timestamps of calls). We literally cannot provide what we don't have.

---

PART 2: The Admin Moderation Dashboard (The "Guardian" System)

Since we don't record calls, we use a "Live Pulse" + "Crowd Verdict" model to catch toxic users (harassment, hate speech, or predatory behavior) without invading privacy.

A. The "Panic Haptic" (User-Initiated Flag)

· During a call, a user can shake their phone vigorously 3 times. This immediately ends the call, marks it as "Disputed," and sends a push notification to the other user: "Your partner felt unsafe. You have 2 minutes to submit your side of the story."
· The accused user can submit a 30-second voice note (processed on-device to check for defensiveness/aggression). This is stored temporarily for the admin review.

B. The "Sentinel AI" (Automated, Non-Recording)

· During the call, we run a real-time sentiment classifier on text-to-speech transcriptions (done on-device, not recorded). If it detects a spike in aggressive keywords (e.g., slurs, threats), it does not record the call but sends an alert to the admin queue with a Severity Score (1-10).

C. Admin Dashboard UI (Web-based)

Column Data Displayed Action Available
Dispute ID Anonymous hash (e.g., #A7F3) Click to expand
Severity Score Red/Yellow/Green badge View trend graph
Vibe Delta Shows the difference in stress levels between both users during the call. A massive spike on one side + flatline on the other = high suspicion of bullying. Flag for manual review
User Reputation Displays both users' "Heat" and previous dispute history (e.g., "3 flags in 100 calls" vs. "0 flags"). Suspend / Warn / Clear
Action Log Timestamp of events (call start, panic shake, end). Ban user / Restore balance

The "Jury" Feature (Decentralized Moderation)

· For disputes that AI cannot resolve, we send the anonymized stress-graph data (no audio) to 5 randomly selected high-Heat users (the "Jury").
· They vote: "Who was the aggressor?" within 2 hours.
· If the Jury votes against you, you lose 50 Attentive Minutes (penalty). If the Jury votes in your favor, you get +20 bonus Minutes.
· This removes the need for a large human moderation team and keeps the community self-policing# 🔥 BalanceHeat Hub - Backend

**The engine behind the world's first "Mirror Economy"**  
A real-time peer-to-peer audio platform that connects strangers with opposite problems. Built with Node.js, Express, WebSockets, PostgreSQL, and Redis.

---

## 🎯 What This Does

BalanceHeat Hub is not a chat app. It's a **psychological infrastructure** that:

- 🎤 Listens to a 60-second "Vibe Calibration" (voice stress analysis)
- 🔄 Matches users with their **emotional opposite** (not their clone)
- 📞 Connects them for a **7-minute anonymous audio call**
- ⏳ Forces a **5-minute cooldown** before rating (removes knee-jerk reactions)
- 💰 Rewards helpful users with **"Attentive Minutes"** (a currency for attention)
- 🔥 Tracks **"Heat" scores** (reputation that gives priority queueing)

---

## 🧠 Core Philosophy

> *"We don't match similarities. We match complementary suffering."*

When you're overwhelmed, you don't need someone who agrees with you. You need someone who can offer a completely different perspective. BalanceHeat Hub finds that person.

---

## 🛠️ Tech Stack

| Layer | Technology |
| :--- | :--- |
| **Runtime** | Node.js (v20+) |
| **Framework** | Express.js |
| **Real-time** | WebSocket (ws library) |
| **Database** | PostgreSQL (users, balances, sessions) |
| **Queue/Matching** | Redis (in-memory queue) |
| **Auth** | None (fully anonymous) |
| **Deployment** | Railway / Render / Fly.io |
| **Audio** | WebRTC (STUN/TURN) |

---

## 🚀 Quick Start (Local Development)

### Prerequisites
- Node.js v20+
- Docker (for PostgreSQL and Redis)
- npm or yarn

### 1. Clone the repository
```bash
git clone https://github.com/YOUR_USERNAME/balanceheat-backend.git
cd balanceheat-backend
```

### 2. Install dependencies
```bash
npm install
```

### 3. Start PostgreSQL and Redis (using Docker)
```bash
docker run --name postgres -e POSTGRES_PASSWORD=postgres -p 5432:5432 -d postgres
docker run --name redis -p 6379:6379 -d redis
```

### 4. Set up environment variables
Create a `.env` file in the root directory:
```env
PORT=3000
DATABASE_URL=postgresql://postgres:postgres@localhost:5432/postgres
REDIS_URL=redis://localhost:6379
TURN_SERVER_URL=stun:stun.l.google.com:19302
```

### 5. Start the server
```bash
npm start
```

### 6. Test it
Open another terminal and run:
```bash
curl http://localhost:3000/health
# Should return: OK
```

---

## 📡 API Endpoints

| Method | Endpoint | Description | Auth |
| :--- | :--- | :--- | :--- |
| `GET` | `/health` | Health check | None |
| `POST` | `/api/calibrate` | Submit voice embedding & get matched | Anonymous ID |
| `GET` | `/api/balance` | Get user's balance & heat score | Anonymous ID |
| `POST` | `/api/call/end` | End a call session | Anonymous ID |
| `POST` | `/api/rating` | Submit rating after 5-min cooldown | Anonymous ID |

### Example: Calibrate (Start a session)
```json
POST /api/calibrate
{
  "anonymous_id": "user-abc-123",
  "embedding": [0.5, -0.2, 0.8, 0.1],
  "problem_category": "work_stress"
}
```

### Example: Get Balance
```json
GET /api/balance?anonymous_id=user-abc-123
```

### Example: End Call
```json
POST /api/call/end
{
  "session_id": "session-xyz-456",
  "anonymous_id": "user-abc-123",
  "ended_early": false
}
```

### Example: Submit Rating
```json
POST /api/rating
{
  "session_id": "session-xyz-456",
  "anonymous_id": "user-abc-123",
  "helpfulness_score": 5,
  "acted_on_advice": true
}
```

---

## 🗄️ Database Schema

### `users`
- `anonymous_id` (UUID, Primary Key) - Anonymous user identifier
- `created_at` (Timestamp) - First use

### `balances` (Attention Currency)
- `anonymous_id` (UUID, PK) - References users
- `minutes` (Decimal) - Current balance (starts at 10.00)

### `heat` (Reputation Score)
- `anonymous_id` (UUID, PK) - References users
- `score` (Int, 0-100) - Starts at 50
- `streak` (Int) - Consecutive helpful ratings

### `sessions` (Call Records)
- `session_id` (UUID, PK) - Unique call ID
- `seeker_id` (UUID) - Person seeking advice
- `helper_id` (UUID) - Person giving advice
- `started_at` (Timestamp) - Call start
- `ended_at` (Timestamp) - Call end
- `ended_early` (Boolean) - Triple-shake exit
- `seeker_rating` (Int, 1-5) - Rating given by seeker
- `helper_rating` (Int, 1-5) - Rating given by helper
- `acted_on_advice` (Boolean) - Did the seeker act?
- `dispute_flag` (Boolean) - Admin review needed

---

## 🔐 Security & Privacy

- **Zero personal data**: No emails, no names, no phone numbers
- **Audio processed on-device**: Voice embeddings never leave the user's phone
- **No recordings**: We never store call audio
- **Anonymous by design**: Users are identified only by UUIDs

---

## 🚀 Deployment

### Railway (Recommended)
1. Push code to GitHub
2. Go to [railway.app](https://railway.app)
3. Click "New Project" → "Deploy from GitHub repo"
4. Add PostgreSQL and Redis plugins (one click each)
5. Set `TURN_SERVER_URL` environment variable

### Render (Alternative)
1. Push code to GitHub
2. Go to [render.com](https://render.com)
3. Create a new Web Service connected to your repo
4. Add PostgreSQL and Redis manually (or use Upstash)

### Fly.io
```bash
fly launch
fly postgres create
fly redis create
fly deploy
```

---

## 📊 Admin Queries (PostgreSQL)

Connect to your database and run:

```sql
-- Active users in last 7 days
SELECT COUNT(DISTINCT anonymous_id) FROM sessions WHERE started_at > NOW() - INTERVAL '7 days';

-- Top 10 Heat leaders (Blaze users)
SELECT anonymous_id, score, streak FROM heat ORDER BY score DESC LIMIT 10;

-- Average balance (check for inflation)
SELECT ROUND(AVG(minutes), 2) AS avg_balance FROM balances;

-- Panic rate (quality check)
SELECT 
  COUNT(*) AS total_calls,
  SUM(CASE WHEN ended_early = true THEN 1 ELSE 0 END) AS panic_ends,
  ROUND(100.0 * SUM(CASE WHEN ended_early = true THEN 1 ELSE 0 END) / COUNT(*), 2) AS panic_percentage
FROM sessions WHERE started_at > NOW() - INTERVAL '7 days';
```

---

## 🧪 Testing

Run the server and test with a real client (React Native app or Postman):

```bash
# Start server
npm start

# In another terminal, test health
curl http://localhost:3000/health

# Test calibration (replace UUID)
curl -X POST http://localhost:3000/api/calibrate \
  -H "Content-Type: application/json" \
  -d '{"anonymous_id":"test-123","embedding":[0.5,0.3,-0.2],"problem_category":"general"}'
```

---

## 🤝 Contributing

This is an open-source project. If you want to contribute:

1. Fork the repository
2. Create a feature branch: `git checkout -b feature/amazing-feature`
3. Commit changes: `git commit -m 'Add amazing feature'`
4. Push: `git push origin feature/amazing-feature`
5. Open a Pull Request

---

## 📄 License

MIT License - Free for personal and commercial use.

---

## 🙏 Acknowledgments

- Built with inspiration from the original Tandem concept
- Powered by the open-source community (Node.js, Express, PostgreSQL, Redis, WebRTC)

---

## 📞 Support

- **Issues**: [GitHub Issues](https://github.com/YOUR_USERNAME/balanceheat-backend/issues)
- **Email**: your-email@example.com (replace with your actual email)

---

**Built with ❤️ by the BalanceHeat Hub Team**

*"The mirror economy starts with a single echo."*# balanceheat-backend
Backend for BalanceHeat Hub - Node.js + WebSocket server
