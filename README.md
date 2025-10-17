<p align="center">

  <!-- Linguagem principal -->
  <a href="https://www.typescriptlang.org/">
    <img src="https://img.shields.io/badge/-TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white" alt="TypeScript" />
  </a>
  
  <!-- Framework principal -->
  <a href="https://reactjs.org/">
    <img src="https://img.shields.io/badge/-React-61DAFB?style=flat-square&logo=react&logoColor=black" alt="React" />
  </a>
  
  <!-- Bundler -->
  <a href="https://vitejs.dev/">
    <img src="https://img.shields.io/badge/-Vite-646CFF?style=flat-square&logo=vite&logoColor=white" alt="Vite" />
  </a>
  
  <!-- Estilização -->
  <a href="https://tailwindcss.com/">
    <img src="https://img.shields.io/badge/-Tailwind_CSS-38B2AC?style=flat-square&logo=tailwind-css&logoColor=white" alt="Tailwind CSS" />
  </a>
  
  <!-- UI Components -->
  <a href="https://ui.shadcn.com/">
    <img src="https://img.shields.io/badge/-shadcn%2Fui-000000?style=flat-square&logo=css3&logoColor=white" alt="shadcn/ui" />
  </a>
  
  <!-- Gerenciamento de estado -->
  <a href="https://tanstack.com/query">
    <img src="https://img.shields.io/badge/-React_Query-FF4154?style=flat-square&logo=react-query&logoColor=white" alt="React Query" />
  </a>
  
  <!-- Validação -->
  <a href="https://zod.dev/">
    <img src="https://img.shields.io/badge/-Zod-3E67B1?style=flat-square&logo=typescript&logoColor=white" alt="Zod" />
  </a>
  
  <!-- Roteamento -->
  <a href="https://reactrouter.com/">
    <img src="https://img.shields.io/badge/-React_Router-CA4245?style=flat-square&logo=react-router&logoColor=white" alt="React Router" />
  </a>
  
  <!-- Ambiente -->
  <a href="https://nodejs.org/">
    <img src="https://img.shields.io/badge/-Node.js-43853D?style=flat-square&logo=node.js&logoColor=white" alt="Node.js" />
  </a>
  
  <!-- Testes -->
  <a href="https://jestjs.io/">
    <img src="https://img.shields.io/badge/-Jest-C21325?style=flat-square&logo=jest&logoColor=white" alt="Jest" />
  </a>
  
  <!-- Status do projeto -->
  <img src="https://img.shields.io/badge/status-em_desenvolvimento-success?style=flat-square" alt="Status" />

  <!-- Licença -->
  <img src="https://img.shields.io/badge/license-MIT-blue?style=flat-square" alt="License" />

</p>

# AXISUS MES - Production Management System

## 📋 Descrição

AXISUS MES is a comprehensive industrial production management system with real-time monitoring, OEE (Overall Equipment Effectiveness) analysis, and machine control. The application offers an integrated platform for production operations management, performance analysis, and data-driven decision-making.

https://github.com/user-attachments/assets/4c0254ec-f761-4a1f-8f45-27e2f674c4d3

## ✨ Features

- **Executive Dashboard**: Overview of production performance
- **Tactical Dashboard**: Detailed analysis of indicators
- **Production Orders**: Production order management
- **Production Record**: Real-time production control
- **Quality Analysis**: Quality monitoring and analysis
- **Availability Analysis**: Equipment availability assessment
- **Performance Analysis**: Analysis of production performance
- **Stoppage Analysis**: Identification and analysis of equipment downtime
- **Flow Analysis**: Production flow monitoring
- **User Management**: Access and permission control
- **Group Management**: Organization of users into groups
- **Product Management**: Product cataloging and control
- **Parameters**: System settings
- **Operational Interface**: Specific screen for machine operators


## 🛠️ Technologies Used

### Languages
- **TypeScript**: Typed superset of JavaScript
- **JavaScript**: Programming language

### Frameworks and Libraries
- **React 18.3.1**: JavaScript library for building interfaces
- **React Router DOM**: Routing and navigation between pages
- **Vite 5.4.19**: Rapid build tool
- **Tailwind CSS**: Utility CSS framework
- **Radix UI**: Styleless primitive components
- **shadcn/ui**: Library of accessible and customizable components

