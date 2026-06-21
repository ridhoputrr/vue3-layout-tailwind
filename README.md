# Vue Dashboard Layout

A modern and responsive dashboard layout built with Vue 3, Vue Router, and Tailwind CSS. This project demonstrates reusable layout architecture, responsive navigation, and scalable component-based development.

## Overview

The application implements a consistent user interface structure consisting of:

- Responsive Header
- Responsive Sidebar Navigation
- Reusable Layout Wrapper
- Dynamic Routing with Vue Router
- Dashboard and Content Pages

The architecture is designed to support future expansion by allowing new pages to inherit the same layout without duplicating code.

## Features

- Responsive Design
- Component-Based Architecture
- Reusable Layout System
- Client-Side Routing
- Tailwind CSS Utility Styling
- Mobile-Friendly Navigation

## Technology Stack

- Vue 3
- Vue Router
- Tailwind CSS
- Vite

## Project Structure

```text
src/
├── assets/
├── components/
│   ├── Header.vue
│   ├── Sidebar.vue
│   └── Layout.vue
├── views/
│   ├── Home.vue
│   ├── About.vue
│   ├── Contact.vue
│   └── Dashboard.vue
├── router/
│   └── index.js
├── App.vue
└── main.js
```

## Getting Started

Clone the repository:

```bash
git clone https://github.com/ridhoputrr/vue3-layout-tailwind.git
```

Install dependencies:

```bash
npm install
```

Start development server:

```bash
npm run dev
```

## Future Improvements

- Authentication System
- User Management Module
- Analytics Dashboard
- Dark Mode Support
- API Integration

## Author

Ridho Putra Nasrullah
