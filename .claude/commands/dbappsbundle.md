---
description: Create a React + FastAPI app with MUI, Framer Motion, and Databricks deployment as an asset bundle with SSO
---

Create a new React + FastAPI application configured as a Databricks Asset Bundle with built-in SSO support and the following structure and features:

## Project Structure
Create a project configured as a Databricks Asset Bundle with the following structure:
- `src/` - Application source code
  - `frontend/` - React application with TypeScript, MUI, and Framer Motion
  - `backend/` - FastAPI application with Databricks SSO support
- `databricks.yml` - Asset bundle configuration
- `.databricks/` - Bundle metadata and state
- `resources/` - Databricks resource configurations
  - `app.yml` - Databricks app resource definition
- `build.py` - Build script to compile everything for deployment
- `requirements.txt` - Python dependencies for the bundle

## Frontend Requirements
Create a React application in the `src/frontend/` folder with:

1. **Dependencies**: Install React, TypeScript, MUI (@mui/material, @mui/icons-material, @emotion/react, @emotion/styled), and Framer Motion

2. **App Structure**:
   - Top AppBar with title, menu button, user profile display, and API Docs link
     - Title should use flexGrow: 1 to push items to the right
     - Display authenticated user's email/name from SSO
     - API Docs button with Api icon that links to `/docs` (opens in new tab)
   - Retractable Drawer navigation on the left side that:
     - Starts in expanded mode showing text labels
     - Can be minimized to icon-only mode
     - Has smooth transitions using Framer Motion
   - Main content area that adjusts based on drawer state
   - Include sample navigation items (Dashboard, Analytics, Reports, Settings)
   - User profile section showing SSO authentication status

3. **Authentication Integration**:
   - Fetch user info from `/api/auth/status` endpoint
   - Display user email and authentication source
   - Show different UI for authenticated vs unauthenticated states

4. **Styling**: Use MUI theming with a modern color scheme

5. **Build Configuration**: Configure Vite to output static files to `src/frontend/dist` with proper base path

## Backend Requirements with Databricks SSO
Create a FastAPI application in the `src/backend/` folder with:

1. **Dependencies**:
   ```
   fastapi==0.104.1
   uvicorn[standard]==0.24.0
   python-dotenv==1.0.0
   httpx==0.25.1
   pyjwt==2.8.0
   cryptography==41.0.7
   databricks-sdk==0.18.0
   ```

2. **SSO Authentication Handler**:
   Implement multi-method authentication that supports:
   - OBO (On-Behalf-Of) authorization via x-forwarded-email header
   - U2M OAuth via x-forwarded-access-token header
   - Cookie-based authentication
   - M2M OAuth fallback using Databricks SDK

3. **API Endpoints**:
   - `/api/health` - Health check endpoint
   - `/api/auth/status` - Check authentication status and return user info
   - `/api/user/profile` - Get current user's profile with SSO info
   - `/api/data` - Sample protected data endpoint
   - `/api/workspace/info` - Get Databricks workspace information
   - Static file serving from `../frontend/dist` directory
   - CORS middleware configured for local development
   - Catch-all route to serve React app for client-side routing

4. **SSO Implementation**:
   Copy the exact authentication logic from the dbusersdemo repository:
   - Priority-based authentication checking (OBO → U2M → Cookie → M2M)
   - Proper header extraction and JWT decoding
   - User info normalization across different auth methods
   - Source tracking to identify which auth method was used

## Databricks Asset Bundle Configuration

### databricks.yml
Create the main bundle configuration file:
```yaml
bundle:
  name: APP_NAME_PLACEHOLDER

workspace:
  host: ${var.workspace_host}

variables:
  workspace_host:
    description: Databricks workspace URL
    default: https://YOUR_WORKSPACE.databricks.com

  catalog:
    description: Unity Catalog name
    default: main

  schema:
    description: Schema name
    default: default

include:
  - resources/*.yml

targets:
  dev:
    mode: development
    workspace:
      host: ${var.workspace_host}
    variables:
      app_name: ${bundle.name}-dev

  staging:
    mode: staging
    workspace:
      host: ${var.workspace_host}
    variables:
      app_name: ${bundle.name}-staging

  prod:
    mode: production
    workspace:
      host: ${var.workspace_host}
    variables:
      app_name: ${bundle.name}
```

