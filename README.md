# React QR Code Generator

A modern, fast, and user-friendly QR code generator built with React and Vite. Generate QR codes instantly from any text or URL and download them directly to your device.

## Features

- 🚀 **Lightning Fast** - Built with Vite for instant hot module replacement and optimized builds
- 📱 **Responsive Design** - Works seamlessly on desktop, tablet, and mobile devices
- 🎨 **Easy to Use** - Simple and intuitive interface for generating QR codes
- ⬇️ **Download Support** - Save generated QR codes as images
- 🔧 **React 18** - Built with the latest React version for better performance
- ✨ **Modern Tooling** - ESLint integration for code quality

## Demo

Visit the live demo: [QR Code Generator](https://qr-generator-three-omega.vercel.app/)

## Getting Started

### Prerequisites

- Node.js (v14 or higher)
- npm or yarn

### Installation

1. Clone the repository:
```bash
git clone https://github.com/Siranjeeviv26/QR-Generator.git
cd QR-Generator
```

2. Install dependencies:
```bash
npm install
```

3. Start the development server:
```bash
npm run dev
```

The application will open at `http://localhost:5173`

## Available Scripts

- `npm run dev` - Start the development server with HMR
- `npm run build` - Build the project for production
- `npm run lint` - Run ESLint to check code quality
- `npm run preview` - Preview the production build locally

## Project Structure

```
QR-Generator/
├── src/
│   ├── main.jsx          # Application entry point
│   └── ...               # React components and utilities
├── public/               # Static assets
├── index.html           # HTML template
├── vite.config.js       # Vite configuration
├── eslint.config.js     # ESLint configuration
└── package.json         # Project dependencies
```

## Usage

1. Enter text or URL in the input field
2. The QR code will be generated automatically
3. Click the download button to save the QR code as an image
4. Share the generated QR code with others

## Technologies Used

- **React 18.3** - JavaScript library for building user interfaces
- **Vite** - Next generation frontend build tool
- **JavaScript (ES2020+)** - Modern JavaScript features
- **ESLint** - Code quality tool
- **React Hooks** - For state management

## Development

### Code Quality

This project uses ESLint with recommended configurations for React and React Hooks. To check code quality:

```bash
npm run lint
```

### Hot Module Replacement

Vite provides instant HMR (Hot Module Replacement) during development for a smooth development experience.

## Building for Production

To create a production-ready build:

```bash
npm run build
```

The optimized files will be generated in the `dist/` directory.

## Deployment

This project is configured to be deployed to GitHub Pages at the path `/QR-Generator`. The base URL is set in `vite.config.js`.

To deploy:
1. Build the project: `npm run build`
2. Push to the `main` branch
3. GitHub Actions will automatically deploy to GitHub Pages

## Contributing

Contributions are welcome! Feel free to:
- Report bugs
- Suggest new features
- Submit pull requests

## License

This project is open source and available under the MIT License.

## Support

If you encounter any issues or have questions, please open an issue on the [GitHub repository](https://github.com/Siranjeeviv26/QR-Generator/issues).

---

Made with ❤️ by [Siranjeeviv26](https://github.com/Siranjeeviv26)
