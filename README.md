Vaartalaap-Ai — Real-Time Multilingual Speech-to-Text Transcription SystemA production-quality web application for real-time speech-to-text transcription supporting English, Hindi, and Hinglish (mixed Hindi-English) using the Google Gemini Live API.🎯 FeaturesCore FunctionalityReal-time speech transcription — Live audio → text with partial and final segmentsMultilingual support — English, Hindi, Hinglish, and 70+ languages via auto-detectionWebSocket-based streaming — Low-latency bidirectional audio/text communicationNo translation — Preserves the original language(s) spoken by the userAudio visualizer — Real-time waveform display during recordingRecording controls — Start, Stop, Pause, ResumeMicrophone selection — Choose from multiple input devicesTranscription Management (CRUD)Save transcriptions to MongoDB with auto-generated titlesSearch & filter — Full-text search, date range, sortingEdit — Modify title and transcript textDelete — With confirmation modalPagination — Efficient browsing of large historiesExport — Download as TXT or PDF, copy to clipboardUI/UXModern SaaS dashboard — Clean, premium design with Tailwind CSSResponsive layout — Works on desktop, tablet, and mobileDark/light mode — Theme toggleLive status indicators — Connection status, recording stateToast notifications — User-friendly feedbackStatistics dashboard — Total transcriptions, duration, today's count🛠️ Technology StackFrontendReact 18 + TypeScriptVite — Fast development server and build toolTailwind CSS — Utility-first stylingReact Router — Client-side routingAxios — HTTP client for REST APIsLucide React — Icon libraryReact Hot Toast — NotificationsBackendNode.js + Express.jsTypeScript — Type-safe server codeWebSocket (ws) — Real-time bidirectional communicationMongoose — MongoDB ODM with schema validationCORS — Cross-origin resource sharingMorgan — HTTP request loggingdotenv — Environment variable managementDatabaseMongoDB Atlas (cloud) or MongoDB Community (local)Full-text search indexingAutomatic timestampsAI ModelGoogle Gemini Live API — gemini-3.8-live (stable, September 2026)Real-time audio input transcriptionNative multilingual supportAudio format: Raw 16-bit PCM, 16 kHz, little-endian📂 Project Structurevaartalaap-ai/
│
├── client/                          # Frontend (React + TypeScript + Vite)
│   ├── src/
│   │   ├── components/              # Reusable UI components
│   │   │   ├── AudioVisualizer.tsx  # Real-time waveform visualization
│   │   │   ├── StatusBadge.tsx      # Connection/recording status indicator
│   │   │   ├── TranscriptDisplay.tsx # Live transcript rendering
│   │   │   ├── DeleteConfirmModal.tsx
│   │   │   ├── EditTranscriptionModal.tsx
│   │   │   └── LoadingSkeleton.tsx  # Loading placeholders
│   │   │
│   │   ├── pages/                   # Route pages
│   │   │   ├── Dashboard.tsx        # Stats and recent transcriptions
│   │   │   ├── LiveTranscription.tsx # Main recording interface
│   │   │   ├── History.tsx          # Transcription CRUD management
│   │   │   └── Settings.tsx         # Backend status, model info
│   │   │
│   │   ├── layouts/
│   │   │   └── AppLayout.tsx        # Sidebar navigation layout
│   │   │
│   │   ├── hooks/                   # Custom React hooks
│   │   │   ├── useRecording.ts      # Mic capture + WebSocket + PCM encoding
│   │   │   └── useTranscriptions.ts # CRUD operations wrapper
│   │   │
│   │   ├── services/                # API clients
│   │   │   ├── api.ts               # REST API (Axios)
│   │   │   └── wsClient.ts          # WebSocket client for live transcription
│   │   │
│   │   ├── context/
│   │   │   └── ThemeContext.tsx     # Dark/light mode state
│   │   │
│   │   ├── types/
│   │   │   └── index.ts             # TypeScript interfaces
│   │   │
│   │   ├── utils/
│   │   │   └── index.ts             # Formatting, clipboard, download helpers
│   │   │
│   │   ├── main.tsx                 # App entry point
│   │   └── index.css                # Tailwind imports + global styles
│   │
│   ├── public/
│   ├── index.html
│   ├── package.json
│   ├── vite.config.ts
│   ├── tailwind.config.js
│   ├── tsconfig.json
│   └── .env.example
│
├── server/                          # Backend (Node.js + Express + TypeScript)
│   ├── src/
│   │   ├── config/                  # Configuration modules
│   │   │   ├── env.ts               # Environment variable loader
│   │   │   └── database.ts          # MongoDB connection setup
│   │   │
│   │   ├── models/
│   │   │   └── Transcription.ts     # Mongoose schema + model
│   │   │
│   │   ├── controllers/
│   │   │   └── transcriptionController.ts # CRUD business logic
│   │   │
│   │   ├── routes/
│   │   │   ├── transcriptionRoutes.ts # /api/transcriptions endpoints
│   │   │   └── systemRoutes.ts      # /api/health, /api/config
│   │   │
│   │   ├── middleware/
│   │   │   ├── errorHandler.ts      # Global error handling
│   │   │   └── validate.ts          # Request validation middleware
│   │   │
│   │   ├── websocket/
│   │   │   ├── wsServer.ts          # WebSocket server (/ws endpoint)
│   │   │   └── geminiLiveProxy.ts   # Gemini Live API proxy
│   │   │
│   │   ├── utils/
│   │   │   └── logger.ts            # Logging utility
│   │   │
│   │   └── app.ts                   # Express app + HTTP server
│   │
│   ├── package.json
│   ├── tsconfig.json
│   └── .env.example
│
├── .gitignore
├── .env.example                     # Root env template
└── README.md                        # This file
🔧 ArchitectureReal-Time Transcription FlowBrowser Microphone
   ↓
