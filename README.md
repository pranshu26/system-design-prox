# SystemDesignPro

![SystemDesignPro Banner](https://github.com/pranshu26/system-design-prox/raw/main/public/system-design-pro-banner.png)

SystemDesignPro is a free and open-source platform for learning system design concepts through interactive diagrams, practice exercises, and comprehensive learning paths.

## 🚀 Features

- **Interactive System Design Playground**: Create, visualize, and test your own system designs
- **Comprehensive Learning Paths**: Structured learning from beginner to advanced concepts
- **System Design Examples**: Explore real-world system architectures
- **Interview Practice**: Prepare for system design interviews with real questions
- **100% Free & Open Source**: No paywalls, no premium tiers

## 📋 Table of Contents

- [Demo](#demo)
- [Getting Started](#getting-started)
- [Project Structure](#project-structure)
- [Contributing](#contributing)
- [License](#license)
- [Contact](#contact)

## 🌐 Demo

Visit our live demo at [systemdesignpro.com](https://systemdesignpro.com) (coming soon)

## 🚦 Getting Started

### Prerequisites

- Node.js 22
- pnpm 10.34.9, as pinned in `package.json`

### Installation

1. Clone the repository:
   ```bash
   git clone https://github.com/pranshu26/system-design-prox.git
   cd system-design-prox
   ```

2. Install dependencies:
   ```bash
   pnpm install --frozen-lockfile
   ```

3. Run the development server:
   ```bash
   pnpm dev
   ```

4. Open [http://localhost:3000](http://localhost:3000) in your browser to see the application.

## 📁 Project Structure

\`\`\`
system-design-prox/
├── app/                  # Next.js app directory
│   ├── about/            # About page
│   ├── interview/        # Interview practice pages
│   ├── learn/            # Learning paths
│   ├── open-source/      # Open source information
│   ├── playground/       # Interactive playground
│   ├── systems/          # System design examples
│   ├── layout.tsx        # Root layout
│   └── page.tsx          # Homepage
├── components/           # Reusable React components
├── hooks/                # Custom React hooks
├── lib/                  # Utility functions
├── public/               # Static assets
├── styles/               # Global styles
└── README.md             # Project documentation
\`\`\`

## 🤝 Contributing

We welcome contributions from everyone! Here's how you can help:

1. Fork the repository
2. Create a new branch (`git checkout -b feature/your-feature-name`)
3. Make your changes
4. Commit your changes (`git commit -m 'Add some feature'`)
5. Push to the branch (`git push origin feature/your-feature-name`)
6. Open a Pull Request

Please read our [Contributing Guidelines](CONTRIBUTING.md) for more details.

## 📄 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

## 📬 Contact

- Email: hello@systemdesignpro.com
- Twitter: [@systemdesignpro](https://twitter.com/systemdesignpro)
- GitHub: [github.com/pranshu26/system-design-prox](https://github.com/pranshu26/system-design-prox)

---

Made with ❤️ by the SystemDesignPro team
\`\`\`

Now, let's remove Vercel and v0 branding from the codebase. Let's start with the layout.tsx file:
