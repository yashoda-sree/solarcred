# SolarCred Platform 🌞

**A Decentralized Clean Energy Credit System Built on Hedera Hashgraph**

SolarCred is a revolutionary platform that tokenizes clean energy generation and consumption, creating a transparent and incentivized ecosystem for renewable energy production. Built on Hedera's enterprise-grade blockchain, it tracks solar energy generation in real-time and rewards producers with tokenized credits.
Contract Deployed - https://hashscan.io/testnet/contract/0.0.6519578

## 🌟 Overview

SolarCred transforms how we think about clean energy by creating a fixed-supply token economy where:
- **Energy Generation** mints new SolarCred tokens
- **Energy Consumption** burns tokens to a vault
- **Fixed Supply** drives value appreciation over time
- **Transparency** ensures trust through blockchain verification

## 🏗️ Architecture

```
┌─────────────────────────────────────────────────────────────┐
│                        Frontend                             │
│  React + TypeScript + Tailwind CSS + Magic Auth            │
└─────────────────────────┬───────────────────────────────────┘
                          │ REST API
┌─────────────────────────▼───────────────────────────────────┐
│                        Backend                              │
│         Node.js + Express + Hedera SDK                     │
└─────────────────────────┬───────────────────────────────────┘
                          │ Smart Contract Calls
┌─────────────────────────▼───────────────────────────────────┐
│                   Smart Contract                           │
│         Solidity + Hedera EVM (SolarCred Token)           │
└─────────────────────────────────────────────────────────────┘
```

## 📁 Project Structure

```
SolarCred/
├── SolarCred-Frontend/          # React TypeScript Frontend
│   ├── src/
│   │   ├── components/          # React components
│   │   ├── contexts/           # Authentication context
│   │   ├── hooks/              # Custom React hooks
│   │   ├── services/           # API and auth services
│   │   └── types/              # TypeScript definitions
│   └── ...
├── SolarCred-Backend/           # Node.js Express Backend
│   ├── src/
│   │   ├── routes/             # API route handlers
│   │   ├── services/           # Business logic services
│   │   ├── middleware/         # Authentication middleware
│   │   └── utils/              # Utility functions
│   └── contracts/              # Smart contract files
└── README.md                   # This file
```

## 🚀 Quick Start

### Prerequisites

- Node.js 18+ and npm
- Hedera Testnet account
- Magic.link account (for authentication)

### 1. Clone the Repository

```bash
git clone <repository-url>
cd SolarCred
```

### 2. Backend Setup

```bash
cd SolarCred-Backend
npm install

# Configure environment variables
cp .env.example .env
# Edit .env with your Hedera and Magic credentials

# Deploy smart contract (if needed)
npm run deploy-contract

# Start backend server
npm run dev
```

### 3. Frontend Setup

```bash
cd SolarCred-Frontend
npm install

# Configure environment variables  
cp env.example .env
# Edit .env with your API endpoints and Magic publishable key

# Start development server
npm run dev
```

### 4. Access the Application

- Frontend: http://localhost:5173
- Backend API: http://localhost:3000
- Health Check: http://localhost:3000/api/health

## 🔧 Features

### Core Functionality

- **🔐 Authentication**: Magic.link passwordless authentication with Hedera integration
- **⚡ Token Management**: Mint, burn, and track SolarCred tokens
- **📊 Dashboard**: Real-time energy and token analytics
- **💱 Energy Trading**: Convert between energy generation and token credits
- **🔄 Burn Vault**: Fixed supply mechanism through token burning

### Smart Contract Features

- **Token Minting**: Mint tokens based on verified energy generation
- **Energy Consumption**: Burn tokens when energy is consumed
- **Vault System**: Burned tokens go to a vault for fixed supply
- **Initialization**: Contract initialization with max supply and vault address

### API Endpoints

