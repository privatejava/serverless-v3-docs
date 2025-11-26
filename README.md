# Serverless Framework v3 Documentation

**Deliver software with radically less overhead.**

> 📚 **[View Live Documentation →](https://privatejava.github.io/serverless-v3-docs/)**

> ⚡ **This repository contains the complete documentation for Serverless Framework v3** - the latest version of the Serverless Framework with improved performance, better developer experience, and enhanced features.

## Quick Links

**🚀 Getting Started**
- [Setup & Installation](https://privatejava.github.io/serverless-v3-docs/getting-started/)
- [Tutorial](https://privatejava.github.io/serverless-v3-docs/tutorial/)
- [Core Concepts](https://privatejava.github.io/serverless-v3-docs/providers/aws/guide/intro/)
- [AWS Credentials Setup](https://privatejava.github.io/serverless-v3-docs/providers/aws/guide/credentials/)

**⚙️ Essential Guides**
- [Deploying to AWS](https://privatejava.github.io/serverless-v3-docs/providers/aws/guide/deploying/)
- [Serverless.yml Reference](https://privatejava.github.io/serverless-v3-docs/providers/aws/guide/serverless.yml/)
- [Functions](https://privatejava.github.io/serverless-v3-docs/providers/aws/guide/functions/)
- [Events Overview](https://privatejava.github.io/serverless-v3-docs/providers/aws/guide/events/)
- [Variables](https://privatejava.github.io/serverless-v3-docs/providers/aws/guide/variables/)
- [Resources](https://privatejava.github.io/serverless-v3-docs/providers/aws/guide/resources/)

**🔌 Plugins & Extensions**
- [Plugins Overview](https://privatejava.github.io/serverless-v3-docs/guides/plugins/)
- [Creating Plugins](https://privatejava.github.io/serverless-v3-docs/guides/plugins/creating-plugins/)
- [Custom Commands](https://privatejava.github.io/serverless-v3-docs/guides/plugins/custom-commands/)

**📋 CLI Reference**
- [CLI Overview](https://privatejava.github.io/serverless-v3-docs/providers/aws/cli-reference/)
- [Deploy Command](https://privatejava.github.io/serverless-v3-docs/providers/aws/cli-reference/deploy/)
- [Invoke Command](https://privatejava.github.io/serverless-v3-docs/providers/aws/cli-reference/invoke/)
- [Logs Command](https://privatejava.github.io/serverless-v3-docs/providers/aws/cli-reference/logs/)

**☁️ Cloud Providers**
- [AWS](https://privatejava.github.io/serverless-v3-docs/providers/aws/)
- [Azure](https://privatejava.github.io/serverless-v3-docs/providers/azure/)
- [Google Cloud](https://privatejava.github.io/serverless-v3-docs/providers/google/)
- [Cloudflare Workers](https://privatejava.github.io/serverless-v3-docs/providers/cloudflare/)

**📊 Dashboard & Monitoring**
- [Dashboard Overview](https://privatejava.github.io/serverless-v3-docs/guides/dashboard/)
- [Monitoring & Observability](https://privatejava.github.io/serverless-v3-docs/guides/dashboard/monitoring/)
- [CI/CD](https://privatejava.github.io/serverless-v3-docs/guides/dashboard/cicd/)

**📖 Learn More**
- [Upgrading to v3](https://privatejava.github.io/serverless-v3-docs/guides/upgrading-v3/) ⭐ **Start here if migrating from v2**
- [Configuration Validation](https://privatejava.github.io/serverless-v3-docs/configuration-validation/)
- [Environment Variables](https://privatejava.github.io/serverless-v3-docs/environment-variables/)
- [Examples & Tutorials](https://privatejava.github.io/serverless-v3-docs/examples-and-tutorials/)
- [Deprecations](https://privatejava.github.io/serverless-v3-docs/deprecations/) - Important changes in v3

---

## About Serverless Framework v3

This is the guiding principle behind the Serverless Framework, which was developed following the release of AWS Lambda in 2014. The Serverless Framework pioneered serverless architecture on AWS, a transformative approach to building applications on cloud infrastructure that auto-scales, incurs no charges when idle, and typically demands minimal maintenance. 

**Serverless Framework v3** represents a major evolution with:
- ⚡ **Faster deployments** - Improved performance and reduced deployment times
- 🎯 **Better developer experience** - Enhanced CLI, clearer error messages, and improved workflows
- 🔒 **Enhanced security** - Better defaults and security practices
- 🚀 **New features** - Direct deployment method, improved variable resolution, and more

Today, it continues to be the leading developer tool for deploying serverless architectures.

Here are the Serverless Framework's highlights:

- **Empowering** - Build more and manage less with serverless architectures.
- **Many Use-Cases** - Choose from tons of efficient serverless use-cases (APIs, Scheduled Tasks, Event Handlers, Streaming Data Pipelines, Web Sockets & more).
- **Automated** - Deploys both code and infrastructure together, resulting in out-of-the-box serverless apps.
- **Easy** - Enjoy simple syntax to safely deploy AWS Lambda functions, event sources and more without being a cloud expert.
- **Multi-Language** - Supports Node.js, Python, Java, Go, C#, Ruby, Swift, Kotlin, PHP, Scala, & F#
- **Full Lifecycle** - Manages the lifecycle of your serverless architecture (build, deploy, update, monitor, troubleshoot).
- **Multi-Domains** - Group domains into Serverless Services for easy management of code, resources & processes, across large projects & teams.
- **Multi-Environments** - Built-in support for multiple stages (e.g. development, staging, production).
- **Guardrails** - Loaded with automation, optimization and best practices.
- **Extensible** - Extend or modify the Framework and its operations via Plugins.
- **Plugin Ecosystem** - Extend or modify the Framework and its operations via Plugins.
- **Welcoming** - A passionate and welcoming community!

## Community & Support

Have questions? Join thousands of other users in our [Slack Channel](https://serverless.com/slack) or check out the [Examples Repository](https://github.com/serverless/examples) for inspiration.

## Repository Structure

This repository contains the **complete source documentation for Serverless Framework v3**. The documentation is built using MkDocs and automatically deployed to GitHub Pages.

- **Source files**: All v3 documentation is in the `docs/` directory
- **Configuration**: `mkdocs.yml` contains the site configuration and navigation
- **Build**: Documentation is automatically built and deployed via GitHub Actions
- **Version**: This documentation is specifically for **Serverless Framework v3**

> 💡 **Note**: If you're looking for v2 documentation, please refer to the [official Serverless Framework docs](https://www.serverless.com/framework/docs/).

## Deploying to GitHub Pages

This documentation is configured to automatically deploy to GitHub Pages using GitHub Actions.

### Initial Setup

1. **Enable GitHub Pages in your repository:**
   - Go to your repository on GitHub
   - Navigate to **Settings** → **Pages**
   - Under **Source**, select **GitHub Actions**

2. **Push your code:**
   - The workflow (`.github/workflows/deploy.yml`) will automatically run on push to `main` or `master` branch
   - The site will be built and deployed automatically

### Manual Deployment (Alternative)

If you prefer to deploy manually, you can use:

```bash
source venv/bin/activate
mkdocs gh-deploy
```

This will build the site and push it to the `gh-pages` branch.

### Local Development

To preview the documentation locally:

```bash
source venv/bin/activate
mkdocs serve
```

Then open `http://127.0.0.1:8000` in your browser.

