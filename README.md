 Bellevie - E-Commerce Store

A modern e-commerce web application built with **Django**, **HTML**, and **CSS**. Features product browsing, shopping cart, user authentication, reviews, and order management.

## Features

✨ **Product Management**
- Browse products by category and brand
- View detailed product information and images
- Product ratings and customer reviews
- Stock availability tracking

🛒 **Shopping Experience**
- Add products to cart with size selection
- View and manage cart items
- Secure checkout and order placement
- Order history and tracking

👤 **User Features**
- User registration and authentication
- User profile management
- Leave product reviews and ratings
- Order history

📱 **Responsive Design**
- Clean, modern UI with HTML and CSS
- Mobile-friendly interface
- Professional product display

## Tech Stack

- **Backend:** Django 6.0.3 (Python)
- **Frontend:** HTML5, CSS3
- **Database:** SQLite
- **Image Processing:** Pillow 12.1.1

## Installation

### Prerequisites
- Python 3.8+
- pip (Python package manager)


## Project Structure

```
Bellevie/
├── mysite/
│   ├── conf/              # Django settings
│   ├── store/             # Main app
│   │   ├── models.py      # Database models
│   │   ├── views.py       # Class-based views
│   │   ├── urls.py        # URL routing
│   │   ├── templates/     # HTML templates
│   │   ├── static/        # CSS, images, JS
│   │   └── migrations/    # Database migrations
│   ├── manage.py          # Django management
│   ├── db.sqlite3         # Database
│   └── requirements.txt   # Dependencies
```

## Database Models

- **Product** - Product details, pricing, stock, ratings
- **Category** - Product categories
- **Brand** - Product brands
- **Review** - Customer reviews and ratings
- **Cart & CartItem** - Shopping cart management
- **Order & OrderItem** - Order tracking
- **ProductImage** - Additional product images

## Usage

### Browse Products
Navigate to the home page to view all products. Use filters by category and brand.

### Add to Cart
Click "Add to Cart" on any product, select size, and proceed to checkout.

### Checkout
Review your cart and complete the order. Your order will appear in order history.

### Leave Reviews
Rate and review products after purchase.

