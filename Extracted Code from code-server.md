# Extracted Code from code-server

## Backend

### `backend/server.py`
```python
from fastapi import FastAPI, APIRouter
from dotenv import load_dotenv
from starlette.middleware.cors import CORSMiddleware
from motor.motor_asyncio import AsyncIOMotorClient
import os
import logging
from pathlib import Path
from pydantic import BaseModel, Field, ConfigDict
from typing import List
import uuid
from datetime import datetime, timezone

ROOT_DIR = Path(__file__).parent
load_dotenv(ROOT_DIR / '.env')

# MongoDB connection
mongo_url = os.environ['MONGO_URL']
client = AsyncIOMotorClient(mongo_url)
db = client[os.environ['DB_NAME']]

# Create the main app without a prefix
app = FastAPI()

# Create a router with the /api prefix
api_router = APIRouter(prefix="/api")

# Define Models
class StatusCheck(BaseModel):
    model_config = ConfigDict(extra="ignore") # Ignore MongoDB's _id
    id: str = Field(default_factory=lambda: str(uuid.uuid4()))
    client_name: str
    timestamp: datetime = Field(default_factory=lambda: datetime.now(timezone.utc))

class StatusCheckCreate(BaseModel):
    client_name: str

# Add your routes to the router instead of directly to app
@api_router.get("/")
async def root():
    return {"message": "Hello World"}

@api_router.post("/status", response_model=StatusCheck)
async def create_status_check(input: StatusCheckCreate):
    status_dict = input.model_dump()
    status_obj = StatusCheck(**status_dict)
    
    # Convert to dict and serialize datetime to ISO string for MongoDB
    doc = status_obj.model_dump()
    # ... (rest of the code)
```

## Frontend

### `frontend/src/App.js`
```javascript
import React from "react";
import "./App.css";
import { BrowserRouter, Routes, Route } from "react-router-dom";

import Navigation from "./components/Navigation";
import Hero from "./components/Hero";
import Story from "./components/Story";
import Experience from "./components/Experience";
import Menu from "./components/Menu";
import Reviews from "./components/Reviews";
import Visit from "./components/Visit";
import Footer from "./components/Footer";

function Landing() {
  return (
    <div className="App" data-testid="app-root">
      <div className="grain-fixed" aria-hidden="true" />
      <Navigation />
      <main>
        <Hero />
        <Story />
        <Experience />
        <Menu />
        <Reviews />
        <Visit />
      </main>
      <Footer />
    </div>
  );
}

function App() {
  return (
    <BrowserRouter>
      <Routes>
        <Route path="/" element={<Landing />} />
      </Routes>
    </BrowserRouter>
  );
}

export default App;
```

### `frontend/src/components/Hero.jsx`
```javascript
import React from "react";
import { ArrowRight, MapPin } from "lucide-react";
import { Lantern, ForestStrip, PineTree } from "./Rustic";

export default function Hero() {
  return (
    <section
      id="top"
      data-testid="hero-section"
      className="relative min-h-screen w-full flex items-end md:items-center"
    >
      {/* Background image */}
      <div className="absolute inset-0">
        <img
          src="/assets/hero-lake.jpg"
          alt="Lakeside cabin view - coffee and cinnamon roll at the lake"
          className="w-full h-full object-cover"
          data-testid="hero-background-image"
        />
        <div className="absolute inset-0 bg-gradient-to-tr from-black/60 to-transparent" />
        <div className="absolute inset-0 bg-gradient-to-b from-black/20 to-black/40" />
        <div className="absolute inset-0 paper-grain" />
      </div>

      {/* Framing pine trees - left edge */}
      <PineTree
        className="hidden md:block absolute left-0 bottom-24"
        color="#0F0905"
      />
      <PineTree
        className="hidden md:block absolute left-12 bottom-28 w-10"
        color="#0F0905"
      />

      {/* Hanging lantern */}
      <div className="absolute top-24 right-8 md:right-16 z-10 pointer-events-none">
        <div className="w-px h-14 bg-[#F5EAD3]/40 mx-auto" />
        <Lantern className="w-12 h-16 md:w-14 md:h-20" />
      </div>

      {/* UNIT 6 wood-sign plaque */}
      <div
        data-testid="hero-unit-plaque"
        className="absolute top-24 left-6 md:left-20 z-10 hidden md:block"
      >
        <div className="wood-sign px-6 py-3 text-center">
          <p className="font-camp-sign text-[11px] tracking-[0.3em] text-[#F5EAD3]/80">
            UNIT 6
          </p>
          <p className="font-vintage text-[10px] text-[#F5EAD3]/60 mt-1">
            EST 2025
          </p>
        </div>
      </div>
      {/* ... (rest of the code) */}
```

