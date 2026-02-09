# Todo App Frontend

A modern, responsive todo application frontend built with Next.js 16+, TypeScript, and Tailwind CSS. Features JWT authentication with Better Auth, task management with filtering/sorting, and a polished user interface.

## Features

### User Authentication (P1)
- Secure login and registration forms
- JWT-based session management
- Automatic redirects after authentication
- Loading states and error handling

### Task Management (P1)
- Create, edit, delete, and toggle task completion
- Filter tasks by status (all, pending, completed)
- Sort tasks by creation date or title
- Optimistic UI updates
- Form validation

### Individual Task Details (P2)
- Detailed task view page
- Inline task editing
- Quick actions for status management
- Breadcrumb navigation

### Responsive UI (P3)
- Mobile-first responsive design
- Touch-friendly interfaces
- Accessible form controls
- Toast notifications
- Loading states and transitions

## Tech Stack

- **Framework**: Next.js 16+ with App Router
- **Language**: TypeScript 5+
- **Styling**: Tailwind CSS
- **Authentication**: Better Auth
- **HTTP Client**: Axios with JWT interceptors
- **Icons**: Lucide React
- **Form Handling**: React Hook Form

## Getting Started

### Prerequisites
- Node.js 18+
- npm or yarn
- Backend API running on `http://localhost:8000/api`

### Installation

1. Clone the repository
2. Install dependencies:
   ```bash
   npm install
   ```

3. Set up environment variables:
   ```bash
   cp .env.local.example .env.local
   ```

   Edit `.env.local` with your configuration:
   ```
   BETTER_AUTH_SECRET=GWfQ0Vzby04cPHtyRHxPFzniSjMR9XTw
   API_BASE_URL=http://localhost:8000/api
   ```

4. Run the development server:
   ```bash
   npm run dev
   ```

5. Open [http://localhost:3000](http://localhost:3000) in your browser

## Scripts

- `npm run dev` - Start development server
- `npm run build` - Build for production
- `npm run start` - Start production server
- `npm run lint` - Run ESLint
- `npm run test` - Run tests (configured but not implemented)
- `npm run test:e2e` - Run end-to-end tests (configured but not implemented)

## Project Structure

```
src/
├── app/                    # Next.js App Router pages
│   ├── login/              # Login page
│   ├── signup/             # Signup page
│   ├── dashboard/          # Dashboard page
│   ├── task/               # Task detail pages
│   ├── globals.css         # Global styles
│   └── layout.tsx          # Root layout
├── components/             # Reusable components
│   ├── TaskCard.tsx        # Individual task display
│   ├── TaskList.tsx        # Task list with filtering
│   ├── TaskForm.tsx        # Create/edit task form
│   ├── Header.tsx          # App header
│   └── Toast.tsx           # Toast notifications
├── lib/
│   ├── api.ts              # API client with JWT
│   └── auth.ts             # Auth context provider
├── types/                  # TypeScript type definitions
│   └── index.ts            # Task, User, API types
├── hooks/                  # Custom React hooks
│   └── useAuth.ts          # Authentication hook
└── utils/                  # Utility functions
    └── format.ts           # Date formatting and validation
```

## API Integration

The frontend communicates with the backend API at `http://localhost:8000/api`:

- `GET /api/tasks?status=all&sort=created` - Fetch user's tasks
- `POST /api/tasks` - Create new task
- `PUT /api/tasks/{id}` - Update task
- `DELETE /api/tasks/{id}` - Delete task
- `PATCH /api/tasks/{id}/complete` - Toggle completion

## Configuration

### Environment Variables

- `BETTER_AUTH_SECRET`: Secret for Better Auth
- `NEXT_PUBLIC_API_BASE_URL`: Backend API URL (default: `http://localhost:8000/api`)

### Development

The application includes development tools:
- Hot reloading with Next.js
- TypeScript strict mode
- ESLint for code quality
- Prettier for code formatting

## Testing

Tests are configured but not yet implemented:
- Unit tests with React Testing Library
- End-to-end tests with Playwright

Run tests with:
```bash
npm run test          # Unit tests
npm run test:e2e      # End-to-end tests
```

## Security Features

- JWT token storage in React Context
- Automatic token refresh (to be implemented with Better Auth)
- Input validation and sanitization
- CSRF protection via Next.js
- Secure headers configuration

## Browser Support

- Chrome 90+
- Firefox 88+
- Safari 14+
- Edge 90+

## Contributing

1. Follow the existing code style
2. Use TypeScript for all new code
3. Test thoroughly before committing
4. Keep components focused and reusable

## License

This project is part of a learning exercise.