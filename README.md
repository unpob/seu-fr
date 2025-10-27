# SEU Room Finder 🏫

A modern, responsive web application built with React, TypeScript, and Tailwind CSS to help students and faculty at Southeast University (SEU) find available rooms in real-time.

## ✨ Features

- **🔍 Smart Search**: Search for specific rooms by name or number
- **📅 Flexible Scheduling**: View room availability by single day or date ranges
- **⏰ Time Slot Filtering**: Filter rooms by specific time periods
- **🏢 Campus Navigation**: Browse rooms by campus (SEU/PC) and floor
- **📊 Real-time Statistics**: See total, free, and occupied room counts
- **📱 Responsive Design**: Works perfectly on desktop, tablet, and mobile devices
- **🎨 Modern UI**: Clean, intuitive interface with smooth animations
- **⚡ Fast Performance**: Optimized for speed with caching and efficient rendering
- **🔄 Auto-refresh**: Real-time updates with automatic cache management

## 🚀 Live Demo

Visit the live application: [https://moraladnan.github.io/faka-r/](https://moraladnan.github.io/faka-r/)

## 📱 Usage Guide

### Getting Started

1. **View Today's Schedule**: The app automatically loads today's room availability
2. **Search Rooms**: Use the search box to find specific rooms (e.g., "SEU301", "PC103")
3. **Select Time Period**: Choose a single day or date range to view schedules
4. **Filter by Time**: Click on time slot buttons to see room availability for specific periods

### Features Overview

#### 🔍 Search & Filter

- **Room Search**: Type room names or numbers in the search box
- **Day Selection**: Choose from Sunday to Saturday for single-day view
- **Date Ranges**: Select predefined ranges like "Mon-Wed" or "Sun-Fri"
- **Time Slots**: Filter by specific class periods (8:30 AM - 5:50 PM)
- **Campus Filter**: Switch between SEU Campus floors and PC Campus

#### 📊 Dashboard Statistics

- **Total Rooms**: Complete count of available rooms
- **Free Slots**: Number of currently available time slots
- **Occupied Slots**: Number of currently booked time slots
- **Current Time**: Real-time clock display

#### 🏢 Room Information

Each room card displays:

- Room number and campus location
- Floor information
- Time slot availability (Free ✅ / Occupied 🔒)
- Real-time status updates

### 📱 Mobile Experience

- Touch-friendly interface
- Swipe-able time slot filters
- Optimized layouts for small screens
- Fast loading on mobile networks

## 🛠️ Development Setup

### Prerequisites

- **Node.js** 16+
- **pnpm** 8+ (preferred package manager)
- **Git**

### Installation

1. **Clone the repository**

   ```bash
   git clone https://github.com/moraladnan/faka-r.git
   cd faka-r
   ```

2. **Install dependencies**

   ```bash
   pnpm install
   ```

3. **Start development server**

   ```bash
   pnpm dev
   ```

4. **Open in browser**
   Navigate to `http://localhost:3000`

### Available Scripts

- `pnpm dev` - Start development server
- `pnpm build` - Build for production
- `pnpm preview` - Preview production build
- `pnpm lint` - Run ESLint
- `pnpm deploy` - Deploy to GitHub Pages

## 🏗️ Tech Stack

### Frontend

- **⚛️ React 18** - Modern React with hooks and concurrent features
- **📝 TypeScript** - Type-safe development
- **🎨 Tailwind CSS** - Utility-first CSS framework
- **⚡ Vite** - Next-generation frontend build tool
- **🎯 Lucide React** - Beautiful, customizable icons

### Development Tools

- **📦 pnpm** - Fast, disk space efficient package manager
- **🔧 ESLint** - Code linting and formatting
- **🔄 PostCSS** - CSS processing
- **📱 Autoprefixer** - Automatic CSS vendor prefixing

### Deployment

- **🚀 GitHub Pages** - Static site hosting
- **⚙️ GitHub Actions** - Automated CI/CD pipeline

## 📁 Project Structure

```
faka-r/
├── 📁 .github/workflows/    # GitHub Actions CI/CD
├── 📁 public/               # Static assets
├── 📁 src/
│   ├── 📁 components/       # React components
│   │   └── Toast.tsx        # Toast notification system
│   ├── 📁 data/            # JSON data files
│   │   └── room_list.json   # Room schedule data
│   ├── 📁 hooks/           # Custom React hooks
│   │   ├── useToast.ts     # Toast management
│   │   └── useDateTime.ts   # Date/time utilities
│   ├── 📁 types/           # TypeScript type definitions
│   │   └── index.ts        # Application interfaces
│   ├── 📁 utils/           # Utility functions
│   │   ├── timeUtils.ts    # Time/date helpers
│   │   └── roomUtils.ts    # Room data processing
│   ├── App.tsx             # Main application component
│   ├── main.tsx            # Application entry point
│   └── index.css           # Global styles
├── 📄 index.html            # HTML template
├── 📄 package.json          # Dependencies and scripts
├── 📄 tailwind.config.js    # Tailwind configuration
├── 📄 tsconfig.json         # TypeScript configuration
├── 📄 vite.config.ts        # Vite configuration
└── 📄 README.md             # You are here!
```

## 🚀 Deployment

### Automatic Deployment (Recommended)

The project is configured for automatic deployment to GitHub Pages using GitHub Actions.

1. **Push to main branch**

   ```bash
   git add .
   git commit -m "Your commit message"
   git push origin main
   ```

2. **GitHub Actions** will automatically:
   - Install dependencies with pnpm
   - Build the project
   - Deploy to GitHub Pages

### Manual Deployment

```bash
# Build the project
pnpm build

# Deploy to GitHub Pages
pnpm deploy
```

### Configuration

Update the following files for your deployment:

1. **package.json** - Update repository URLs and homepage
2. **vite.config.ts** - Update the `base` path to match your repository name
3. **README.md** - Update demo links and repository references

## 🔧 Configuration

### Environment Setup

The application works out of the box with the included sample data. For production use:

1. **Update Room Data**: Replace `src/data/room_list.json` with your current semester data
2. **Configure GitHub Pages**: Update repository settings to enable GitHub Pages
3. **Custom Domain** (optional): Add a `CNAME` file to the `public` folder

### Customization

- **Colors**: Modify Tailwind theme in `tailwind.config.js`
- **Time Slots**: Update time periods in `src/utils/timeUtils.ts`
- **Campus Info**: Customize campus/floor data in `src/utils/roomUtils.ts`

## 🤝 Contributing

We welcome contributions! Please see our contributing guidelines:

1. **Fork** the repository
2. **Create** a feature branch (`git checkout -b feature/amazing-feature`)
3. **Commit** your changes (`git commit -m 'Add amazing feature'`)
4. **Push** to the branch (`git push origin feature/amazing-feature`)
5. **Open** a Pull Request

### Development Guidelines

- Follow TypeScript best practices
- Write meaningful commit messages
- Test your changes on multiple devices
- Update documentation for new features

## 📄 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

## 🆘 Support

### Common Issues

**Build Errors**

- Ensure Node.js 16+ and pnpm 8+ are installed
- Delete `node_modules` and run `pnpm install` again
- Check TypeScript errors with `pnpm lint`

**Deployment Issues**

- Verify GitHub Pages is enabled in repository settings
- Check GitHub Actions logs for build errors
- Ensure `base` path in `vite.config.ts` matches repository name

**Data Issues**

- Verify `room_list.json` format matches expected schema
- Check browser console for JSON parsing errors
- Ensure all required fields are present in the data

### Getting Help

- 📧 **Email**: Create an issue on GitHub
- 🐛 **Bug Reports**: Use GitHub Issues
- 💡 **Feature Requests**: Use GitHub Discussions
- 📖 **Documentation**: Check this README and code comments

## 🏆 Acknowledgments

- **Southeast University** for the inspiration and use case
- **React Team** for the excellent framework
- **Tailwind CSS** for the utility-first CSS approach
- **Vite Team** for the blazing-fast build tool
- **Contributors** who help improve this project

---

Made with ❤️ for the SEU community

**Happy Room Hunting! 🏫✨**
