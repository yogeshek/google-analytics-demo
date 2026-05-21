# Google Analytics Demo - E-Commerce Store

A demonstration HTML page showcasing Google Analytics 4 (GA4) event tracking implementation for an e-commerce website.

## Features

- **Automatic Page View Tracking** - Tracks page loads automatically
- **Product Interactions** - View item and add to cart events
- **E-commerce Events** - Checkout and purchase tracking
- **User Engagement** - Navigation clicks, search, video interactions
- **Form Tracking** - Contact form submission events
- **Performance Monitoring** - Page load time tracking
- **Scroll Depth Tracking** - User engagement metrics

## Live Demo

Visit the live demo at: [https://yogeshek.github.io/google-analytics-demo/](https://yogeshek.github.io/google-analytics-demo/)

## Setup

1. Open `index.html` in your browser
2. Interact with the page (click products, buttons, forms)
3. Check the event log at the bottom to see tracked events
4. View real-time data in your Google Analytics dashboard

## Google Analytics Configuration

The page is configured with measurement ID: `G-PWBH2FTSC4`

To use with your own GA4 property:
1. Replace `G-PWBH2FTSC4` with your measurement ID in `index.html` (lines 10 and 17)
2. Get your measurement ID from [Google Analytics](https://analytics.google.com)

## Events Tracked

| Event Type | Description |
|------------|-------------|
| `page_view` | Automatic page load tracking |
| `navigation_click` | Navigation menu interactions |
| `view_item` | Product detail views |
| `add_to_cart` | Adding products to cart |
| `begin_checkout` | Starting checkout process |
| `purchase` | Completed transactions |
| `search` | Product searches |
| `video_start` | Video playback |
| `form_submit` | Contact form submissions |
| `page_timing` | Page load performance |
| `scroll_depth` | User scroll engagement (25%, 50%, 75%, 100%) |

## Technologies Used

- HTML5
- CSS3
- JavaScript
- Google Analytics 4 (GA4)
- gtag.js

## Local Development

### Method 1: Direct File Open
Simply double-click `index.html` or open it directly in your browser.

### Method 2: HTTP Server (Recommended)

Using a local HTTP server provides a better testing environment and ensures Google Analytics works correctly.

**Steps:**

1. **Navigate to the project directory:**
   ```bash
   cd D:/projects/google-analytics-demo
   ```

2. **Start the Python HTTP server:**
   ```bash
   python -m http.server 8000
   ```
   
   This command:
   - Serves all files from the current directory
   - Starts a web server on port 8000
   - Automatically serves `index.html` when you visit the root URL
   - Keeps running until you stop it (Ctrl+C)

3. **Open your browser and visit:**
   ```
   http://localhost:8000/
   ```
   
   The server automatically finds and serves `index.html`

4. **Test the Google Analytics tracking:**
   - Interact with products, buttons, and forms
   - Watch the event log at the bottom of the page
   - Check real-time events in your [Google Analytics dashboard](https://analytics.google.com)

5. **Stop the server:**
   - Press `Ctrl+C` in the terminal where the server is running

**Why use a local server?**
- Simulates a real web environment
- Avoids CORS issues with certain features
- Better matches how the page works when deployed
- Some browsers restrict features when opening files directly

## License

MIT License - Feel free to use for learning and demonstration purposes.