MediaStream API (16kHz PCM audio)
   ↓
ScriptProcessorNode (capture raw samples)
   ↓
Float32 → Int16 PCM → Base64 encoding
   ↓
WebSocket → ws://localhost:5000/ws
   ↓
Node.js Backend (wsServer.ts)
   ↓
GeminiLiveProxy (geminiLiveProxy.ts)
   ↓
WebSocket → wss://generativelanguage.googleapis.com/.../BidiGenerateContent?key=...
   ↓
Gemini Live API (gemini-3.8-live)
   ↓
inputTranscription events (partial/final)
   ↓
Backend → Frontend WebSocket
   ↓
React state update
   ↓
Live Transcript Display
Security: The Gemini API key never leaves the server. The backend acts as a secure proxy.REST API ArchitectureFrontend (Axios)
   ↓
HTTP REST → localhost:5000/api/...
   ↓
Express Routes
   ↓
Controllers (validation + business logic)
   ↓
Mongoose Models
   ↓
MongoDB (Atlas or local)
🚀 Setup InstructionsPrerequisitesNode.js v20+ (v24.13.0 tested)npm (comes with Node.js)MongoDB — Either:MongoDB Atlas account (cloud, free tier) → https://cloud.mongodb.comMongoDB Community (local) → https://www.mongodb.com/try/download/communityGemini API key → https://aistudio.google.com/apikey (free tier available)1. Clone or Navigate to ProjectBashcd d:\Nilesh\vaartalaap-ai
2. Backend SetupInstall DependenciesBashcd server
npm install
Configure Environment VariablesCreate server/.env:BashPORT=5000
NODE_ENV=development

# MongoDB connection string
# Option A: MongoDB Atlas (cloud)
MONGODB_URI=mongodb+srv://username:password@cluster.mongodb.net/vaartalaap-ai?retryWrites=true&w=majority

# Option B: Local MongoDB
# MONGODB_URI=mongodb://localhost:27017/vaartalaap-ai

# Get your key at https://aistudio.google.com/apikey
GEMINI_API_KEY=your_actual_gemini_api_key_here

GEMINI_MODEL=gemini-3.8-live
CORS_ORIGIN=http://localhost:5173
MongoDB Atlas Setup:Go to https://cloud.mongodb.com → Clusters → ConnectChoose Drivers → Copy connection stringReplace <username>, <password>, and add database name /vaartalaap-aiGo to Network Access → Add IP Address → Allow Access from Anywhere (0.0.0.0/0)DNS Fix (if SRV lookup fails):If you get querySrv ECONNREFUSED, your network blocks DNS SRV lookups. Run this in PowerShell as Administrator:PowerShellSet-DnsClientServerAddress -InterfaceAlias "Ethernet 3" -ServerAddresses ("8.8.8.8","8.8.4.4")
(Replace "Ethernet 3" with your actual network adapter name from Get-NetAdapter)Start BackendBashnpm run dev
Expected output:[DB] ✅ Connected to MongoDB successfully
🚀 Vaartalaap-Ai server running
   HTTP  → http://localhost:5000
   WS    → ws://localhost:5000/ws
   Model → gemini-3.8-live
