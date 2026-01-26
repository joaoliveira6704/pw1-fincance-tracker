# Stackr - Finances Made Easy

---

## 📋 Project Information

- **Course:** Tecnologias e Sistemas de Informação para a Web
- **Class:** Web Programming 1
- **Group:** 11

### 👥 Team Members

| Name          | Student ID | GitHub                                                 |
| ------------- | ---------- | ------------------------------------------------------ |
| João Oliveira | 40240391   | [@joaoliveira6704](https://github.com/joaoliveira6704) |
| Miguel Neto   | 40240358   | [@migueljc-neto](https://github.com/migueljc-neto)     |

---

## 🚀 About Stackr

Stackr is a modern, feature-rich personal finance management application that empowers users to take control of their financial life. Built with Vue 3 and cutting-edge web technologies, it combines powerful expense tracking, goal setting, and social features in an intuitive, responsive interface.

### ✨ Key Highlights

- 📊 **Real-time Analytics** - Visual insights into your spending patterns
- 👛 **Multi-wallet Support** - Organize finances across different accounts
- 🎯 **Goal Tracking** - Set and achieve financial objectives
- 👥 **Social Features** - Collaborate with friends on shared goals
- 🤖 **AI Assistant** - Built-in chatbot powered by project documentation
- 🎨 **Modern UI** - Beautiful dark/light themes with smooth animations

---

## 🎯 Features

### 📈 Interactive Dashboard

- Comprehensive financial overview with real-time charts
- Balance tracking and expense breakdowns
- Progress indicators for financial objectives
- Transaction heatmap visualizing daily activity patterns

### 💸 Expense Management

- Quick and intuitive expense logging
- Smart categorization system
- Advanced filtering and search capabilities
- Full edit and delete functionality with history tracking

### 👛 Digital Wallet System

- Create unlimited custom wallets with color-coding
- Individual balance tracking per wallet
- Seamless deposits and withdrawals
- Complete transaction history for each wallet

### 🎯 Financial Objectives

- Set personal or collaborative financial goals
- Real-time progress tracking
- Friend collaboration on shared objectives
- Contribution management and history

### 🤝 Community & Social

- Connect with friends and view public profiles
- Activity feeds showing recent transactions
- Collaborative goal achievement
- Privacy controls for profile visibility

### 👤 User Profiles

- Personalized activity timeline
- Customizable spending limits
- Profile visibility settings
- Personal information management

### 🔐 Admin Panel

- Protected administrative area
- User management dashboard
- Category administration
- System-wide oversight tools

### 🛡️ Security & Authentication

- Secure user registration and login
- Password encryption with bcrypt
- Session management
- Protected routes with navigation guards

### 🎨 Theming

- Seamless light and dark mode switching
- Persistent theme preferences
- Accessible color schemes

### 🤖 AI Chatbot

- Intelligent assistant powered by project knowledge base
- Built with Chatling
- Context-aware responses

---

## 🛠️ Tech Stack

### Frontend Framework

- **Vue 3** - Progressive JavaScript framework with Composition API
- **Vite** - Next-generation frontend build tool
- **Vue Router** - Official routing solution
- **Pinia** - Intuitive state management

### UI & Styling

- **Tailwind CSS** - Utility-first CSS framework
- **PrimeIcons** - Comprehensive icon library
- **FontAwesome** - Dynamic icons
- **Lucide** - Beautiful, consistent icons
- **SweetAlert2** - Elegant popup notifications

### Data Visualization

- **Chart.js** - Flexible charting library
- **vue-chartjs** - Vue wrapper for Chart.js
- **vue3-calendar-heatmap** - GitHub-style contribution heatmap

### Backend & Data

- **json-server** - Full fake REST API with zero coding
- **Axios** - Promise-based HTTP client

### Development Tools

- **Vitest** - Fast, modern unit testing framework
- **Vue Test Utils** - Official testing utilities for Vue

### Utilities

- **Fuse.js** - Lightweight fuzzy-search library
- **GSAP** - Professional-grade animation engine
- **bcrypt.js** - Secure password hashing

---

## 🚀 Getting Started

### Prerequisites

Ensure you have the following installed:

- **Node.js**: `^20.19.0` or `>=22.12.0`
- **npm**: Latest version (comes with Node.js)

### Installation

1. **Clone the repository**

   ```bash
   git clone https://github.com/joaoliveira6704/pw1-fincance-tracker.git
   cd pw1-fincance-tracker
   ```

2. **Install dependencies**

   ```bash
   npm install
   ```

3. **Start the mock backend**

   Open a terminal and run:

   ```bash
   npm run backend
   ```

   This starts `json-server` on `http://localhost:3000` serving `db/db.json`

4. **Launch the development server**

   In a new terminal window:

   ```bash
   npm run dev
   ```

   The application will be available at `http://localhost:5173`

5. **Open your browser**

   Navigate to `http://localhost:5173` and start exploring!

Admin accounts:
- username: joao
- password: joao

- username: admin
- password: admin

Non-Admin Accounts:
- username: miguel
- password: miguel
---

## 📜 Available Scripts

| Script              | Description                                                |
| ------------------- | ---------------------------------------------------------- |
| `npm run dev`       | Starts Vite development server with hot module replacement |
| `npm run build`     | Compiles and minifies for production deployment            |
| `npm run preview`   | Locally preview production build                           |
| `npm run test:unit` | Runs unit tests with Vitest                                |
| `npm run backend`   | Starts json-server mock API on port 3000                   |

---

## 📁 Project Structure

```
stackr/
├── 📂 db/
│   └── db.json                 # Mock database for json-server
│
├── 📂 public/                  # Static assets
│   ├── fonts/                  # Custom fonts
│   └── icons/                  # App icons and favicons
│
├── 📂 src/
│   ├── 📂 api/                 # API communication layer
│   │   └── [API helpers and Axios configuration]
│   │
│   ├── 📂 assets/              # Asset files (currently unused)
│   │
│   ├── 📂 components/          # Reusable Vue components
│   │   ├── cards/              # Card components
│   │   ├── modals/             # Modal dialogs
│   │   ├── forms/              # Form components
│   │   └── [shared UI elements]
│   │
│   ├── 📂 router/              # Vue Router configuration
│   │   ├── index.js            # Route definitions
│   │   └── guards.js           # Navigation guards
│   │
│   ├── 📂 stores/              # Pinia state management
│   │   ├── auth.js             # Authentication state
│   │   ├── expenses.js         # Expense tracking state
│   │   ├── wallets.js          # Wallet management state
│   │   └── [other stores]
│   │
│   ├── 📂 utils/               # Utility functions
│   │   ├── formatters.js       # Data formatting helpers
│   │   ├── validators.js       # Input validation
│   │   ├── factories.js        # Object factories
│   │   └── [helper functions]
│   │
│   ├── 📂 views/               # Page-level components
│   │   ├── Dashboard.vue       # Main dashboard
│   │   ├── Expenses.vue        # Expense management
│   │   ├── Wallets.vue         # Wallet overview
│   │   ├── Objectives.vue      # Goal tracking
│   │   ├── Profile.vue         # User profile
│   │   ├── Admin.vue           # Admin panel
│   │   └── [other pages]
│   │
│   ├── App.vue                 # Root component
│   └── main.js                 # Application entry point
│
├── index.html                  # HTML entry file
├── main.css                    # Global styles & Tailwind configuration
├── package.json                # Dependencies and scripts
├── vite.config.js              # Vite configuration
├── tailwind.config.js          # Tailwind CSS configuration
└── README.md                   # This file
```

---

## 🌐 Custom Inspirational Quotes API

To enhance the user experience and provide personalized motivation, we developed a custom RESTful API that delivers contextual inspirational quotes based on user financial trends.

### 📊 Smart Quote Delivery

The API intelligently adapts to user behavior:

- **Positive Trends** → `category=momentum` - Celebrates progress with motivational quotes
- **Negative Trends** → `category=boost` - Provides encouraging quotes to inspire improvement
- **Randomization** → `random=true` - Ensures fresh, varied content on each request

### 🛠️ Technical Implementation

- **Runtime:** Node.js with Express framework
- **Hosting:** Deployed on Vercel for reliable, serverless execution
- **Architecture:** Clean separation of concerns with Controller and Service layers
- **Best Practices:** RESTful design patterns and proper HTTP semantics

### 🔗 API Access

**Base URL:**

```
https://inspirational-quotes-api.vercel.app/api/v1/quotes
```

**Example Query:**

```
https://inspirational-quotes-api.vercel.app/api/v1/quotes?category=motivation&random=true
```

### 📂 Source Code

The complete API implementation is open-source and available at:  
**[github.com/joaoliveira6704/inspirational-quotes-api](https://github.com/joaoliveira6704/inspirational-quotes-api)**

This custom solution demonstrates full-stack development capabilities and provides a meaningful enhancement to the user's financial journey.

---

## 🤖 AI-Powered Assistant

Stackr features an intelligent chatbot assistant that helps users navigate the application and understand its features.

### 🧠 Knowledge Base

The chatbot is powered by **Chatling** and trained on comprehensive project documentation, enabling it to:

- Answer questions about application features and functionality
- Guide users through common tasks and workflows
- Provide contextual help based on user queries
- Offer instant support without leaving the application

### 💬 Seamless Integration

The assistant is embedded directly into the application interface, providing:

- **Instant Access** - Available throughout the user journey
- **Context-Aware Responses** - Understands Stackr's features and capabilities
- **24/7 Availability** - Always ready to assist users
- **Natural Interaction** - Conversational interface for intuitive help

This intelligent assistant enhances user onboarding and reduces the learning curve for new features.

<div align="center">

### Chatbot Knowledge Base

[![Ask DeepWiki](https://devin.ai/assets/askdeepwiki.png)](https://deepwiki.com/joaoliveira6704/pw1-fincance-tracker)

</div>

---

## Gamification

- **Unique Profile Avatar:** Unique profile avatar based on your username, the github style
- **Custom Wallet Colors:** Customize your wallets with any color
- **Shared Objectives:** Feeling like saving up with your friends? In Stackr you can
- **Custom Motivating Quotes:** You get a motivation quote based on your performance

---

## 🧪 Testing

The project includes comprehensive unit testing to ensure code quality and reliability.

Run the test suite with:

```bash
npm run test:unit
```

### Test Coverage

- **20 unit tests implemented** covering critical functionality
- Tests written using **Vitest** and **Vue Test Utils**
- Focus areas include:
  - Component rendering and behavior
  - State management (Pinia stores)
  - Utility functions and helpers
  - User interactions and form validation

Tests ensure component reliability, data integrity, and consistent user experience across the application.

---

## 🔀 Development Workflow

This project follows a modified **Gitflow** workflow for organized and collaborative development:

### Branch Strategy

- **`main`** - Production-ready code
- **`develop`** - Integration branch for features
- **`feat-x`** - Individual feature development

### Workflow Process

1. Create feature branches from `develop`
2. Develop and test features in isolation
3. Merge completed features back to `develop`
4. Create release branches for final testing
5. Merge releases to `main` and tag versions
6. Hotfixes branch from `main` when needed

This workflow ensures clean version history, organized collaboration, and stable releases.

---

## 🤝 Contributing

This is an academic project for Web Programming 1. If you'd like to suggest improvements:

1. Fork the repository
2. Create a feature branch (`git checkout -b feat-AmazingFeature`)
3. Commit your changes (`git commit -m 'Add some AmazingFeature'`)
4. Push to the branch (`git push origin feat-AmazingFeature`)
5. Open a Pull Request

---

## 📄 License

This project is part of an academic assignment for educational purposes.

---

<div align="center">

[⬆ Back to Top](#stackr---finances-made-easy-)

</div>
