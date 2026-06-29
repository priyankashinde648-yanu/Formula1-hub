# 🏎️ Formula 1 Hub

A modern, high-performance Formula 1 fan website with a futuristic racing design. Features real-time driver and constructor standings, interactive race calendar, driver profiles, team information, and an extensive F1 history section.

## 🌟 Features

### Pages & Sections
- **Home Page** - Full-screen F1 car animation hero, latest news, Grand Prix countdown, featured drivers/teams
- **Drivers Page** - Comprehensive driver profiles with stats, search, and filtering
- **Teams Page** - Team logos, principals, drivers, engine suppliers, championships, and history
- **Race Calendar** - Interactive 2026 F1 calendar with circuit images and country flags
- **Standings** - Live driver and constructor championship standings with live points updates (API-ready)
- **Gallery** - High-quality racing images with lightbox viewer
- **Videos** - F1 video content section
- **History** - F1 timeline, legendary drivers, historic cars, greatest races
- **Contact** - Contact form, social links, newsletter, and Google Maps

### Extra Features
- 🌙 Dark mode toggle
- 📱 Mobile-friendly responsive design
- ✨ Smooth animations and scroll effects
- 🔝 Back-to-top button
- ⏱️ Live clock display
- 🔍 Global search bar
- 📊 SEO optimization
- ♿ Accessibility support
- ⚡ Fast performance
- 💬 Clean, commented code
- 🎯 Sticky navigation bar

## 🛠️ Tech Stack

- **Frontend:** HTML5, CSS3, JavaScript (ES6+)
- **Styling:** Custom CSS with CSS Variables for theming
- **Animations:** CSS animations + JavaScript scroll effects
- **Libraries:** 
  - Lightbox for image gallery
  - Chart library for standings (ready for integration)
  - Google Maps API (for contact page)
- **Performance:** Optimized images, lazy loading, minified assets

## 📁 Project Structure

```
formula1-hub/
├── index.html              # Home page
├── drivers.html            # Drivers listing & profiles
├── teams.html              # Teams information
├── calendar.html           # Race calendar
├── standings.html          # Driver & constructor standings
├── gallery.html            # Image gallery with lightbox
├── videos.html             # Video section
├── history.html            # F1 history & timeline
├── contact.html            # Contact & newsletter
├── css/
│   ├── styles.css          # Main stylesheet
│   ├── variables.css       # CSS variables & theming
│   ├── dark-mode.css       # Dark mode styles
│   ├── responsive.css      # Mobile/responsive styles
│   └── animations.css      # Animations & transitions
├── js/
│   ├── main.js             # Global scripts & utilities
│   ├── theme.js            # Dark mode toggle
│   ├── navigation.js       # Sticky navbar & mobile menu
│   ├── scroll.js           # Scroll animations
│   ├── countdown.js        # Grand Prix countdown timer
│   ├── search.js           # Global search functionality
│   ├── gallery.js          # Gallery lightbox
│   ├── filters.js          # Driver/team filtering
│   └── api.js              # API integration helpers
├── assets/
│   ├── images/             # All images (heroes, drivers, teams, circuits, etc.)
│   ├── videos/             # Video thumbnails/embeds
│   ├── icons/              # SVG icons & flags
│   └── fonts/              # Custom fonts
├── data/
│   ├── drivers.json        # Driver data (name, number, team, stats)
│   ├── teams.json          # Team data (principal, drivers, engine, history)
│   ├── calendar.json       # 2026 F1 calendar
│   ├── standings.json      # Current standings (API-ready)
│   └── news.json           # Latest F1 news
├── 404.html                # 404 error page
├── sitemap.xml             # SEO sitemap
├── robots.txt              # SEO robots file
└── manifest.json           # PWA manifest

```

## 🚀 Getting Started

### Quick Start
1. Clone the repository
```bash
git clone https://github.com/priyankashinde648-yanu/formula1-hub.git
cd formula1-hub
```

2. Open in browser
   - Simply open `index.html` in your browser
   - Or use a local server:
```bash
# Python 3
python -m http.server 8000

# Or Node.js (http-server)
npx http-server
```

3. Visit `http://localhost:8000`

### Features Setup

**Dark Mode**
- Toggle in header - styles load from `css/dark-mode.css`
- Preference saved to localStorage

**Countdown Timer**
- Automatically calculates next Grand Prix
- Updates every second (see `js/countdown.js`)

**Search**
- Global search across drivers, teams, news
- Filters results in real-time

**API Integration**
- Standings are ready for live API data
- See `js/api.js` for integration helpers
- Ready for F1 data APIs (Ergast, official APIs, etc.)

## 📊 Data Format

### drivers.json
```json
{
  "drivers": [
    {
      "id": 1,
      "name": "Max Verstappen",
      "number": 1,
      "team": "Red Bull Racing",
      "nationality": "Dutch",
      "wins": 52,
      "podiums": 89,
      "championships": 3,
      "image": "assets/images/drivers/verstappen.jpg"
    }
  ]
}
```

### teams.json
```json
{
  "teams": [
    {
      "id": 1,
      "name": "Red Bull Racing",
      "principal": "Christian Horner",
      "drivers": ["Max Verstappen", "Sergio Pérez"],
      "engine": "Honda RBPT",
      "championships": 5,
      "history": "...",
      "logo": "assets/images/teams/redbull.png"
    }
  ]
}
```

## 🎨 Design System

### Color Scheme
- **Primary:** Red (#E8002D)
- **Secondary:** Black (#000000)
- **Accent:** White (#FFFFFF)
- **Dark Mode Background:** #1a1a1a
- **Dark Mode Text:** #f0f0f0

### Typography
- Headings: Bold, sans-serif
- Body: Clean, readable sans-serif
- Monospace: Code sections

## ♿ Accessibility

- WCAG 2.1 AA compliant
- Semantic HTML
- ARIA labels
- Keyboard navigation
- Color contrast ratios
- Alt text for all images

## 📱 Browser Support

- Chrome/Edge (latest)
- Firefox (latest)
- Safari (latest)
- Mobile browsers (iOS Safari, Chrome Mobile)

## 🔧 Customization

### Change Theme Colors
Edit `css/variables.css`:
```css
:root {
  --primary-color: #E8002D;
  --secondary-color: #000000;
  --accent-color: #FFFFFF;
}
```

### Add New Pages
1. Create new `.html` file
2. Include `css/styles.css` and `js/main.js`
3. Add navigation link in header
4. Follow existing page structure

## 🚀 Performance

- Optimized images (WebP format available)
- CSS minification ready
- Lazy loading for images
- Efficient animations (CSS over JS)
- Fast page loads

## 📈 SEO

- Meta tags for all pages
- Structured data (schema.json)
- Open Graph tags
- XML sitemap
- robots.txt
- Optimized headings

## 📝 License

MIT License - Feel free to use and modify

## 🤝 Contributing

1. Fork the repository
2. Create a feature branch
3. Make your changes
4. Submit a pull request

## 📞 Support

For issues, questions, or suggestions, please open an issue on GitHub.

---

**Enjoy! May the best driver win! 🏁**