### State and Data Management
- **React Query (TanStack Query)**: Cache management and data synchronization
- **React Hook Form**: Form management
- **Zod**: Schema validation

### Components and UI
- **Radix UI Primitives**: Accessible components and non-styled
- **Lucide React**: SVG icons
- **Recharts**: Data visualization library
- **Date-fns**: Date manipulation
- **Sonner**: Toast notifications
- **Cmdk**: Command palette component

### Utilities
- **Class Variance Authority**: Utility for class variants
- **CLSX**: Utility for CSS class conditionals
- **Tailwind Merge**: Secure Tailwind class merging
- **Input OTP**: Single-use code verification component

### Styling
- **Tailwind CSS 3.4.17**: Utility styling framework
- **Tailwind CSS Animate**: Tailwind-ready animations
- **Tailwind CSS Typography**: Plugin for content styling

## 🏗️ Structure Project

```
src/
├── components/ # Reusable application components
│ ├── ui/ # UI components (shadcn/ui)
│ └── AppSidebar.tsx # Application sidebar
├── pages/ # Application page components
│ ├── Dashboard.tsx # Executive dashboard
│ ├── DashboardTatico.tsx # Tactical dashboard
│ ├── Analise*.tsx # Analysis pages (Quality, Availability, etc.)
│ ├── Gestao*.tsx # Management pages (Users, Groups, etc.)
│ ├── Login.tsx # Login screen
│ ├── NotFound.tsx # 404 error page
│ └── ...
├── hooks/ # Custom hooks
├── lib/ # Utility code and helper functions
├── App.tsx # Main application component
├── main.tsx # Application entry point
├── index.css # Global CSS styles
└── App.css # Application-specific styles
```

## 🔧 Prerequisites

Before you begin, you'll need to have installed:

- [Node.js](https://nodejs.org/) (version 18 or higher)
- [npm](https://www.npmjs.com/) or [yarn](https://yarnpkg.com/)
- [Git](https://git-scm.com/)

## 🚀 Installation and Running

### Local Installation

1. Clone the repository:
```bash
git clone <repository-url>
cd artful-route-mapper
```

2. Install the dependencies:
```bash
npm install
```

3. Start the application in development mode:
```bash
npm run dev
```

The application will be available at `http://localhost:8080`

### Running with Docker

The application can also be run using Docker:

1. Make sure you have Docker installed on your system

2. Run the application with docker-compose:
```bash
docker-compose up -d
```

The application will be available at `http://localhost`

3. To stop the application:
```bash
docker-compose down
```

## 📦 Available Scripts

In the project directory, you can run:

- `npm run dev` - Starts the development server with hot-reload
- `npm run build` - Creates a production-optimized build in the `dist` folder
- `npm run build:dev` - Creates a development build in the `dist` folder
- `npm run lint` - Runs ESLint to check for code issues
- `npm run preview` - Starts a local server to preview the production build

## 🚢 Deploy

### For production
1. Run the production build:
```bash
npm run build
```

2. The optimized files will be Available in the `dist` folder

3. Configure your web server to serve static files (e.g., Nginx, Apache)

### With Docker
1. Use the Dockerfile to create an image:
```bash
docker build -t axisus-mes .
```

2. Run the container:
```bash
docker run -p 80:80 axisus-mes
```

## 🧪 Tests

No tests have been implemented yet, but it is recommended to add unit and integration tests with frameworks such as Jest and React Testing Library.

## 🤝 Contribution

1. Fork the project
2. Create a branch for your feature (`git checkout -b feature/NovaFeature`)
3. Commit your changes (`git commit -m 'Add new feature'`)
4. Push to the branch (`git push origin feature/NovaFeature`)
5. Open a Pull Request

## 📄 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

## 👨‍💻 Author

AXISUS MES - Production Management System

## 🐳 Docker

The project includes support for Docker and Docker Compose for easy deployment to production environments. The Dockerfile uses a multi-step build approach to optimize
Set the final image size.

## 🔒 Security

The project implements security best practices, including:

- Static typing with TypeScript
- Form validation with Zod
- Accessible components with Radix UI
- Secure state management with React Query