3. Frontend SetupInstall DependenciesOpen a new terminal:Bashcd client
npm install
Configure Environment VariablesCreate client/.env:BashVITE_API_URL=http://localhost:5000
VITE_WS_URL=ws://localhost:5000
Start FrontendBashnpm run dev
Expected output:  VITE v5.x.x  ready in xxx ms

  ➜  Local:   http://localhost:5173/
  ➜  Network: use --host to expose
4. Open the ApplicationNavigate to http://localhost:5173 in your browser.📡 API EndpointsSystemMethodEndpointDescriptionGET/api/healthBackend & database health checkGET/api/configSafe frontend configurationTranscriptionsMethodEndpointDescriptionPOST/api/transcriptionsCreate a new transcriptionGET/api/transcriptionsList all (with search, filters, pagination)GET/api/transcriptions/:idGet a single transcription by IDPUT/api/transcriptions/:idUpdate title or transcript textDELETE/api/transcriptions/:idDelete a transcriptionQuery Parameters (GET /api/transcriptions)?search=keyword         # Full-text search in title & transcript
&sortBy=createdAt       # Sort field: createdAt | updatedAt | title | duration | wordCount
&order=desc             # Sort direction: asc | desc
&page=1                 # Pagination page number
&limit=10               # Results per page
&dateFrom=2024-01-01    # Filter by creation date range
&dateTo=2024-12-31
🎤 Gemini Live API IntegrationModel: gemini-3.8-liveStatus: Stable (not deprecated as of September 2026)Official Documentation:Live API Overview: https://aistudio.google.com/docs/live-apiModel Details: https://aistudio.google.com/docs/models/gemini-3.8-liveWebSocket API Reference: https://aistudio.google.com/api-reference/liveWhy This Model?Based on official Google AI documentation verification (September 2026):Currently supported — Not deprecated, stable production modelNative real-time audio — Built for low-latency voice interactionsInput transcription — Provides inputAudioTranscription for speech-to-textMultilingual — Supports 70+ languages including Hindi and EnglishFree tier eligible — Available on free quota with rate limitsAudio SpecificationsInput format: Raw 16-bit PCM audio, 16 kHz, little-endian, base64-encodedMIME type: audio/pcm;rate=16000Protocol: WebSocket (bidirectional streaming)Endpoint: wss://[generativelanguage.googleapis.com/ws/google.ai.generativelanguage.v1beta.GenerativeService.BidiGenerateContent?key=API_KEY](https://generativelanguage.googleapis.com/ws/google.ai.generativelanguage.v1beta.GenerativeService.BidiGenerateContent?key=API_KEY)Configuration UsedJavaScript{
  setup: {
    model: "models/gemini-3.8-live",
    responseModalities: ["AUDIO"],  // Required by model (audio output ignored)
    inputAudioTranscription: {},    // Enable real-time transcription
    systemInstruction: {
      parts: [{
        text: "You are a transcription assistant. Transcribe EXACTLY what the user speaks. " +
              "Do NOT translate. Preserve the original language(s) — including Hindi, English, " +
              "and Hinglish. Output only the transcribed text with proper punctuation."
      }]
    }
  }
}
Transcription FlowBrowser captures microphone audio at 16 kHzFrontend encodes PCM samples to base64 and sends via WebSocketBackend proxy forwards chunks to Gemini Live APIGemini returns serverContent.inputTranscription events:Partial — In-progress transcription (displayed in italic)Final — Completed segment (normal text)Frontend updates UI in real time🔒 Security Best PracticesImplemented✅ API key stored only on server (never exposed to frontend)✅ Backend acts as secure proxy for Gemini API✅ .env files excluded from git (.gitignore)✅ CORS configured for specific origin✅ Input validation on all API endpoints (express-validator)✅ MongoDB injection protection via Mongoose✅ Error messages sanitized (no stack traces in production)✅ Microphone permissions requested before recording✅ WebSocket connections properly cleaned up on unmountRecommended for Production🔐 Use HTTPS/WSS (TLS encryption)🔐 Add authentication (JWT or session-based)🔐 Rate limiting on API endpoints🔐 Helmet.js for HTTP security headers🔐 MongoDB user with minimal privileges🔐 IP whitelist in Atlas limited to known servers🔐 Environment-specific .env files (staging, production)🔐 Secrets management (AWS Secrets Manager, HashiCorp Vault)🐛 TroubleshootingBackend won't startError: GEMINI_API_KEY is not configuredFix: Add your API key to server/.envError: querySrv ECONNREFUSED _mongodb._tcp...Fix: Your network blocks DNS SRV lookups. Change DNS to Google's:PowerShell# PowerShell as Administrator
Get-NetAdapter | Where-Object {$_.Status -eq "Up"} | Select-Object Name
Set-DnsClientServerAddress -InterfaceAlias "YOUR_ADAPTER_NAME" -ServerAddresses ("8.8.8.8","8.8.4.4")
Error: Could not connect to any servers in your MongoDB Atlas clusterFix:Go to https://cloud.mongodb.com → Network AccessAdd 0.0.0.0/0 to allow all IPs (or add your specific IP)Restart the serverFrontend won't connect to backendError: Network Error or ERR_CONNECTION_REFUSEDFix:Ensure backend is running (npm run dev in server/)Check client/.env has correct URLs:VITE_API_URL=http://localhost:5000
VITE_WS_URL=ws://localhost:5000
Restart the frontend dev serverMicrophone not workingError: Permission denied or no audio capturedFix:Allow microphone access in browser (check address bar icon)Test microphone in browser settingsEnsure no other app is using the microphoneTry a different browser (Chrome/Edge recommended for best Web Audio API support)Transcription not appearingCheck:WebSocket connection status (should show "Live" badge)Browser console for errors (F12 → Console tab)Backend logs for Gemini API errorsGEMINI_API_KEY is correct and has quota remaining📊 LimitationsKnown LimitationsGemini Free Tier: Rate limits apply (see https://ai.google.dev/pricing)Audio quality: Depends on microphone quality and background noiseLanguage mixing: Very rapid code-switching may occasionally lose contextPunctuation: Auto-generated; may not always match user's intent perfectlyNetwork dependency: Requires stable internet for Gemini API accessBrowser support: Best on Chromium-based browsers (Chrome, Edge, Brave)Future Improvements[ ] Add user authentication (JWT)[ ] Export transcriptions as DOCX/SRT[ ] Real-time collaboration (multiple users viewing same transcript)[ ] Speaker diarization (distinguish multiple speakers)[ ] Offline mode with local speech recognition fallback[ ] Custom vocabulary biasing for domain-specific terms[ ] Transcript editing with auto-save[ ] Dark mode improvements (currently basic implementation)📜 LicenseThis project was built as a technical hiring assignment for Procucev AI Tech.All rights reserved. Code is provided for evaluation purposes only.🙏 AcknowledgmentsGoogle Gemini Team — For the excellent Live API and multilingual supportReact Team — For the best UI libraryTailwind CSS — For rapid, beautiful stylingMongoDB — For flexible document storageLucide — For clean, modern icons📧 ContactDeveloper: NileshAssignment: Procucev AI Tech Hiring ChallengeDate: 2024🎓 Technical Notes for ReviewersKey Implementation HighlightsReal Audio StreamingUsed ScriptProcessorNode for raw PCM capture (not deprecated getUserMedia only)Proper Float32 → Int16 conversion with clampingBase64 encoding for WebSocket transmissionSample rate resampling to 16 kHz via AudioContextWebSocket Lifecycle ManagementProper cleanup on component unmountReconnection logic with exponential backoffQueuing mechanism for audio chunks during session initSeparation of connection states (disconnected, connecting, connected, error)State ManagementPartial vs. final transcription segments tracked separatelyEfficient replacement of partial text as new chunks arriveDuration timer with pause/resume supportPrevents duplicate recording sessionsBackend Proxy ArchitectureAPI key isolation (never sent to frontend)Single backend WebSocket connection per clientForward-only design (no audio storage on server)Graceful error handling with specific error typesMongoDB Schema DesignFull-text search indexes on title and transcriptAutomatic wordCount calculation via pre-save hookFlexible segments array for future speaker diarizationTimestamps for created/updated trackingTypeScript Type SafetyStrict mode enabledFull type coverage (no any types in production code)Interface-driven API contractsProper error type narrowingEnd of README
