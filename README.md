# 📋 Project Management App

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)
[![React](https://img.shields.io/badge/React-19.0.0-blue.svg)](https://reactjs.org/)
[![Vite](https://img.shields.io/badge/Vite-4.4.5-646CFF.svg)](https://vitejs.dev/)
[![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-3.3.3-38B2AC.svg)](https://tailwindcss.com/)

A modern, responsive project management application built with React, Vite, and Tailwind CSS. Streamline your workflow by creating projects, managing tasks, and tracking progress with an intuitive user interface.

## 🚀 Features

- 🗂️ **Project Management**: Create, edit, and delete projects with descriptions
- 📝 **Task Management**: Add, update, and organize tasks within projects
- 📊 **Progress Tracking**: Monitor task status (Todo, In Progress, Done)
- 🧠 **Intuitive UI**: Clean, responsive design with smooth interactions
- ⚡ **Real-time Updates**: Instant UI updates without page refreshes
- 🎯 **Productivity Focused**: Designed for simplicity and efficiency
- 📱 **Responsive Design**: Works seamlessly on desktop and mobile devices

## 🧱 Tech Stack

- **Frontend**: React 19, JavaScript (ES6+)
- **Styling**: Tailwind CSS
- **Build Tool**: Vite
- **Linting**: ESLint
- **Development**: PostCSS, Autoprefixer

## 📁 Project Structure

```
Project-Management-App/
├── public/
├── src/
│   ├── assets/
│   ├── components/
│   │   ├── Button.jsx
│   │   ├── Input.jsx
│   │   ├── Modal.jsx
│   │   ├── NewProject.jsx
│   │   ├── NewTask.jsx
│   │   ├── NoProjectSelected.jsx
│   │   ├── ProjectSidebar.jsx
│   │   └── SelectedProject.jsx
│   ├── App.jsx
│   ├── index.css
│   ├── main.jsx
│   └── Tasks.jsx
├── index.html
├── package.json
├── postcss.config.js
├── tailwind.config.js
├── vite.config.js
└── README.md
```

## 🛠️ Installation & Setup

### Prerequisites

- Node.js (v16 or higher)
- npm or yarn

```bash
# Check versions
node --version
npm --version
```

### Run Locally

1. **Clone the repository**
   ```bash
   git clone https://github.com/your-username/project-management-app.git
   cd project-management-app
   ```

2. **Install dependencies**
   ```bash
   npm install
   ```

3. **Start the development server**
   ```bash
   npm run dev
   ```

4. **Open in browser**
   ```
   http://localhost:5173
   ```

### Build for Production

```bash
npm run build
npm run preview
```

## 💼 How to Use

1. **Launch the App**: Open `http://localhost:5173` in your browser
2. **Create a Project**: Click "Create new project" and fill in title and description
3. **Add Tasks**: Select a project and add tasks with descriptions
4. **Manage Tasks**: Update task status by clicking on tasks (Todo → In Progress → Done)
5. **Track Progress**: View completed tasks and overall project progress
6. **Edit/Delete**: Use the sidebar to edit project details or delete projects/tasks

## 📈 Future Enhancements

- ✅ User authentication and multi-user support
- 🗃️ Database integration (MongoDB/Firebase/SQLite)
- 📊 Dashboard with charts and statistics
- 🎨 Drag-and-drop task reordering
- 🔔 Push notifications and reminders
- ☁️ Cloud deployment as a SaaS application
- 📅 Due dates and calendar integration
- 🔍 Advanced search and filtering

## 🤝 Contributing

Contributions are welcome! Please follow these steps:

1. Fork the repository
2. Create a feature branch: `git checkout -b feature/amazing-feature`
3. Commit your changes: `git commit -m 'Add amazing feature'`
4. Push to the branch: `git push origin feature/amazing-feature`
5. Open a Pull Request

### Development Guidelines

- Run `npm run lint` before committing
- Follow React best practices
- Add tests for new features
- Update documentation as needed

## 📄 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

## 📞 Contact

If you have any questions or suggestions, feel free to open an issue or reach out!

---

**Made with ❤️ using React & Vite**