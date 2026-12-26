\# Twiggy Genie – System Architecture



\## 1. Overview



Twiggy Genie is an AI-powered food ordering application consisting of three main components:



1\. Frontend – React and TypeScript user interface.

2\. Backend – Node.js and Express API.

3\. MCP Server – Provides application functionality through Model Context Protocol tools.



Supabase provides database and authentication services, while Google Gemini provides AI capabilities.



\## 2. High-Level Architecture



```mermaid

flowchart TD

&#x20;   U\[User] --> F\[React Frontend]

&#x20;   F --> B\[Express Backend]

&#x20;   B --> S\[Supabase Database and Authentication]

&#x20;   B --> G\[Google Gemini API]

&#x20;   B --> M\[MCP Server]

&#x20;   M --> T\[Restaurant and Ordering Tools]

&#x20;   T --> B

```



\## 3. Component Responsibilities



\### Frontend



Location: `frontend/`



Technologies:

\- React

\- TypeScript

\- Vite



Responsibilities:

\- Display the application interface.

\- Allow users to discover restaurants.

\- Display restaurant menus.

\- Support cart and ordering interactions.

\- Provide conversational AI interaction.

\- Display user and admin features.

\- Communicate with the backend using HTTP requests.



\### Backend



Location: `backend/`



Technologies:

\- Node.js

\- Express.js

\- Supabase JavaScript client

\- Google Gemini SDK

\- MCP SDK



Responsibilities:

\- Provide application API endpoints.

\- Handle authentication and user-related operations.

\- Access application data through Supabase.

\- Process restaurant, menu, cart, and order requests.

\- Integrate with Gemini for AI functionality.

\- Communicate with the MCP server.



\### MCP Server



Location: `mcp-server/`



Technologies:

\- Node.js

\- Express.js

\- Model Context Protocol SDK

\- Zod



Responsibilities:

\- Expose application capabilities as MCP tools.

\- Support restaurant discovery and menu retrieval.

\- Provide cart and ordering operations.

\- Communicate with the backend.

\- Validate tool inputs.



\## 4. Application Data Flow



\### Restaurant Discovery



1\. User requests restaurant recommendations.

2\. Frontend sends a request to the backend.

3\. Backend processes the request.

4\. Restaurant data is retrieved from the configured data source.

5\. Results are returned to the frontend.



\### AI Conversation



1\. User enters a message in the frontend.

2\. Backend receives the message.

3\. Backend uses Gemini for AI processing.

4\. Application tools can be accessed through the MCP integration when required.

5\. The response is returned to the frontend.



\### Ordering Workflow



1\. User selects menu items.

2\. Application manages cart operations.

3\. Backend processes ordering requests.

4\. Supabase is used for configured data operations.

5\. Order-related information is returned to the user.



\## 5. MCP Tools



| Tool | Responsibility |

|---|---|

| search\_restaurants | Search restaurants |

| get\_menu | Retrieve restaurant menus |

| add\_to\_cart | Add items to a cart |

| view\_cart | View cart contents |

| update\_cart | Update cart items |

| remove\_from\_cart | Remove cart items |

| preview\_order | Preview an order |

| place\_order | Submit an order |

| track\_order | Retrieve order status |

| cancel\_order | Request order cancellation |



The backend handles application-level processing and data access.



\## 6. Backend API Organization



The backend contains the following API route groups:



\- `/api/restaurants`

\- `/api/menu`

\- `/api/eval`

\- `/api/cart`

\- `/api/orders`

\- `/api/chat`

\- `/api/auth`

\- `/api/admin`

\- `/api/health`

\- `/api/test-db`

\- `/api/profile`



Refer to the backend source code for exact HTTP methods, parameters, and response formats.



\## 7. Database and Authentication



Supabase is used for database and authentication functionality.



The application uses user profiles and roles to distinguish user and administrative functionality.



The exact database tables, relationships, constraints, and access policies are defined in the configured Supabase schema.



\## 8. Security Considerations



\- Store API keys and credentials in environment variables.

\- Never commit `.env` files.

\- Keep Supabase secret credentials on the server.

\- Validate incoming API and MCP tool inputs.

\- Apply authentication and authorization checks.

\- Do not expose administrative passwords or private credentials.



\## 9. Design Decisions and Trade-offs



\### Separate Frontend and Backend



Separating the frontend and backend allows independent development and deployment.



\### MCP Integration



MCP provides a structured interface for AI workflows to interact with application capabilities.



\### Managed Database and Authentication



Supabase provides managed database and authentication services, reducing the need to build these services from scratch.



\### Independent Deployment



The frontend, backend, and MCP server can be deployed independently, making configuration and maintenance easier.



\## 10. Deployment Architecture



```mermaid

flowchart TD

&#x20;   U\[User Browser] --> N\[Netlify Frontend]

&#x20;   N --> R\[Render Backend]

&#x20;   R --> S\[Supabase]

&#x20;   R --> G\[Gemini API]

&#x20;   R --> H\[Render MCP Server]

&#x20;   H --> R

```



Deployment services:



\- Netlify – Frontend hosting

\- Render – Backend hosting

\- Render – MCP server hosting

\- Supabase – Database and authentication

\- Google Gemini –

