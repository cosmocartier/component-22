# Interactive WebGL Gradient Background

A Next.js application featuring an interactive WebGL-based fluid gradient background with real-time mouse interaction and customizable visual effects.

## 🎨 Features

- **Real-time Fluid Simulation**: Dynamic fluid-like effects using GLSL shaders
- **Interactive Mouse Control**: Brush strokes and fluid manipulation with mouse movement
- **Customizable Visual Effects**: Extensive configuration options for colors, brush properties, and fluid dynamics
- **Responsive Design**: Adapts to different screen sizes and devices
- **High Performance**: Optimized WebGL rendering with efficient shader-based graphics
- **Modern UI**: Clean, minimalist interface with smooth animations

## 🛠️ Technology Stack

- **Framework**: Next.js 15 (App Router)
- **Frontend**: React 19
- **3D Graphics**: Three.js 0.178.0
- **Styling**: CSS with Host Grotesk font
- **Language**: JavaScript/JSX
- **Graphics API**: WebGL with GLSL shaders

## 📋 Prerequisites

Before running this application, make sure you have:

- **Node.js** (version 18.17 or higher)
- **npm** (comes with Node.js) or **yarn** or **pnpm**
- A modern web browser with WebGL support

## 🚀 Installation & Setup

### 1. Clone the Repository

```bash
git clone <repository-url>
cd component-22
```

### 2. Install Dependencies

```bash
npm install
# or
yarn install
# or
pnpm install
```

### 3. Run the Development Server

```bash
npm run dev
# or
yarn dev
# or
pnpm dev
```

### 4. Open Your Browser

Navigate to [http://localhost:3000](http://localhost:3000) to view the application.

## 🎛️ Configuration

The InteractiveGradient component accepts various props for customization:

```jsx
<InteractiveGradient
  brushSize={25.0}           // Size of the brush effect
  brushStrength={0.5}        // Intensity of brush strokes
  distortionAmount={2.5}     // Amount of visual distortion
  fluidDecay={0.98}          // How quickly fluid effects fade
  trailLength={0.8}          // Length of fluid trails
  stopDecay={0.85}           // Decay when mouse stops moving
  color1="#b8fff7"           // Primary color 1
  color2="#6e3466"           // Primary color 2
  color3="#0133ff"           // Primary color 3
  color4="#66d1fe"           // Primary color 4
  colorIntensity={1.0}       // Overall color intensity
  softness={1.0}             // Softness of visual effects
/>
```

## 📁 Project Structure

```
component-22/
├── public/                          # Static assets
│   ├── logo_01.png                 # Main logo
│   ├── logo_02.png                 # Additional logos
│   ├── logo_03.png
│   ├── logo_04.png
│   └── *.svg                       # Various SVG icons
├── src/
│   ├── app/                        # Next.js App Router
│   │   ├── globals.css             # Global styles
│   │   ├── layout.js               # Root layout
│   │   └── page.js                 # Main page component
│   └── components/
│       └── InteractiveGradient/    # Core WebGL component
│           ├── InteractiveGradient.jsx    # Main component
│           ├── InteractiveGradient.css    # Component styles
│           └── shaders.js                 # GLSL shader code
├── package.json                    # Dependencies and scripts
├── next.config.mjs                 # Next.js configuration
└── jsconfig.json                   # JavaScript configuration
```

## 🔧 Available Scripts

- `npm run dev` - Start development server
- `npm run build` - Build for production
- `npm run start` - Start production server
- `npm run lint` - Run ESLint

## 🌐 Deployment

### Vercel (Recommended)

1. **Install Vercel CLI**:
   ```bash
   npm install -g vercel
   ```

2. **Deploy**:
   ```bash
   vercel
   ```

3. **Follow the prompts** to connect your repository and deploy.

### Other Platforms

#### Netlify

1. **Build the project**:
   ```bash
   npm run build
   ```

2. **Deploy the `out` directory** to Netlify.

#### Traditional Server Deployment

1. **Build the application**:
   ```bash
   npm run build
   ```

2. **Install PM2** (for process management):
   ```bash
   npm install -g pm2
   ```

3. **Start the production server**:
   ```bash
   npm run start
   # or with PM2
   pm2 start npm --name "interactive-gradient" -- start
   ```

4. **Set up reverse proxy** (nginx example):
   ```nginx
   server {
       listen 80;
       server_name your-domain.com;
       
       location / {
           proxy_pass http://localhost:3000;
           proxy_http_version 1.1;
           proxy_set_header Upgrade $http_upgrade;
           proxy_set_header Connection 'upgrade';
           proxy_set_header Host $host;
           proxy_cache_bypass $http_upgrade;
       }
   }
   ```

## 🔍 Technical Details

### WebGL Implementation

The application uses Three.js with custom GLSL shaders to create:

- **Fluid Simulation**: Real-time fluid dynamics using fragment shaders
- **Mouse Interaction**: Brush effects that respond to mouse movement
- **Color Blending**: Smooth color transitions and effects
- **Performance Optimization**: Efficient rendering with render targets

### Shader Architecture

- **Vertex Shader**: Handles geometry and UV coordinates
- **Fluid Shader**: Implements fluid simulation physics
- **Display Shader**: Renders final visual output with color effects

### Browser Compatibility

- Chrome 60+
- Firefox 55+
- Safari 12+
- Edge 79+

Requires WebGL 2.0 support for optimal performance.

## 🎨 Customization

### Changing Colors

Modify the color props in `src/app/page.js`:

```jsx
<InteractiveGradient
  color1="#ff0000"  // Red
  color2="#00ff00"  // Green
  color3="#0000ff"  // Blue
  color4="#ffff00"  // Yellow
/>
```

### Adjusting Fluid Behavior

Tweak fluid simulation parameters:

```jsx
<InteractiveGradient
  brushSize={30.0}        // Larger brush
  brushStrength={0.8}     // Stronger effects
  fluidDecay={0.95}       // Slower decay
  trailLength={0.9}       // Longer trails
/>
```

## 🐛 Troubleshooting

### Common Issues

1. **WebGL not supported**:
   - Update your browser
   - Check WebGL support at [get.webgl.org](https://get.webgl.org)

2. **Performance issues**:
   - Reduce `brushSize` or `brushStrength`
   - Lower `colorIntensity`
   - Check for other GPU-intensive applications

3. **Build errors**:
   - Clear node_modules and reinstall: `rm -rf node_modules && npm install`
   - Update Node.js to latest LTS version

### Development Tips

- Use browser dev tools to monitor WebGL performance
- Test on different devices for responsive behavior
- Monitor memory usage during development

## 📄 License

This project is licensed under the MIT License - see the LICENSE file for details.

## 🤝 Contributing

1. Fork the repository
2. Create a feature branch
3. Make your changes
4. Test thoroughly
5. Submit a pull request

## 📞 Support

For questions or issues:
- Create an issue in the repository
- Check the troubleshooting section above
- Review the Three.js and Next.js documentation

---

**Built with ❤️ using Next.js, Three.js, and WebGL**
