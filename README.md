# Pest-awareness-residential-and-industrial
import React, { useState, useEffect } from 'react';
import { 
  Shield, 
  MapPin, 
  CheckCircle, 
  AlertTriangle, 
  Box, 
  ChevronRight, 
  ArrowRight, 
  X, 
  Menu,
  Info,
  Construction,
  Stethoscope,
  Truck,
  Utensils,
  Search,
  CheckCircle2,
  BookOpen,
  ClipboardCheck,
  Target,
  FileText,
  Bug,
  Zap,
  Waves,
  Home,
  Users,
  Building2,
  Warehouse
} from 'lucide-react';

// --- BRANDING COMPONENTS ---

const PDSLogo = ({ className = "h-12" }) => (
  <svg viewBox="0 0 450 120" className={className} xmlns="http://www.w3.org/2000/svg">
    <g fill="currentColor">
      {[...Array(24)].map((_, i) => {
        const angle = (i * 360) / 24;
        const x = 50 + 35 * Math.cos((angle * Math.PI) / 180);
        const y = 60 + 35 * Math.sin((angle * Math.PI) / 180);
        return <circle key={i} cx={x} cy={y} r="3" opacity={0.6 + (Math.random() * 0.4)} />;
      })}
      {[...Array(12)].map((_, i) => {
        const angle = (i * 360) / 12;
        const x = 50 + 20 * Math.cos((angle * Math.PI) / 180);
        const y = 60 + 20 * Math.sin((angle * Math.PI) / 180);
        return <circle key={i} cx={x} cy={y} r="2.5" opacity={0.8} />;
      })}
    </g>
    <rect x="105" y="25" width="2" height="70" fill="currentColor" opacity="0.5" />
    <text x="115" y="45" fontFamily="sans-serif" fontWeight="700" fontSize="28" letterSpacing="2" fill="currentColor">PDS</text>
    <text x="115" y="72" fontFamily="sans-serif" fontWeight="600" fontSize="24" letterSpacing="1" fill="currentColor">ENVIRONMENTAL</text>
    <text x="115" y="96" fontFamily="sans-serif" fontWeight="500" fontSize="22" letterSpacing="1" fill="currentColor">SERVICES</text>
  </svg>
);

// --- DATA CONSTANTS ---

const RESIDENTIAL_SOP = {
  id: 'residential',
  name: 'Residential Homeowners',
  icon: <Home className="w-6 h-6" />,
  color: 'bg-rose-500',
  sops: [
    "Keep pet food in airtight BIN containers overnight.",
    "Inspect window screens for mesh tears and loose frames.",
    "Clear gutters of debris and eliminate standing water in yards.",
    "Seal gaps under kitchen and bathroom sink pipe entries."
  ]
};

const COMMERCIAL_INDUSTRIES = [
  { 
    id: 'food', 
    name: 'Food Service', 
    icon: <Utensils className="w-5 h-5" />, 
    color: 'bg-orange-500',
    sops: [
      "Wipe down specialized equipment after every operational shift.",
      "Maintain 6-inch vertical floor clearance for all inventory.",
      "Ensure sealed trash management with heavy-duty BIN liners.",
      "Report structural gaps or equipment leaks immediately."
    ]
  },
  { 
    id: 'healthcare', 
    name: 'Healthcare', 
    icon: <Stethoscope className="w-5 h-5" />, 
    color: 'bg-sky-500',
    sops: [
      "Monitor sterile zone entry point monitoring for breach signs.",
      "Inspect bed frames and patient furniture for hidden voids.",
      "Apply high-frequency drain cleaning protocols (IPM standard).",
      "Utilize HEPA filtered waste disposal for organic materials."
    ]
  },
  { 
    id: 'logistics', 
    name: 'Logistics/WH', 
    icon: <Truck className="w-5 h-5" />, 
    color: 'bg-emerald-500',
    sops: [
      "Inspect dock leveler brush sweeps for light-gaps.",
      "Rotate pallets (FIFO) to prevent long-term nesting spots.",
      "Maintain a 10ft weed-free exterior perimeter zone.",
      "Conduct trailer door seal integrity audits upon arrival."
    ]
  }
];

