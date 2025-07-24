# 🌿 GreenMap

> 🚀 **Monitoring Nairobi's Green Spaces Through Satellite Data & Community Action**

## 📖 What is GreenMap?

GreenMap is an innovative web application designed to visualize three key environmental indicators for Nairobi's urban environment. By combining **cutting-edge satellite technology** 🛰️ with **community engagement** 👥, we empower city planners, researchers, and residents to make data-driven decisions for a greener, more sustainable Nairobi.

### 🎯 Core Environmental Indicators

#### 🟢 **Vegetation Health (NDVI)**
With the use of **MODIS and Landsat** to assess **Normalized Difference Vegetation Index (NDVI)**, this helps track urban greening or degradation — we can see which wards are losing green cover and prioritize reforestation or greening strategies in the city.

**Key Benefits:**
- 📉 Identify wards losing green cover
- 🌳 Prioritize reforestation efforts
- 📊 Track long-term vegetation trends
- 🎯 Support strategic urban planning

#### 🔥 **Urban Heat Islands (UHI)**
By using **MODIS Land Surface Temperature (LST)** data, we visualize urban hotspots — areas significantly hotter which tends to occur in densely built-up areas with little vegetation. GreenMap helps link high temperatures with low vegetation, enabling planners to mitigate heat stress through urban greening.

**Key Insights:**
- 🌡️ Identify heat stress zones
- 🏗️ Link temperature with vegetation patterns
- 🌿 Guide strategic greening initiatives
- ❄️ Plan heat mitigation strategies

#### 🌧️ **Rainfall Distribution**
We also integrated rainfall patterns to assess how precipitation impacts vegetation over time. Sometimes low NDVI isn't due to human activity — it's due to seasonal rainfall changes. Rainfall helps explain these trends and supports climate-smart planning.

**Understanding Patterns:**
- 💧 Distinguish weather vs. human impacts
- 🌱 Seasonal vegetation analysis
- 📈 Climate-smart urban planning
- 🔄 Long-term trend correlation

### ✨ Key Features

- 📍 **Interactive Ward-Level Maps**: Explore environmental data across Nairobi's 85 wards
- 📊 **Dynamic Environmental Dashboards**: Beautiful charts showing NDVI, LST, and rainfall trends
- 🗺️ **Satellite Overlay Layers**: Toggle between different environmental indicators
- 📱 **Community Reporting System**: Enable residents to report environmental issues in real-time
- 📈 **Trend Analysis**: Track changes across months and years
- 🎯 **GPS Location Services**: Find your current location on the map
- 📋 **Statistics Panel**: Key environmental metrics for selected wards
- 📤 **Data Export**: Download environmental data for research

## 🛠️ Technologies Used

### Frontend
- ⚛️ **Next.js 13+** - React framework with Pages Router
- 🎨 **Tailwind CSS** - Utility-first CSS framework
- 🗺️ **Leaflet.js + React-Leaflet** - Interactive maps with satellite overlays
- 📈 **Recharts** - Beautiful, responsive data visualization
- 🔥 **Firebase v9** - Authentication & real-time Firestore database
- 📱 **Responsive Design** - Mobile-first approach with breakpoints

### Satellite Data & APIs
- 🛰️ **MODIS** - Land Surface Temperature and vegetation data
- 🌍 **Landsat** - High-resolution NDVI analysis
- 🌧️ **Precipitation APIs** - Rainfall pattern integration
- 📡 **Google Earth Engine** - Satellite data processing
- 🔄 **RESTful APIs** - Environmental data fetching

### Backend & Database
- 🌐 **Next.js API Routes** - Serverless API endpoints
- 🗃️ **Firestore** - NoSQL database for community reports
- ⚡ **Real-time Sync** - Live data updates
- 🔄 **API Proxy Routes** - Secure satellite data handling
- 🛡️ **CORS Management** - Cross-origin request handling

### Development Tools
- 📝 **TypeScript** - Type-safe development
- 🔧 **ESLint & Prettier** - Code quality and formatting
- 🚀 **Vercel** - Deployment and hosting
- 🛡️ **Environment Variables** - Secure API key management
- 🎨 **Lucide Icons** - Beautiful, consistent iconography

## 📁 Project Structure

```
green-map/
├── 📂 components/           # Reusable UI components
│   ├── 📂 dashboard/        # Environmental dashboards & analytics
│   │   ├── 📊 ChartSection.tsx      # NDVI, LST, Rainfall charts with responsive design
│   │   ├── 📈 StatisticsPanel.tsx   # Key environmental metrics display
│   │   ├── 🎛️ WardSelector.tsx      # Ward selection dropdown
│   │   └── 📋 DashboardContainer.tsx # Main dashboard layout
│   ├── 📂 layout/           # Layout components
│   │   ├── 🏠 Header.tsx            # Navigation header
│   │   └── 🦶 Footer.tsx            # Site footer
│   ├── 📂 map/              # Interactive map components
│   │   ├── 🗺️ MapContainer.tsx      # Main Leaflet map container
│   │   ├── 🗺️ MiniMap.tsx           # Dashboard mini-map
│   │   ├── 📍 LocationButton.tsx    # GPS location finder
│   │   └── 🎛️ LayerControls.tsx     # Satellite layer toggles
│   └── 📂 utils/            # Utility components & constants
│       └── 📅 constants.ts          # Month names and other constants
├── 📂 hooks/                # Custom React hooks
│   ├── 🌿 useMapOverlay.ts          # Satellite overlay management (NDVI, LST, Precipitation)
│   ├── 📊 useWardStats.ts           # Ward-level statistics fetching
│   ├── 🗺️ useWardData.ts            # Ward names and boundaries
│   └── 📝 useReportsCount.ts        # Community reports tracking
├── 📂 interfaces/           # TypeScript type definitions
│   └── 📋 index.ts                  # All interface definitions
├── 📂 pages/                # Next.js pages (App Router)
│   ├── 📂 api/              # API proxy routes
│   │   └── 🛰️ ndvi.ts               # Satellite data endpoints
│   ├── 📄 index.tsx         # Landing page with impact statistics
│   ├── 📄 dashboard.tsx     # Main environmental dashboard
│   └── 📂 report/           # Community reporting system
│       └── 📄 index.tsx             # Report submission form
├── 📂 public/               # Static assets & icons
├── 📂 styles/               # Global styles
│   └── 🎨 globals.css              # Tailwind CSS imports
├── 🔥 firebase.ts           # Firebase configuration
├── ⚙️ next.config.js        # Next.js configuration
├── 📋 package.json          # Dependencies and scripts
└── 📝 README.md             # This file
```

