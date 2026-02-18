# 🎲 Board Games E-shop – WordPress Project

This is a fully functional e-commerce website for board games, built as my first WordPress project. It includes a custom-designed online store with product filtering, store locator, email configuration, and more.

## 🛠️ Technologies Used

### Theme
- **Interior Space** – A versatile WordPress theme (customized for board games)

### Plugins

#### E-Commerce & WooCommerce
- **WooCommerce** – Complete e-commerce platform
- **Weight Based Shipping for WooCommerce** – Shipping method based on product weight
- **Payment Gateway Based Fees and Discounts for WooCommerce** – Add fees/discounts per payment method
- **Cancel Order / Refund Request for WooCommerce** – Allow customers to request order cancellation
- **Disable Payment Method / Partial Payment for WooCommerce** – Conditionally disable payment methods
- **YITH WooCommerce Ajax Product Filter** – Advanced product filtering (Ajax-powered)

#### Store Locator
- **Locatoraid** – Store locator functionality to find nearby board game shops

#### Page Builder & Design
- **Easy Accordion** – Create responsive accordions and FAQ sections
- **Simple Custom CSS and JS** – Add custom CSS/JS with an elegant editor
- **SMNTCS Custom Logo Link** – Customize the logo link URL

#### Search & Navigation
- **Ivory Search** – Advanced WordPress search with WooCommerce and AJAX support

#### Forms & Communication
- **Contact Form 7** – Simple and flexible contact forms
- **WP Mail SMTP** – Reconfigure wp_mail() to use SMTP for reliable email delivery

#### Social Features
- **Super Socializer** – Social login, sharing, commenting, and follow buttons

#### Performance & Caching
- **WP Super Cache** – Fast caching plugin for better performance

#### Backup & Migration
- **Duplicator** – Site migration and backup (used for this installation)
- **UpdraftPlus** – Backup/restore with cloud storage support (Dropbox, Google Drive, etc.)

#### Development Tools
- **Code Snippets** – Safely add custom PHP/JS/CSS without editing functions.php
- **Arile Extra / Arile Super** – Enhancements for ThemeArile (compatible with Interior Space)

---

## 🚀 Features

- ✅ Full WooCommerce integration with product listings, cart, and checkout
- ✅ Advanced product filtering (price, category, attributes) with Ajax
- ✅ Store locator to find physical board game shops
- ✅ Responsive design – works on desktop, tablet, and mobile
- ✅ Contact forms for customer inquiries
- ✅ Social login and sharing
- ✅ Email configuration via SMTP for reliable notifications
- ✅ Accordion sections for FAQs and product details
- ✅ Customizable search functionality
- ✅ Fast loading with caching enabled
- ✅ Easy migration via Duplicator installer

---

## 📦 Installation Guide

### Prerequisites
- [XAMPP](https://www.apachefriends.org/) (or any local server environment)
- Git (optional)

### Steps

1. **Clone or download** this repository into your `htdocs` folder:
   
3. **Create an empty database** via phpMyAdmin:
- Open: `http://localhost/phpmyadmin`
- Create a new database (e.g., `board_games_db`)

3. **Run the Duplicator installer**:
- Navigate to: `http://localhost/board-games-wordpress/installer.php`
- Follow the installation wizard
- When prompted for database details, enter:
  - **Host:** `localhost`
  - **Database:** `board_games_db`
  - **User:** `root`
  - **Password:** (leave blank)

4. **Complete the migration** – the installer will set up all files and database tables automatically

5. **Login to wp-admin** with your original credentials (or reset password via phpMyAdmin if needed)

---

## 🔧 Troubleshooting

- **Port issues:** If you changed MySQL port in XAMPP, use `localhost:your_port` as Host
- **Migration errors:** Ensure both `installer.php` and the archive file are in the same folder
- **Plugin conflicts:** If site doesn't load, deactivate all plugins via phpMyAdmin:
- Table `wp_options`, field `active_plugins` → set value to `a:0:{}`

---

## 📄 License

This project is for educational and portfolio purposes. All plugins and themes belong to their respective owners.

---

## 📬 Contact

- GitHub: [Alex-Vlandos](https://github.com/Alex-Vlandos)