const EXCLUSION_TIPS = [
  { title: "The Dime Rule", desc: "Mice enter gaps > 6mm.", icon: <MapPin />, remedy: "Stainless steel wool + sealant." },
  { title: "Door Sweeps", desc: "Block light to block pests.", icon: <Shield />, remedy: "Heavy-duty nylon brush sweeps." },
  { title: "Pipe Seals", desc: "Utility gaps are highways.", icon: <Box />, remedy: "Pest-resistant foam + plates." }
];

const PEST_DATA = [
  { category: "Rodents", name: "Norway Rat", risk: "Fire hazard (chewing); transmits Leptospirosis.", signs: "Capsule-shaped droppings, rub marks on baseboards." },
  { category: "Rodents", name: "House Mouse", risk: "Enters via 6mm gaps; contaminates food stores.", signs: "Shredded paper nests, small black droppings." },
  { category: "Crawling", name: "German Cockroach", risk: "Major pathogen vector (Salmonella/E. coli).", signs: "Fecal spotting (pepper-like), musty oily odor." },
  { category: "Crawling", name: "American Cockroach", risk: "Found in sewage/drains; rapid breeding.", signs: "Large egg cases (oothecae), activity near floor drains." },
  { category: "Crawling", name: "Oriental Cockroach", risk: "Dampness indicator; carries enteric diseases.", signs: "Found in dark, damp basements or crawl spaces." },
  { category: "Crawling", name: "Pharaoh Ant", risk: "Sterility risk in hospitals; nests in wall voids.", signs: "Trailing near water sources; tiny light-brown body." },
  { category: "Crawling", name: "Pavement Ant", risk: "Structural nuisance; nests under concrete slabs.", signs: "Small sand piles near expansion joints." },
  { category: "Flying", name: "House Fly", risk: "Transmits over 65 diseases; sanitation indicator.", signs: "Active during daylight; clustering near trash." },
  { category: "Flying", name: "Fruit Fly", risk: "Rapid contamination of produce/fermentation.", signs: "Swarming near overripe fruit or moist drains." },
  { category: "Flying", name: "Drain Fly", risk: "Breeds in gelatinous drain film.", signs: "Fuzzy appearance; resting near sinks/drains." },
  { category: "Stored Products", name: "Indian Meal Moth", risk: "Food contamination; economic loss.", signs: "Silken webbing, small white larvae." },
  { category: "Specialized", name: "Bed Bug", risk: "High liability; blood-feeder; travel risk.", signs: "Blood spots on linens, shed skins, bites." },
  { category: "Specialized", name: "Silverfish", risk: "Destroys archives and paper materials.", signs: "Feeding marks on glue/paper; metallic appearance." }
];

const QUIZ_QUESTIONS = [
  { question: "What is the primary goal of Integrated Pest Management (IPM)?", options: ["Chemical elimination", "Prevention & Exclusion", "Heavy Trapping", "Monitoring only"], correct: 1 },
  { question: "How large is the 'BIN Air Gap' standard?", options: ["2 inches", "6 inches", "12 inches", "24 inches"], correct: 2 },
  { question: "A young mouse can enter through a gap the size of a:", options: ["Quarter", "Nickel", "Dime", "Brick"], correct: 2 }
];