## 🚀 Getting Started

### Prerequisites
- 📦 **Node.js** (v18 or higher)
- 🔥 **Firebase account** with Firestore enabled
- 🛰️ **Satellite data API access** (Google Earth Engine or similar)
- 🌐 **Internet connection** for real-time data

### Installation

1. **Clone the repository**
   ```bash
   git clone https://github.com/yourusername/green-map.git
   cd green-map
   ```

2. **Install dependencies**
   ```bash
   npm install
   # or
   yarn install
   ```

3. **Set up environment variables**
   ```bash
   cp .env.example .env.local
   ```
   
   Add your configuration:
   ```env
   # Firebase Configuration
   NEXT_PUBLIC_FIREBASE_API_KEY=your_api_key
   NEXT_PUBLIC_FIREBASE_AUTH_DOMAIN=your_project.firebaseapp.com
   NEXT_PUBLIC_FIREBASE_PROJECT_ID=your_project_id
   
   # Satellite Data API
   NEXT_PUBLIC_API_URL=your_satellite_api_url
   ```

4. **Configure Firebase**
   - Create a Firebase project at [firebase.google.com](https://firebase.google.com)
   - Enable Firestore database
   - Create a `reports` collection
   - Add your config to `.env.local`

5. **Run the development server**
   ```bash
   npm run dev
   # or
   yarn dev
   ```

6. **Open your browser**
   ```
   http://localhost:3000
   ```

## 🌟 How It Works

### 🛰️ **Satellite Data Processing**
1. **Data Collection**: Fetch MODIS/Landsat imagery for Nairobi's 85 wards
2. **NDVI Calculation**: Process vegetation health indicators using satellite bands
3. **LST Analysis**: Extract land surface temperature patterns from thermal data
4. **Rainfall Integration**: Correlate precipitation data with vegetation changes
5. **Real-time Updates**: Monthly data updates with historical comparisons

### 📊 **Data Visualization**
- **Interactive Charts**: Responsive bar charts showing monthly/yearly trends
- **Heat Maps**: Visual representation of temperature and vegetation patterns
- **Ward Comparisons**: Side-by-side environmental indicator analysis
- **Time Series**: Historical data trends from 2020 onwards
- **Mobile Optimization**: Touch-friendly charts with proper spacing

### 👥 **Community Engagement**
- **GPS-Enabled Reporting**: Citizens report issues with precise coordinates
- **Photo Documentation**: Visual evidence of environmental concerns
- **Real-time Database**: Instant submission tracking with Firestore
- **Impact Statistics**: Community contribution metrics on homepage

### 🗺️ **Interactive Mapping**
- **Leaflet Integration**: Fast, responsive mapping with OpenStreetMap
- **Satellite Overlays**: Toggle between NDVI, LST, and precipitation layers
- **Location Services**: GPS-powered "Find My Location" functionality
- **Ward Boundaries**: Clear administrative boundary visualization

## 🎯 Use Cases

### 🏛️ **Urban Planners**
- Identify priority areas for greening initiatives
- Plan heat mitigation strategies in hot zones
- Monitor urban development impact on vegetation
- Allocate resources based on environmental data

### 🔬 **Researchers & Academia**
- Access historical environmental data (2020-present)
- Study climate-vegetation relationships
- Export data for academic research
- Analyze urban heat island effects

### 👥 **Community Members**
- Report illegal tree cutting or environmental damage
- Track neighborhood environmental health changes
- Participate in citizen science initiatives
- Stay informed about local environmental trends

### 🏢 **Government Agencies**
- Monitor compliance with environmental regulations
- Plan sustainable development projects
- Track progress on green city initiatives
- Make data-driven policy decisions

## 📱 Features in Detail

### 🏠 **Landing Page**
- Real-time impact statistics (wards covered, community reports)
- Clear explanation of vegetation monitoring and heat mapping
- Call-to-action for community engagement
- Mobile-responsive hero section

### 📊 **Dashboard**
- Ward selector with all 85 Nairobi wards
- Environmental statistics panel with current metrics
- Interactive charts with mobile optimization
- Mini-map showing selected ward location

### 🗺️ **Interactive Map**
- Multiple satellite data layers
- Smooth zoom and pan functionality
- Location-based services
- Responsive design for all devices

### 📝 **Community Reporting**
- GPS coordinate capture
- Photo upload functionality
- Categorized issue types (illegal cutting, maintenance needed, etc.)
- Urgency level selection
- Real-time submission confirmation


<div align="center">
  <h3>🌱 Making Nairobi Greener, One Ward at a Time 🌳</h3>
  <p><strong>Made with ❤️ by Valentine Irungu</strong></p>
  <p><em>"Data-driven environmental action for a sustainable future"</em> 🌍</p>
  
  <br>
  
  
  
</div>