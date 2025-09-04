# AI Resume Analyzer

<div align="center">
  <img alt="React" src="https://img.shields.io/badge/React-61DAFB?style=for-the-badge&logo=react&logoColor=black">
  <img alt="TypeScript" src="https://img.shields.io/badge/TypeScript-3178C6?style=for-the-badge&logo=typescript&logoColor=white">
  <img alt="Tailwind CSS" src="https://img.shields.io/badge/Tailwind_CSS-38B2AC?style=for-the-badge&logo=tailwind-css&logoColor=white">
  <img alt="Vite" src="https://img.shields.io/badge/Vite-646CFF?style=for-the-badge&logo=vite&logoColor=white">
</div>

<br />

<div align="center">
  <h3>🚀 AI-Powered Resume Analysis & Job Matching</h3>
  <p>Upload resumes, analyze them against job descriptions, and get instant ATS scores with AI-powered feedback</p>
</div>

---

## 📖 About

AI Resume Analyzer is a modern web application that helps job seekers optimize their resumes for specific job postings. Using advanced AI technology, it provides detailed analysis, ATS compatibility scores, and personalized recommendations to improve your chances of getting hired.

## ✨ Features

- 🔐 **Secure Authentication** - Browser-based auth with Puter.js
- 📄 **Resume Upload** - Support for PDF and DOCX formats
- 🤖 **AI Analysis** - Intelligent resume evaluation and job matching
- 📊 **ATS Scoring** - Get compatibility scores with Applicant Tracking Systems
- 💡 **Smart Feedback** - Personalized suggestions for improvement
- 📱 **Responsive Design** - Works on desktop, tablet, and mobile
- ⚡ **Fast Performance** - Built with Vite for lightning-fast loading
- 🎨 **Modern UI** - Clean interface with Tailwind CSS

## 🛠️ Tech Stack

| Technology | Purpose |
|------------|---------|
| **React 18** | Frontend framework |
| **TypeScript** | Type safety and better DX |
| **React Router v7** | Client-side routing |
| **Tailwind CSS** | Styling and responsive design |
| **Puter.js** | Authentication and file storage |
| **Zustand** | State management |
| **Vite** | Build tool and dev server |

## 🚀 Quick Start

### Prerequisites

Before you begin, ensure you have:
- **Node.js** (v18 or higher)
- **npm** or **yarn**
- **Git**

### Installation

1. **Clone the repository**
   ```bash
   git clone https://github.com/yourusername/ai-resume-analyzer.git
   cd ai-resume-analyzer
   ```

2. **Install dependencies**
   ```bash
   npm install
   ```

3. **Start development server**
   ```bash
   npm run dev
   ```

4. **Open your browser**
   Navigate to `http://localhost:5173`

### Build for Production

```bash
npm run build
npm run preview
```

## 📁 Project Structure

```
ai-resume-analyzer/
├── public/                 # Static assets
├── src/
│   ├── components/         # Reusable UI components
│   │   ├── ui/            # Base UI components
│   │   └── layout/        # Layout components
│   ├── pages/             # Application pages
│   ├── hooks/             # Custom React hooks
│   ├── stores/            # Zustand state stores
│   ├── types/             # TypeScript definitions
│   ├── utils/             # Utility functions
│   ├── styles/            # CSS files
│   └── main.tsx           # Application entry point
├── package.json
└── README.md
```

## 🎯 How It Works

1. **Sign Up/Login** - Create an account or sign in securely
2. **Upload Resume** - Upload your resume in PDF or DOCX format
3. **Add Job Description** - Paste the job posting you're targeting
4. **Get Analysis** - Receive detailed AI-powered feedback
5. **Improve & Reapply** - Use suggestions to optimize your resume

## 🔧 Available Scripts

| Command | Description |
|---------|-------------|
| `npm run dev` | Start development server |
| `npm run build` | Build for production |
| `npm run preview` | Preview production build |
| `npm run lint` | Run ESLint |
| `npm run type-check` | Run TypeScript compiler |

## 🌟 Key Components

- **Resume Uploader** - Drag & drop interface for file uploads
- **Job Matcher** - AI-powered analysis engine
- **Score Dashboard** - Visual ATS compatibility metrics
- **Feedback Panel** - Detailed improvement suggestions
- **History View** - Track analysis history and progress

## 🔒 Security & Privacy

- All authentication handled securely through Puter.js
- Resume files stored encrypted and private
- No data shared with third parties
- GDPR compliant data handling

## 🤝 Contributing

We welcome contributions! Please follow these steps:

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/amazing-feature`)
3. Make your changes
4. Commit your changes (`git commit -m 'Add some amazing feature'`)
5. Push to the branch (`git push origin feature/amazing-feature`)
6. Open a Pull Request

### Development Guidelines

- Follow TypeScript best practices
- Use meaningful commit messages
- Add tests for new features
- Ensure code passes linting
- Update documentation as needed

## 📄 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

## 🐛 Issues & Support

If you encounter any issues or have questions:

1. Check the [Issues](https://github.com/yourusername/ai-resume-analyzer/issues) page
2. Create a new issue with detailed information
3. Include steps to reproduce the problem

## 🚀 Roadmap

- [ ] Integration with more job boards
- [ ] Resume template suggestions
- [ ] Cover letter analysis
- [ ] Interview preparation tips
- [ ] Multi-language support
- [ ] Mobile app version

---

<div align="center">
  <p>Made with ❤️ for job seekers everywhere</p>
  <p>⭐ Star this repo if you found it helpful!</p>
</div>
