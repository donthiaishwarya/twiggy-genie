\# Twiggy Genie



Twiggy Genie is an AI-powered food ordering assistant that helps users discover restaurants, explore menus, manage carts, and interact with food-ordering services through a conversational interface.



\## Technology Stack



| Component | Technologies |

|---|---|

| Frontend | React, TypeScript, Vite |

| Backend | Node.js, Express.js |

| Database and Authentication | Supabase |

| AI | Google Gemini API |

| Tool Integration | Model Context Protocol (MCP) |

| MCP Server | Node.js, Express.js, MCP SDK, Zod |



\## Features



\- Restaurant discovery

\- Restaurant menu browsing

\- AI-powered conversational food assistant

\- Cart management

\- Food-ordering workflows

\- Order tracking and cancellation workflows

\- User authentication and profiles

\- Admin dashboard and management features



\## Project Structure



```text

twiggy-genie/

├── frontend/

├── backend/

├── mcp-server/

├── dataset/

├── README.md

└── ARCHITECTURE.md

```



\## Local Setup



\### Requirements



\- Node.js and npm

\- Supabase project

\- Google Gemini API key



\### 1. Clone the repository



```bash

git clone https://github.com/donthiaishwarya/twiggy-genie.git

cd twiggy-genie

```



\### 2. Backend Setup



```bash

cd backend

npm install

```



Create a `.env` file inside the backend directory:



```env

PORT=5000

GEMINI\_API\_KEY=your\_gemini\_api\_key

SUPABASE\_URL=your\_supabase\_project\_url

SUPABASE\_PUBLISHABLE\_KEY=your\_supabase\_publishable\_key

SUPABASE\_SECRET\_KEY=your\_supabase\_secret\_key

MCP\_SERVER\_URL=http://localhost:3001/mcp

```



Start the backend:



```bash

npm run dev

```



\### 3. MCP Server Setup



Open another terminal:



```bash

cd mcp-server

npm install

```



Create a `.env` file:



```env

BACKEND\_URL=http://localhost:5000

```



Start the MCP server:



```bash

npm run dev

```



\### 4. Frontend Setup



Open another terminal:



```bash

cd frontend

npm install

```



Create a `.env` file:



```env

VITE\_API\_URL=http://localhost:5000

```



Start the frontend:



```bash

npm run dev

```



Open the local URL displayed by Vite.



\*\*Note:\*\* Configure the MCP port and endpoint to match the actual server configuration.



\## Environment Variables



| Variable | Purpose |

|---|---|

| GEMINI\_API\_KEY | Gemini API access |

| SUPABASE\_URL | Supabase project URL |

| SUPABASE\_PUBLISHABLE\_KEY | Supabase publishable key |

| SUPABASE\_SECRET\_KEY | Server-side Supabase secret |

| PORT | Backend port |

| MCP\_SERVER\_URL | MCP server endpoint |

| BACKEND\_URL | Backend URL used by MCP |

| VITE\_API\_URL | Backend URL used by frontend |



Never commit `.env` files, API keys, passwords, or private credentials.



\## MCP Tools



The MCP server exposes tools for application functionality:



\- `search\_restaurants`

\- `get\_menu`

\- `add\_to\_cart`

\- `view\_cart`

\- `update\_cart`

\- `remove\_from\_cart`

\- `preview\_order`

\- `place\_order`

\- `track\_order`

\- `cancel\_order`



\## Deployment



| Component | Hosting |

|---|---|

| Frontend | Netlify |

| Backend | Render |

| MCP Server | Render |

| Database and Authentication | Supabase |



\*\*Live Application:\*\* https://twiggy-genie-xi58.netlify.app



\*\*Backend:\*\* https://twiggy-genie-3ltd.onrender.com



\*\*MCP Server:\*\* https://twiggy-genie-mcp-2.onrender.com



Free hosting services may take time to wake up after inactivity.



\## Build Verification



To verify the frontend production build:



```bash

cd frontend

npm install

npm run build

```



The backend and MCP server currently have placeholder test scripts. Test the actual application workflows before claiming they have automated test coverage.



\## Test Accounts



Use your own registered account for testing. Do not publish administrator passwords or private credentials.



\## AI Usage Log



\- Google Gemini API is used for AI-powered functionality.

\- Model Context Protocol is used to expose application tools.

\- AI development tools assisted with parts of development and documentation. Review and understand all generated code before submission.



Update this section to accurately describe the AI tools actually used.



\## License



This project is developed for educational and hackathon purposes.

