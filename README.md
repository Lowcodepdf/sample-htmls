# LowCodePDF Sample HTML Pages

A collection of professional HTML templates designed to showcase PDF generation capabilities using LowCodePDF.

## Overview

This repository contains 12 diverse HTML templates across 4 categories, demonstrating various design patterns, layouts, and features optimized for PDF conversion.

## Current Samples (4/12 Complete)

### Business Documents
- ✅ **Digital Product Receipt** (`business/receipt.html`) - Modern e-commerce receipt with gradient header, QR code tracking, itemized pricing, and clean Grid/Flexbox layout
- ✅ **Certificate of Achievement** (`business/certificate.html`) - Elegant certificate with ornamental CSS borders, digital signatures, verification QR code, and serif typography
- ⏳ **Conference Badge** - Coming soon

### Data Reports & Analytics
- ✅ **Analytics Dashboard** (`reports/analytics-dashboard.html`) - Comprehensive dashboard with KPI cards, ApexCharts visualizations (area, donut, bar charts), and data tables
- ⏳ **Scientific Lab Report** - Coming soon
- ⏳ **Real Estate Property Listing** - Coming soon

### Marketing & Creative
- ✅ **Restaurant Menu** (`marketing/restaurant-menu.html`) - Multi-section menu with dietary indicators, elegant typography (Lora, Raleway), and food photography placeholders
- ⏳ **Event Flyer/Poster** - Coming soon
- ⏳ **Travel Itinerary** - Coming soon

### Technical & Educational
- ⏳ **API Documentation** - Coming soon
- ⏳ **Educational Worksheet** - Coming soon
- ⏳ **Medical Prescription** - Coming soon

## Features Demonstrated

### CSS Capabilities
- CSS Grid and Flexbox layouts
- Gradient backgrounds and effects
- Custom borders and ornamental designs
- Print media queries for PDF optimization
- Responsive design patterns
- Custom web fonts (Google Fonts)

### Advanced Styling
- Box shadows and depth effects
- Background patterns and watermarks
- Color-coded status indicators
- Badge and tag systems
- Table striping and hover effects

### Data Visualization
- **ApexCharts Integration** - Interactive charts that render beautifully in PDFs
  - Area charts (revenue trends)
  - Donut charts (traffic sources)
  - Bar charts (category comparisons)
- KPI cards with metrics
- Progress indicators
- Data tables with sorting

### Print Optimization
- Proper page margins and sizing
- Page break controls
- Print-specific color profiles
- Optimized layouts for PDF rendering
- Landscape and portrait orientations

## Getting Started

### View the Samples

1. Open `index.html` in your browser to see the landing page with all samples
2. Click on any card to view the individual sample
3. Each sample is a standalone HTML file that can be converted to PDF

### Using with LowCodePDF

```javascript
// Example: Convert Analytics Dashboard to PDF
const response = await fetch('https://api.lowcodepdf.com/convert', {
  method: 'POST',
  headers: {
    'Content-Type': 'application/json',
    'Authorization': 'Bearer YOUR_API_KEY'
  },
  body: JSON.stringify({
    url: 'https://yoursite.com/reports/analytics-dashboard.html',
    // or use html: '<html>...</html>' for direct HTML
    options: {
      format: 'A4',
      printBackground: true,
      margin: {
        top: '20px',
        bottom: '20px',
        left: '20px',
        right: '20px'
      }
    }
  })
});

const pdf = await response.blob();
```

## File Structure

```
/
├── index.html              # Landing page with sample gallery
├── assets/
│   ├── css/
│   │   └── common.css      # Shared styles and utilities
│   ├── images/
│   │   └── placeholders/   # Placeholder images
│   └── fonts/              # Custom fonts (if needed)
├── business/               # Business document templates
│   ├── receipt.html
│   ├── conference-badge.html
│   └── certificate.html
├── reports/                # Report and analytics templates
│   ├── analytics-dashboard.html
│   ├── lab-report.html
│   └── property-listing.html
├── marketing/              # Marketing materials
│   ├── restaurant-menu.html
│   ├── event-flyer.html
│   └── travel-itinerary.html
├── technical/              # Technical documentation
│   ├── api-docs.html
│   ├── worksheet.html
│   └── prescription.html
└── README.md
```

## Key Technologies

- **HTML5** - Semantic markup
- **CSS3** - Modern styling with Grid, Flexbox, gradients
- **ApexCharts** - Data visualization library
- **Google Fonts** - Typography (Playfair Display, Merriweather, Lora, Raleway)
- **Print CSS** - Optimized for PDF generation

## Browser Compatibility

All samples are designed to work in modern browsers and are optimized for conversion to PDF:
- Chrome/Chromium-based browsers (recommended for PDF generation)
- Firefox
- Safari
- Edge

## Customization

Each sample can be easily customized:

1. **Colors** - Update gradient values and color schemes
2. **Fonts** - Change Google Fonts imports or use system fonts
3. **Data** - Replace placeholder data with dynamic content
4. **Layout** - Adjust grid columns, spacing, and sizing
5. **Branding** - Add your logo and company information

## License

These samples are provided as examples for LowCodePDF users. Feel free to use and modify them for your projects.

## Contributing

Have an idea for a new sample? Want to improve existing ones? Contributions are welcome!

## Support

For questions about LowCodePDF or these samples:
- Documentation: [LowCodePDF Docs](https://docs.lowcodepdf.com)
- GitHub: [LowCodePDF Repository](https://github.com/lowcodepdf)

---

Built with ❤️ for the LowCodePDF community
