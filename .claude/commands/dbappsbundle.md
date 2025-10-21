---
description: Create a React + FastAPI app with MUI, Framer Motion, and Databricks deployment as an asset bundle with SSO
---

Create a new React + FastAPI application configured as a Databricks Asset Bundle with built-in SSO support, fully automated deployment, and the following structure and features:

## Project Structure
Create a project configured as a Databricks Asset Bundle with the following structure:
- `src/` - Application source code
  - `frontend/` - React application with TypeScript, MUI, and Framer Motion
  - `backend/` - FastAPI application with Databricks SSO support
- `databricks.yml` - Asset bundle configuration (with correct workspace host)
- `.databricks/` - Bundle metadata and state
- `resources/` - Databricks resource configurations
  - `app.yml` - Simplified Databricks app resource definition
- `build.py` - Enhanced build script that creates app.yaml and prepares deployment
- `deploy.py` - Fully automated deployment script (Python for cross-platform compatibility)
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
   - Static file serving from `static/` directory (for production)
   - CORS middleware configured for local development
   - Catch-all route to serve React app for client-side routing

4. **SSO Implementation**:
   Copy the exact authentication logic from the dbusersdemo repository:
   - Priority-based authentication checking (OBO → U2M → Cookie → M2M)
   - Proper header extraction and JWT decoding
   - User info normalization across different auth methods
   - Source tracking to identify which auth method was used

## Databricks Asset Bundle Configuration (FIXED)

### databricks.yml
Create the main bundle configuration file with CORRECT workspace host configuration:
```yaml
bundle:
  name: APP_NAME_PLACEHOLDER

# IMPORTANT: Use direct workspace URL, not variable interpolation
workspace:
  host: https://YOUR_WORKSPACE.cloud.databricks.com

variables:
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
      root_path: /Workspace/Users/${workspace.current_user.userName}/.bundle/${bundle.name}/dev

  staging:
    mode: development
    workspace:
      root_path: /Workspace/Users/${workspace.current_user.userName}/.bundle/${bundle.name}/staging

  prod:
    mode: production
    workspace:
      root_path: /Workspace/Applications/${bundle.name}
```

### resources/app.yml (SIMPLIFIED)
Create a SIMPLIFIED app resource definition without unsupported fields:
```yaml
resources:
  apps:
    APP_NAME_PLACEHOLDER:
      # Use simple name without user suffix to avoid underscore issues
      name: APP_NAME_PLACEHOLDER
      description: "React + FastAPI application with SSO support"

      # This will be set automatically during deployment
      source_code_path: ${workspace.file_path}/app
```

## Enhanced Build Script (build.py)
Create an ENHANCED build script that:
```python
#!/usr/bin/env python3
import os
import sys
import subprocess
import shutil
from pathlib import Path

def run_command(command, cwd=None):
    """Run a shell command and handle errors"""
    result = subprocess.run(command, shell=True, cwd=cwd, capture_output=True, text=True)
    if result.returncode != 0:
        print(f"Error: {result.stderr}")
        sys.exit(1)
    return result.stdout

def main():
    print("=" * 60)
    print("Building APP_NAME_PLACEHOLDER")
    print("=" * 60)

    project_root = Path(__file__).parent
    frontend_dir = project_root / "src" / "frontend"
    backend_dir = project_root / "src" / "backend"
    build_dir = project_root / "build"
    app_dir = build_dir / "app"

    # Clean and create build directory
    if build_dir.exists():
        shutil.rmtree(build_dir)
    app_dir.mkdir(parents=True)

    # Step 1: Install and build frontend
    print("\n" + "=" * 60)
    print("Building React frontend")
    print("=" * 60)
    run_command("npm install", cwd=frontend_dir)
    run_command("npm run build", cwd=frontend_dir)

    # Step 2: Copy backend files
    print("\n" + "=" * 60)
    print("Copying backend files")
    print("=" * 60)
    shutil.copy2(backend_dir / "app.py", app_dir / "app.py")
    shutil.copy2(backend_dir / "requirements.txt", app_dir / "requirements.txt")
    if (backend_dir / ".env.example").exists():
        shutil.copy2(backend_dir / ".env.example", app_dir / ".env.example")

    # Step 3: Copy frontend build to static
    print("\n" + "=" * 60)
    print("Copying frontend build to static directory")
    print("=" * 60)
    static_dir = app_dir / "static"
    shutil.copytree(frontend_dir / "dist", static_dir)

    # Step 4: Create app.yaml for Databricks Apps
    print("\n" + "=" * 60)
    print("Creating app.yaml")
    print("=" * 60)
    app_yaml_content = """command: ["python", "-m", "uvicorn", "app:app", "--host", "0.0.0.0", "--port", "8000"]

env:
  - name: ENV
    value: "production"
  - name: PORT
    value: "8000"
  - name: DEBUG
    value: "False"
"""

    with open(app_dir / "app.yaml", "w") as f:
        f.write(app_yaml_content)

    print("\n" + "=" * 60)
    print("Build Summary")
    print("=" * 60)
    print(f"✅ Build completed successfully!")
    print(f"📦 Bundle location: {build_dir}")
    print(f"📁 App directory: {app_dir}")
    print(f"📄 app.yaml created: {app_dir / 'app.yaml'}")
    print("\nNext step: Run ./deploy.sh to deploy to Databricks")
    print("=" * 60)

if __name__ == "__main__":
    main()
```

