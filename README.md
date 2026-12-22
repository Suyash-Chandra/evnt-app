# Evnt - Event Booking Platform

A modern, full-stack event booking platform built with Node.js, Express, MySQL, and vanilla JavaScript. This platform allows users to discover, register for, and host events with proper database integration and authentication.

## 🚀 Features

### For Users
- **Event Discovery**: Browse and search events with advanced filtering
- **Event Registration**: Easy registration for events with capacity management
- **User Profiles**: Personal profiles with preferences and history
- **Dashboard**: View registered events and personal statistics

### For Organizers
- **Event Creation**: Create and manage events with detailed information
- **Attendee Management**: Track registrations and attendee counts
- **Event Analytics**: Monitor event performance and statistics
- **Event Updates**: Edit or cancel events as needed

### Technical Features
- **Database Integration**: MySQL schema with views, triggers and transactional stored procedures
- **Authentication**: JWT-based auth (httpOnly cookie) with forgot/reset password
- **RESTful API**: Clean, documented API endpoints
- **Responsive Design**: Modern UI that works on all devices
- **Real-time Updates**: Live attendee counts and availability

## 🛠️ Technology Stack

### Backend
- **Node.js** - Runtime environment
- **Express.js** - Web framework
- **MySQL 8** (via `mysql2`) - Database
- **JWT** - Authentication tokens
- **bcryptjs** - Password hashing

### Frontend
- **Vanilla JavaScript** - No framework dependencies
- **CSS3** - Modern styling with CSS variables
- **HTML5** - Semantic markup
- **Responsive Design** - Mobile-first approach

## 📁 Project Structure

```
Evnt App/
├── schema.sql           # Full MySQL schema: tables, views, triggers, procedures
├── database.js          # MySQL connection pool + auto-creates core tables on startup
├── server.js            # Express server and API routes
├── app.js               # Frontend JavaScript application
├── index.html           # Main HTML file
├── styles.css           # Styles and responsive design
├── package.json         # Dependencies and scripts
└── README.md            # This documentation
```

## 🗄️ Database Schema

The full schema lives in [`schema.sql`](schema.sql) (MySQL 8, InnoDB, utf8mb4). It is safe to re-run.

### Tables
| Table | Purpose |
|-------|---------|
| `users` | Accounts, profile info, role (`member` / `admin`) |
| `event_categories` | Pre-defined categories with icon and colour |
| `events` | Event details, mode, dates, capacity, price, status, waitlist / approval flags |
| `event_images` | Extra images per event |
| `registrations` | Who registered for what — status, payment amount/status; one row per (event, user) |
| `payments` | Payment records linked to registrations |
| `event_reviews` | 1–5 star ratings and reviews (`CHECK` constraint) |
| `notifications` | In-app notifications |
| `password_reset_tokens` | One-time tokens for the forgot-password flow |
| `registration_audit` | Append-only log of registrations and cancellations, written only by triggers |

### Views
- **`v_event_summary`** — events joined with organiser, category and live attendee count, plus `upcoming` / `ongoing` / `ended` status
- **`v_user_stats`** — per-user events hosted, events attended and revenue earned
- **`v_registration_details`** — attendee list joined with user and event info (for exports)

### Triggers
- **`trg_notify_organizer_on_registration`** — notifies the organiser when someone registers
- **`trg_auto_cancel_registrations_on_event_cancel`** — when an event is cancelled, notifies active attendees and cancels their registrations
- **`trg_audit_on_registration_insert`** / **`trg_audit_on_registration_cancel`** — write to `registration_audit`

### Stored procedures (with transactions)
- **`sp_safe_register(user_id, event_id, @msg)`** — locks the event row (`SELECT … FOR UPDATE`), checks status, end date, deadline, organiser, duplicates and capacity, then inserts as `confirmed`, `pending` (approval required) or `waitlist` (full + waitlist enabled). Any failure rolls back.
- **`sp_cancel_event_safely(organizer_id, event_id, @msg)`** — verifies ownership and cancels the event atomically; the trigger above handles attendees.

```sql
CALL sp_safe_register(2, 1, @msg);
SELECT @msg;
```

## 🔧 Installation & Setup

### Prerequisites
- Node.js (v18 or higher)
- npm
- MySQL 8 (local, or a hosted MySQL with SSL)

### Installation Steps

1. **Clone/Download the project**
   ```bash
   cd "Evnt App"
   ```

2. **Install dependencies**
   ```bash
   npm install
   ```

3. **Environment Setup**
   Create a `.env` file with the following variables:
   ```
   PORT=3000
   JWT_SECRET=your-secret-key
   DB_HOST=localhost
   DB_PORT=3306
   DB_USER=root
   DB_PASSWORD=your-mysql-password
   DB_NAME=evnt_db
   DB_SSL=false        # set to true for hosted MySQL that requires SSL
   ```

4. **Create the database**
   Run `schema.sql` once (MySQL Workbench: *File → Open SQL Script → Run All*, or from a terminal):
   ```bash
   mysql -u root -p < schema.sql
   ```
   The server also auto-creates the core tables on startup, but the views, triggers and stored procedures only come from `schema.sql`.

5. **Start the application**
   ```bash
   npm start
   # or
   node server.js
   ```

6. **Access the application**
   Open your browser and navigate to `http://localhost:3000`

## 📚 API Documentation

### Authentication Endpoints

#### POST /api/auth/signup
Register a new user account.
```json
{
  "email": "user@example.com",
  "password": "password123",
  "firstName": "John",
  "lastName": "Doe"
}
```

