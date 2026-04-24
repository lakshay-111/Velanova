# VelaNova - Product Price Comparison Platform

VelaNova is a comprehensive product price comparison web application that aggregates and compares prices across multiple major e-commerce platforms including Amazon, Flipkart, and Croma. Users can search for products, track prices, manage wishlists, and view detailed product information from different sellers.

## Features

### 🛍️ Core Features
- **Multi-Store Price Comparison**: Compare prices across Amazon, Flipkart, and Croma in real-time
- **Advanced Web Scraping**: Uses Puppeteer with stealth plugin to reliably fetch product data
- **User Authentication**: Secure signup and login system with password hashing
- **Wishlist Management**: Save favorite products and track them over time
- **User Profiles**: Personalized user profiles with account management
- **Responsive Design**: Modern, animated UI with responsive layouts

### 🔧 Technical Features
- **Real-time Data Fetching**: Automated price comparison using headless browser automation
- **CORS Support**: Cross-origin resource sharing for seamless API calls
- **Session Management**: PHP-based session handling for user authentication
- **Database Integration**: MySQL database for user management and wishlist storage

## Tech Stack

### Backend
- **Node.js** - Runtime environment
- **Express.js** - Web framework
- **Puppeteer** - Headless browser automation for web scraping
- **Cheerio** - HTML parsing and manipulation
- **Axios** - HTTP client for API requests

### Frontend
- **HTML5** - Markup
- **CSS3** - Styling with animated backgrounds
- **JavaScript** - Interactivity and DOM manipulation

### Database
- **MySQL** - Relational database (via XAMPP)
- **PHP** - Backend server-side scripting for user/wishlist management

## Project Structure

```
VelaNova/
├── server.js                 # Express server & web scraping logic
├── connection.php            # Database connection configuration
├── package.json              # Node.js dependencies
│
├── Frontend Pages
├── index3.html               # Main product listing page
├── login.html                # Login page with animations
├── signup.html               # User registration page
├── profile.php               # User profile page
├── wishlist.php              # Wishlist management page
├── about.html                # About page
├── heart.html                # Wishlist interaction component
│
├── Stylesheets
├── styles3.css               # Main stylesheet
├── login.css                 # Login page styling
├── signup.css                # Signup page styling
├── about.css                 # About page styling
├── profile.css               # Profile styling
├── wishlist.css              # Wishlist styling
│
├── JavaScript
├── index3.js                 # Main application logic
├── login.js                  # Login form handling
├── signup.js                 # Signup form handling
├── abtscript.js              # About page scripts
├── scriptsloader.js          # Dynamic script loading
│
├── Backend Logic
├── login.php                 # User login handler
├── signup.php                # User registration handler
├── logout.php                # Session logout handler
├── add_wishlist_item.php     # Wishlist management
├── profile.php               # User profile retrieval
│
├── Utilities
├── start.sh                  # Script to start the application
├── stop.sh                   # Script to stop the application
└── test-*.js                 # Testing files for scraping logic
```

## Installation & Setup

### Prerequisites
- Node.js (v14 or higher)
- npm (comes with Node.js)
- PHP 7.4+ (for backend services)
- MySQL database (XAMPP recommended for easy setup)
- Google Chrome/Chromium browser installed

### Step 1: Clone/Download the Project
```bash
cd d:\Projects\Velanova
```

### Step 2: Install Node.js Dependencies
```bash
npm install
```

### Step 3: Database Setup (MySQL)
1. Start XAMPP and enable MySQL and Apache
2. Create a new database named `velanova`
3. Import the database schema (if available) or manually create required tables:
   ```sql
   CREATE TABLE users (
       id INT AUTO_INCREMENT PRIMARY KEY,
       email VARCHAR(255) UNIQUE NOT NULL,
       password VARCHAR(255) NOT NULL
   );

   CREATE TABLE wishlist (
       id INT AUTO_INCREMENT PRIMARY KEY,
       user_id INT NOT NULL,
       product_name VARCHAR(255),
       store VARCHAR(100),
       price DECIMAL(10, 2),
       FOREIGN KEY (user_id) REFERENCES users(id)
   );
   ```

