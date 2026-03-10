# Redynox Consulting Web Solutions

## Overview

Redynox is a professional consulting website designed to showcase innovative business solutions and services. Built with modern web technologies, this site provides a comprehensive platform for consulting firms to connect with clients, highlight expertise, and drive business growth.

## Features

- **Responsive Design**: Fully responsive layout that works seamlessly across all devices
- **Modern UI/UX**: Clean, professional design with smooth animations and transitions
- **Hero Section**: Eye-catching landing area with gradient text effects and call-to-action buttons
- **About Page**: Detailed company information with feature highlights and team expertise
- **Contact Page**: Interactive contact form with location information and business hours
- **Statistics Display**: Dynamic counters showing company achievements and client metrics
- **Social Media Integration**: Links to major social platforms
- **SEO Optimized**: Proper meta tags and semantic HTML structure

## Task 2: Introduction to Back-End Concepts & Form Handling

This project implements the requirements for Task 2, focusing on client-side form handling, validation, and data processing using JavaScript.

### Form Design
- The contact form in `contact.html` includes required fields: Name (text), Email (email), and Message (textarea).
- Uses HTML5 validation attributes (`required`) and Bootstrap for styling.

### Client-Side Validation
- Implemented in `assets/vendor/php-email-form/validate.js`:
  - Checks for empty fields.
  - Validates email format using regex.
  - Displays custom error messages in the DOM.

### Data Capture and Processing
- Form submission is handled via JavaScript with client-side validation.
- Valid data is sent to the server (PHP script) via AJAX POST request.
- Server processes the data, validates again, and stores it in the MySQL database.
- Success/error responses are returned to the client, updating the UI accordingly.

### GET vs POST Methods
- **GET**: Appends form data to the URL as query parameters (e.g., `?name=John&email=john@example.com`). Visible in the address bar, limited data size (~2048 characters), not secure for sensitive data. Used for fetching data or bookmarkable requests.
- **POST**: Sends data in the request body, not visible in URL. Supports larger data, more secure. Used for form submissions, file uploads, and state-changing operations.
- This project uses POST conceptually in the JS `fetch` (though modified for client-side), but demonstrates client-side handling without actual HTTP requests.

### Basic API Concepts
- **API (Application Programming Interface)**: A set of rules allowing software to communicate. Web APIs use HTTP methods (GET, POST, etc.) to exchange data, often in JSON format.
- **Endpoints**: URLs where API requests are sent (e.g., `/submit-form`).
- **Requests/Responses**: Client sends request with data/method; server responds with status/data.
- In this project, the JS mimics API interaction by processing data locally instead of sending to a server.

### Data Flow from Browser to Server
1. **User Input**: User fills form fields in the browser.
2. **Client-Side Validation**: JS checks for errors; shows messages if invalid.
3. **AJAX Submission**: Valid data sent via POST to PHP endpoint.
4. **Server Processing**: PHP validates, sanitizes, and stores data in MySQL database.
5. **Response**: Success/error sent back; UI updates with confirmation or error.

### Screenshots and Submission Flow
- **Validation Flow**: Open `contact.html` in browser, leave fields empty, submit → Error messages appear.
- **Submission Flow**: Fill fields, submit → Console logs data, page displays submitted info, success message.
- Use browser DevTools (F12) to view console logs and network tab (though no network requests in client-side version).

## Technologies Used

- **HTML5**: Semantic markup and structure
- **CSS3**: Custom styling with gradients, shadows, and responsive design
- **Bootstrap 5.3.7**: Responsive framework for layout and components
- **JavaScript**: Interactive elements and animations
- **AOS (Animate On Scroll)**: Smooth scroll animations
- **PureCounter**: Animated number counters
- **Swiper**: Modern touch slider
- **GLightbox**: Image lightbox functionality
- **Isotope**: Filtering and sorting layouts

## Design and Development Approach

### Project Structure
The project follows a modular, organized structure to ensure maintainability and scalability:
- **Root Files**: Core HTML pages (`index.html`, `about.html`, `contact.html`) for different sections of the site.
- **Assets Folder**: Centralized for all static resources:
  - `css/`: Compiled stylesheets (e.g., `main.css` for custom styles).
  - `js/`: JavaScript files (`main.js` for general interactions).
  - `img/`: Organized subfolders for images (e.g., `bg/`, `person/`, `services/`) to keep media assets categorized.
  - `vendor/`: Third-party libraries (e.g., Bootstrap, AOS) to separate external dependencies.
  - `scss/`: Source SCSS files for advanced styling workflows.
