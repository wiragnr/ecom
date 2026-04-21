# Setup Instructions for Ecom Project

## Prerequisites
- Node.js (version 14 or above)
- npm (Node Package Manager)
- Supabase account
- Stripe account

## Supabase Setup Steps
1. Sign in to your Supabase account.
2. Create a new project.
3. Configure your database settings as needed.
4. Note your Supabase URL and Anon Key, as you'll need these for environment variables.

## Stripe Setup
1. Sign in to your Stripe account.
2. Create a new product to test.
3. Note your Stripe API keys (both publishable and secret keys).

## Cloning Repository
Run the following command to clone the repository:
```bash
git clone https://github.com/wiragnr/ecom.git
cd ecom
```

## Installing Dependencies
Once in the project directory, run:
```bash
npm install
```

## Configuring Environment Variables
Create a `.env` file in the root of your project and add the following:
```plaintext
SUPABASE_URL=your_supabase_url
SUPABASE_ANON_KEY=your_supabase_anon_key
STRIPE_PUBLIC_KEY=your_stripe_public_key
STRIPE_SECRET_KEY=your_stripe_secret_key
```

## Running Frontend and Backend Servers
### Running Frontend
Navigate to the frontend directory and run:
```bash
npm start
```

### Running Backend
Navigate to the backend directory and run:
```bash
npm run start
```

Make sure both servers are running. You can now access the application in your browser!