## Automated Deployment Script (deploy.py)
Create a FULLY AUTOMATED deployment script in Python for cross-platform compatibility:
```python
#!/usr/bin/env python3
"""
Automated Databricks Asset Bundle Deployment Script
Handles complete deployment pipeline from build to app deployment
"""

import os
import sys
import json
import subprocess
import argparse
from pathlib import Path
from typing import Tuple, Optional

class DatabricksDeployer:
    def __init__(self, app_name: str, target: str = "dev", profile: str = None):
        self.app_name = app_name
        self.target = target
        self.profile = profile or os.getenv("DATABRICKS_CONFIG_PROFILE", "DEFAULT")
        self.workspace_path = None
        self.app_path = None
        self.user_email = None

    def run_command(self, command: list, check: bool = True) -> Tuple[int, str, str]:
        """Run a command and return exit code, stdout, stderr"""
        try:
            result = subprocess.run(
                command,
                capture_output=True,
                text=True,
                check=check
            )
            return result.returncode, result.stdout, result.stderr
        except subprocess.CalledProcessError as e:
            return e.returncode, e.stdout, e.stderr

    def print_section(self, title: str):
        """Print a formatted section header"""
        print()
        print("=" * 70)
        print(f" {title}")
        print("=" * 70)

    def step1_build_application(self):
        """Step 1: Build the application"""
        self.print_section("Step 1: Building application")
        exit_code, stdout, stderr = self.run_command(["python3", "build.py"])
        if exit_code != 0:
            print(f"❌ Build failed: {stderr}")
            sys.exit(1)
        print("✅ Application built successfully")

    def step2_validate_bundle(self):
        """Step 2: Validate bundle configuration"""
        self.print_section("Step 2: Validating bundle configuration")
        cmd = ["databricks", "bundle", "validate", "-t", self.target]
        if self.profile:
            cmd.extend(["--profile", self.profile])

        exit_code, stdout, stderr = self.run_command(cmd)
        if exit_code != 0:
            print(f"❌ Validation failed: {stderr}")
            sys.exit(1)
        print(stdout)
        print("✅ Bundle validation successful")

    def step3_deploy_bundle(self):
        """Step 3: Deploy the bundle"""
        self.print_section("Step 3: Deploying bundle to Databricks")
        cmd = ["databricks", "bundle", "deploy", "-t", self.target, "--force"]
        if self.profile:
            cmd.extend(["--profile", self.profile])

        exit_code, stdout, stderr = self.run_command(cmd)
        if exit_code != 0:
            print(f"❌ Bundle deployment failed: {stderr}")
            sys.exit(1)
        print("✅ Bundle deployed successfully")

    def step4_get_workspace_paths(self):
        """Step 4: Get workspace paths"""
        self.print_section("Step 4: Determining workspace paths")

        # Get current user email
        cmd = ["databricks", "current-user", "me", "--output", "json"]
        if self.profile:
            cmd.extend(["--profile", self.profile])

        exit_code, stdout, stderr = self.run_command(cmd)
        if exit_code != 0:
            print(f"❌ Failed to get user info: {stderr}")
            sys.exit(1)

        user_info = json.loads(stdout)
        self.user_email = user_info.get("userName", user_info.get("user_name"))

        # Set workspace paths
        self.workspace_path = f"/Workspace/Users/{self.user_email}/.bundle/{self.app_name}/{self.target}"
        self.app_path = f"{self.workspace_path}/app"

        print(f"User: {self.user_email}")
        print(f"Workspace path: {self.workspace_path}")
        print(f"App path: {self.app_path}")
        print("✅ Workspace paths determined")

    def step5_upload_app(self):
        """Step 5: Upload built app to workspace"""
        self.print_section("Step 5: Uploading built app to workspace")

        cmd = [
            "databricks", "workspace", "import-dir",
            "build/app", self.app_path,
            "--overwrite"
        ]
        if self.profile:
            cmd.extend(["--profile", self.profile])

        exit_code, stdout, stderr = self.run_command(cmd)
        if exit_code != 0:
            print(f"❌ Upload failed: {stderr}")
            sys.exit(1)
        print(stdout)
        print("✅ App uploaded to workspace")

    def step6_deploy_app(self):
        """Step 6: Deploy the app"""
        self.print_section("Step 6: Deploying app to Databricks Apps")

        cmd = [
            "databricks", "apps", "deploy", self.app_name,
            "--source-code-path", self.app_path
        ]
        if self.profile:
            cmd.extend(["--profile", self.profile])

        exit_code, stdout, stderr = self.run_command(cmd)
        if exit_code != 0:
            print(f"❌ App deployment failed: {stderr}")
            sys.exit(1)

        # Parse and display deployment info
        try:
            deployment_info = json.loads(stdout)
            print(f"✅ Deployment ID: {deployment_info.get('deployment_id')}")
            print(f"✅ Status: {deployment_info.get('status', {}).get('state')}")
        except:
            print(stdout)
        print("✅ App deployed successfully")

    def step7_get_app_info(self):
        """Step 7: Get and display app information"""
        self.print_section("Step 7: Getting app information")

        cmd = ["databricks", "apps", "get", self.app_name, "--output", "json"]
        if self.profile:
            cmd.extend(["--profile", self.profile])

        exit_code, stdout, stderr = self.run_command(cmd)
        if exit_code != 0:
            print(f"❌ Failed to get app info: {stderr}")
            sys.exit(1)

        app_info = json.loads(stdout)
        app_url = app_info.get("url")
        sso_scopes = app_info.get("effective_user_api_scopes", [])

        self.print_section("✅ Deployment Complete!")
        print(f"App Name: {self.app_name}")
        print(f"Environment: {self.target}")
        print(f"URL: {app_url}")
        print(f"")
        print(f"SSO Status:")
        if sso_scopes:
            for scope in sso_scopes:
                print(f"  ✅ {scope}")
        else:
            print("  ⚠️  No SSO scopes configured")
        print("=" * 70)

        return app_url

    def deploy(self):
        """Run the complete deployment pipeline"""
        print(f"Deploying {self.app_name} to Databricks ({self.target} environment)")

        try:
            # Run all deployment steps
            self.step1_build_application()
            self.step2_validate_bundle()
            self.step3_deploy_bundle()
            self.step4_get_workspace_paths()
            self.step5_upload_app()
            self.step6_deploy_app()
            app_url = self.step7_get_app_info()

            print(f"\n🚀 App is live at: {app_url}")

        except KeyboardInterrupt:
            print("\n\n⚠️  Deployment interrupted by user")
            sys.exit(1)
        except Exception as e:
            print(f"\n❌ Deployment failed: {e}")
            sys.exit(1)

def main():
    parser = argparse.ArgumentParser(description="Deploy Databricks Asset Bundle")
    parser.add_argument(
        "target",
        nargs="?",
        default="dev",
        choices=["dev", "staging", "prod"],
        help="Deployment target (default: dev)"
    )
    parser.add_argument(
        "--profile",
        default=None,
        help="Databricks CLI profile to use"
    )
    parser.add_argument(
        "--app-name",
        default="APP_NAME_PLACEHOLDER",
        help="Application name"
    )

    args = parser.parse_args()

    deployer = DatabricksDeployer(
        app_name=args.app_name,
        target=args.target,
        profile=args.profile
    )

    deployer.deploy()

if __name__ == "__main__":
    main()
```

