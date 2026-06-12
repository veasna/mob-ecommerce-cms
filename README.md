# MOB E-Commerce CMS

A complete customer-facing e-menu CMS for MOB products with QR code scanning, product management, and sales tracking.

## Features

### Customer-Facing E-Menu
- 📱 Mobile-responsive design
- 🔲 QR code scanning support
- 🏷️ Direct URL access
- 🖼️ Product grid view with images, prices, and descriptions
- 📂 Category filtering (Long Stick Floor Mob, Mob Stick for Floor Cleaning, Mob buckets, Cleaning Kits, etc.)
- 📤 Share to Telegram sales group
- 🛒 Add to cart & checkout

### Admin Dashboard
- 📊 Sales analytics
- 📦 Product management
- 📋 Order management
- 👥 Customer tracking
- 📈 Revenue reports

## Tech Stack

- **Frontend:** React 18+ / Next.js
- **Backend:** Node.js / Express
- **Database:** MongoDB
- **Authentication:** JWT
- **Deployment:** Docker, AWS/Vercel ready

## Quick Start

### Prerequisites
- Node.js 16+
- MongoDB
- Docker (optional)

### Installation

1. Clone the repository
```bash
git clone https://github.com/veasna/mob-ecommerce-cms.git
cd mob-ecommerce-cms
```

2. Install dependencies
```bash
# Backend
cd backend
npm install

# Frontend
cd ../frontend
npm install
```

3. Setup environment variables
```bash
cp .env.example .env.local
```

4. Start development servers
```bash
# Terminal 1 - Backend
cd backend
npm run dev

# Terminal 2 - Frontend
cd frontend
npm run dev
```

### Docker Setup
```bash
docker-compose up -d
```

## Support

For issues and questions, please create a GitHub issue.
