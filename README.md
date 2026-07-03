# InAmigos Foundation Website

A responsive, modern website for InAmigos Foundation, a Section 8 registered non-profit organization dedicated to creating lasting social impact through education, healthcare, environmental awareness, women empowerment, and community welfare.

## 📋 Project Overview

InAmigos Foundation was founded on September 23, 2020, by Mr. Govind Shukla (Founder & CEO). Based in Chhattisgarh, the foundation operates across India, working with dedicated professionals and volunteers to address critical societal issues.

## 🎯 Key Features

- **Responsive Design** - Works seamlessly on desktop and mobile devices
- **Fixed Header Navigation** - Sticky header with foundation branding
- **Interactive Gallery** - 24-image horizontal scrolling gallery with:
  - Left/right arrow buttons for navigation
  - Mouse wheel scroll support
  - Clickable images that open in a modal popup
- **Multiple Sections**:
  - About Us - Foundation mission and background
  - Programs We Lead - 5 major projects with descriptions
  - Impact at a Glance - Key focus areas
  - Gallery - Photo gallery of foundation activities
  - Volunteer Call-to-Action - Join the movement
  - Contact Information - Footer with details

## 📁 File Structure

```
InAmigos/
├── index.html          # Main HTML document
├── Style.css          # Complete styling and layout
├── README.md          # This file
└── images/            # Local images
    ├── logo.png
    ├── project_1.png
    ├── project_2.png
    ├── project_3.png
    ├── project_4.png
    └── project_5.png
```

## 🚀 Getting Started

### Opening the Website

Simply open `index.html` in any modern web browser:
- Double-click the file, or
- Right-click → Open With → Browser

### Key Sections

**1. Header**
- Contains InAmigos Foundation logo and tagline
- Fixed at top of page for easy navigation
- Accessible from any scroll position

**2. About Section**
- Foundation story and mission
- Sticky title that stays visible during scroll

**3. Programs Section**
- 5 project cards with images and descriptions:
  - Project SEVA - Food and clothing distribution
  - Project Bachpanshala - Educational support
  - Project Udaan - Women empowerment
  - Project Prakriti - Environmental initiatives
  - Project Jeev - Animal welfare

**4. Impact Section**
- Four key impact areas with detailed descriptions
- Education, Women Empowerment, Environment, Community Welfare

**5. Gallery Section**
- 24 images from foundation activities
- **Navigation Options**:
  - Click left arrow (❮) to scroll left
  - Click right arrow (❯) to scroll right
  - Use mouse wheel/trackpad to scroll
  - Click any image to view in full modal
  - Close modal by clicking X or clicking outside the image

**6. Volunteer Section**
- Call-to-action to join the foundation
- "Volunteer Now" button

## 🎨 Design Features

- **Gradient Text** - Section titles use gradient colors (#7d0404 → #2769aa → #8960e9)
- **Sticky Positioning** - Section titles remain visible during scroll
- **CSS Grid Gallery** - 2-row horizontal scrolling layout
- **Smooth Animations** - Transitions on buttons and card hover effects
- **Semi-transparent Buttons** - Gallery arrow buttons with hover effects
- **Card Hover Effects** - Project cards scale up on hover

## 💻 Technical Details

### HTML Structure
- Semantic HTML5 elements (header, section, article, footer)
- Proper heading hierarchy
- Accessible image alt text

### CSS Features
- Responsive design with mobile breakpoint at 768px
- CSS Grid for gallery layout
- Flexbox for header and card arrangements
- Sticky positioning for section titles
- Smooth scroll behavior

### JavaScript Functionality
- Gallery arrow button event listeners
- Dynamic image modal popup
- Smooth scroll amount: 270px per click
- Click outside modal to close

## 📱 Responsive Behavior

The website is optimized for:
- **Desktop** - Full layout with all features
- **Tablet** - Adjusted spacing and font sizes
- **Mobile** (max-width: 768px) - 
  - Stacked layout
  - Single column card display
  - Adjusted button sizing

## 🖼️ Gallery Details

- **24 Total Images** - Arranged in 2-row grid
- **Image Size** - 250px × 250px with cover fit
- **Scroll Distance** - 270px per arrow button click
- **External Source** - Gallery images sourced from `https://inamigosfoundation.org.in/public/storage/gallery/`

## 🔧 Customization

### Change Colors
Edit gradient in `Style.css`:
```css
background: linear-gradient(90deg, #7d0404, #2769aa, #8960e9);
```

### Adjust Gallery Scroll Amount
In `index.html`, modify the `scrollAmount` variable:
```javascript
const scrollAmount = 270; // Change to desired pixel value
```

### Update Images
- **Local Images**: Replace files in `images/` folder
- **Gallery Images**: Update URLs in gallery section
- **Modal Images**: All gallery images automatically support modal viewing

## 📝 Browser Compatibility

- Chrome/Edge (latest)
- Firefox (latest)
- Safari (latest)
- Mobile browsers (iOS Safari, Chrome Mobile)

## 🔗 Resources

- **Foundation Website**: https://inamigosfoundation.org.in/
- **Contact Email**: support@inamigosfoundation.org.in
- **Founder**: Mr. Govind Shukla

## 📄 License

© 2026 InAmigos Foundation. All Rights Reserved.

---

**Last Updated**: July 2026  
**Status**: Active and Maintained
