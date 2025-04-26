# 🛠️ Running ThreatShield Locally

Follow these steps to run the **ThreatShield** project on your machine.

---

## 1. Clone the Repository

```bash
git clone https://github.com/arnvjshi/Threat-Detection-Dashboard.git
cd Threat-Detection-Dashboard
```

---

## 2. Install Dependencies

Make sure you have **Node.js** installed (preferably latest LTS).  
Then install the required packages:

```bash
npm install
```

---

## 3. Setup Environment Variables

Create a `.env.local` file in the root directory.

Add the following variables:

```env
GROQ_API_KEY=your-groq-api-key
GEMINI_API_KEY=your-gemini-api-key
NEXT_PUBLIC_SOME_URL=your-site-url
```

_(Adjust according to your project config.)_

---

## 4. Start the Development Server

```bash
npm run dev
```

Your app will be running at:

```
http://localhost:3000
```

---

## 5. Notes

- Use **valid API keys** for GROQ and Gemini APIs to enable detection.
- Speech-to-Text and Image Analysis will fail if APIs are not correctly configured.
- Dashboard data may be static unless MongoDB integration is enabled (coming soon).

---

✅ That's it! You are ready to explore **ThreatShield** locally.

---