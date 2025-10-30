# EventScope - AI Event Finder App

EventScope is a modern full-stack web application that uses Google Gemini AI to help users find events based on natural language descriptions.

## Features

- **Natural Language Search**: Describe events in plain English (e.g., "live music tonight", "family-friendly festival this weekend")
- **AI-Powered Understanding**: Google Gemini API parses and understands user intent
- **Location-Aware**: Uses browser geolocation for hyperlocal event recommendations
- **Multiple Event Sources**: Integrates with Eventbrite, Ticketmaster, and Meetup APIs
- **Rich Event Display**: Shows event details with images, dates, locations, and descriptions
- **Interactive Features**: "Open in Maps", "Add to Calendar", bookmark, and share buttons
- **Search History**: Locally stored search history for quick access

## Tech Stack

- **Frontend**: React + TypeScript + Tailwind CSS + Vite
- **Backend**: Node.js + Express
- **AI**: Google Gemini API
- **Styling**: Tailwind CSS with shadcn/ui components
- **Icons**: Lucide React

## Quick Start

1. **Clone and Install**:
   ```bash
   cd EventScope
   npm install
   npm run install:all
   ```

2. **Environment Setup**:
   ```bash
   cp .env.example .env
   # Add your Google Gemini API key to .env
   ```

3. **Get API Keys**:
   - **Google Gemini API**: Visit [Google AI Studio](https://makersuite.google.com/app/apikey)
   - **Eventbrite API** (optional): [Eventbrite API](https://www.eventbrite.com/platform/api)
   - **Ticketmaster API** (optional): [Ticketmaster Developer](https://developer.ticketmaster.com/)

4. **Run Development Server**:
   ```bash
   npm run dev
   ```

   This starts both backend (port 3001) and frontend (port 3000) servers.

## Project Structure

```
EventScope/
├── backend/                 # Node.js Express server
│   ├── src/
│   │   ├── controllers/     # Route controllers
│   │   ├── services/        # Business logic & API integrations
│   │   ├── utils/          # Helper functions
│   │   └── app.js          # Express app setup
│   └── package.json
├── frontend/               # React TypeScript app
│   ├── src/
│   │   ├── components/     # React components
│   │   ├── services/       # API calls
│   │   ├── types/          # TypeScript definitions
│   │   ├── utils/          # Helper functions
│   │   └── App.tsx         # Main app component
│   └── package.json
├── package.json            # Root package.json
└── README.md
```

## API Endpoints

- `POST /api/events/search` - Search for events using natural language
- `GET /api/events/history` - Get search history (if implemented with backend storage)

## Example Queries

Try these example searches:
- "live music tonight in downtown"
- "family-friendly events this weekend"
- "tech meetups near me"
- "outdoor festivals in the next month"
- "comedy shows on Friday evening"

## Development

- **Backend**: `npm run backend:dev` (runs on port 3001)
- **Frontend**: `npm run frontend:dev` (runs on port 3000)
- **Both**: `npm run dev` (runs both concurrently)

## Deployment

1. Build the frontend: `npm run build`
2. Deploy backend to your preferred platform (Heroku, Railway, etc.)
3. Deploy frontend build to Netlify, Vercel, or similar

## Contributing

1. Fork the repository
2. Create a feature branch
3. Make your changes
4. Submit a pull request

## License

MIT License - see LICENSE file for details.
