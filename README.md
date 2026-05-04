# EquaHealth AI

A comprehensive web application for managing and analyzing AI models with a focus on fairness metrics and insights. This application helps users upload datasets, train models, and monitor fairness metrics across different demographic groups.

## Features

- **Dataset Management**
  - Upload and manage datasets
  - View dataset statistics and distributions
  - Track dataset versions and changes

- **Model Training & Management**
  - Train new AI models
  - Monitor training progress
  - View model performance metrics
  - Delete models with confirmation

- **Fairness Analysis**
  - Monitor fairness metrics across demographic groups
  - Visualize bias and fairness scores
  - Set fairness thresholds
  - Receive fairness warnings

- **User Profile & Settings**
  - Manage account information
  - Configure application settings
  - Enable two-factor authentication
  - Change password securely

## Tech Stack

- **Frontend Framework**: React with TypeScript
- **UI Components**: Shadcn UI
- **Styling**: Tailwind CSS
- **State Management**: React Context
- **Routing**: React Router
- **Charts**: Recharts
- **Form Handling**: React Hook Form
- **Build Tool**: Vite

## Getting Started

### Prerequisites

- Node.js (v16 or higher)
- npm (v7 or higher)

### Installation

1. Clone the repository:
   ```bash
   git clone https://github.com/SevenzoPetros/Fairnessapp.git
   ```

2. Navigate to the project directory:
   ```bash
   cd Fairnessapp
   ```

3. Install dependencies:
   ```bash
   npm install
   ```

4. Start the development server:
   ```bash
   npm run dev
   ```

The application will be available at `http://localhost:8080`

### Building for Production

To create a production build:

```bash
npm run build
```

To preview the production build:

```bash
npm run preview
```

## Project Structure

```
src/
├── components/         # Reusable UI components
├── context/           # React Context providers
├── pages/             # Application pages
├── lib/               # Utility functions
└── App.tsx            # Main application component
```

## Deployment

### Prerequisites for Deployment

- Node.js 18+ (for local builds)
- npm or yarn package manager
- Git repository (for most platforms)

### Environment Setup

1. Copy the environment variables template:
   ```bash
   cp .env.example .env
   ```

2. Fill in your actual values in `.env` file

### Build Process

```bash
# Install dependencies
npm install

# Build for production
npm run build

# Run type checking
npm run type-check

# Fix linting issues
npm run lint:fix
```

### Deployment Options

#### 1. Vercel (Recommended)

```bash
# Install Vercel CLI
npm i -g vercel

# Deploy to production
npm run deploy:vercel

# Or deploy with automatic configuration
vercel --prod
```

**Manual Vercel Setup:**
1. Connect your GitHub repository to Vercel
2. Configure build settings:
   - Build Command: `npm run build`
   - Output Directory: `dist`
   - Install Command: `npm install`

#### 2. Netlify

```bash
# Install Netlify CLI
npm i -g netlify-cli

# Deploy to production
npm run deploy:netlify
```

**Manual Netlify Setup:**
1. Connect your repository to Netlify
2. Configure build settings:
   - Build command: `npm run build`
   - Publish directory: `dist`
   - Node version: 18

#### 3. Docker

```bash
# Build Docker image
docker build -t fairness-app .

# Run with Docker Compose
docker-compose up -d

# Or run standalone
docker run -p 80:80 fairness-app
```

#### 4. Static Hosting (GitHub Pages, S3, etc.)

```bash
# Build the application
npm run build

# Upload the contents of the `dist` folder to your hosting provider
```

### Performance Optimizations

The build includes:
- Gzip compression (via nginx config)
- Asset caching headers
- Code splitting recommendations
- Bundle size warnings for chunks >500KB

To optimize further:
```bash
# Analyze bundle size
npm run build -- --analyze

# Update browserslist
npx update-browserslist-db@latest
```

### Custom Domain

#### Vercel
1. Navigate to Project > Settings > Domains
2. Click Connect Domain
3. Follow the instructions

#### Netlify
1. Navigate to Site settings > Domain management
2. Add custom domain
3. Configure DNS records

#### Docker/Nginx
Update `nginx.conf` with your domain and SSL configuration.

## Contributing

1. Fork the repository
2. Create your feature branch (`git checkout -b feature/AmazingFeature`)
3. Commit your changes (`git commit -m 'Add some AmazingFeature'`)
4. Push to the branch (`git push origin feature/AmazingFeature`)
5. Open a Pull Request

## License

This project is licensed under the MIT License - see the LICENSE file for details.

## Acknowledgments

- Shadcn UI for the beautiful component library
- Recharts for the charting capabilities
- The React and TypeScript communities for their excellent documentation and tools

## Contact

Sevenzo Petros Kudakwashe +263780068789

Project Link: [https://github.com/SevenzoPetros/Fairnessapp](https://github.com/SevenzoPetros/Fairnessapp)
