name=package.json
{
  "name": "blanca-portfolio",
  "private": true,
  "version": "0.0.1",
  "type": "module",
  "scripts": {
    "dev": "vite",
    "build": "vite build",
    "preview": "vite preview"
  },
  "dependencies": {
    "framer-motion": "^11.2.6",
    "react": "^18.2.0",
    "react-dom": "^18.2.0",
    "react-router-dom": "^6.28.0"
  },
  "devDependencies": {
    "@vitejs/plugin-react": "^4.3.1",
    "vite": "^5.4.0"
  }
}
name=vite.config.js
import { defineConfig } from 'vite'
import react from '@vitejs/plugin-react'

export default defineConfig({
  plugins: [react()]
})
name=index.html
<!doctype html>
<html lang="es">
  <head>
    <meta charset="UTF-8" />
    <meta name="viewport" content="width=device-width, initial-scale=1.0" />
    <title>Blanca Sevilla — Portfolio</title>
    <meta name="description" content="Portfolio de Blanca Sevilla — Diseñadora de producto, UX/UI y modelado 3D." />
  </head>
  <body>
    <div id="root"></div>
    <script type="module" src="/src/main.jsx"></script>
  </body>
</html>
name=src/index.css
@import url('https://fonts.googleapis.com/css2?family=Space+Grotesk:wght@300;400;500;600;700&display=swap');

