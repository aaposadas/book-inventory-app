# Book Inventory App - Frontend

An Angular and TypeScript frontend for managing a personal book collection, backed by a separate ASP.NET Core API. Demonstrates authenticated workflows, API integration, reactive state and reusable loading/error states.

**Open the [live app](https://book-inventory-app-seven.vercel.app/) (sign-in required)** · [Backend API and setup](https://github.com/aaposadas/book-inventory-api) · [Portfolio](https://andrew-posadas.dev)

## Features

- 🔐 **Secure Authentication** - JWT-based auth with httpOnly cookies
- 📚 **Book Management** - Add, edit, delete, and search books
- 🔍 **ISBN Lookup** - Automatically fetch book details from Google Books API
- 📱 **Responsive Design** - Built with Bootstrap 5
- ⚡ **Modern Angular** - Standalone components with Signals for reactive state management
- 🎨 **Material Design** - Angular Material components for consistent UI
- 🔄 **Reusable Components** - Shared loading states and error alerts for consistent UX

## Tech Stack

- **Angular 20** - Standalone component architecture with standalone components
- **TypeScript** - Type-safe development
- **Angular Signals** - Modern reactive state management
- **RxJS** - Reactive programming
- **Bootstrap 5** - Responsive UI framework
- **Angular Material** - Material Design components

## Prerequisites

- Node.js 22.12+ (recommended; see [Angular 20.3 compatibility](https://angular.dev/reference/versions))
- npm 9 or higher
- Backend API running (see [Backend Repository](https://github.com/aaposadas/book-inventory-api))

## Installation

1. **Clone the repository**

   ```bash
   git clone https://github.com/aaposadas/book-inventory-app.git
   cd book-inventory-app
   ```

2. **Install dependencies**

   ```bash
   npm install
   ```

3. **Configure environment**

   Update `src/environments/environment.development.ts`:

   ```typescript
   export const environment = {
     production: false,
     apiUrl: 'http://localhost:5210/api', // Your backend API URL
   };
   ```

4. **Run development server**

   ```bash
   npm start
   ```

5. **Open browser**

   Navigate to `http://localhost:4200`

## Development

### Run development server

```bash
npm start
```

### Run with custom port

```bash
npm start -- --port 4300
```

### Build for production

```bash
npm run build -- --configuration production
```

### Run tests

```bash
npm test
```

## Project Structure

```
src/
├── app/
│   ├── core/                    # Core services and interceptors
│   │   ├── guards/
│   │   │   └── auth.guard.ts   # Route protection
│   │   ├── interceptors/
│   │   │   ├── auth.interceptor.ts    # Adds credentials to requests
│   │   │   └── error.interceptor.ts   # Global error handling
│   │   └── services/
│   │       └── auth.service.ts        # Authentication logic
│   ├── features/               # Feature modules
│   │   ├── auth/              # Login, Register components
│   │   └── books/             # Book list, add, edit components
│   ├── shared/                # Shared components
│   │   └── components/
│   │       ├── navbar/        # Navigation bar
│   │       ├── loading-state/ # Loading spinner component
│   │       └── error-alert/   # Error message display
│   ├── app.component.ts       # Root component
│   ├── app.config.ts          # App configuration
│   └── app.routes.ts          # Route definitions
├── environments/              # Environment configurations
└── assets/                    # Static assets
```

## Key Features Explained

### Authentication

- **httpOnly Cookies** - JWT tokens stored securely in httpOnly cookies (not accessible via JavaScript)
- **Auto Refresh** - Tokens automatically refresh before expiration
- **Route Guards** - Protected routes redirect to login if not authenticated
- **Session Management** - Clear session expired notifications

### State Management

- **Angular Signals** - Reactive state without complex RxJS
- **Computed Values** - Derived state automatically updates
- **Centralized Auth State** - Single source of truth for user authentication

### Shared Components

- **Loading State** - Reusable loading spinner for async operations
- **Error Alert** - Consistent error message display across the app
- **Navbar** - Responsive navigation with authentication state

### HTTP Interceptors

- **Auth Interceptor** - Automatically includes credentials with every request
- **Error Interceptor** - Global error handling with user-friendly messages

## Environment Variables

### Development (`environment.development.ts`)

```typescript
export const environment = {
  production: false,
  apiUrl: 'http://localhost:5210/api',
};
```

### Production (`environment.ts`)

```typescript
export const environment = {
  production: true,
  apiUrl: 'https://your-api.com/api',
};
```

## Available Scripts

| Command         | Description                 |
| --------------- | --------------------------- |
| `npm start`     | Start development server    |
| `npm run build` | Build for production        |
| `npm test`      | Run unit tests              |
| `npm run watch` | Build and watch for changes |

## Browser Support

- Chrome (latest)
- Firefox (latest)
- Safari (latest)
- Edge (latest)

## Backend Repository

This frontend requires the Book Inventory API backend:

- Repository: [Backend Repository](https://github.com/aaposadas/book-inventory-api)
- Make sure the backend is running before starting the frontend

## Contributing

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/AmazingFeature`)
3. Commit your changes (`git commit -m 'Add some AmazingFeature'`)
4. Push to the branch (`git push origin feature/AmazingFeature`)
5. Open a Pull Request

## Coding Standards

- Follow [Angular Style Guide](https://angular.io/guide/styleguide)
- Use TypeScript strict mode
- Write meaningful commit messages
- Add comments for complex logic
- Use signals for state management
- Keep components focused and small

## Troubleshooting

- **Login/API errors:** start the API at port 5210, confirm the environment URL and allow the frontend origin on the API.
- **Protected routes:** the hosted app redirects signed-out visitors to login; the local setup can be used to explore the full workflow.
- **ISBN lookup failures:** inspect the network/error response and confirm the backend Google Books configuration.

## Future Enhancements

- [ ] Book cover upload
- [ ] Export book list to CSV
- [ ] Dark mode support
- [ ] Advanced filtering and sorting
- [ ] Book recommendations
- [ ] Reading progress tracking

## Author

**Andrew Posadas** · [GitHub](https://github.com/aaposadas) · [Portfolio](https://andrew-posadas.dev)

## Acknowledgments

- [Angular](https://angular.io/) - Framework
- [Bootstrap](https://getbootstrap.com/) - CSS Framework
- [Angular Material](https://material.angular.io/) - Material Design components
- [Google Books API](https://developers.google.com/books) - Book data source
