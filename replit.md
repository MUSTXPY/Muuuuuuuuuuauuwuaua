# Arabic Tic-Tac-Toe Online Game

## Overview

This is a real-time multiplayer Tic-Tac-Toe game built with Arabic language support. Players can create or join game rooms using room codes and play against each other in real-time. The application features a modern dark gaming theme with responsive design and includes WebSocket communication for instant gameplay updates.

## User Preferences

Preferred communication style: Simple, everyday language.

## System Architecture

### Frontend Architecture
- **Framework**: React 18 with TypeScript and Vite for fast development and building
- **Routing**: Wouter for lightweight client-side routing
- **UI Components**: Radix UI primitives with shadcn/ui design system for consistent, accessible components
- **Styling**: Tailwind CSS with custom gaming theme variables and dark mode support
- **State Management**: React Query (TanStack Query) for server state and custom hooks for local state
- **Real-time Communication**: Native WebSocket API with custom hooks for connection management

### Backend Architecture
- **Server**: Express.js with TypeScript running on Node.js
- **WebSocket Server**: ws library integrated with HTTP server for real-time gameplay
- **API Pattern**: RESTful endpoints combined with WebSocket events for different types of interactions
- **Development Tools**: tsx for TypeScript execution and hot reloading during development

### Data Storage Solutions
- **Database**: PostgreSQL with Drizzle ORM for type-safe database operations
- **Connection**: Neon serverless PostgreSQL for cloud database hosting
- **Schema Management**: Drizzle Kit for migrations and schema synchronization
- **Fallback Storage**: In-memory storage implementation for development and testing

### Authentication and Session Management
- **Session Storage**: PostgreSQL-backed sessions using connect-pg-simple
- **Player Identification**: Socket-based player identification with room-based authorization
- **Connection Tracking**: WebSocket connection state management with automatic reconnection

### Game State Management
- **Game Logic**: Server-side game state validation and winner detection
- **Real-time Updates**: WebSocket broadcasting for instant game state synchronization
- **Room System**: Unique room codes for private game sessions
- **Player Matching**: Automatic player assignment (X/O) and turn management

### External Dependencies

#### Core Dependencies
- **@neondatabase/serverless**: Serverless PostgreSQL driver for Neon database
- **drizzle-orm**: Type-safe SQL ORM with PostgreSQL dialect
- **express**: Web server framework with JSON and URL-encoded body parsing
- **ws**: WebSocket server implementation for real-time communication

#### Frontend Dependencies
- **@tanstack/react-query**: Server state management and caching
- **@radix-ui/react-***: Accessible UI component primitives
- **tailwindcss**: Utility-first CSS framework
- **wouter**: Lightweight routing library
- **class-variance-authority**: CSS class management utility

#### Development Dependencies
- **vite**: Build tool and development server
- **tsx**: TypeScript execution engine
- **@replit/vite-plugin-runtime-error-modal**: Development error handling
- **@replit/vite-plugin-cartographer**: Replit-specific development tools

#### UI and Styling
- **Cairo & Inter Fonts**: Arabic and Latin font families via Google Fonts
- **Font Awesome**: Icon library for UI elements
- **Custom CSS Variables**: Gaming-themed color palette with dark mode support

The application uses a hybrid storage approach where Drizzle ORM provides the database layer structure, but includes fallback in-memory storage for development scenarios. The WebSocket architecture enables real-time multiplayer functionality while maintaining RESTful patterns for non-real-time operations.