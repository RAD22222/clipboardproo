# 📋 ClipboardPro - Universal Clipboard

**Seamless file and text sharing across devices via peer-to-peer connection**

![Version](https://img.shields.io/badge/version-1.0.0-blue)
![License](https://img.shields.io/badge/license-MIT-green)

---

## ✨ Features

- 🔗 **Instant Pairing** - QR code or shareable link connection
- 📝 **Real-time Text Sync** - Type once, see everywhere
- 📁 **Universal File Support** - Images, videos, audio, documents
- 🚀 **Peer-to-Peer** - Direct connection, no server storage
- 🎨 **Premium UI** - Glassmorphism design with smooth animations
- 📱 **Mobile Responsive** - Works flawlessly on all devices
- 🔄 **Auto Clipboard Sync** - Optional automatic clipboard monitoring
- ⚡ **Fast Transfer** - Chunked file transmission with progress

---

## 🚀 Quick Start

### Installation

```bash
# Install dependencies
npm install

# Start development server with network access
npm run dev
```

### Access the App

- **Desktop**: `http://localhost:5173`
- **Mobile** (on local network): `http://YOUR_IP:5173`

---

## 📖 How to Use

### Connect Two Devices

**Option 1: QR Code** (Mobile)
1. Open app on desktop
2. Click "Show QR Code"
3. Scan with mobile camera
4. ✨ Connected!

**Option 2: Share Link**
1. Copy the shareable link
2. Open on another device
3. Auto-connects instantly

**Option 3: Manual ID**
1. Note the peer ID (e.g., `clipboard-abc123`)
2. Enter ID on second device
3. Click "Connect"

### Share Content

- **Text**: Type in the text area → syncs in real-time
- **Files**: Click the "+" button or drag & drop
- **Clipboard**: Enable "Auto-Sync" for automatic clipboard monitoring

---

## 🛠️ Tech Stack

- **React 18** - Modern UI library
- **Vite** - Lightning-fast build tool
- **PeerJS** - WebRTC P2P connections
- **Lucide React** - Beautiful icon set
- **QRCode.react** - QR code generation

---

## 📂 Project Structure

```
src/
├── components/          # React components
│   ├── ConnectionPage.jsx
│   ├── ClipboardPage.jsx
│   ├── FileCard.jsx
│   └── StatusBar.jsx
├── services/           # Core services
│   ├── PeerService.js      # WebRTC connection
│   └── ClipboardService.js # Clipboard integration
├── utils/              # Helper functions
│   ├── fileHelpers.js
│   └── chunkHelpers.js
└── styles/             # CSS styling
    └── index.css
```

---

## 🎨 Design Highlights

- **Glassmorphism** - Modern transparent effects with backdrop blur
- **Gradient Animations** - Floating gradient orbs
- **Dark Theme** - Easy on the eyes
- **Smooth Transitions** - Micro-animations on all interactions
- **Custom Scrollbars** - Styled to match theme

---

## 🌐 Network URL

Your app is accessible on your local network at:

```
http://192.168.0.110:5173
```

Use this URL to connect from mobile devices on the same WiFi network.

---

## 🔧 Configuration

### Vite Config
The app is configured to allow network access for mobile testing:

```javascript
server: {
  host: '0.0.0.0',  // Allow network access
  port: 5173,
}
```

### PeerJS Config
Uses Google STUN servers for NAT traversal:

```javascript
config: {
  iceServers: [
    { urls: 'stun:stun.l.google.com:19302' },
    { urls: 'stun:stun1.l.google.com:19302' },
  ]
}
```

---

## 📱 Mobile Testing

1. Ensure both devices are on the same WiFi
2. Open `http://192.168.0.110:5173` on mobile
3. Or scan QR code from desktop
4. Start sharing!

---

## 🔒 Privacy & Security

- **No server storage** - All data transferred peer-to-peer
- **Local network** - Optimized for same WiFi performance
- **Session-based** - Data not persisted (browser storage only)
- **Permission-based** - Clipboard access requires user approval

---

## 🎯 Supported File Types

- **Images**: JPG, PNG, GIF, WebP, SVG
- **Videos**: MP4, WebM, MOV, AVI
- **Audio**: MP3, WAV, OGG, M4A
- **Documents**: PDF, DOC, TXT, and more
- **Any file type**: Full support with original size preservation

---

## 📊 Performance

- **Bundle Size**: Optimized with Vite code splitting
- **Transfer Speed**: ~1-2 MB/s over local WiFi
- **Chunk Size**: 16KB for reliable WebRTC transmission
- **Memory Efficient**: Streams files without full loading

---

## 🐛 Troubleshooting

**Connection fails?**
- Ensure both devices are on the same WiFi network
- Check if firewall is blocking WebRTC ports
- Try refreshing both pages

**Files not transferring?**
- Check file size (large files may take time)
- Ensure stable network connection
- Monitor progress bar for status

**Clipboard sync not working?**
- Grant clipboard permissions when prompted
- Some browsers require HTTPS for clipboard API
- Use manual copy/paste as fallback

---

## 📄 License

MIT License - Feel free to use for personal or commercial projects!

---

## 🤝 Contributing

Contributions welcome! This is a portfolio-ready, startup-viable application.

---

## 🎉 Enjoy!

Built with ❤️ using modern web technologies.

**Happy clipboard syncing!** 🚀