## Development Setup
Include instructions for:
- Local development (frontend on port 5173, backend on port 8000)
- **ONE-COMMAND DEPLOYMENT**: `python deploy.py dev` (or staging/prod)
- No manual steps required!

## Claude Code Instructions
Create a `.claude/instructions.md` file with:
```markdown
# Instructions for Claude Code

## Deploying This Databricks Asset Bundle

This project includes FULLY AUTOMATED deployment scripts.

### Quick Deploy (One Command!)

Deploy to development:
```bash
python deploy.py dev
```

Deploy to staging:
```bash
python deploy.py staging
```

Deploy to production:
```bash
python deploy.py prod
```

### What the Scripts Do

The deployment is FULLY AUTOMATED:
1. ✅ Builds the React frontend
2. ✅ Creates app.yaml configuration
3. ✅ Validates bundle configuration
4. ✅ Deploys bundle to Databricks
5. ✅ Uploads built app to workspace
6. ✅ Deploys app to Databricks Apps
7. ✅ Shows the app URL and SSO status

### Prerequisites
- Databricks CLI installed: `pip install databricks-cli`
- Databricks CLI configured: `databricks configure --token`
- Node.js and npm installed
- Python 3.8+

### SSO Configuration
The app automatically detects and uses the appropriate authentication method.
Check authentication status at: `/api/auth/status`

### NO MANUAL STEPS REQUIRED!
Everything is automated in the deployment script.
```

## README
Create a comprehensive README.md with:
- **Quick Deploy**: One command deployment: `python deploy.py dev`
- Clear indication that deployment is FULLY AUTOMATED
- No manual configuration steps needed
- SSO setup instructions
- Troubleshooting guide

## Important Configuration Notes
1. **databricks.yml**: MUST use direct workspace URL (no variable interpolation)
2. **app.yml**: MUST use simple app name (no underscores from user suffix)
3. **build.py**: MUST create app.yaml in the build directory
4. **deploy.py**: MUST handle all deployment steps in Python for cross-platform compatibility

## Key Improvements from Original
1. ✅ Fixed workspace host configuration (no variable interpolation)
2. ✅ Simplified app.yml (removed unsupported fields)
3. ✅ Enhanced build.py to create app.yaml
4. ✅ Added fully automated deploy.py script (Python for cross-platform)
5. ✅ Proper app name without user suffix
6. ✅ Complete workspace upload and app deployment
7. ✅ One-command deployment process

Ensure all files are properly configured with these fixes to enable FULLY AUTOMATED deployment!