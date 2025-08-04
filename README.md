# Hotels & Cars Booking Application

A comprehensive full-stack web application for booking hotels and car rentals. This application provides a modern, user-friendly interface for users to browse, search, and book hotels and cars with integrated payment processing and user management.

## 🏗️ Project Structure

```
HOTELS&CARS-Bookin/
├── Hotels book front - Copy/     # React Frontend
│   ├── src/
│   │   ├── components/          # Reusable UI components
│   │   ├── pages/              # Page components
│   │   └── main.jsx           # Application entry point
│   └── package.json
└── Hotels book Back - Copy/     # Node.js Backend
    ├── routes/                 # API routes
    ├── models/                 # Database models
    ├── controllers/            # Business logic
    ├── middlewares/           # Authentication & validation
    └── main.js               # Server entry point
```

## 🚀 Features

### Core Functionality
- **Hotel Booking System**: Browse, search, and book hotels with detailed information
- **Car Rental System**: Rent cars with specifications and availability tracking
- **User Authentication**: Secure login/registration with JWT tokens
- **Booking Management**: View, modify, and cancel bookings
- **Admin Dashboard**: Comprehensive admin panel for managing hotels, cars, and bookings
- **Search & Filtering**: Advanced search with filters for location, price, rating, and amenities
- **Responsive Design**: Mobile-friendly interface with modern UI/UX

### Advanced Features
- **Real-time Availability**: Check hotel and car availability in real-time
- **Payment Integration**: Secure payment processing for bookings
- **Review System**: User reviews and ratings for hotels and cars
- **Favorites System**: Save and manage favorite hotels and cars
- **Booking History**: Complete booking history with status tracking
- **Multi-language Support**: Internationalization ready

## 🛠️ Technologies Used

### Frontend
- **React 18** - Modern JavaScript library for building user interfaces
- **Vite** - Fast build tool and development server
- **React Router** - Client-side routing
- **Tailwind CSS** - Utility-first CSS framework
- **Lucide React** - Beautiful & consistent icon toolkit
- **Axios** - HTTP client for API requests

### Backend
- **Node.js** - JavaScript runtime environment
- **Express.js** - Web application framework
- **MongoDB** - NoSQL database
- **Mongoose** - MongoDB object modeling tool
- **JWT** - JSON Web Tokens for authentication
- **bcryptjs** - Password hashing
- **CORS** - Cross-origin resource sharing
- **dotenv** - Environment variable management

### Development Tools
- **Nodemon** - Automatic server restart during development
- **ESLint** - Code linting and formatting

## 📋 Prerequisites

Before running this application, make sure you have the following installed:

- **Node.js** (v16 or higher)
- **npm** or **yarn**
- **MongoDB** (local installation or MongoDB Atlas account)

## 🔧 Installation & Setup

### 1. Clone the Repository
```bash
git clone <repository-url>
cd HOTELS&CARS-Bookin
```

### 2. Backend Setup

Navigate to the backend directory:
```bash
cd "Hotels book Back - Copy"
```

Install dependencies:
```bash
npm install
```

Create a `.env` file in the backend directory:
```env
PORT=5000
DB_URL=mongodb://localhost:27017/hotels-cars-booking
JWT_SECRET=your_jwt_secret_here
```

Start the backend server:
```bash
npm run dev
```

The backend will be running on `http://localhost:5000`

### 3. Frontend Setup

Open a new terminal and navigate to the frontend directory:
```bash
cd "Hotels book front - Copy"
```

Install dependencies:
```bash
npm install
```

Start the development server:
```bash
npm run dev
```

The frontend will be running on `http://localhost:5173`

## 🎯 Usage Examples

### For Users

1. **Browse Hotels**
   - Visit `/hotels` to see all available hotels
   - Use filters to narrow down by location, price, rating, or amenities
   - Click on a hotel to view detailed information

2. **Book a Hotel**
   - Select your desired dates and number of guests
   - Choose additional services (car rental, parking, etc.)
   - Complete the booking process with payment

3. **Rent a Car**
   - Browse available cars at `/cars`
   - Select car type, dates, and location
   - Complete the rental process

4. **Manage Bookings**
   - View all your bookings at `/user-orders`
   - Cancel or modify existing bookings
   - Track booking status

### For Administrators

1. **Admin Dashboard**
   - Access admin panel with proper credentials
   - Manage hotels, cars, and user bookings
   - View analytics and reports

2. **Hotel Management**
   - Add new hotels with images and details
   - Update hotel information and availability
   - Manage hotel reviews and ratings

3. **Car Management**
   - Add new cars to the inventory
   - Update car specifications and pricing
   - Monitor car availability and bookings

## 🔐 API Endpoints

### Authentication
- `POST /login` - User login
- `POST /register` - User registration
- `GET /logout` - User logout

### Hotels
- `GET /hotels/allHotels` - Get all hotels
- `GET /hotels/:id` - Get hotel by ID
- `POST /hotels` - Add new hotel (admin only)
- `PUT /hotels/:id` - Update hotel (admin only)
- `DELETE /hotels/:id` - Delete hotel (admin only)

### Cars
- `GET /car/allCars` - Get all cars
- `GET /car/:id` - Get car by ID
- `POST /car` - Add new car (admin only)
- `PUT /car/:id` - Update car (admin only)
- `DELETE /car/:id` - Delete car (admin only)

### Bookings
- `POST /booking/hotel` - Create hotel booking
- `POST /booking/car` - Create car booking
- `GET /booking/hotel/byUser/:userId` - Get user's hotel bookings
- `GET /booking/car/byUser/:userId` - Get user's car bookings
- `DELETE /booking/hotel/delete/:id` - Cancel hotel booking
- `DELETE /booking/car/delete/:id` - Cancel car booking

### Users
- `GET /user/profile` - Get user profile
- `PUT /user/profile` - Update user profile
- `GET /user/bookings` - Get user's booking history

## 🌟 Standout Features

### 1. **Integrated Hotel & Car Booking**
- Seamless integration between hotel and car rental services
- Combined booking experience for complete travel planning

### 2. **Advanced Search & Filtering**
- Real-time search with multiple filter options
- Location-based filtering with governorate support
- Price range and rating filters
- Amenity-based filtering

### 3. **Modern UI/UX**
- Responsive design that works on all devices
- Smooth animations and transitions
- Intuitive navigation and user flow
- Beautiful, modern interface with Tailwind CSS

### 4. **Comprehensive Admin Panel**
- Full CRUD operations for hotels and cars
- Booking management and analytics
- User management capabilities
- Real-time dashboard with overview statistics

### 5. **Security Features**
- JWT-based authentication
- Password hashing with bcrypt
- Protected routes and middleware
- Input validation and sanitization

## 🤝 Contributing

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/amazing-feature`)
3. Commit your changes (`git commit -m 'Add some amazing feature'`)
4. Push to the branch (`git push origin feature/amazing-feature`)
5. Open a Pull Request

## 📝 License

This project is licensed under the ISC License.

## 📞 Support

For support and questions, please contact the development team or create an issue in the repository.

---

**Note**: This application is designed for educational and demonstration purposes. For production use, additional security measures, error handling, and testing should be implemented. 