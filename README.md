#  Universal-auth-system/
│
├── docs/                     # Documentation & design
│   ├── README.md              # Overview of the system
│   ├── THREAT_MODEL.md        # Security considerations
│   └── ARCHITECTURE.md        # High-level system architecture
│
├── auth-server/               # Node.js + Express backend
│   ├── package.json
│   ├── index.js                # Server entry
│   ├── config.js               # Env vars & Firebase config
│   ├── routes/
│   │   ├── auth.js             # WebAuthn + OTP endpoints
│   │   └── recovery.js         # Social recovery endpoints
│   ├── utils/
│   │   ├── token.js            # JWT/PASETO handling
│   │   └── roles.js            # Role-based access logic
│   └── services/
│       ├── webauthn.js         # WebAuthn/FIDO2 integration
│       ├── otp.js              # Email/SMS OTP logic
│       └── vc.js               # Verifiable credentials handling
│
├── web-client/                 # Next.js web client
│   ├── pages/
│   │   ├── index.js
│   │   ├── login.js
│   │   ├── register.js
│   │   └── dashboard.js
│   ├── components/
│   │   ├── PasskeyLogin.js
│   │   ├── OTPLogin.js
│   │   └── RoleProtectedRoute.js
│   └── package.json
│
├── mobile-client/              # React Native app
│   ├── screens/
│   │   ├── LoginScreen.js
│   │   ├── RegisterScreen.js
│   │   └── DashboardScreen.js
│   ├── components/
│   │   ├── PasskeyLogin.js
│   │   └── OTPLogin.js
│   └── package.json
│
├── recovery/                   # Social recovery coordinator
│   ├── package.json
│   ├── index.js
│   └── threshold.js             # 3-of-5 recovery logic
│
├── scripts/
│   ├── dev-start.sh             # Run local dev for all services
│   └── deploy.sh                # Deploy instructions
│
├── infra/                       # Future infra code
│   └── docker-compose.yml
│
└── README.md   # Main overview + setup guide