#### POST /api/auth/login
Authenticate user and receive JWT token.
```json
{
  "email": "user@example.com",
  "password": "password123"
}
```

#### GET /api/auth/me
Get current user information (requires authentication).

#### POST /api/auth/logout
Logout and clear authentication token.

#### POST /api/auth/forgot-password
Request a password reset token. Body: `{ "email": "user@example.com" }`

#### POST /api/auth/reset-password
Set a new password using the token. Body: `{ "token": "...", "newPassword": "..." }`

### Event Endpoints

#### GET /api/events
Get all published events with optional filtering.
Query parameters:
- `category`: Filter by category
- `type`: Filter by type (online, offline, hybrid)
- `search`: Search in title and description
- `featured`: Get featured events only
- `limit`: Number of results (default: 20)
- `offset`: Pagination offset

#### GET /api/events/:id
Get detailed information about a specific event.

#### POST /api/events
Create a new event (requires authentication).
```json
{
  "title": "Event Title",
  "description": "Event description",
  "category": "conference",
  "type": "offline",
  "startDate": "2024-12-31T18:00:00Z",
  "endDate": "2024-12-31T22:00:00Z",
  "location": "Venue Name",
  "address": "Full Address",
  "capacity": 100,
  "price": 45.00,
  "imageUrl": "https://example.com/image.jpg"
}
```

#### PUT /api/events/:id
Update an existing event (requires authentication, event owner).

#### DELETE /api/events/:id
Delete an event (requires authentication, event owner).

### Registration Endpoints

#### POST /api/events/:id/register
Register a user for an event (requires authentication).

#### DELETE /api/events/:id/register
Cancel event registration (requires authentication).

#### GET /api/events/:id/registration-status
Whether the current user is registered for an event (requires authentication).

### Dashboard Endpoints

#### GET /api/user/dashboard
Organiser dashboard stats and hosted events (requires authentication).

#### GET /api/user/registered-events
Events the current user is registered for (requires authentication).

#### GET /api/user/attendees
Attendees across the current user's events (requires authentication).

### User Endpoints

#### GET /api/user/profile
Get current user profile (requires authentication).

#### PUT /api/user/profile
Update user profile (requires authentication).

#### GET /api/categories
Get all event categories.

## 🎨 Frontend Architecture

The frontend is built with a class-based JavaScript architecture for better organization and maintainability:

### Main Components

1. **EventBookingApp Class**: Main application controller
2. **Authentication System**: Login, signup, and session management
3. **Event Management**: Event creation, browsing, and registration
4. **Dashboard**: User-specific event management
5. **UI Components**: Modals, forms, and interactive elements

### Key Features

- **Component-based Architecture**: Modular and maintainable code
- **API Integration**: Clean API calls with error handling
- **State Management**: Centralized application state
- **Responsive Design**: Mobile-first approach
- **Modern UI/UX**: Clean, intuitive interface

## 🔒 Security Features

- **JWT Authentication**: Secure token-based authentication
- **Password Hashing**: bcrypt for secure password storage
- **Input Validation**: Server-side validation for all inputs
- **SQL Injection Protection**: Parameterized queries
- **XSS Protection**: Input sanitization and output encoding
- **CORS Configuration**: Proper cross-origin resource sharing

## 📱 Responsive Design

The application features a fully responsive design that works seamlessly across:

- **Desktop**: Full-featured experience with all functionality
- **Tablet**: Optimized layout for touch interactions
- **Mobile**: Streamlined interface for small screens

## 🚀 Deployment

### Production Deployment

1. **Environment Setup**
   - Set production environment variables
   - Configure database for production
   - Set up SSL certificates

2. **Database Migration**
   - Run `schema.sql` against the production MySQL database
   - Core tables are also created automatically on first run

3. **Process Management**
   - Use PM2 or similar for process management
   - Set up proper logging and monitoring

### Docker Deployment (Optional)

```dockerfile
FROM node:20-alpine
WORKDIR /app
COPY package*.json ./
RUN npm ci --only=production
COPY . .
EXPOSE 3000
CMD ["node", "server.js"]
```

## 🤝 Contributing

This project is designed as a demonstration of modern web development practices and database integration. Feel free to extend and modify it for your specific needs.

## 📄 License

This project is provided as-is for educational and demonstration purposes.

## 🆘 Troubleshooting

### Common Issues

1. **Database Connection Errors**
   - Make sure MySQL is running and the `DB_*` values in `.env` are correct
   - The startup log shows `✅ MySQL connected` or the exact connection error
   - For hosted MySQL that requires SSL, set `DB_SSL=true`

2. **Authentication Issues**
   - Verify JWT_SECRET is set in environment
   - Check token expiration settings

3. **Port Conflicts**
   - Change PORT in environment variables
   - Check if port 3000 is already in use

4. **Stored procedure / trigger not found**
   - Run `schema.sql` — the server's auto-setup only creates tables

### Development Tips

- Use browser developer tools for debugging
- Check server logs for API errors
- Test with different user roles and permissions
- Verify responsive design on various screen sizes

## 🎯 Future Enhancements

Potential improvements for production use:

- **Payment Integration**: Stripe or PayPal for paid events
- **Email Notifications**: Event reminders and updates
- **File Uploads**: Event images and attachments
- **Advanced Search**: Full-text search capabilities
- **Social Features**: Event sharing and social integration
- **Analytics Dashboard**: Advanced event analytics
- **Mobile App**: Native mobile applications
- **Multi-language Support**: Internationalization

---

**Built with ❤️ for demonstrating modern web development and database integration**