### resources/app.yml
Create the Databricks app resource definition:
```yaml
resources:
  apps:
    APP_NAME_PLACEHOLDER:
      name: ${var.app_name}
      description: "React + FastAPI application with Databricks SSO"

      source_code_path: ${workspace.file_path}/src

      config:
        command:
          - "uvicorn"
          - "backend.app:app"
          - "--host"
          - "0.0.0.0"
          - "--port"
          - "8000"

        env:
          - name: ENV
            value: "production"
          - name: PORT
            value: "8000"
          - name: DEBUG
            value: "False"
          - name: DATABRICKS_HOST
            value: ${workspace.host}

      resources:
        cpu: "1"
        memory: "2Gi"

      permissions:
        - user_name: ${workspace.current_user.userName}
          level: CAN_MANAGE
```

## Build Script (build.py)
Create a build script that:
- Installs frontend dependencies
- Builds the React app to static files
- Copies static files to backend/static for production serving
- Ensures backend has required dependencies
- Validates bundle configuration
- Prepares the project for deployment via `databricks bundle deploy`

## Bundle Deployment Scripts

### deploy.sh
Create a deployment script for the bundle:
```bash
#!/bin/bash
# Deploy Databricks Asset Bundle

# Validate bundle
databricks bundle validate

# Deploy to target environment (default: dev)
TARGET=${1:-dev}
databricks bundle deploy -t $TARGET

# Show deployment status
databricks bundle run -t $TARGET APP_NAME_PLACEHOLDER
```

## Development Setup
Include instructions for:
- Local development (frontend on port 5173, backend on port 8000)
- Building for production using `python build.py`
- Bundle validation: `databricks bundle validate`
- Deploying bundle: `databricks bundle deploy -t dev`
- Managing different targets (dev, staging, prod)

## Claude Code Instructions
Create a `.claude/instructions.md` file with:
```markdown
# Instructions for Claude Code

## Deploying This Databricks Asset Bundle

This project is configured as a Databricks Asset Bundle with built-in SSO support.

### Prerequisites
- Databricks CLI installed: `pip install databricks-cli`
- Bundle extension: `databricks bundle --help`
- Workspace with OBO authorization enabled for SSO

### Deployment Commands

Deploy to development:
\```bash
databricks bundle deploy -t dev
\```

Deploy to production:
\```bash
databricks bundle deploy -t prod
\```

### SSO Configuration
The app automatically detects and uses the appropriate authentication method:
1. OBO (On-Behalf-Of) - Shows actual user email
2. U2M OAuth - Full token passthrough
3. M2M OAuth - Service principal fallback

Check authentication status at: `/api/auth/status`
```

## README
Create a comprehensive README.md with:
- Quick deploy commands for the bundle
- SSO setup instructions referencing workspace configuration
- Bundle structure explanation
- API documentation with authentication details
- Troubleshooting guide for common SSO issues
- Development vs production authentication flows

## Important SSO Notes
- The app MUST include the exact authentication handler from dbusersdemo
- Support all four authentication methods (OBO, U2M, Cookie, M2M)
- Display authentication source in the UI for debugging
- Include detailed logging for authentication attempts
- Workspace must have "Databricks Apps - On-Behalf-Of User Authorization" enabled for user SSO

## Bundle-Specific Features
- Multi-target deployment (dev, staging, prod)
- Environment-specific configurations
- Unity Catalog integration ready
- Resource permissions management
- Bundle state tracking in .databricks/
- Automated validation before deployment

Ensure all files are properly configured with TypeScript types, proper imports, production-ready code, and complete Databricks Asset Bundle structure.