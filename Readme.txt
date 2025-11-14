Local Setup for MCP Jam Inspector with Local Convex Backend

This guide explains how to run MCP Jam Inspector fully locally using a local Convex backend, without any cloud Convex project.

You can run everything in two ways:

Manual setup (local Convex + Docker Inspector)

Full Docker Compose setup (recommended)

🏗️ 1. Prerequisites

Before starting, ensure you have:

Node.js (v18+ recommended)

npm

Docker Desktop

Git (optional)

⚙️ 2. Create a Local Convex Backend

We will create a backend that runs fully offline, no Convex account required.

Run:
npm create convex@latest inspector-local


When prompted:

Choose client: none

Login: Start without an account

Continue: Yes

This creates a minimal local Convex project.

🚀 3. Start Local Convex Backend

Inside the project folder:

cd inspector-local
npx convex dev


You should see output like:

Started running a deployment locally at http://127.0.0.1:3210


This is your local Convex HTTP endpoint.

Keep this terminal running.

🐳 4. Run MCP Jam Inspector in Docker (manual method)

If you want to run the Inspector manually:

Run:
docker run -p 3001:3001 ^
  -e CONVEX_HTTP_URL="http://host.docker.internal:3210" ^
  mcpjam/mcp-inspector:latest


Then open:

👉 http://localhost:3001

🔁 5. Full Docker Compose Setup (Recommended)

This method runs Convex + MCP Inspector together automatically.

Create a file named docker-compose.yml:
version: "3.8"

services:
  convex:
    image: convexdev/local
    container_name: convex-local
    ports:
      - "3210:3210"
    networks:
      - mcp-net

  inspector:
    image: mcpjam/mcp-inspector:latest
    container_name: mcp-inspector
    environment:
      CONVEX_HTTP_URL: "http://convex:3210"
    ports:
      - "3001:3001"
    depends_on:
      - convex
    networks:
      - mcp-net

networks:
  mcp-net:
    driver: bridge

Start all services:
docker compose up


Or run in background:

docker compose up -d

🧪 6. Test the Setup
MCP Jam Inspector UI

👉 http://localhost:3001

Convex Dashboard (optional)

👉 http://localhost:6790

(Might vary depending on the convexdev/local image.)

💾 7. Enable Persistent Storage (Optional)

If you want Convex data to survive container restarts, modify the convex service:

volumes:
  - convex_data:/root/.convex

volumes:
  convex_data:

🆘 8. Troubleshooting
❌ Inspector says "CONVEX_HTTP_URL is required"

You forgot to provide:

-e CONVEX_HTTP_URL=


or your compose file didn’t load.

❌ Inspector cannot connect to Convex

Use:

http://convex:3210


inside Docker
and:

http://host.docker.internal:3210


outside Docker (Windows/macOS).

❌ Port already in use

Change the port mapping for Convex or Inspector:

- "3211:3210"