#### User Management
- `GET /api/user/profile` - Get user profile
- `PUT /api/user/profile` - Update user profile
- `GET /api/user/solar-credits` - Get user's token balance
- `POST /api/user/mint-tokens` - Mint tokens for energy generation
- `POST /api/user/burn-tokens` - Burn tokens for energy consumption

#### Smart Contract Interaction
- `GET /api/contract/status` - Get contract initialization status
- `POST /api/contract/initialize` - Initialize contract
- `POST /api/contract/mint` - Mint tokens via contract
- `POST /api/contract/burn` - Burn tokens via contract
- `GET /api/contract/balance/:address` - Get token balance

#### Analytics
- `GET /api/user/energy-usage-chart` - Energy usage chart data
- `GET /api/user/market-data` - Market analytics
- `GET /api/mirror/*` - Hedera Mirror Node queries

## 🛠️ Technology Stack

### Frontend
- **React 19**: Modern React with hooks and context
- **TypeScript**: Type-safe development
- **Tailwind CSS**: Utility-first styling
- **React Router**: Client-side routing
- **Magic SDK**: Passwordless authentication
- **Vite**: Fast development and building

### Backend
- **Node.js**: JavaScript runtime
- **Express.js**: Web application framework
- **Hedera SDK**: Blockchain interaction
- **Magic SDK Admin**: Server-side auth verification
- **Axios**: HTTP client for external APIs
- **CORS & Helmet**: Security middleware

### Smart Contract
- **Solidity 0.8+**: Smart contract language
- **Hedera EVM**: Ethereum Virtual Machine on Hedera
- **OpenZeppelin**: Secure contract patterns

### Infrastructure
- **Hedera Testnet**: Blockchain network
- **Magic.link**: Authentication provider
- **Hedera Mirror Node**: Transaction indexing

## 📋 Environment Variables

### Backend (.env)
```env
# Hedera Configuration
OPERATOR_ID=0.0.YOUR_ACCOUNT_ID
OPERATOR_PRIVATE_KEY=YOUR_PRIVATE_KEY
CONTRACT_ID=0.0.CONTRACT_ID

# Magic.link
MAGIC_SECRET_KEY=sk_live_your_secret_key

# Server
PORT=3000
NODE_ENV=development
```

### Frontend (.env)
```env
# API Configuration
VITE_API_BASE_URL=http://localhost:3000
VITE_API_TIMEOUT=10000

# Magic.link
VITE_MAGIC_PUBLISHABLE_KEY=pk_live_your_publishable_key

# Hedera
VITE_HEDERA_NETWORK=testnet
```

## 🔒 Security Features

- **Authentication**: Magic.link integration with Hedera accounts
- **API Security**: Helmet.js security headers
- **Input Validation**: Comprehensive request validation
- **Error Handling**: Secure error responses
- **CORS**: Configured cross-origin requests

## 📈 Development Workflow

### Code Quality
```bash
# Frontend linting
cd SolarCred-Frontend
npm run lint

# Backend testing (when implemented)
cd SolarCred-Backend
npm test
```

### Building for Production
```bash
# Frontend build
cd SolarCred-Frontend
npm run build

# Backend deployment
cd SolarCred-Backend
npm start
```

## 🤝 Contributing

1. Fork the repository
2. Create your feature branch (`git checkout -b feature/amazing-feature`)
3. Commit your changes (`git commit -m 'Add amazing feature'`)
4. Push to the branch (`git push origin feature/amazing-feature`)
5. Open a Pull Request

## 📄 License

This project is licensed under the ISC License - see the LICENSE file for details.

## 🆘 Support

For support and questions:
- Create an issue in this repository
- Check the [Hedera Documentation](https://docs.hedera.com)
- Visit [Magic.link Docs](https://docs.magic.link)

## 🔗 Links

- [Hedera Hashgraph](https://hedera.com)
- [Magic.link](https://magic.link)
- [React Documentation](https://react.dev)
- [Express.js](https://expressjs.com)

---

**Built with ❤️ for a sustainable future powered by clean energy and blockchain technology.**