- **Forms Folder**: Originally contained server-side handlers (e.g., `contact.php`), but modified for client-side processing in Task 2.
- **README.md**: Comprehensive documentation for setup, features, and concepts.

This structure promotes separation of concerns, making it easy to update styles, scripts, or content without affecting other parts.

### Styling Decisions
- **Framework Choice**: Bootstrap 5.3.7 was selected for its modern grid system, utility classes, and component library, enabling rapid development of responsive layouts without reinventing common UI elements.
- **Custom CSS**: `main.css` provides overrides and enhancements:
  - Gradient backgrounds and text effects for visual appeal (e.g., hero section).
  - Custom shadows, borders, and animations for a professional look.
  - Color scheme: Dark backgrounds with accent colors (e.g., blues and whites) to convey trust and modernity in a consulting context.
- **SCSS Usage**: Source files in `scss/` allow for variables, nesting, and mixins, improving maintainability (e.g., consistent spacing and color variables).
- **Typography and Icons**: Bootstrap's default fonts with custom sizing; Bootstrap Icons for scalable, consistent iconography.
- **Animations**: AOS library for subtle scroll-triggered animations, enhancing user engagement without overwhelming the interface.
- **Accessibility**: Semantic HTML, alt texts for images, and sufficient color contrast to ensure usability for all users.

### Responsiveness Approach
- **Mobile-First Design**: Bootstrap's mobile-first grid ensures layouts adapt from small screens up, prioritizing mobile users.
- **Breakpoint Utilization**: Uses Bootstrap's breakpoints (sm, md, lg, xl) for adaptive layouts:
  - Columns stack on mobile, expand to multi-column on larger screens.
  - Navigation collapses to a hamburger menu on small devices.
- **Flexible Images and Media**: Images use responsive classes (`img-fluid`); iframes (e.g., Google Maps) are embedded with responsive containers.
- **CSS Media Queries**: Custom queries in `main.css` for fine-tuning (e.g., adjusting font sizes or padding at specific widths).
- **Testing Strategy**: Designed and tested across devices using browser dev tools, ensuring consistent experience on phones, tablets, and desktops.
- **Performance Considerations**: Lightweight assets and lazy loading (where applicable) to maintain fast load times on mobile networks.

## Project Structure

```
Redynox_WebTask/
├── index.html          # Homepage with hero section and statistics
├── about.html          # About page with company information
├── contact.html        # Contact page with client-side form handling
├── assets/
│   ├── css/
│   │   └── main.css    # Main stylesheet
│   ├── js/
│   │   └── main.js     # Main JavaScript file
│   ├── img/            # Image assets
│   ├── vendor/         # Third-party libraries
│   └── scss/           # SCSS source files
└── README.md           # Project documentation
```

## Installation & Setup

### Prerequisites
- Web server (Apache, Nginx, or similar)
- Modern web browser
- PHP 7.0+ (for contact form functionality)

### Local Development
1. Clone or download the project files
2. Place the project folder in your web server's root directory
   - For XAMPP: `htdocs/Redynox_WebTask/`
   - For WAMP: `www/Redynox_WebTask/`
3. Start your web server
4. Open `http://localhost/Redynox_WebTask/` in your browser

### Contact Form Setup
- Ensure PHP is enabled on your server
- Update email settings in `forms/contact.php` if needed
- Test the contact form functionality

## Usage

### Navigation
- **Home**: Main landing page with company overview
- **About**: Detailed information about services and expertise
- **Contact**: Get in touch with the consulting team

### Customization
- Update company information in the HTML files
- Modify colors and styles in `assets/css/main.css`
- Replace images in `assets/img/` with your own assets
- Update contact details and social media links

## Browser Support

- Chrome (latest)
- Firefox (latest)
- Safari (latest)
- Edge (latest)
- Mobile browsers (iOS Safari, Chrome Mobile)

## Performance

- Optimized images and assets
- Minified CSS and JavaScript
- Lazy loading for images
- Efficient animations with AOS

## Contributing

1. Fork the repository
2. Create a feature branch
3. Make your changes
4. Test thoroughly
5. Submit a pull request

## License

This project is based on the Nexa Bootstrap template by BootstrapMade. Please refer to the original license terms.

## Contact Information

**Redynox Consulting**
- Address: A108 Adam Street, Nairobi, Kenya
- Email: info@example.com
- Phone: +1 5589 55488 55

## Credits

- **Template**: Nexa by BootstrapMade
- **Icons**: Bootstrap Icons
- **Fonts**: Google Fonts (Roboto, Montserrat, Inter)
- **Animations**: AOS (Animate On Scroll)

---

*Built with ❤️ for consulting excellence*
