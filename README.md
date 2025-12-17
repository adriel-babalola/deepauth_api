# DeepAuth Backend - AI-Powered News Fact Checker

An intelligent backend service that verifies news claims using Google's Gemini AI with real-time web search capabilities. This API analyzes claims against current news sources to provide accurate fact-checking results.

## 🎯 Features

- **AI-Powered Verification**: Uses Google Gemini 2.0 Flash for intelligent claim analysis
- **Real-Time Web Search**: Integrates with Google Search for current news data
- **Rate Limiting**: Built-in protection with Upstash Redis rate limiting
- **CORS Support**: Configured for secure cross-origin requests
- **Health Checks**: Endpoint monitoring for service reliability
- **Comprehensive Logging**: Detailed request and response tracking
- **Production Ready**: Error handling, input validation, and security middleware

## 📋 Prerequisites

- Node.js 16+ 
- npm or yarn
- Google API Key (for Gemini AI)
- Upstash Redis credentials (optional, for rate limiting)

## 🚀 Installation

1. **Clone the repository**
   ```bash
   git clone <repository-url>
   cd deepauth_api
   ```

2. **Install dependencies**
   ```bash
   npm install
   ```

3. **Create `.env` file**
   ```bash
   cp .env.example .env
   ```

4. **Configure environment variables**
   ```env
   # Required
   GOOGLE_API_KEY=your_google_api_key_here
   
   # Optional
   PORT=5000
   NODE_ENV=development
   FRONTEND_URL=http://localhost:3000
   
   # Rate Limiting (optional)
   UPSTASH_REDIS_REST_URL=your_upstash_url
   UPSTASH_REDIS_REST_TOKEN=your_upstash_token
   ```

## 📚 Environment Variables

| Variable | Type | Required | Description |
|----------|------|----------|-------------|
| `GOOGLE_API_KEY` | string | ✅ | Google Gemini API key from [AI Studio](https://aistudio.google.com/apikey) |
| `PORT` | number | ❌ | Server port (default: 5000) |
| `NODE_ENV` | string | ❌ | Environment mode (development/production) |
| `FRONTEND_URL` | string | ❌ | Frontend origin for CORS (production only) |
| `UPSTASH_REDIS_REST_URL` | string | ❌ | Upstash Redis REST API URL |
| `UPSTASH_REDIS_REST_TOKEN` | string | ❌ | Upstash Redis REST API token |

## 🏃 Getting Started

### Development Mode
```bash
npm run dev
```
Starts the server with hot-reload using Nodemon on `http://localhost:5000`

### Production Mode
```bash
npm start
```

## 📡 API Endpoints

### POST `/api/verify`
Verify a news claim using AI-powered fact checking.

**Request:**
```json
{
  "claim": "Your news claim to verify (10-500 characters)"
}
```

**Response:**
```json
{
  "claim": "The verified claim",
  "verdict": "TRUE|FALSE|UNCLEAR",
  "confidence": 0.95,
  "explanation": "Detailed explanation of the verification",
  "sources": ["source1", "source2"],
  "processingTime": 1234
}
```

**Rate Limits:**
- 5 requests per 60 seconds per IP (with Upstash)
- 20 general API requests per 60 seconds per IP

### GET `/health`
Check service health status.

**Response:**
```json
{
  "status": "healthy",
  "gemini": "connected",
  "timestamp": "2025-12-17T10:30:00Z"
}
```

## 📁 Project Structure

```
deepauth_api/
├── src/
│   ├── server.js           # Express server setup
│   ├── config/
│   │   └── upstash.js      # Rate limiter configuration
│   ├── middleware/
│   │   └── rateLimiter.js  # Rate limiting middleware
│   ├── routes/
│   │   └── verify.js       # Verification endpoint
│   └── services/
│       └── geminiService.js # Gemini AI integration
├── .env                     # Environment variables
├── .gitignore              # Git ignore rules
├── package.json            # Dependencies
├── nodemon.json            # Nodemon configuration
└── README.md               # This file
```

## 🔧 Technologies

- **Express.js** - Web framework
- **Google Generative AI** - Gemini AI integration
- **Upstash** - Redis-based rate limiting
- **Axios** - HTTP client
- **Cheerio** - HTML parsing
- **Chalk** - Terminal styling
- **Cors** - Cross-Origin Resource Sharing
- **Dotenv** - Environment variable management

## 🛡️ Security Features

- **CORS Protection**: Configured for specific origins
- **Rate Limiting**: Prevents abuse with configurable limits
- **Input Validation**: Claim length and type validation
- **Proxy Trust**: Handles X-Forwarded-For headers
- **Error Handling**: Graceful error responses

## 📊 Request Validation

The `/api/verify` endpoint validates:
- **Claim presence**: Must be provided
- **Claim type**: Must be a string
- **Claim length**: 10-500 characters
- **Rate limiting**: Based on IP address

## 🐛 Error Handling

The API returns appropriate HTTP status codes:

| Code | Meaning |
|------|---------|
| `200` | Successful verification |
| `400` | Invalid request (missing/invalid claim) |
| `429` | Rate limit exceeded |
| `500` | Server error |
| `503` | Service unavailable |

## 📝 Development

### Adding Dependencies
```bash
npm install package-name
```

### Development Commands
- `npm run dev` - Start with hot-reload
- `npm start` - Start production server

### Code Structure
- Keep business logic in `services/`
- Route handlers in `routes/`
- Middleware in `middleware/`
- Configuration in `config/`

## 🚀 Deployment

### Heroku
```bash
git push heroku main
```

### Docker
```bash
docker build -t deepauth-api .
docker run -p 5000:5000 --env-file .env deepauth-api
```

### Environment Setup
Set all required environment variables on your hosting platform.

## 🤝 Contributing

1. Create a new branch: `git checkout -b feature/your-feature`
2. Make your changes
3. Commit: `git commit -am 'Add new feature'`
4. Push: `git push origin feature/your-feature`
5. Submit a pull request

## 📄 License

See LICENSE file for details.

## 🆘 Troubleshooting

### "GOOGLE_API_KEY is not set"
- Ensure `.env` file exists
- Add `GOOGLE_API_KEY=your_key` to `.env`
- Restart the server

### Rate limiting not working
- Upstash Redis credentials are optional
- Without them, rate limiting is disabled
- Add credentials to `.env` to enable

### CORS errors
- In development: Allows `http://localhost:3000` and `http://localhost:5173`
- In production: Set `FRONTEND_URL` environment variable

## 📞 Support

For issues or questions, please open an issue on the repository.

---

**Version**: 2.1.0  
**Last Updated**: December 17, 2025
