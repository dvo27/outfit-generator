# Outfit Generator

A browser-based outfit generator built with Next.js, React, and Tailwind CSS.

## Features

### Frontend Features
- Drag-and-drop image upload for shirts and pants
- Image compression and optimization
- Random outfit generation
- Manual outfit selection with hover effects
- Animated upload success alerts
- Add more clothes functionality

Uploaded clothing images stay in browser memory and are cleared when the page is refreshed. The app currently has no sign-in or database requirement.

## Possible future ETL work (not implemented)

### 1. Data Extraction Layer
- Extract image metadata (dimensions, file size, format)
- Track user interactions (clicks, uploads, outfit selections)
- Collect outfit generation patterns
- Extract weather data for outfit recommendations

### 2. Data Transformation Layer
- Normalize image data for consistent storage
- Aggregate user preferences and patterns
- Process weather data for outfit suggestions
- Generate analytics insights

### 3. Data Loading Layer
- Store processed data in PostgreSQL/MySQL
- Cache frequently accessed data in Redis
- Load analytics data for dashboard
- Feed recommendation engine

## Tech Stack

### Frontend
- Next.js 14 with App Router
- React 18 with hooks
- Tailwind CSS for styling
- Framer Motion for animations
- React Dropzone for file uploads
- Browser Image Compression

## Project Structure

```
outfit-generator-next/
├── src/
│   ├── app/                    # Next.js app router
│   ├── components/             # React components
│   ├── lib/                    # Utility functions
│   └── types/                  # TypeScript type definitions
```

## Getting Started

1. Install dependencies:
```bash
npm install
```

2. Run the development server:
```bash
npm run dev
```

3. Open http://localhost:3000. No OAuth credentials or database setup is needed.

## Possible future ETL workflows (not implemented)

### Daily Data Pipeline
1. Extract user interaction data
2. Transform and aggregate analytics
3. Load into analytics database
4. Update recommendation engine

### Image Processing Pipeline
1. Extract image metadata
2. Transform images (resize, compress, format)
3. Load processed images to CDN
4. Update image database records

### Weather Integration Pipeline
1. Extract weather data from APIs
2. Transform into outfit recommendations
3. Load recommendations into cache
4. Update outfit suggestion engine

## Future Enhancements

- Machine learning for outfit recommendations
- Real-time data streaming with WebSockets
- Advanced analytics dashboard
- A/B testing framework
- Multi-tenant architecture
- Cloud deployment with Docker/Kubernetes
