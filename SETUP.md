# SEU Room Finder

A modern web application for finding available rooms at Southeast University.

## Quick Setup for GitHub Pages

1. **Update Repository Settings**:

   - Go to your GitHub repository settings
   - Enable GitHub Pages from the Actions tab
   - Update the repository URL in `package.json` homepage field
   - Update the base path in `vite.config.ts` to match your repository name

2. **Deploy**:

   ```bash
   git add .
   git commit -m "Initial commit - SEU Room Finder"
   git push origin main
   ```

3. **GitHub Actions** will automatically build and deploy your app.

## Local Development

```bash
# Install dependencies
pnpm install

# Start development server
pnpm dev

# Build for production
pnpm build

# Preview production build
pnpm preview
```

## Features

- 🔍 Room search and filtering
- 📅 Day and time range selection
- 🏢 Campus and floor navigation
- 📊 Real-time statistics
- 📱 Responsive design
- ⚡ Fast performance

## Tech Stack

- React 18 + TypeScript
- Vite for build tooling
- Tailwind CSS for styling
- pnpm for package management
- GitHub Pages for hosting

Built with ❤️ for the SEU community.
