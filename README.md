# 🚗 Car Rental – Reservation Website

🇺🇦 [Українська версія](README.uk.md)

A complete website for managing car reservations, built with PHP, HTML, CSS and JSON.

## 📋 Project requirements

1. ✅ Login / registration
2. ✅ List of current reservations
3. ✅ Browsing available vehicles
4. ✅ Making a reservation
5. ✅ Cancelling reservations
6. ✅ Remembering the logged-in user
7. ✅ Logging out

## 🗂️ Project structure

```
Strona samochod/
├── index.php                 # Home page
├── login.php                 # Login page
├── register.php              # Registration page
├── vehicles.php              # Vehicle list
├── reserve.php               # Reservation form
├── reservations.php          # My reservations
├── profile.php               # User profile
│
├── css/
│   └── style.css             # Main styles (responsive)
│
├── includes/
│   ├── config.php            # Configuration and helper functions
│   ├── header.php            # Top navigation bar
│   └── footer.php            # Footer
│
├── api/
│   ├── logout.php            # Log out
│   └── cancel_reservation.php# Cancel a reservation
│
├── data/
│   ├── users.json            # Users
│   ├── vehicles.json         # Vehicles
│   └── reservations.json     # Reservations
│
└── README.md                 # This file
```

## 🚀 Installation and running

### Requirements
- XAMPP (or any local PHP server)
- PHP 7.4+

### Steps

1. **Install XAMPP** (if you don't have it yet)
   - Download it from https://www.apachefriends.org/
   - Install it

2. **Put the project into XAMPP**
   - Copy the project folder to `c:\xampp\htdocs\Strona samochod\`

3. **Start XAMPP**
   - Open the XAMPP Control Panel
   - Click "Start" next to Apache

4. **Open the site**
   - Open a browser
   - Go to `http://localhost/Strona%20samochod/`
   - You'll be redirected to the login page

## 👤 Test account

- **Email:** test@example.com
- **Password:** password

You can also create a new account on the registration page.

## 📊 Data storage (JSON)

To keep things simple, the project stores data in JSON files instead of an SQL database:

### users.json
```json
{
  "id": "unique_id",
  "email": "user@example.com",
  "password": "hashed_password",
  "name": "User name",
  "phone": "123456789",
  "created_at": "ISO_DATE"
}
```

### vehicles.json
```json
{
  "id": "vehicle_001",
  "name": "BMW X5",
  "brand": "BMW",
  "model": "X5",
  "year": 2024,
  "license_plate": "WAR12345",
  "price_per_day": 250,
  "fuel_type": "Diesel",
  "seats": 5,
  "transmission": "Automatic"
}
```

### reservations.json
```json
{
  "id": "reservation_id",
  "user_id": "user_id",
  "vehicle_id": "vehicle_id",
  "start_date": "2025-01-10",
  "end_date": "2025-01-15",
  "status": "confirmed",
  "total_price": 1250,
  "created_at": "ISO_DATE"
}
```

## 🎨 Features

### 1. Authentication
- **Registration:** new users can sign up
- **Login:** secure login with password hashing (bcrypt)
- **Session:** the user is remembered via PHP sessions
- **Logout:** the session is cleared on logout

### 2. Vehicles
- List of all available cars
- Unavailable vehicles are filtered out
- Details for every car

### 3. Reservations
- **Create:** pick dates and book
- **View:** list of all the user's reservations
- **Cancel:** a confirmed reservation can be cancelled
- **Pricing:** the total price is calculated automatically

### 4. User profile
- View profile information
- Edit name and phone number
- Email can't be changed

## 🔒 Security

- ✅ Password hashing (bcrypt)
- ✅ Session-based CSRF protection
- ✅ Server-side validation
- ✅ HTML escaping against XSS
- ✅ Authentication check on every protected page

## 🎯 Main files

| File | Purpose |
|------|---------|
| `config.php` | Configuration, JSON and session helpers |
| `login.php` | User login |
| `register.php` | New user registration |
| `index.php` | Home / dashboard |
| `vehicles.php` | Available vehicles |
| `reserve.php` | Reservation form |
| `reservations.php` | Managing reservations |
| `profile.php` | Profile editing |

## 📱 Responsive design

- ✅ Mobile (480px)
- ✅ Tablet (768px)
- ✅ Desktop (1200px+)
- ✅ CSS Grid and Flexbox

## 🐛 Troubleshooting

### "Page not found"
- Make sure XAMPP (Apache) is running
- Check the URL: `http://localhost/Strona%20samochod/`

### "Database error"
- Make sure the `data/` folder is writable
- Check the file permissions

### "Login error"
- Make sure you're using the right email
- Try registering again

## 📝 Ideas for further development

1. **MySQL database** instead of JSON
2. **API for a mobile app**
3. **Payments** (Stripe, PayPal)
4. **Email notifications** for reservations
5. **Admin panel** for managing vehicles
6. **Reviews and ratings**
7. **Digital contracts** for reservations

---

**Version:** 1.0
**Last updated:** January 2025
**License:** MIT