### Step 4: Configuration
Update `connection.php` with your database credentials:
```php
$servername = "localhost";
$username = "root";
$password = "";  // Your XAMPP MySQL password
$db_name = "velanova";
```

### Step 5: Start the Application
Using the provided startup script (Unix/Mac):
```bash
./start.sh
```

Or run directly on Windows/any OS:
```bash
npm start
```

The server will start on `http://localhost:4000`

## Usage

### Accessing the Application
1. Open your browser and navigate to `http://localhost:4000`
2. You'll see the main product comparison page

### Creating an Account
1. Click on "Sign Up" link
2. Enter your email and password
3. Click register to create your account

### Logging In
1. Go to the login page
2. Enter your email and password
3. Click login

### Searching for Products
1. On the main page, enter a product name in the search box
2. The application will fetch and compare prices from Amazon, Flipkart, and Croma
3. View prices, links, and product details from each store

### Managing Wishlist
1. Click the heart icon to add a product to your wishlist
2. Go to the Wishlist page to view all saved products
3. Remove products by clicking the heart icon again

### Viewing Profile
1. Click on "Profile" in the navigation
2. View your account information and settings

## Stopping the Application

Using the provided shutdown script (Unix/Mac):
```bash
./stop.sh
```

Or manually stop the Node process (find PID and kill it).

## API Endpoints

### Product Comparison
- **GET** `/search?q=<product-name>` - Search and compare prices across stores

### User Management
- **POST** `/login` - User login
- **POST** `/signup` - User registration
- **GET** `/logout` - User logout

### Wishlist
- **POST** `/add_wishlist_item` - Add item to wishlist
- **GET** `/wishlist` - Retrieve user's wishlist

## Features in Detail

### Web Scraping
- Uses **Puppeteer** with headless Chrome for reliable data fetching
- **Stealth plugin** prevents detection by anti-bot measures
- Handles dynamic content and JavaScript-rendered pages
- Fallback to **Cheerio** for faster HTML parsing when possible

### Authentication Security
- Passwords hashed using PHP's `password_hash()` function
- SQL prepared statements to prevent injection attacks
- Session management for secure user sessions

### Performance
- Background browser instance to reduce startup time
- Connection pooling for efficient database queries
- Configurable timeouts to handle slow websites

## Troubleshooting

### Browser Launch Issues
- Ensure Google Chrome is installed on your system
- On macOS, update the Chrome path in `server.js` if needed
- On Windows, Puppeteer will automatically download Chromium if not found

### Database Connection Errors
- Verify MySQL is running and accessible
- Check database credentials in `connection.php`
- Ensure the `velanova` database exists

### Scraping Failures
- Some websites may have additional anti-bot protection
- Check server logs for specific error messages
- Test individual scraping functions using test files

### Port Already in Use
- If port 4000 is in use, modify the port in `server.js`
- Use `lsof -i :4000` (Mac/Linux) to find and kill processes

## Testing

Several test files are included for validating scraping functionality:
```bash
node test-puppeteer.js          # Basic Puppeteer test
node test-croma-direct.js       # Croma-specific scraping
node test-croma-final.js        # Final Croma test
node test-puppeteer-croma.js    # Puppeteer + Croma integration
```

## Development Notes

- Main scraping logic is in `server.js`
- Frontend interaction is handled by `index3.js`
- User management is handled by PHP backend scripts
- CSS animations provide a modern, polished UI experience

## Future Enhancements

- [ ] Support for additional e-commerce platforms (eBay, Myntra, etc.)
- [ ] Price history tracking and trend analysis
- [ ] Email notifications for price drops
- [ ] Advanced filtering and sorting options
- [ ] Product reviews and ratings integration
- [ ] Mobile app version
- [ ] Real-time price alerts

## License

This project is provided as-is for educational and personal use.

## Support

For issues, bugs, or feature requests, please review the code and test files included in the project.

---

**VelaNova** - Making smart shopping choices easier! 🛍️