### `frontend/src/components/Menu.jsx`
```javascript
import React, { useState } from "react";
import { 
  Flame, 
  Snowflake, 
  Droplet, 
  Leaf, 
  Coffee, 
  Utensils, 
  Plus, 
} from "lucide-react";
import { ForestStrip, PineTree, Antlers } from "./Rustic";

/* ---------- MENU DATA ---------- */

const hotDrinks = [
  { name: "Bear Claw Brew", sizes: [["12oz", "3.50"], ["16oz", "4.00"]] },
  { name: "Adirondack Americano", sizes: [["12oz", "3.25"], ["16oz", "3.75"]] },
  { name: "Lakehouse Latte", sizes: [["12oz", "5.25"], ["20oz", "5.75"]] },
  { name: "Rustic Ridge Red Eye", sizes: [["12oz", "4.00"], ["16oz", "4.50"]] },
  { name: "Early Trail Espresso", sizes: [["Single Shot", "3.75"]] },
  { name: "Cabin Café Au Lait", sizes: [["12oz", "3.25"], ["20oz", "4.25"]] },
  { name: "Mountain View Macchiato", sizes: [["-", "3.75"]] },
  { name: "Campfire Cappuccino", sizes: [["Ask us", "-"]] },
];

const coldDrinks = [
  { name: "Iced Bear-Claw Brew", sizes: [["16oz", "4.50"]] },
  { name: "Iced Lakehouse Latte", sizes: [["16oz", "4.50"], ["24oz", "5.25"]] },
  { name: "Iced Adirondack Americano", sizes: [["16oz", "5.00"]] },
  { name: "Frozen Forest Frappe", sizes: [["Ask us", "-"]] },
];

const refreshers = ["Orange", "Lime", "Blue Raspberry", "Strawberry"];
const flavors = [
  "Chocolate Covered Strawberry", "Toasted Marshmallow", "Strawberry",
  "S'mores", "Caramel", "French Vanilla", "Vanilla", "Chocolate Mint",
  "Chocolate Chip Cookie Dough", "Hazelnut", "Brown Sugar", "Mint",
  "Peppermint", "Cheesecake", "Butterscotch", "Birthday Cake", "Key Lime"
];
const sugarFree = ["Caramel", "Vanilla", "Hazelnut", "Chocolate Mocha"];
const hotTea = ["Spiced Chai", "Green Tea", "Decaf Green Tea", "Black Tea"];
const addOns = [["Flavor Shot", "0.50"], ["Espresso Shot", "0.75"]];

/* ---------- COMPONENTS ---------- */

function DrinkRow({ item, index }) {
  return (
    <div
      data-testid={`menu-drink-${index}`}
      className="grid grid-cols-12 gap-3 items-baseline py-4 border-b border-[#F5EAD3]/10"
    >
      <h4 className="col-span-7 font-camp-sign text-sm md:text-base text-[#F5EAD3] tracking-wide uppercase">
        {item.name}
      </h4>
      <div className="col-span-5 flex flex-col items-end gap-1">
        {item.sizes.map(([size, price], i) => (
          <div key={i} className="flex gap-3 text-xs md:text-sm">
            <span className="font-body italic text-[#F5EAD3]/40">{size}</span>
            <span className="font-camp-sign text-[#D4C3A3]">{price}</span>
          </div>
        ))}
      </div>
    </div>
  );
}
// ... (rest of the code)
```

