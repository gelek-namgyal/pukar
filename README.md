# Bike Service Maintenance System

A comprehensive web-based bike service management system built with PHP and MySQL for managing bike services, bookings, products, and customer interactions.

## 🚀 Features

- **Service Management**: Add, edit, and manage different bike services
- **Booking System**: Online booking system for customers
- **Product Catalog**: Manage bike parts and accessories by brand (Honda, Yamaha, TVS, Hero, Bajaj)
- **User Management**: Customer registration and login system
- **Admin Dashboard**: Complete admin panel for managing all operations
- **Order Management**: Track and manage customer orders
- **Category Management**: Organize services and products by categories

## 🛠️ Technologies Used

- **Frontend**: HTML, CSS, JavaScript, Bootstrap
- **Backend**: PHP
- **Database**: MySQL
- **Server**: Apache (XAMPP)

## 📋 Prerequisites

- XAMPP or WAMP server
- PHP 7.4 or higher
- MySQL 5.7 or higher
- Web browser

## 🔧 Installation

1. Clone the repository:
   ```bash
   git clone https://github.com/yourusername/bike-service-maintenance-system.git
   ```

2. Move the project to your web server directory:
   ```
   Copy the project folder to xampp/htdocs/ or your web server's root directory
   ```

3. Import the database:
   - Open phpMyAdmin
   - Create a new database named `infinity_service`
   - Import the `infinity_service.sql` file from the project directory

4. Configure database connection:
   - Update `connection.php` with your database credentials

5. Start your web server and navigate to:
   ```
   http://localhost/Bike_Service_maintain_project_4th_sem/
   ```

## 📁 Project Structure

```
Bike_Service_maintain_project_4th_sem/
├── css/                    # Stylesheets
├── js/                     # JavaScript files
├── img/                    # Images and assets
├── uploads/                # Uploaded files
├── Bikeservices/          # Service-related files
├── *.php                  # PHP application files
├── infinity_service.sql   # Database schema
└── README.md              # Project documentation
```

## 🔐 Default Login Credentials

**Admin Access:**
- Username: admin
- Password: admin123

**Customer Registration:**
- Customers can register through the registration form

## 🌟 Key Features

### For Customers:
- Browse available services
- Book appointments online
- View product catalog by bike brands
- Track booking status
- Contact support

### For Administrators:
- Manage all bookings and appointments
- Add/edit services and products
- View customer details
- Generate reports
- Manage categories

## 🤝 Contributing

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/AmazingFeature`)
3. Commit your changes (`git commit -m 'Add some AmazingFeature'`)
4. Push to the branch (`git push origin feature/AmazingFeature`)
5. Open a Pull Request

## 📝 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

## 📞 Contact

For any queries or support, please contact:
- Email: your.email@example.com
- Project Link: [https://github.com/yourusername/bike-service-maintenance-system](https://github.com/yourusername/bike-service-maintenance-system)

## 🙏 Acknowledgments

- Built as part of BCA 4th Semester project
- Thanks to all contributors and supporters
