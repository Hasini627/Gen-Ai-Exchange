# Google Custom Search API Setup Guide

To get realistic product images from Google, you need to set up the Google Custom Search API:

## Step 1: Create a Google Cloud Project
1. Go to [Google Cloud Console](https://console.developers.google.com/)
2. Create a new project or select an existing one
3. Enable the "Custom Search API"

## Step 2: Create API Key
1. Go to "Credentials" in the Google Cloud Console
2. Click "Create Credentials" → "API Key"
3. Copy your API key

## Step 3: Create Custom Search Engine
1. Go to [Google Custom Search Engine](https://cse.google.com/cse/)
2. Click "Add" to create a new search engine
3. In "Sites to search", enter: `*` (to search the entire web)
4. Click "Create"
5. Go to "Setup" → "Basics" and copy your "Search engine ID"

## Step 4: Configure Environment Variables
Add these to your `.env.local` file:

```bash
GOOGLE_CUSTOM_SEARCH_API_KEY=your_api_key_here
GOOGLE_CUSTOM_SEARCH_CX=your_search_engine_id_here
```

## Step 5: Test the API
The API will now:
1. **First try**: Google Custom Search for real product images
2. **Second try**: OpenAI DALL-E 3 for generated images  
3. **Final fallback**: Local placeholder SVGs

## API Limits
- Google Custom Search: 100 free queries per day
- After that, you'll need to enable billing for more queries

## Benefits
- Real product photos from the web
- High-quality, professional images
- Automatic fallback system
- Caching for performance


