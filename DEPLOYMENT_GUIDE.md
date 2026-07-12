# Deployment Guide: InsightView AI Investment Research Agent

This guide provides step-by-step instructions to deploy your **InsightView** application, hosting the React frontend on **Vercel** and the Node.js backend on **Render**.

---

## Prerequisites

1. A **GitHub**, **GitLab**, or **Bitbucket** repository containing your code.
2. A **Vercel** account (linked to your GitHub).
3. A **Render** account (linked to your GitHub).
4. API Keys for the market data and AI services (e.g. Gemini, Groq, Finnhub, etc.).

---

## Part 1: Deploy Backend on Render

Render will host the Node.js Express server. We have provided a `render.yaml` Blueprint specification, which automates the setup.

### Option A: Using Render Blueprints (Recommended & Simplest)

1. Log in to your [Render Dashboard](https://dashboard.render.com/).
2. Click the **New +** button in the top right corner, then select **Blueprint**.
3. Connect your GitHub repository containing this project.
4. Render will detect the `render.yaml` file in the root directory.
5. In the blueprint setup page:
   - Provide a unique **Service Group Name** (e.g., `insightview-group`).
   - You will see a list of environment variables. Enter the values for each API key (e.g., `GEMINI_API_KEY`, `FINNHUB_API_KEY`, etc.).
6. Click **Apply**.
7. Render will spin up the `insightview-backend` web service.
8. Once the build and deployment succeed, copy your service's URL (e.g., `https://insightview-backend.onrender.com`).

---

### Option B: Manual Web Service Setup (Alternative)

If you prefer to configure the service manually through the Render dashboard:

1. Click **New +** -> **Web Service**.
2. Select your repository.
3. Configure the following settings:
   - **Name**: `insightview-backend`
   - **Region**: Select a region close to your user base.
   - **Branch**: `main` (or your default branch)
   - **Root Directory**: `server`
   - **Runtime**: `Node`
   - **Build Command**: `npm install`
   - **Start Command**: `npm start`
4. Expand the **Advanced** section:
   - Add the following environment variables (click **Add Environment Variable**):
     - `PORT` = `5000` (Render will override this, but it's good to define)
     - `NODE_ENV` = `production`
     - `API_REQUEST_TIMEOUT_MS` = `10000`
     - `API_REQUEST_RETRIES` = `2`
     - `GEMINI_API_KEY` = *[Your Gemini API Key]*
     - `GEMINI_MODEL` = `gemini-2.5-flash`
     - `FINNHUB_API_KEY` = *[Your Finnhub API Key]*
     - `FMP_API_KEY` = *[Your FMP API Key]*
     - `ALPHA_VANTAGE_API_KEY` = *[Your Alpha Vantage API Key]*
     - `TWELVE_DATA_API_KEY` = *[Your Twelve Data API Key]*
     - `NEWS_API_KEY` = *[Your News API Key]*
     - `MARKETAUX_API_KEY` = *[Your Marketaux API Key]*
     - `OPENROUTER_API_KEY` = *[Your OpenRouter API Key]*
     - `OPENROUTER_MODEL` = `openai/gpt-4o-mini`
     - `GROQ_API_KEY` = *[Your Groq API Key]*
     - `GROQ_MODEL` = `llama-3.1-8b-instant`
5. Click **Create Web Service**.
6. Once the service deploys, copy the public URL provided at the top of the page.

---

## Part 2: Deploy Frontend on Vercel

Vercel will host the React frontend. Vercel automatically detects the Vite configuration and builds the site.

1. Log in to the [Vercel Dashboard](https://vercel.com/).
2. Click **Add New...** -> **Project**.
3. Import your GitHub repository.
4. Configure the project settings:
   - **Project Name**: `insightview-client`
   - **Framework Preset**: `Vite` (automatically detected)
   - **Root Directory**: `client` *(Make sure to click "Edit" next to Root Directory and select the `client` folder!)*
5. Under **Build and Output Settings**, keep the default values:
   - Build Command: `npm run build` or `vite build`
   - Output Directory: `dist`
6. Expand the **Environment Variables** section:
   - Add the key `VITE_API_BASE_URL` and set its value to your Render backend URL (e.g., `https://insightview-backend.onrender.com`).
   - *Note: Do not include a trailing slash in the URL.*
7. Click **Deploy**.
8. Vercel will build the frontend and host it. Once finished, click on the preview image to visit your live site!

---

## Part 3: Verification & Diagnostics

To ensure both applications are communicating correctly:

1. **Verify Backend Status**:
   - Visit `https://<your-render-url>.onrender.com/` in your browser.
   - You should see the following JSON response:
     ```json
     {
       "success": true,
       "message": "Investment Research API Running"
     }
     ```
2. **Verify Frontend Integration**:
   - Open your deployed Vercel site in your browser.
   - Open Developer Tools (F12) -> **Network** tab.
   - Search for a company or trigger an analysis.
   - Confirm that API requests (e.g., `/api/analyze`) are sent to `https://<your-render-url>.onrender.com/api/analyze` and return status code `200 OK`.

---

## Troubleshooting

- **Server spin-up delays on Render (Free Plan)**:
  - If you are on Render's Free tier, the server will automatically spin down (sleep) after 15 minutes of inactivity. When a user first loads the frontend, the backend might take 50–90 seconds to wake up. This is a standard limitation of the Render Free Plan. To avoid this, upgrade to a "Starter" or higher web service plan.
- **CORS Issues**:
  - The server is pre-configured with a broad CORS policy (`app.use(cors())`), allowing all origins by default. This avoids CORS blocking during deployment.
- **Environment Variables failing to load**:
  - In Vite, environment variables must start with the prefix `VITE_` to be exposed to client-side code (e.g., `VITE_API_BASE_URL`).
  - For the backend, standard `process.env.*` variables are used. Make sure they are typed exactly as listed above.
