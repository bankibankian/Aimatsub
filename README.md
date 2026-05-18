# AIMATSUB VTU PLATFORM

A complete production-ready VTU (Virtual Top-Up) fintech platform built with Node.js, Express.js, MongoDB, HTML, CSS, JavaScript, and Bootstrap/Tailwind.

## Features

- User Registration and Login with JWT Authentication
- Password Hashing and Session Management
- Wallet System with Balance Management
- Transaction History and Management
- Airtime Purchase
- Data Bundle Purchase
- Cable TV Subscription
- Electricity Bill Payment
- Recharge Card Printing
- Transfer System
- Admin Dashboard
- User Dashboard
- Agent Dashboard
- Responsive UI with Tailwind CSS
- Dark Mode Support
- Charts and Analytics
- Transaction Receipt Generation
- Live Status Checker
- Referral Code System
- Bonus on Signup
- API Integration Ready
- Security Protection
- Error Handling
- Fraud Detection Logic
- Activity Logs
- User Verification with KYC
- Bank Transfer Integration
- Payment Gateway Integration (Paystack/Flutterwave/Monnify)
- Recharge PIN Generator
- Search and Export Transactions
- Pagination
- Notification System
- Support Chat Section
- FAQ Section
- Contact Section
- Terms and Privacy Pages

## Tech Stack

- **Backend**: Node.js, Express.js
- **Database**: MongoDB
- **Frontend**: HTML, CSS (Tailwind), JavaScript
- **Authentication**: JWT
- **Security**: Helmet, CORS, Rate Limiting
- **Real-time**: Socket.io
- **File Upload**: Multer

## Installation

1. Clone the repository
2. Install dependencies:
   ```bash
   npm install
   ```
3. Set up environment variables in `.env` file
4. Start MongoDB service
5. Run the application:
   ```bash
   npm start
   ```
   or for development:
   ```bash
   npm run dev
   ```

## Environment Variables

Create a `.env` file in the root directory with the following variables:

```
PORT=3000
MONGO_URI=mongodb://localhost:27017/tigopayvtu
JWT_SECRET=your_jwt_secret_key_here
SESSION_SECRET=your_session_secret_key_here
API_KEYS=your_api_keys_here
EMAIL_CONFIG=your_email_config_here
PAYSTACK_KEY=your_paystack_key_here
FLUTTERWAVE_KEY=your_flutterwave_key_here
MONNIFY_KEY=your_monnify_key_here
```

## API Endpoints

### Authentication
- `POST /api/users/register` - Register a new user
- `POST /api/users/login` - Login user
- `GET /api/users/profile` - Get user profile
- `PUT /api/users/profile` - Update user profile

### Transactions
- `POST /api/transactions` - Create a transaction
- `GET /api/transactions` - Get user transactions
- `GET /api/transactions/:id` - Get transaction by ID
- `PUT /api/transactions/:id` - Update transaction status

## Project Structure

```
tigo-pay-vtu-platform/
├── backend/
│   ├── controllers/
│   │   ├── userController.js
│   │   └── transactionController.js
│   ├── models/
│   │   ├── User.js
│   │   └── Transaction.js
│   ├── routes/
│   │   ├── userRoutes.js
│   │   └── transactionRoutes.js
│   ├── middleware/
│   │   └── auth.js
│   ├── services/
│   ├── utils/
├── config/
│   ├── database.js
│   └── auth.js
├── public/
│   ├── css/
│   │   └── main.css
│   ├── js/
│   │   └── main.js
│   └── images/
├── views/
│   ├── admin/
│   ├── user/
│   └── auth/
├── server.js
├── package.json
├── package-lock.json
├── .env
├── index.html
├── login.html
├── register.html
├── dashboard.html
├── success.html
└── README.md
```

## Usage

1. Open `index.html` in your browser for the landing page
2. Register a new account or login
3. Access the dashboard to perform transactions
4. Fund your wallet and make purchases

## Security Features

- JWT Authentication
- Password Hashing with bcrypt
- Rate Limiting
- Helmet Security Headers
- CORS Protection
- Input Validation
- SQL Injection Prevention
- XSS Protection

## Contributing

1. Fork the repository
2. Create a feature branch
3. Commit your changes
4. Push to the branch
5. Create a Pull Request

## License

This project is licensed under the ISC License.

## Support

For support, email support@aimatsub.com or visit our contact page.