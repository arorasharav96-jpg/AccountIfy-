# AccountIfy - AI-Powered Accounting SaaS

A modern, full-stack accounting SaaS platform powered by AI, built with Next.js and ready for Vercel deployment.

## Features

- 🔐 **User Authentication** - Secure JWT-based authentication
- 💰 **Transaction Management** - Track income and expenses with AI-powered categorization
- 📄 **Invoice Management** - Create and manage invoices with AI data extraction
- 📊 **Financial Reports** - Visual reports with charts and category breakdowns
- 🤖 **AI Integration** - OpenAI-powered insights, categorization, and invoice extraction
- 💳 **Payment Plans** - Stripe integration for subscription management (Free, Starter, Professional)
- 📱 **Responsive Design** - Modern, mobile-friendly UI
- 🚀 **Vercel Ready** - Optimized for Vercel deployment

## Tech Stack

- **Framework**: Next.js 14 (App Router)
- **Language**: TypeScript
- **Database**: PostgreSQL
- **Authentication**: JWT
- **Payments**: Stripe
- **AI**: OpenAI API
- **Styling**: CSS Modules
- **Charts**: Recharts

## Getting Started

### Prerequisites

- Node.js 18+ 
- PostgreSQL database
- OpenAI API key (optional, for AI features)
- Stripe account (for payment plans)

### Installation

1. Clone the repository:
```bash
git clone <your-repo-url>
cd AccountIfy
```

2. Install dependencies:
```bash
npm install
```

3. Set up environment variables:

Copy `.env.example` to `.env` and fill in your values:
```bash
cp .env.example .env
```

Required environment variables:
- `DATABASE_URL` - PostgreSQL connection string
- `JWT_SECRET` - Secret key for JWT tokens
- `OPENAI_API_KEY` - OpenAI API key (optional)
- `STRIPE_SECRET_KEY` - Stripe secret key
- `NEXT_PUBLIC_STRIPE_PUBLISHABLE_KEY` - Stripe publishable key
- `STRIPE_WEBHOOK_SECRET` - Stripe webhook secret
- `STRIPE_STARTER_PRICE_ID` - Stripe price ID for Starter plan
- `STRIPE_PROFESSIONAL_PRICE_ID` - Stripe price ID for Professional plan
- `NEXT_PUBLIC_APP_URL` - Your app URL (e.g., http://localhost:3000)

4. Set up the database:

The database tables will be created automatically when you first run the app. Make sure PostgreSQL is running and the database exists.

5. Run the development server:

```bash
npm run dev
```

Open [http://localhost:3000](http://localhost:3000) in your browser.

## Stripe Setup

1. Create a Stripe account at [stripe.com](https://stripe.com)
2. Create products and prices for:
   - Starter plan ($9.99/month)
   - Professional plan ($29.99/month)
3. Get the Price IDs and add them to your `.env` file
4. Set up webhook endpoint: `/api/subscriptions/webhook`
5. Add webhook secret to `.env`

## Payment Plans

### Free Plan
- Up to 50 transactions/month
- Basic reports
- Manual categorization

### Starter Plan ($9.99/month)
- Up to 500 transactions/month
- AI-powered categorization
- AI invoice extraction
- Advanced reports
- Email support

### Professional Plan ($29.99/month)
- Unlimited transactions
- Unlimited invoices
- All AI features
- Advanced analytics
- Priority support
- Export capabilities

## Deployment to Vercel

1. Push your code to GitHub
2. Import your repository in Vercel
3. Add all environment variables in Vercel dashboard
4. Deploy!

The app is automatically configured for Vercel with:
- Serverless API routes
- Edge-ready configuration
- Optimized build settings

## Project Structure

```
AccountIfy/
├── app/
│   ├── api/              # API routes
│   │   ├── auth/         # Authentication endpoints
│   │   ├── subscriptions/# Stripe subscription endpoints
│   │   ├── transactions/ # Transaction endpoints
│   │   └── ai/           # AI endpoints
│   ├── dashboard/        # Dashboard page
│   ├── login/            # Login page
│   ├── register/         # Registration page
│   ├── pricing/          # Pricing page
│   └── layout.tsx        # Root layout
├── components/           # React components
├── context/              # React context providers
├── lib/                  # Utility libraries
│   ├── db.ts            # Database connection
│   ├── auth.ts          # Authentication utilities
│   ├── plans.ts         # Payment plan definitions
│   └── aiService.ts     # AI service integration
└── vercel.json          # Vercel configuration
```

## API Endpoints

### Authentication
- `POST /api/auth/register` - Register new user
- `POST /api/auth/login` - Login user
- `GET /api/auth/me` - Get current user

### Transactions
- `GET /api/transactions` - Get all transactions
- `POST /api/transactions` - Create transaction
- `PUT /api/transactions/[id]` - Update transaction
- `DELETE /api/transactions/[id]` - Delete transaction

### Subscriptions
- `POST /api/subscriptions/create-checkout` - Create Stripe checkout session
- `POST /api/subscriptions/webhook` - Stripe webhook handler

### Reports
- `GET /api/reports/summary` - Get financial summary

### AI
- `POST /api/ai/insights` - Generate AI financial insights

## License

MIT

## Contributing

Contributions are welcome! Please feel free to submit a Pull Request.
