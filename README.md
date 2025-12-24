# ReelRecs

An AI-powered movie recommendation chatbot that uses semantic search to provide personalized film suggestions. Ask ReelRecs for movie recommendations and get intelligent suggestions powered by OpenAI embeddings and GPT-4.

## Features

- 🤖 AI-powered movie recommendations
- 🔍 Semantic search using OpenAI embeddings
- 💬 Conversational chat interface
- ⚡ Built with Vite for fast development

## Prerequisites

Before running this project, you'll need:

1. **OpenAI API Key** - Get it from [OpenAI](https://platform.openai.com/api-keys)
2. **Supabase Account** - Set up at [Supabase](https://supabase.com) with a project containing movie embeddings
3. **Node.js** - Version 14 or higher

## Setup Instructions

1. **Clone the repository**
   ```bash
   git clone <your-github-url>
   cd ReelRecs
   ```

2. **Install dependencies**
   ```bash
   npm install
   ```

3. **Set up environment variables**
    - The project expects a `.env` file in the project root (the same folder that contains `package.json` and `config.js`). Do NOT commit this file.
    - Copy the `.env.example` file to create a local `.env` file **in the project root**:
       - macOS / Linux:
          ```bash
          cp .env.example .env
          ```
       - Windows PowerShell:
          ```powershell
          Copy-Item .env.example .env
          ```
    - Open the new `.env` file and replace the placeholder values with your actual credentials:
       ```ini
       OPENAI_API_KEY=sk-proj-your-actual-key-here
       SUPABASE_URL=https://your-project.supabase.co
       SUPABASE_API_KEY=your-anon-public-key-here
       ```
    - Where to put your keys: paste them into the `.env` file you created in the project root. The app reads these via `process.env` in `config.js`.

    **How to get these credentials:**
    - **OpenAI API Key**: Go to https://platform.openai.com/api-keys, log in, and create a new secret key
    - **Supabase URL & Key**: Go to your Supabase project, navigate to Settings → API, and copy the Project URL and anon public key

    ⚠️ **Security Note**: Never commit your `.env` file to GitHub! It's already in `.gitignore` to keep your keys safe.

4. **Run the project**
   ```bash
   npm start
   ```
   The project will open in your browser at `http://localhost:5173`

## Development

- `npm start` - Start development server
- `npm run dev` - Alternative dev command
- `npm run build` - Build for production
- `npm run preview` - Preview production build

## How It Works

1. User types a movie question or request
2. The input is converted to an embedding vector using OpenAI
3. Supabase searches for semantically similar movie matches
4. GPT-4 generates a friendly, conversational recommendation response

## Technologies Used

- **Vite** - Frontend build tool
- **OpenAI API** - Embeddings and GPT-4
- **Supabase** - Vector database for semantic search
- **JavaScript** - Vanilla JS, no framework

