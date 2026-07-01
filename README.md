# 🔥 BalanceHeat Hub - Backend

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
