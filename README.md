# Educa - Learning Management System (LMS) Website

A professional, modern, and fully responsive LMS website built with HTML, CSS, and JavaScript. Features a clean educational design with a consistent olive green theme.

## 🎯 Project Overview

Educa is a complete multi-page LMS website designed for online education platforms. It includes public pages for browsing courses and instructors, as well as authenticated pages for student dashboard and course management.

## 🎨 Design Philosophy

- **Color Theme**: Olive green primary (#7A7F00) with neutral grays
- **Typography**: Poppins font family for modern, clean readability
- **UI Style**: Rounded corners, soft shadows, minimal and professional
- **Responsive**: Mobile-first approach, works on all devices

## 📁 Project Structure

```
lms-website/
├── index.html              # Home page with hero, categories, courses
├── about.html              # About us, mission, vision, values
├── courses.html            # Course catalog with search and filters
├── course-detail.html      # Individual course details page
├── teachers.html           # Instructor profiles
├── contact.html            # Contact form
├── login.html              # User login page
├── register.html           # User registration page
├── dashboard.html          # Student dashboard (authenticated)
├── css/
│   └── style.css          # Main stylesheet with all styles
├── js/
│   └── main.js            # JavaScript for interactions
└── images/                # (Empty - ready for your images)
```

## 🌟 Features

### Public Pages

1. **Home Page** (`index.html`)
   - Hero section with call-to-action
   - Top categories grid
   - Popular courses preview
   - Why choose us section
   - Student testimonials
   - Statistics display

2. **About Page** (`about.html`)
   - Mission and vision statements
   - Core values
   - Company story
   - Statistics and achievements
   - What sets us apart

3. **Courses Page** (`courses.html`)
   - Search functionality
   - Category filters (Development, Design, Business, Marketing)
   - Course cards with ratings and student count
   - Real-time filtering

4. **Course Detail Page** (`course-detail.html`)
   - Course hero image
   - Detailed description
   - Instructor information
   - Course syllabus
   - Pricing sidebar
   - Course includes list
   - Enroll button

5. **Teachers Page** (`teachers.html`)
   - Instructor profile cards
   - Expertise tags
   - Course and student statistics
   - Hover effects

6. **Contact Page** (`contact.html`)
   - Contact form with validation
   - Support email and phone
   - Professional layout

### Authentication Pages

7. **Login Page** (`login.html`)
   - Email and password fields
   - Remember me checkbox
   - Forgot password link
   - Link to registration

8. **Register Page** (`register.html`)
   - Full name, email, password fields
   - Password confirmation
   - Terms acceptance checkbox
   - Form validation

### Student Dashboard

9. **Dashboard Page** (`dashboard.html`)
   - Welcome message with user name
   - Quick options (likes, comments, playlists)
   - Top categories
   - Popular topics
   - My courses section
   - Continue learning buttons

## 🎨 Color Palette

```css
Primary: #7A7F00 (Olive Green)
Secondary Background: #F2F2F2
Main Background: #FFFFFF
Card Background: #F7F7F7
Text Primary: #222222
Text Secondary: #6B6B6B
Borders: #E0E0E0
```

## 💻 Technical Features

### CSS Features
- CSS Variables for consistent theming
- Flexbox and CSS Grid layouts
- Smooth transitions and animations
- Responsive breakpoints (768px, 480px)
- Hover effects on interactive elements
- Custom form styling
- Mobile menu with hamburger icon

### JavaScript Features
- Mobile menu toggle
- Active navigation highlighting
- Course filtering by category
- Real-time search functionality
- Form validation
- Alert system
- Scroll animations
- Rating star display
- Login/logout functionality
- LocalStorage for session management
- URL parameter handling
- Smooth scrolling

## 🚀 Getting Started

### Quick Setup

1. **Download the project**
   ```bash
   # All files are ready to use
   ```

2. **Open in browser**
   ```bash
   # Simply open index.html in your web browser
   # Or use a local server (recommended)
   ```

3. **Using a local server (recommended)**
   ```bash
   # Using Python 3
   python -m http.server 8000
   
   # Using Node.js (http-server)
   npx http-server
   
   # Using PHP
   php -S localhost:8000
   ```

4. **Access the website**
   ```
   Open: http://localhost:8000
   ```

## 📱 Responsive Design

The website is fully responsive with breakpoints at:

- **Desktop**: > 768px (Full layout)
- **Tablet**: 768px (Adjusted grid)
- **Mobile**: < 480px (Single column, mobile menu)

## 🔧 Customization Guide

### Changing Colors

Edit `css/style.css` CSS variables:

```css
:root {
    --primary-olive: #7A7F00;  /* Change primary color */
    --bg-main: #FFFFFF;         /* Change background */
    /* ... other variables */
}
```

### Adding New Courses

1. Open `courses.html`
2. Copy an existing course card
3. Update:
   - Background color
   - Course title
   - Instructor name
   - Rating
   - Student count
   - Category (data-category attribute)

### Adding New Pages

1. Copy the structure from any existing page
2. Update navigation links
3. Maintain consistent header and footer
4. Use existing CSS classes

## 🔗 Navigation Flow

```
Home (index.html)
├── About (about.html)
├── Courses (courses.html)
│   └── Course Detail (course-detail.html)
├── Teachers (teachers.html)
├── Contact (contact.html)
├── Login (login.html)
│   └── Dashboard (dashboard.html)
└── Register (register.html)
    └── Dashboard (dashboard.html)
```

## 🔐 Authentication Flow

### Current Implementation (Demo)
- Uses LocalStorage to store login state
- Simulated authentication (no real backend)
- Redirects to dashboard on successful login

### For Production Integration

1. **Login Form** (`login.html`)
   ```javascript
   // Replace in js/main.js
   // Current: localStorage.setItem('userLoggedIn', 'true');
   // Replace with: API call to your backend
   
   fetch('/api/login', {
       method: 'POST',
       body: JSON.stringify({ email, password })
   })
   ```

2. **Register Form** (`register.html`)
   ```javascript
   // Replace registration simulation with API call
   fetch('/api/register', {
       method: 'POST',
       body: JSON.stringify({ name, email, password })
   })
   ```

3. **Dashboard Protection** (`dashboard.html`)
   ```javascript
   // Add proper session/token validation
   // Check authentication status from backend
   ```

## 🐍 Django Integration Guide

### Step 1: Setup Django Project

```python
# settings.py
TEMPLATES = [{
    'DIRS': [BASE_DIR / 'templates'],
    'APP_DIRS': True,
}]

STATICFILES_DIRS = [BASE_DIR / 'static']
```

### Step 2: Convert HTML to Templates

Move files:
```
lms-website/
├── templates/
│   ├── index.html
│   ├── about.html
│   ├── courses.html
│   └── ...
└── static/
    ├── css/
    └── js/
```

### Step 3: Add Django Template Tags

Update HTML files:
```html
{% load static %}

<!-- Replace href="css/style.css" with: -->
<link rel="stylesheet" href="{% static 'css/style.css' %}">

<!-- Replace href="index.html" with: -->
<a href="{% url 'home' %}">Home</a>
```

### Step 4: Create Django Views

```python
# views.py
from django.shortcuts import render
from .models import Course, Instructor

def home(request):
    courses = Course.objects.all()[:3]
    return render(request, 'index.html', {'courses': courses})

def courses(request):
    courses = Course.objects.all()
    return render(request, 'courses.html', {'courses': courses})
```

### Step 5: Define URLs

```python
# urls.py
from django.urls import path
from . import views

urlpatterns = [
    path('', views.home, name='home'),
    path('about/', views.about, name='about'),
    path('courses/', views.courses, name='courses'),
    # ... add more URLs
]
```

## 📊 Future Enhancements

### Suggested Features
- [ ] User profile editing
- [ ] Course progress tracking
- [ ] Video player integration
- [ ] Discussion forums
- [ ] Notifications system
- [ ] Payment integration
- [ ] Course reviews and ratings
- [ ] Search autocomplete
- [ ] Advanced filtering
- [ ] Social media integration

## 🎯 Best Practices

### HTML
- Semantic HTML5 elements
- Proper heading hierarchy
- Alt text for images (when added)
- Form labels and accessibility

### CSS
- Mobile-first approach
- CSS variables for maintainability
- BEM-like naming convention
- Reusable utility classes

### JavaScript
- Event delegation where appropriate
- DRY principle
- Clear function names
- Commented complex logic

## 🐛 Troubleshooting

### Common Issues

**Issue**: Mobile menu not working
- **Solution**: Ensure JavaScript file is loaded correctly

**Issue**: Styles not applying
- **Solution**: Check CSS file path, clear browser cache

**Issue**: Course filter not working
- **Solution**: Verify data-category attributes match filter values

**Issue**: Forms not submitting
- **Solution**: Check form validation, ensure JavaScript is loaded

## 📄 Browser Support

- Chrome (latest)
- Firefox (latest)
- Safari (latest)
- Edge (latest)
- Mobile browsers (iOS Safari, Chrome Mobile)

## 📝 License

This project is created for educational purposes. Feel free to use and modify as needed.

## 👤 Credits

**Created by**: Faika Khan
**Copyright**: © 2026 All rights reserved

## 🤝 Contributing

Feel free to:
- Report bugs
- Suggest features
- Submit improvements
- Share your implementations

## 📞 Support

For questions or support:
- Email: support@educa.com
- Phone: +1 (555) 123-4567

---

**Note**: This is a frontend template. For production use, integrate with a proper backend (Django, Node.js, etc.) for authentication, database management, and API endpoints.
