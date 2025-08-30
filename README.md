# Swanson Designs - Tailwind CSS 4 Baseline Template

A modern Tailwind CSS 4 setup using the latest `@source` directive approach.

## 🚀 Features

- **Tailwind CSS 4** (Modern approach with `@source` directives, no config file needed)
- **Typography Plugin** (`@tailwindcss/typography`) via `@plugin` directive
- **Modular Safelist** - Separate `safelist.css` file for reusability across projects
- **Organized File Structure** - Source files in `src/css/`, output to `dist/css/`
- **Development Scripts** - Build, watch, and minify commands
- **Sample HTML** - Ready-to-use example

## 📁 Project Structure

```
swansondesigns/
├── src/css/            # Source CSS files
│   ├── tailwind.css    # Main input file with @source directives
│   └── safelist.css    # Reusable safelist for dynamic classes
├── dist/css/           # Output directory for compiled CSS
│   └── tailwind.css    # Compiled Tailwind CSS
├── index.html          # Sample HTML file
├── package.json        # NPM configuration with scripts
└── README.md          # This file
```

## 🛠 Installation & Setup

1. **Clone or copy this template**
2. **Install dependencies:**
   ```bash
   npm install
   ```
3. **Build CSS:**
   ```bash
   npm run build
   ```

## 📝 Available Scripts

| Command | Description |
|---------|-------------|
| `npm run build` | Build CSS once |
| `npm run watch` | Build CSS and watch for changes |
| `npm run build:minify` | Build and minify CSS for production |

## ⚙️ Modern Tailwind 4 Configuration

### No Config File Needed!
Tailwind CSS 4 uses the modern approach with `@source` directives directly in your CSS:

```css
@import 'tailwindcss';
@plugin "@tailwindcss/typography";
@import './safelist.css';

@source "./src/**/*.{html,js,php}";
@source "./index.html";
@source "./*.html";
@source "./*.php";
```

### Modular Safelist
The `safelist.css` file uses `@source inline()` patterns to prevent purging of commonly needed classes:

```css
@source inline("bg-{red,blue,green,yellow,purple}-{300,500,600}");
@source inline("{sm:,md:,lg:,xl:}grid-cols-{1,2,3,4,5,6}");
@source inline("{m,p}{t,r,b,l,x,y}-{0,1,2,3,4,5,6,8,10,12,16,20,24,32}");
```

**Benefits:**
- ✅ Reusable across multiple projects
- ✅ Pattern-based syntax is concise and powerful
- ✅ No config file complexity
- ✅ Modern Tailwind 4 approach

### Content Sources
Update the `@source` directives in `src/css/tailwind.css` to match your project structure.

## 🚀 Getting Started

1. Open `index.html` in your browser to see the sample
2. Edit HTML content to match your design
3. Run `npm run watch` to automatically rebuild CSS as you work
4. Modify `@source` paths in `src/css/tailwind.css` for your project structure

---

**Modern Tailwind CSS 4 baseline template.**
