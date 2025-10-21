# Databricks Asset Bundle Structure Documentation

## What are Databricks Asset Bundles?

Databricks Asset Bundles are a unified way to package, deploy, and manage Databricks resources and applications. They provide a declarative, version-controlled approach to deploying code, configurations, and resources to Databricks workspaces. Asset Bundles enable:

- **Infrastructure as Code**: Define all resources (apps, jobs, pipelines, etc.) in YAML configuration files
- **Multi-environment deployment**: Easily deploy to development, staging, and production with environment-specific configurations
- **Consistent deployments**: Ensure reproducible deployments across different workspaces
- **CI/CD integration**: Integrate with GitHub Actions, Azure DevOps, or other CI/CD systems
- **State management**: Track deployment state and manage resource lifecycle

Asset Bundles use a declarative YAML format to define resources, making it easy to review changes, collaborate with teams, and maintain deployment history in version control.

📚 **Learn more**: [Official Databricks Asset Bundles Documentation](https://docs.databricks.com/en/dev-tools/bundles/index.html)

## Overview
The `/dbappsbundle` command creates a complete Databricks Asset Bundle with React + FastAPI application, featuring built-in SSO support and multi-environment deployment capabilities. This structure follows Databricks best practices for deploying applications as bundles.

## Complete File Structure

```
project-root/
├── databricks.yml                 # Main bundle configuration
├── .databricks/                   # Bundle state and metadata (auto-generated)
│   └── bundle/                    # Bundle deployment state
├── resources/                     # Databricks resource configurations
│   └── app.yml                    # Databricks app resource definition
├── src/                           # Application source code
│   ├── frontend/                  # React application
│   │   ├── src/
│   │   │   ├── App.tsx           # Main React component with drawer & SSO
│   │   │   ├── main.tsx          # React entry point
│   │   │   ├── index.css         # Global styles
│   │   │   ├── vite-env.d.ts    # TypeScript declarations
│   │   │   └── components/       # React components
│   │   │       ├── Navigation.tsx # Drawer navigation component
│   │   │       ├── UserProfile.tsx # User profile display
│   │   │       └── Dashboard.tsx  # Main dashboard view
│   │   ├── public/               # Static assets
│   │   ├── package.json          # Frontend dependencies
│   │   ├── tsconfig.json         # TypeScript configuration
│   │   ├── vite.config.ts        # Vite build configuration
│   │   └── dist/                 # Built frontend files (generated)
│   └── backend/                   # FastAPI application
│       ├── app.py                # Main FastAPI app with SSO
│       ├── auth.py               # SSO authentication handler
│       ├── requirements.txt      # Python dependencies
│       ├── .env                  # Environment variables (local dev)
│       └── static/               # Static files (production)
├── build.py                       # Build script for production
├── deploy.sh                      # Bundle deployment script
├── requirements.txt               # Root Python dependencies
├── .gitignore                    # Git ignore patterns
├── .claude/                      # Claude Code configuration
│   └── instructions.md           # Instructions for Claude Code
└── README.md                     # Project documentation
```

## File Descriptions

### Root Configuration Files

#### `databricks.yml`
Main bundle configuration file that defines:
- Bundle name and metadata
- Workspace configuration
- Variables for different environments
- Include paths for resource files
- Target definitions (dev, staging, prod)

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

#### `resources/app.yml`
Defines the Databricks app resource with:
- App name and description
- Source code path
- Command to run the application
- Environment variables
- Resource requirements (CPU, memory)
- Permissions configuration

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

### Frontend Files (`src/frontend/`)

#### `package.json`
Defines frontend dependencies:
- React 18.x
- TypeScript
- Vite (build tool)
- MUI (Material-UI) components
- Framer Motion (animations)
- Axios (HTTP client)

#### `src/App.tsx`
Main React application component featuring:
- Material-UI AppBar with user profile display
- Collapsible drawer navigation
- Authentication status from SSO
- Responsive layout
- API documentation link

#### `src/components/UserProfile.tsx`
Displays authenticated user information:
- User email from SSO
- Authentication source (OBO, U2M, M2M)
- Login/logout functionality
- Profile avatar

#### `src/components/Navigation.tsx`
Drawer navigation component with:
- Expandable/collapsible sidebar
- Framer Motion animations
- Navigation items (Dashboard, Analytics, Reports, Settings)
- Icon and text display modes

#### `vite.config.ts`
Vite configuration for:
- Development server proxy to backend
- Production build output to `dist/`
- TypeScript support
- Hot module replacement

### Backend Files (`src/backend/`)

#### `app.py`
Main FastAPI application with:
- Multi-method SSO authentication handler
- API endpoints for health, auth, user profile
- Static file serving for React app
- CORS configuration
- Databricks SDK integration

Key endpoints:
- `/api/health` - Health check
- `/api/auth/status` - Authentication status with user info
- `/api/user/profile` - Current user's profile
- `/api/data` - Protected data endpoint
- `/api/workspace/info` - Databricks workspace information

#### `auth.py`
SSO authentication handler supporting:
1. **OBO (On-Behalf-Of)** - via `x-forwarded-email` header
2. **U2M OAuth** - via `x-forwarded-access-token` header
3. **Cookie-based** - via `__Host-databricksapps` cookie
4. **M2M OAuth** - via Databricks SDK (fallback)

#### `requirements.txt`
Python dependencies:
```txt
fastapi==0.104.1
uvicorn[standard]==0.24.0
python-dotenv==1.0.0
httpx==0.25.1
pyjwt==2.8.0
cryptography==41.0.7
databricks-sdk==0.18.0
```

### Build and Deployment Files

#### `build.py`
Python build script that:
1. Installs frontend dependencies (`npm install`)
2. Builds React app (`npm run build`)
3. Copies built files to `backend/static`
4. Validates Python requirements
5. Prepares bundle for deployment

#### `deploy.sh`
Bash deployment script:
```bash
#!/bin/bash
# Validate bundle
databricks bundle validate

# Deploy to target environment
TARGET=${1:-dev}
databricks bundle deploy -t $TARGET

# Show deployment status
databricks bundle run -t $TARGET APP_NAME_PLACEHOLDER
```

### Documentation Files

#### `README.md`
Comprehensive documentation including:
- Quick start guide
- Deployment instructions for each environment
- SSO configuration guide
- API documentation
- Troubleshooting section
- Development setup

#### `.claude/instructions.md`
Claude Code specific instructions:
- How to deploy the bundle
- SSO configuration requirements
- Available commands
- Development vs production workflows

## Bundle Deployment Flow

### 1. Local Development
```bash
# Frontend (terminal 1)
cd src/frontend
npm install
npm run dev  # Runs on http://localhost:5173

# Backend (terminal 2)
cd src/backend
pip install -r requirements.txt
uvicorn app:app --reload  # Runs on http://localhost:8000
```

### 2. Build for Production
```bash
python build.py
```
This will:
- Build frontend to `src/frontend/dist/`
- Copy static files to `src/backend/static/`
- Validate dependencies

### 3. Deploy Bundle

#### Development Environment
```bash
databricks bundle validate
databricks bundle deploy -t dev
```

#### Staging Environment
```bash
databricks bundle deploy -t staging
```

#### Production Environment
```bash
databricks bundle deploy -t prod
```

## Environment Variables

### Development (`.env` file)
```env
ENV=development
PORT=8000
DEBUG=True
DATABRICKS_HOST=https://your-workspace.databricks.com
```

### Production (set in `resources/app.yml`)
- `ENV=production`
- `PORT=8000`
- `DEBUG=False`
- `DATABRICKS_HOST=${workspace.host}`

## SSO Authentication Flow

1. **User accesses the app** → Databricks gateway authenticates user
2. **Gateway injects headers** based on workspace configuration:
   - With OBO: `x-forwarded-email: user@example.com`
   - With U2M: `x-forwarded-access-token: <JWT>`
3. **Backend checks headers** in priority order:
   - First: `x-forwarded-email` (OBO)
   - Second: `x-forwarded-access-token` (U2M)
   - Third: Cookie authentication
   - Fallback: M2M OAuth via SDK
4. **Frontend displays** authenticated user info and source

## Key Features of the Bundle Structure

### 1. **Multi-Environment Support**
- Separate configurations for dev, staging, and production
- Environment-specific variables
- Target-based deployment

### 2. **SSO Integration**
- Automatic detection of authentication method
- Support for all Databricks auth types
- User identity display in UI

### 3. **Asset Bundle Benefits**
- Version control friendly
- Declarative configuration
- State tracking
- Automated deployment
- Resource management

### 4. **Development Experience**
- Hot reload in development
- TypeScript support
- Modern React with hooks
- Material-UI components
- Framer Motion animations

### 5. **Production Ready**
- Optimized builds
- Static file serving
- CORS configuration
- Health checks
- Error handling

## Bundle State Management

The `.databricks/` directory (auto-generated) contains:
- Deployment state
- Resource tracking
- Bundle lock files
- Deployment history

This directory should be added to `.gitignore` as it contains environment-specific state.

## Best Practices

1. **Version Control**: Commit all files except `.databricks/` and `dist/` directories
2. **Secrets**: Never commit `.env` files; use Databricks secrets instead
3. **Testing**: Test in dev environment before promoting to staging/prod
4. **SSO**: Ensure workspace has OBO authorization enabled for user SSO
5. **Resources**: Adjust CPU/memory in `resources/app.yml` based on needs

## Troubleshooting

### Common Issues and Solutions

1. **SSO not working**:
   - Check if OBO is enabled in workspace settings
   - Verify app was deployed after enabling OBO
   - Check authentication source in `/api/auth/status`

2. **Bundle deployment fails**:
   - Run `databricks bundle validate` first
   - Check workspace permissions
   - Verify Databricks CLI is configured

3. **Frontend not loading**:
   - Ensure `build.py` was run before deployment
   - Check static file paths in backend
   - Verify base path in Vite config

4. **Authentication shows service principal**:
   - This is expected without OBO enabled
   - Enable OBO in workspace settings
   - Redeploy the bundle

---

This structure provides a complete, production-ready Databricks Asset Bundle with modern web stack and enterprise SSO support.