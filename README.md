# 📱 Sober Quest - 7 Day Challenge Mobile App

A Progressive Web App (PWA) designed to help users on their 7-day journey towards transformation and recovery from various addictions.

## 🚀 Features

- **📱 Mobile-First Design** - Optimized for mobile devices with touch-friendly interface
- **🔐 Firebase Authentication** - Secure login with email/password and Google sign-in
- **⏰ 7-Day Timer** - Track your progress with a beautiful countdown timer
- **🎯 Addiction Selection** - Choose from various addiction types or skip
- **💾 Offline Support** - Works without internet connection
- **📲 Installable** - Can be installed on mobile devices like a native app
- **🎨 Beautiful UI** - Modern, responsive design with animations

## 📱 How to Install on Mobile

### Android (Chrome/Samsung Internet)
1. Open the app in Chrome or Samsung Internet browser
2. Tap the menu (⋮) in the top right
3. Select "Add to Home screen" or "Install app"
4. Follow the prompts to install

### iPhone (Safari)
1. Open the app in Safari browser
2. Tap the Share button (📤) at the bottom
3. Scroll down and tap "Add to Home Screen"
4. Tap "Add" to install

### Desktop (Chrome/Edge)
1. Open the app in Chrome or Edge browser
2. Click the install icon (📱) in the address bar
3. Click "Install" to add to desktop

## 🛠️ Development

### Prerequisites
- Node.js (v16 or higher)
- npm or yarn

### Installation
```bash
# Clone the repository
git clone <repository-url>
cd Habventure-main

# Install dependencies
npm install

# Start development server
npm run dev
```

### Build for Production
```bash
npm run build
```

## 🏗️ Project Structure

```
src/
├── App.jsx              # Main application component
├── App.css              # Main styles with mobile optimizations
├── firebase.js          # Firebase configuration
├── firebaseUtils.js     # Firebase utility functions
├── TimerComponent.jsx   # 7-day countdown timer
├── AddictionType.jsx    # Addiction selection modal
├── PWAInstallPrompt.jsx # PWA installation prompt
└── assets/              # Images and static assets

public/
├── manifest.json        # PWA manifest file
├── sw.js               # Service worker for offline support
└── index.html          # Main HTML file with PWA meta tags
```

## 🔧 PWA Features

### Service Worker
- Caches app resources for offline use
- Provides fast loading times
- Enables background sync (future feature)

### Web App Manifest
- Defines app appearance and behavior
- Enables "Add to Home Screen" functionality
- Sets app theme colors and icons

### Mobile Optimizations
- Touch-friendly buttons (44px minimum)
- Responsive design for all screen sizes
- Prevents zoom on input focus
- Smooth animations and transitions

## 🎨 Customization

### Colors
The app uses a blue theme (`#3498db`) which can be customized in:
- `src/App.css` - Main color variables
- `public/manifest.json` - Theme colors for PWA

### Icons
Replace the placeholder icon files:
- `public/icon-192x192.png` - Small app icon
- `public/icon-512x512.png` - Large app icon

### Firebase Configuration
Update Firebase settings in `src/firebase.js`:
- API keys
- Project ID
- Authentication settings

## 📊 Firebase Setup

1. Create a Firebase project at [firebase.google.com](https://firebase.google.com)
2. Enable Authentication (Email/Password and Google)
3. Create a Firestore database
4. Update the configuration in `src/firebase.js`

## 🚀 Deployment

### Vercel (Recommended)
```bash
npm install -g vercel
vercel
```

### Netlify
```bash
npm run build
# Upload the dist folder to Netlify
```

### Firebase Hosting
```bash
npm install -g firebase-tools
firebase login
firebase init hosting
npm run build
firebase deploy
```

## 📱 Mobile Testing

### Chrome DevTools
1. Open DevTools (F12)
2. Click the device toggle (📱)
3. Select a mobile device
4. Test touch interactions and responsive design

### Real Device Testing
1. Deploy to a hosting service
2. Open on your mobile device
3. Test installation process
4. Verify offline functionality

## 🔒 Security Features

- Firebase Authentication
- Secure data storage in Firestore
- HTTPS required for PWA features
- Input validation and sanitization

## 📈 Performance

- Service worker caching
- Optimized images and assets
- Lazy loading of components
- Minimal bundle size

## 🐛 Troubleshooting

### PWA Not Installing
- Ensure HTTPS is enabled
- Check that manifest.json is accessible
- Verify service worker is registered
- Clear browser cache

### Firebase Issues
- Check API keys in firebase.js
- Verify Firebase project settings
- Enable required authentication methods

### Mobile Display Issues
- Test on different screen sizes
- Check viewport meta tag
- Verify CSS media queries

## 🤝 Contributing

1. Fork the repository
2. Create a feature branch
3. Make your changes
4. Test on mobile devices
5. Submit a pull request

## 📄 License

This project is licensed under the MIT License.

## 🙏 Acknowledgments

- Firebase for backend services
- React for the frontend framework
- Vite for build tooling
- PWA community for best practices

---

**Made with ❤️ for recovery and transformation** 