### `frontend/src/components/Footer.jsx`
```javascript
import React from "react";
import { Instagram, Facebook } from "lucide-react";
import { ForestStrip, Lantern, Cabin } from "./Rustic";

export default function Footer() {
  return (
    <footer
      data-testid="site-footer"
      className="relative forest-night text-[#F5EAD3] pt-36 pb-14 overflow-hidden"
    >
      {/* Forest silhouette at top */}
      <div className="absolute top-0 left-0 right-0 -translate-y-1/2">
        <ForestStrip className="w-full h-32 md:h-36" />
      </div>

      {/* Small cabin + lantern */}
      <div className="absolute top-16 left-12 hidden md:block pointer-events-none">
        <Cabin className="w-20 h-20 opacity-80" color="#0F0905" />
      </div>
      <div className="absolute top-14 right-16 hidden md:block pointer-events-none">
        <Lantern className="w-10 h-14" />
      </div>

      <div className="max-w-7xl mx-auto px-6 md:px-12 relative z-10">
        <div className="grid grid-cols-1 md:grid-cols-4 gap-10 items-start">
          <div className="md:col-span-2">
            <div className="flex items-center gap-3">
              <img
                src="/assets/logo-sm.png"
                alt="The Rustic Bean logo"
                className="w-16 h-16 rounded-full object-cover border border-[#F5EAD3]/20"
                style={{ mixBlendMode: "lighten" }}
              />
              <span className="flex flex-col leading-tight">
                <span className="font-vintage text-[13px] tracking-[0.2em] text-[#F5EAD3]/60">
                  THE RUSTIC
                </span>
                <span className="font-handwritten text-2xl text-[#F5EAD3]">
                  Bean
                </span>
              </span>
            </div>
            <p className="mt-5 font-body italic text-[15px] leading-relaxed text-[#F5EAD3]/70">
              A little piece of the Adirondacks, brewed fresh on the Treasure
              Coast. Tucked away in Unit 6 — lanterns lit, chairs pulled up,
              kettle on.
            </p>
          </div>
          {/* ... (rest of the code) */}
```

### `frontend/src/components/Navigation.jsx`
```javascript
import React, { useState } from "react";
import { Menu as MenuIcon, X } from "lucide-react";

const links = [
  { label: "Our Story", href: "#story" },
  { label: "Experience", href: "#experience" },
  { label: "Menu", href: "#menu" },
  { label: "Reviews", href: "#reviews" },
  { label: "Visit", href: "#visit" },
];

export default function Navigation() {
  const [open, setOpen] = useState(false);
  return (
    <nav
      data-testid="main-navigation"
      className="fixed top-0 left-0 right-0 z-40 px-5 md:px-10 py-5 transition-all duration-300"
      style={{
        backgroundImage:
          "repeating-linear-gradient(180deg, rgba(255,229,176,0.03) 0px, rgba(255,229,176,0.03) 1px, transparent 1px, transparent 4px)",
      }}
    >
      <div className="max-w-7xl mx-auto flex items-center justify-between">
        <a
          href="#top"
          data-testid="nav-logo"
          className="flex items-center gap-3 text-[#F5EAD3] group"
        >
          <img
            src="/assets/logo-sm.png"
            alt="The Rustic Bean logo"
            className="w-14 h-14 rounded-full object-cover border border-[#F5EAD3]/20"
            style={{ mixBlendMode: "lighten" }}
          />
          <span className="hidden sm:flex flex-col leading-tight">
            <span className="font-vintage text-[15px] text-[#F5C989]/80">
              The Rustic
            </span>
            <span className="font-handwritten text-[28px] text-[#F5EAD3]">
              Bean
            </span>
          </span>
        </a>
        {/* ... (rest of the code) */}
```

### `frontend/src/index.js`
```javascript
import React from "react";
import ReactDOM from "react-dom/client";
import "./index.css";
import App from "./App";

const root = ReactDOM.createRoot(document.getElementById("root"));
root.render(
  <React.StrictMode>
    <App />
  </React.StrictMode>,
);
```

