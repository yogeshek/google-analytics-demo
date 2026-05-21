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

Simply open `index.html` in your browser, or serve via HTTP:

```bash
python -m http.server 8000
```

Then visit `http://localhost:8000/`

## License

MIT License - Feel free to use for learning and demonstration purposes.
