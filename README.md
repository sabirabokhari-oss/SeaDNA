# SeaDNA
Making open marine data accessible and actionable for everyone
git clone https://github.com/sabirabokhari/SeaDNA.git
npm create vite@latest . -- --template react-ts
npm install
npm install leaflet react-leaflet
npm install lucide-react recharts
npm install -D tailwindcss @tailwindcss/vite
npm run dev
oceanlens/
│
├── public/
│
├── src/
│   ├── components/
│   │   ├── Navbar.tsx
│   │   ├── OceanMap.tsx
│   │   ├── StatsCards.tsx
│   │   ├── SpeciesList.tsx
│   │   └── InsightPanel.tsx
│   │
│   ├── services/
│   │   ├── gbif.ts
│   │   └── emodnet.ts
│   │
│   ├── types/
│   │   └── marine.ts
│   │
│   ├── App.tsx
│   ├── index.css
│   └── main.tsx
│
├── README.md
└── package.json
