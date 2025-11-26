# Serverless Framework Documentation

**Deliver software with radically less overhead.**

This is the guiding principle behind the Serverless Framework, which was developed following the release of AWS Lambda in 2014. The Serverless Framework pioneered serverless architecture on AWS, a transformative approach to building applications on cloud infrastructure that auto-scales, incurs no charges when idle, and typically demands minimal maintenance. Today, it continues to be the leading developer tool for deploying serverless architectures.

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

Get started via the Serverless Framework CLI using [this guide](getting-started.md).

Have questions? Join thousands of other users in our [Slack Channel](https://serverless.com/slack).

After that, we recommend you...

- [Study Serverless Framework's core concepts](providers/aws/guide/intro.md)
- [Get inspiration from these Serverless Framework templates](https://github.com/serverless/examples)
- [Discover all of the events that can trigger AWS Lambda functions](providers/aws/guide/events.md)
- [Bookmark Serverless Framework's `serverless.yml` guide](providers/aws/guide/serverless.yml.md)
- [Search the plugins registry to extend Serverless Framework](https://www.serverless.com/plugins)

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