:root{ --bg: #ffffff; --fg: #111111; }
* { box-sizing: border-box; }
html, body, #root { height: 100%; }
body {
  margin: 0;
  background: var(--bg);
  color: var(--fg);
  font-family: 'Space Grotesk', -apple-system, BlinkMacSystemFont, 'Segoe UI', sans-serif;
  cursor: none !important;
}
h1,h2,h3,h4,h5,h6{ font-weight: 700; letter-spacing: -0.02em; margin: 0 0 .5rem; }
a,button,[role="button"]{ transition: transform .3s cubic-bezier(.34,1.56,.64,1); }
a:hover,button:hover,[role="button"]:hover{ transform: scale(1.05); }
main{ min-height: 100vh; }
.container{ width: min(1080px, 92vw); margin-inline: auto; }
.btn{ display:inline-block; padding: 14px 22px; border-radius: 12px; background:#111; color:#fff; text-decoration:none; }
nav a{ color: inherit; text-decoration: none; opacity:.8; }
nav a.active{ opacity:1; text-decoration: underline; text-underline-offset: 6px; }
name=src/main.jsx
import React from 'react'
import { createRoot } from 'react-dom/client'
import { BrowserRouter } from 'react-router-dom'
import App from './App.jsx'
import './index.css'

createRoot(document.getElementById('root')).render(
  <BrowserRouter>
    <App />
  </BrowserRouter>
)
name=src/Layout.jsx
import React, { useEffect, useState } from 'react';

export default function Layout({ children, currentPageName }) {
  const [cursorPosition, setCursorPosition] = useState({ x: 0, y: 0 });
  const [isHovering, setIsHovering] = useState(false);

  useEffect(() => {
    const handleMouseMove = (e) => setCursorPosition({ x: e.clientX, y: e.clientY });
    const handleMouseOver = (e) => {
      if (e.target.closest('a, button, [role="button"]')) setIsHovering(true);
      else setIsHovering(false);
    };
    window.addEventListener('mousemove', handleMouseMove);
    window.addEventListener('mouseover', handleMouseOver);
    return () => {
      window.removeEventListener('mousemove', handleMouseMove);
      window.removeEventListener('mouseover', handleMouseOver);
    };
  }, []);

  return (
    <>
      {/* Cursor personalizado (mix-blend-difference) */}
      <div
        style={{
          position: 'fixed',
          pointerEvents: 'none',
          zIndex: 9999,
          mixBlendMode: 'difference',
          left: `${cursorPosition.x}px`,
          top: `${cursorPosition.y}px`,
          transform: 'translate(-50%, -50%)',
          transition: 'width 0.3s ease, height 0.3s ease'
        }}
      >
        <div
          style={{
            background: '#fff',
            borderRadius: '999px',
            width: isHovering ? 64 : 12,
            height: isHovering ? 64 : 12,
            transition: 'all .3s ease'
          }}
        />
      </div>

      <div>{children}</div>
    </>
  );
}
name=src/pages/Home.jsx
import React from 'react'
import { motion } from 'framer-motion'
import { Link } from 'react-router-dom'

export default function Home(){
  return (
    <motion.main
      className="container"
      initial={{ opacity: 0 }}          // fade al ENTRAR por primera vez
      animate={{ opacity: 1 }}
      exit={{ opacity: 0 }}             // fade al SALIR a otra página
      transition={{ duration: 0.6, ease: 'easeOut' }}
      style={{ display:'grid', placeItems:'center', padding:'18vh 0', textAlign:'center', gap:24 }}
    >
      <div>
        <h1 style={{fontSize:'clamp(40px,10vw,120px)'}}>blanca sevilla</h1>
        <p style={{opacity:.8, marginBottom:24}}>Diseñadora de producto · UX/UI · Modelado 3D</p>
        <div style={{display:'flex', gap:16, justifyContent:'center'}}>
          <Link to="/bind" className="btn">Ver Bind Case Study</Link>
          <Link to="/mondo" className="btn" style={{background:'#444'}}>Ver Mondo Case Study</Link>
        </div>
      </div>
    </motion.main>
  )
}
name=src/pages/BindCaseStudy.jsx
import React from 'react'
import { motion } from 'framer-motion'

export default function BindCaseStudy(){
  return (
    <motion.main
      className="container"
      initial={{ opacity: 0 }}
      animate={{ opacity: 1 }}
      exit={{ opacity: 0 }}
      transition={{ duration: 0.5 }}
      style={{ padding:'10vh 0' }}
    >
      <h1>Bind — Case Study</h1>
      <p style={{opacity:.8}}>Aquí irá tu contenido (texto, imágenes, vídeo, etc.).</p>
    </motion.main>
  )
}
name=src/pages/MondoCaseStudy.jsx
import React from 'react'
import { motion } from 'framer-motion'

export default function MondoCaseStudy(){
  return (
    <motion.main
      className="container"
      initial={{ opacity: 0 }}
      animate={{ opacity: 1 }}
      exit={{ opacity: 0 }}
      transition={{ duration: 0.5 }}
      style={{ padding:'10vh 0' }}
    >
      <h1>Mondo — Case Study</h1>
      <p style={{opacity:.8}}>Contenido del estudio de caso Mondo.</p>
    </motion.main>
  )
}
name=src/App.jsx
import React from 'react'
import { Routes, Route, Link, useLocation, NavLink } from 'react-router-dom'
import { AnimatePresence, motion } from 'framer-motion'
import Layout from './Layout.jsx'
import Home from './pages/Home.jsx'
import BindCaseStudy from './pages/BindCaseStudy.jsx'
import MondoCaseStudy from './pages/MondoCaseStudy.jsx'

function PageFade({ children }){
  return (
    <motion.div
      initial={{ opacity: 0 }}
      animate={{ opacity: 1 }}
      exit={{ opacity: 0 }}
      transition={{ duration: 0.5 }}
      style={{ minHeight: '100vh' }}
    >
      {children}
    </motion.div>
  )
}

export default function App(){
  const location = useLocation()

  return (
    <Layout currentPageName={location.pathname}>
      <header className="container" style={{display:'flex', alignItems:'center', justifyContent:'space-between', padding:'16px 0'}}>
        <Link to="/" style={{fontWeight:700, textDecoration:'none', color:'inherit'}}>Blanca Sevilla</Link>
        <nav style={{display:'flex', gap:18}}>
          <NavLink to="/" end>Home</NavLink>
          <NavLink to="/bind">Bind</NavLink>
          <NavLink to="/mondo">Mondo</NavLink>
        </nav>
      </header>

      <AnimatePresence mode="wait">
        <Routes location={location} key={location.pathname}>
          <Route path="/" element={<PageFade><Home /></PageFade>} />
          <Route path="/bind" element={<PageFade><BindCaseStudy /></PageFade>} />
          <Route path="/mondo" element={<PageFade><MondoCaseStudy /></PageFade>} />
          <Route path="*" element={<PageFade><NotFound /></PageFade>} />
        </Routes>
      </AnimatePresence>

      <footer className="container" style={{padding:'48px 0', opacity:.7}}>
        © {new Date().getFullYear()} Blanca Sevilla
      </footer>
    </Layout>
  )
}

function NotFound(){
  return (
    <main className="container" style={{padding:'12vh 0'}}>
      <h1>Página no encontrada</h1>
      <p>Vuelve a <Link to="/">Home</Link>.</p>
    </main>
  )
}
