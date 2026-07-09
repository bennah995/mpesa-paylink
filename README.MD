# Mpesa-Paylink

A self-hosted M-Pesa payment link generator built with Node.js, Express, SQLite and React — featuring STK Push integration, Daraja API webhook callbacks, and automatic PDF receipt generation.

## Features

- Generate shareable payment links for clients
- Trigger M-Pesa STK Push prompts directly to customer phones
- Handle Daraja API webhook callbacks automatically
- Generate and store PDF receipts on successful payment
- Track payment status in real time
- SQLite database for lightweight local storage

## Tech Stack

- **Backend:** Node.js, Express, sqlite
- **Frontend:** React, Axios, React Router
- **Payment:** Safaricom Daraja API (M-Pesa STK Push)
- **Other:** ngrok (local tunneling), dotenvx, PDFKit

## Getting Started

### Prerequisites

- Node.js 
- A Safaricom Daraja API account
- ngrok for local webhook testing

### Installation

```bash
# Clone the repository
git clone https://github.com/bennah995/mpesa-paylink.git

# Install server dependencies
cd server
npm install

# Install client dependencies
cd ../client
npm install
```

### Environment Variables

Create a `.env` file in the `server` folder:

```env
PORT=5000
MPESA_CONSUMER_KEY=your_consumer_key
MPESA_CONSUMER_SECRET=your_consumer_secret
MPESA_SHORTCODE=174379
MPESA_PASSKEY=your_passkey
MPESA_CALLBACK_URL=https://your-ngrok-url/api/mpesa/callback
APP_URL=http://localhost:3000
```

### Running the App

```bash
# Start the backend
cd server
npm run dev

# Start the frontend
cd client
npm start

# Start ngrok tunnel
ngrok http 5000
```

## How It Works

1. Create a payment link for a client with their name, phone, amount, and description
2. Share the generated link with the client
3. Client opens the link, confirms their phone number, and clicks Pay
4. An M-Pesa STK Push prompt is sent to their phone
5. Client enters their PIN to complete payment
6. Daraja API sends a callback to your server
7. Payment status updates and a PDF receipt is generated automatically

## API Endpoints

| Method | Endpoint | Description |
|--------|----------|-------------|
| POST | /api/links | Create a payment link |
| GET | /api/links | List all payment links |
| POST | /api/pay | Initiate STK Push |
| POST | /api/mpesa/callback | Daraja webhook callback |
| GET | /api/payment-status/:linkId | Check payment status |
| GET | /api/receipts/:linkId | Download PDF receipt |