### `frontend/src/components/Rustic.jsx`
```javascript
import React from "react";

/* Hand-drawn lantern icon */
export function Lantern({ className = "w-6 h-6", glow = true }) {
  return (
    <svg
      viewBox="0 0 40 56"
      className={className}
      fill="none"
      xmlns="http://www.w3.org/2000/svg"
      aria-hidden="true"
    >
      {/* hanger */}
      <path d="M20 2 C 14 2 14 8 20 8 C 26 8 26 2 20 2 Z" stroke="#3F2A1E" strokeWidth="2" />
      <line x1="20" y1="8" x2="20" y2="12" stroke="#3F2A1E" strokeWidth="2" />
      {/* top cap */}
      <path d="M10 12 L30 12 L28 16 L12 16 Z" fill="#6B4527" stroke="#3F2A1E" strokeWidth="1" />
      {/* body */}
      <rect x="13" y="16" width="14" height="22" rx="1" fill="#E8D4A2" stroke="#3F2A1E" strokeWidth="1" />
      {/* vertical bars */}
      <line x1="17" y1="16" x2="17" y2="38" stroke="#3F2A1E" strokeWidth="0.5" />
      <line x1="23" y1="16" x2="23" y2="38" stroke="#3F2A1E" strokeWidth="0.5" />
      {/* flame */}
      <path d="M20 22 C 18 25 18 28 20 30 C 22 28 22 25 20 22 Z" fill="#F5C989" />
      {/* base */}
      <path d="M10 38 L30 38 L28 42 L12 42 Z" fill="#6B4527" stroke="#3F2A1E" strokeWidth="1" />
      <rect x="15" y="42" width="10" height="3" fill="#3F2A1E" />
    </svg>
  );
}
// ... (rest of the code)
```

### `frontend/src/components/Story.jsx`
```javascript
import React from "react";
import { Lantern, Cabin, PineTree } from "./Rustic";

export default function Story() {
  return (
    <section
      id="story"
      data-testid="story-section"
      className="relative py-24 md:py-36 wood-planks paper-grain overflow-hidden"
    >
      {/* nails at corners - the "wall" is nailed to the frame */}
      <span className="nail" style={{ top: 24, left: 24 }} />
      <span className="nail" style={{ top: 24, right: 24 }} />
      <span className="nail" style={{ bottom: 24, left: 24 }} />
      <span className="nail" style={{ bottom: 24, right: 24 }} />

      {/* Hanging lantern top-right */}
      <div className="absolute top-4 right-24 md:right-40 pointer-events-none">
        <div className="w-px h-12 bg-[#3F2A1E]/50 mx-auto" />
        <Lantern className="w-10 h-14" />
      </div>

      {/* Antlers centered top as decoration */}
      <div className="absolute top-6 left-1/2 -translate-x-1/2 z-10 opacity-60">
        {/* Antlers component call here */}
      </div>

      {/* Pine tree left edge */}
      <PineTree
        className="hidden lg:block absolute left-2 bottom-0 w-10 opacity-30"
        color="#3E4E37"
      />

      <div className="max-w-7xl mx-auto px-6 md:px-12 grid grid-cols-1 lg:grid-cols-12 gap-16 items-center">
        {/* Left: Images collage framed like polaroids pinned on the wall */}
        <div className="lg:col-span-5 relative">
          <div className="relative">
            <div className="p-3 bg-[#EADFC6] soft-shadow tilt-left">
              <span className="nail" style={{ top: -4, left: "50%" }} />
              <img
                src="https://images.unsplash.com/photo-1558491313-f1a9a3b96e22?q=80&w=800"
                alt="Adirondack chair in the woods"
                data-testid="story-image-primary"
                className="w-full h-[480px] object-cover"
              />
              <p className="mt-3 font-handwritten text-xl text-[#3F2A1E]/80 text-center">
                our first chair.
              </p>
            </div>
            {/* ... (rest of the code) */}
```
