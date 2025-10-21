# Claude Databricks Apps Bundle Command

A Claude Code slash command that creates production-ready Databricks Asset Bundles with React + FastAPI stack and built-in SSO support.

## 🚀 Features

- **Databricks Asset Bundle Structure**: Proper bundle configuration with multi-environment support
- **Full SSO Integration**: Built-in support for Databricks OBO, U2M, and M2M authentication
- **Modern Web Stack**: React with TypeScript, Material-UI, and Framer Motion
- **FastAPI Backend**: Python backend with authentication and static file serving
- **Production Ready**: Includes build scripts, deployment configuration, and documentation

## 📦 What is Created

The `/dbappsbundle` command creates a complete Databricks Asset Bundle with:

- **Frontend**: React application with Material-UI components and SSO integration
- **Backend**: FastAPI application with multi-method authentication
- **Bundle Configuration**: `databricks.yml` with dev, staging, and prod targets
- **Resource Definitions**: Databricks app configuration with proper permissions
- **Build Tools**: Scripts for building and deploying the application
- **Documentation**: Comprehensive README and Claude Code instructions

See [BUNDLE_STRUCTURE.md](BUNDLE_STRUCTURE.md) for detailed documentation of all files created.

## 🔧 Installation

### Prerequisites

- Claude Code CLI installed
- Databricks CLI configured
- Node.js and npm (for frontend development)
- Python 3.8+ (for backend development)

### Install the Command

1. Clone this repository:
```bash
git clone https://github.com/honnuanand/claude-dbappsbundle-command.git
cd claude-dbappsbundle-command
```

2. The command is already available in `.claude/commands/dbappsbundle.md`

3. To use in Claude Code, simply invoke:
```
/dbappsbundle
```

## 🎯 Usage

1. **Create a new project** using Claude Code:
```
/dbappsbundle
```

2. **Configure** your Databricks workspace URL in `databricks.yml`

3. **Build** the application:
```bash
python build.py
```

4. **Deploy** to Databricks:
```bash
# Deploy to development
databricks bundle deploy -t dev

# Deploy to production
databricks bundle deploy -t prod
```

## 🔐 SSO Configuration

The application supports multiple authentication methods:

1. **OBO (On-Behalf-Of)**: Shows actual user email (requires workspace configuration)
2. **U2M OAuth**: Full token passthrough
3. **M2M OAuth**: Service principal fallback

### Enable SSO in Your Workspace

1. Navigate to your Databricks workspace settings
2. Enable "Databricks Apps - On-Behalf-Of User Authorization"
3. Redeploy your application

Check authentication status at: `/api/auth/status`

## 📁 Project Structure

```
your-app/
├── databricks.yml          # Bundle configuration
├── resources/              # Databricks resources
│   └── app.yml            # App definition
├── src/                   # Application code
│   ├── frontend/          # React app
│   └── backend/           # FastAPI app
├── build.py               # Build script
└── README.md              # Documentation
```

## 🛠️ Development

### Local Development

1. **Frontend** (Terminal 1):
```bash
cd src/frontend
npm install
npm run dev
```

2. **Backend** (Terminal 2):
```bash
cd src/backend
pip install -r requirements.txt
uvicorn app:app --reload
```

### Environment Variables

Create a `.env` file in `src/backend/`:
```env
ENV=development
PORT=8000
DEBUG=True
DATABRICKS_HOST=https://your-workspace.databricks.com
```

## 📚 Documentation

- [Bundle Structure Documentation](BUNDLE_STRUCTURE.md) - Complete file structure and descriptions
- [Databricks Asset Bundles](https://docs.databricks.com/en/dev-tools/bundles/index.html) - Official documentation
- [Databricks Apps Authentication](https://docs.databricks.com/en/dev-tools/databricks-apps/auth.html) - SSO setup guide

## 🤝 Contributing

Contributions are welcome! Please feel free to submit a Pull Request.

## 📄 License

MIT License - see LICENSE file for details

## 🙏 Acknowledgments

- Inspired by [claude-dbapps-command](https://github.com/honnuanand/claude-dbapps-command)
- SSO implementation from [dbusersdemo](https://github.com/honnuanand/dbusersdemo)
- Built for use with [Claude Code](https://claude.com)

## 🏷️ Version

Current Version: v1.0.0

## 📞 Support

For issues or questions:
- Open an issue on GitHub
- Check the [troubleshooting section](BUNDLE_STRUCTURE.md#troubleshooting) in the documentation

---

Created with ❤️ for the Databricks and Claude Code community