export default function App() {
  const [currentModule, setCurrentModule] = useState('dashboard');
  const [progress, setProgress] = useState({ residential: false, commercial: false, exclusion: false, identification: false, quiz: false });
  const [selectedCommercial, setSelectedCommercial] = useState(COMMERCIAL_INDUSTRIES[0]);
  const [quizStep, setQuizStep] = useState(0);
  const [score, setScore] = useState(0);
  const [showResults, setShowResults] = useState(false);
  const [searchTerm, setSearchTerm] = useState('');

  const completeModule = (moduleId) => {
    setProgress(prev => ({ ...prev, [moduleId]: true }));
    setCurrentModule('dashboard');
  };

  const calculateProgressPercentage = () => {
    const total = Object.keys(progress).length;
    const completed = Object.values(progress).filter(v => v).length;
    return Math.round((completed / total) * 100);
  };

  const filteredPests = PEST_DATA.filter(pest => 
    pest.name.toLowerCase().includes(searchTerm.toLowerCase()) || 
    pest.category.toLowerCase().includes(searchTerm.toLowerCase())
  );

  const renderDashboard = () => (
    <div className="space-y-10 animate-in fade-in duration-700">
      <div className="bg-sky-50 rounded-[2.5rem] p-10 flex flex-col md:flex-row items-center justify-between gap-8 border border-sky-100 shadow-sm">
        <div className="space-y-4">
          <h1 className="text-4xl font-black tracking-tight text-gray-900">Training Dashboard</h1>
          <p className="text-gray-600 text-lg max-w-md">Complete all modules below to finalize your Pest Awareness training path.</p>
          <div className="flex items-center gap-4">
            <div className="flex-1 bg-gray-200 h-3 rounded-full overflow-hidden max-w-xs">
              <div className="bg-[#1A9AD6] h-full transition-all duration-700" style={{ width: `${calculateProgressPercentage()}%` }} />
            </div>
            <span className="font-black text-[#1A9AD6] text-sm tracking-wider">{calculateProgressPercentage()}% COMPLETE</span>
          </div>
        </div>
        <div className="bg-white p-6 rounded-3xl shadow-xl shadow-sky-900/5 flex items-center gap-6">
          <div className="text-center border-r pr-6">
            <p className="text-[10px] font-black text-gray-400 uppercase tracking-widest mb-1">Status</p>
            <p className="text-[#1A9AD6] font-bold">Active Track</p>
          </div>
          <div className="text-center">
            <p className="text-[10px] font-black text-gray-400 uppercase tracking-widest mb-1">Modules</p>
            <p className="text-gray-900 font-bold">{Object.values(progress).filter(v => v).length} / 5</p>
          </div>
        </div>
      </div>

      <div className="grid md:grid-cols-2 lg:grid-cols-3 gap-6">
        {[
          { id: 'residential', title: '01. Residential Hub', desc: 'Awareness for homeowners and household safety.', icon: <Home className="text-rose-500" />, status: progress.residential },
          { id: 'commercial', title: '02. Commercial Protocols', desc: 'Specialized cross-industry safety standards.', icon: <Building2 className="text-orange-500" />, status: progress.commercial },
          { id: 'exclusion', title: '03. Exclusion Science', desc: 'The engineering of physical pest barriers.', icon: <Construction className="text-sky-500" />, status: progress.exclusion },
          { id: 'identification', title: '04. Identification', desc: `Field signs of primary commercial threats.`, icon: <Search className="text-emerald-500" />, status: progress.identification },
          { id: 'quiz', title: '05. Knowledge Assessment', desc: 'Final knowledge verification and review.', icon: <ClipboardCheck className="text-indigo-500" />, status: progress.quiz }
        ].map((mod) => (
          <div 
            key={mod.id}
            onClick={() => setCurrentModule(mod.id)}
            className={`p-8 rounded-[2rem] border-2 transition-all cursor-pointer flex flex-col justify-between group shadow-sm hover:shadow-lg ${mod.status ? 'bg-gray-50 border-emerald-100' : 'bg-white border-gray-100 hover:border-[#1A9AD6]'}`}
          >
            <div className="space-y-4">
              <div className="bg-white p-3 rounded-2xl shadow-sm w-fit group-hover:scale-110 transition-transform">{mod.icon}</div>
              <div>
                <h3 className="font-black text-xl mb-1 tracking-tight">{mod.title}</h3>
                <p className="text-gray-500 text-xs leading-relaxed">{mod.desc}</p>
              </div>
            </div>
            <div className="mt-8 flex justify-between items-center">
               {mod.status ? <span className="text-emerald-600 font-black text-[10px] uppercase tracking-widest">Verified</span> : <span className="text-[#1A9AD6] font-black text-[10px] uppercase tracking-widest">Start Module</span>}
               {mod.status ? <CheckCircle className="text-emerald-500 w-5 h-5" /> : <ChevronRight className="text-gray-300 group-hover:text-[#1A9AD6] transition-colors" />}
            </div>
          </div>
        ))}
      </div>
    </div>
  );

  const renderResidentialModule = () => (
    <div className="space-y-8 animate-in slide-in-from-bottom-4 duration-500">
      <div className="flex items-center gap-4 text-[#1A9AD6] font-black uppercase tracking-widest text-[10px] mb-4">
        <button onClick={() => setCurrentModule('dashboard')} className="hover:underline">Dashboard</button>
        <span>/</span>
        <span>Residential Hub</span>
      </div>
      <div className="max-w-3xl">
        <h2 className="text-4xl font-black mb-4 tracking-tight">Home & Residential Safety</h2>
        <p className="text-gray-600 text-lg leading-relaxed">Protecting your living space starts with proactive daily habits and minor structural maintenance. This module covers the BIN standard for residential protection.</p>
      </div>
      
      <div className="bg-white p-10 rounded-[2.5rem] border-2 border-rose-50 shadow-sm">
        <div className="flex items-center gap-4 mb-8">
          <div className="bg-rose-100 p-4 rounded-2xl text-rose-500"><Home className="w-8 h-8" /></div>
          <h3 className="text-2xl font-black uppercase tracking-tight text-gray-900">Residential SOP</h3>
        </div>
        <div className="grid md:grid-cols-2 gap-6">
          {RESIDENTIAL_SOP.sops.map((sop, i) => (
            <div key={i} className="flex gap-4 p-5 bg-rose-50/30 rounded-2xl border border-rose-50">
              <CheckCircle2 className="text-rose-500 w-6 h-6 flex-shrink-0" />
              <p className="text-sm font-semibold text-gray-700">{sop}</p>
            </div>
          ))}
        </div>
      </div>

      <div className="bg-gray-900 text-white p-10 rounded-[2.5rem] flex flex-col md:flex-row gap-8 items-center">
        <div className="flex-1 space-y-4">
          <h4 className="text-xl font-black uppercase text-[#1A9AD6]">Pro Tip: The Pantry Audit</h4>
          <p className="text-gray-400 text-sm leading-relaxed">Pests like Indian Meal Moths and Flour Beetles often enter homes via grocery packaging. Inspect all cardboard boxes for tiny holes or webbing before placing them in your cupboard.</p>
        </div>
        <div className="bg-white/5 p-6 rounded-3xl border border-white/10"><Box className="w-12 h-12 text-[#1A9AD6]" /></div>
      </div>

      <button onClick={() => completeModule('residential')} className="w-full bg-[#1A9AD6] text-white py-5 rounded-2xl font-black uppercase tracking-widest shadow-xl shadow-sky-100 hover:scale-[1.01] transition-all">Complete Residential Module</button>
    </div>
  );

  const renderCommercialModule = () => (
    <div className="space-y-8 animate-in slide-in-from-bottom-4 duration-500">
      <div className="flex items-center gap-4 text-[#1A9AD6] font-black uppercase tracking-widest text-[10px] mb-4">
        <button onClick={() => setCurrentModule('dashboard')} className="hover:underline">Dashboard</button>
        <span>/</span>
        <span>Commercial Protocols</span>
      </div>
      <h2 className="text-4xl font-black mb-8 tracking-tight">Cross-Industry Standards</h2>
      <div className="grid sm:grid-cols-2 md:grid-cols-3 gap-4">
        {COMMERCIAL_INDUSTRIES.map(ind => (
          <button 
            key={ind.id} 
            onClick={() => setSelectedCommercial(ind)}
            className={`p-6 rounded-2xl border-2 transition-all text-left group ${selectedCommercial.id === ind.id ? 'border-[#1A9AD6] bg-sky-50' : 'bg-white border-gray-100 hover:border-[#1A9AD6]'}`}
          >
            <div className={`${ind.color} w-10 h-10 rounded-xl flex items-center justify-center text-white mb-4 shadow-md`}>{ind.icon}</div>
            <p className={`font-black uppercase text-[10px] tracking-wider ${selectedCommercial.id === ind.id ? 'text-[#1A9AD6]' : 'text-gray-500'}`}>{ind.name}</p>
          </button>
        ))}
      </div>
      
      <div className="bg-gray-900 text-white p-10 rounded-[2.5rem] mt-8 relative overflow-hidden">
        <div className="absolute top-0 right-0 p-8 opacity-10">{selectedCommercial.icon}</div>
        <div className="relative z-10">
          <h3 className="text-2xl font-black mb-8 uppercase tracking-tight">BIN {selectedCommercial.name} Professional SOP</h3>
          <div className="grid md:grid-cols-2 gap-6">
            {selectedCommercial.sops.map((sop, i) => (
              <p key={i} className="flex items-start gap-3 bg-white/5 p-5 rounded-2xl border border-white/10">
                <CheckCircle2 className="text-[#1A9AD6] flex-shrink-0 w-5 h-5" /> 
                <span className="text-sm font-medium tracking-tight leading-relaxed">{sop}</span>
              </p>
            ))}
          </div>
        </div>
      </div>
      <button onClick={() => completeModule('commercial')} className="w-full bg-[#1A9AD6] text-white py-5 rounded-2xl font-black uppercase tracking-widest shadow-xl shadow-sky-100 hover:scale-[1.01] transition-all">Finish Commercial Module</button>
    </div>
  );

  const renderExclusionModule = () => (
    <div className="space-y-10 animate-in slide-in-from-bottom-4 duration-500">
      <div className="flex items-center gap-4 text-[#1A9AD6] font-black uppercase tracking-widest text-[10px]">
        <button onClick={() => setCurrentModule('dashboard')} className="hover:underline">Dashboard</button>
        <span>/</span>
        <span>Exclusion Science</span>
      </div>
      <div className="grid md:grid-cols-3 gap-6">
        {EXCLUSION_TIPS.map((tip, i) => (
          <div key={i} className="bg-white p-8 rounded-3xl border-2 border-gray-50 shadow-sm flex flex-col justify-between">
            <div>
              <div className="bg-sky-50 w-10 h-10 rounded-xl flex items-center justify-center text-[#1A9AD6] mb-6">{tip.icon}</div>
              <h4 className="font-black text-xl mb-4 tracking-tight">{tip.title}</h4>
              <p className="text-gray-500 text-sm mb-6 leading-relaxed">{tip.desc}</p>
            </div>
            <div className="p-4 bg-gray-50 rounded-xl border-l-4 border-[#1A9AD6]">
              <p className="text-[10px] font-black uppercase text-gray-400 mb-1">BIN Standard Remedy</p>
              <p className="text-sm font-bold tracking-tight">{tip.remedy}</p>
            </div>
          </div>
        ))}
      </div>
      <button onClick={() => completeModule('exclusion')} className="w-full bg-[#1A9AD6] text-white py-5 rounded-2xl font-black uppercase tracking-widest shadow-xl shadow-sky-100">Finish Exclusion Module</button>
    </div>
  );

  const renderIdentificationModule = () => (
    <div className="space-y-8 animate-in slide-in-from-bottom-4 duration-500">
      <div className="flex items-center gap-4 text-[#1A9AD6] font-black uppercase tracking-widest text-[10px]">
        <button onClick={() => setCurrentModule('dashboard')} className="hover:underline">Dashboard</button>
        <span>/</span>
        <span>Identification Index</span>
      </div>
      
      <div className="flex flex-col md:flex-row md:items-center justify-between gap-6 bg-gray-50 p-8 rounded-[2.5rem]">
        <div className="space-y-1">
          <h2 className="text-3xl font-black tracking-tight uppercase">Pest Field Index</h2>
          <p className="text-gray-500 text-xs font-bold uppercase tracking-widest">Guide to {PEST_DATA.length} primary threats</p>
        </div>
        <div className="relative w-full md:w-80">
          <Search className="absolute left-4 top-1/2 -translate-y-1/2 text-gray-400 w-5 h-5" />
          <input 
            type="text" 
            placeholder="Search by name or category..." 
            value={searchTerm}
            onChange={(e) => setSearchTerm(e.target.value)}
            className="w-full pl-12 pr-6 py-4 border-2 border-white rounded-2xl text-sm font-semibold focus:outline-none focus:ring-4 focus:ring-[#1A9AD6]/10 focus:border-[#1A9AD6] bg-white transition-all shadow-sm" 
          />
        </div>
      </div>

      <div className="space-y-4">
        {filteredPests.length > 0 ? (
          filteredPests.map((pest, i) => (
            <div key={i} className="bg-white p-6 rounded-3xl border-2 border-gray-50 flex flex-col md:flex-row gap-6 items-center group hover:border-[#1A9AD6]/30 transition-all shadow-sm">
              <div className="bg-sky-50 p-5 rounded-2xl text-[#1A9AD6] group-hover:scale-110 transition-transform">
                <AlertTriangle className="w-6 h-6" />
              </div>
              <div className="flex-1 space-y-1">
                <div className="flex items-center gap-3">
                  <h4 className="text-lg font-black uppercas
