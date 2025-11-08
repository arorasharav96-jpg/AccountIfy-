# Vercel Deployment Guide

## Quick Deploy to Vercel

1. **Push to GitHub**
   ```bash
   git init
   git add .
   git commit -m "Initial commit"
   git remote add origin <your-github-repo-url>
   git push -u origin main
   ```

2. **Import to Vercel**
   - Go to [vercel.com](https://vercel.com)
   - Click "New Project"
   - Import your GitHub repository
   - Vercel will auto-detect Next.js

3. **Environment Variables**
   Add these in Vercel dashboard → Settings → Environment Variables:

   **Required:**
   - `DATABASE_URL` - Your PostgreSQL connection string
   - `JWT_SECRET` - Random secret string for JWT tokens
   - `STRIPE_SECRET_KEY` - Your Stripe secret key (starts with `sk_`)
   - `NEXT_PUBLIC_STRIPE_PUBLISHABLE_KEY` - Your Stripe publishable key (starts with `pk_`)
   - `STRIPE_WEBHOOK_SECRET` - Webhook secret from Stripe
   - `STRIPE_STARTER_PRICE_ID` - Price ID for Starter plan
   - `STRIPE_PROFESSIONAL_PRICE_ID` - Price ID for Professional plan
   - `NEXT_PUBLIC_APP_URL` - Your Vercel app URL (e.g., `https://your-app.vercel.app`)

   **Optional:**
   - `OPENAI_API_KEY` - For AI features
   - `NODE_ENV` - Set to `production`

4. **Database Setup**
   - Use Vercel Postgres, Supabase, or any PostgreSQL provider
   - Run the init endpoint: `GET https://your-app.vercel.app/api/init`
   - Or manually run the SQL from `lib/db.ts`

5. **Stripe Webhook Setup**
   - In Stripe Dashboard → Developers → Webhooks
   - Add endpoint: `https://your-app.vercel.app/api/subscriptions/webhook`
   - Select events:
     - `checkout.session.completed`
     - `customer.subscription.updated`
     - `customer.subscription.deleted`
   - Copy the webhook signing secret to `STRIPE_WEBHOOK_SECRET`

6. **Deploy!**
   - Click "Deploy" in Vercel
   - Wait for build to complete
   - Your app is live! 🚀

## Stripe Product Setup

1. Create products in Stripe Dashboard:
   - **Starter Plan**: $9.99/month (recurring)
   - **Professional Plan**: $29.99/month (recurring)

2. Copy the Price IDs (start with `price_`) to environment variables

## Database Initialization

After deployment, initialize the database by visiting:
```
https://your-app.vercel.app/api/init
```

Or run the SQL manually from `lib/db.ts` in your database.

## Post-Deployment Checklist

- [ ] Database initialized
- [ ] Environment variables set
- [ ] Stripe webhook configured
- [ ] Test registration/login
- [ ] Test subscription flow
- [ ] Verify AI features (if OpenAI key is set)

## Troubleshooting

**Build fails:**
- Check environment variables are set
- Ensure TypeScript compiles without errors

**Database connection fails:**
- Verify `DATABASE_URL` is correct
- Check database allows connections from Vercel IPs
- Ensure SSL is enabled for production

**Stripe webhook fails:**
- Verify webhook secret matches
- Check webhook endpoint URL is correct
- Ensure events are selected in Stripe dashboard

