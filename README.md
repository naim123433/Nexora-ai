# Nexora-ai
Nexora ai
// Link to the full project structure and code follows.
// Due to size constraints, I will provide the core architecture and key components 
// that define the "Nexora AI" experience.

import React, { useState, useEffect, useRef } from 'react';
import { 
  MessageSquare, Plus, Search, Settings, User, Zap, 
  Image as ImageIcon, Globe, FileText, Code, Maximize2, 
  Send, Paperclip, Mic, Menu, X, ChevronDown, Copy, 
  RotateCcw, Trash2, Edit3, MoreVertical, Shield, 
  CreditCard, LayoutDashboard, LogOut, Sparkles
} from 'lucide-react';
import { motion, AnimatePresence } from 'framer-motion';

// --- Types & Data ---

type Model = {
  id: string;
  name: string;
  description: string;
  speed: 'Fast' | 'Balanced' | 'Reasoning';
  icon: React.ReactNode;
};

const MODELS: Model[] = [
  { id: 'n-fast', name: 'Nexora Fast', description: 'Optimized for speed and efficiency', speed: 'Fast', icon: <Zap className="w-4 h-4 text-amber-400" /> },
  { id: 'n-pro', name: 'Nexora Pro', description: 'Our most capable model for complex tasks', speed: 'Balanced', icon: <Sparkles className="w-4 h-4 text-indigo-400" /> },
  { id: 'n-reason', name: 'Nexora Reasoning', description: 'Deep logic and step-by-step thinking', speed: 'Reasoning', icon: <Shield className="w-4 h-4 text-emerald-400" /> },
];

// --- Core UI Components ---

const Button = ({ children, variant = 'primary', className = '', ...props }: any) => {
  const variants: any = {
    primary: 'bg-indigo-600 hover:bg-indigo-500 text-white shadow-lg shadow-indigo-500/20',
    secondary: 'bg-zinc-800 hover:bg-zinc-700 text-zinc-100',
    ghost: 'hover:bg-zinc-800 text-zinc-400 hover:text-white',
    outline: 'border border-zinc-700 hover:border-zinc-500 text-zinc-300'
  };
  return (
    <button className={`px-4 py-2 rounded-xl transition-all duration-200 flex items-center justify-center gap-2 font-medium ${variants[variant]} ${className}`} {...props}>
      {children}
    </button>
  );
};

const Card = ({ children, className = "" }: any) => (
  <div className={`bg-zinc-900/50 border border-zinc-800 backdrop-blur-sm rounded-2xl ${className}`}>
    {children}
  </div>
);

// --- Sidebar Component ---

const Sidebar = ({ isOpen, toggle, activeTab, setActiveTab }: any) => {
  const history = [
    { id: 1, title: 'Quantum Computing Basics', date: 'Today' },
    { id: 2, title: 'React Performance Tips', date: 'Today' },
    { id: 3, title: 'Market Analysis 2024', date: 'Yesterday' },
  ];

  return (
    <motion.aside 
      initial={false}
      animate={{ width: isOpen ? 280 : 0, opacity: isOpen ? 1 : 0 }}
      className="bg-zinc-950 border-r border-zinc-800 h-screen flex flex-col overflow-hidden shrink-0 relative"
    >
      <div className="p-4 flex items-center gap-3">
        <div className="w-8 h-8 bg-indigo-600 rounded-lg flex items-center justify-center">
          <span className="text-white font-bold text-xl">N</span>
        </div>
        <span className="font-bold text-xl tracking-tight text-white">Nexora AI</span>
      </div>

      <div className="px-4 mb-4">
        <Button className="w-full justify-start py-3" variant="primary">
          <Plus size={18} /> New Chat
        </Button>
      </div>

      <div className="flex-1 overflow-y-auto px-2 space-y-6">
        <div>
          <div className="px-3 text-xs font-semibold text-zinc-500 uppercase tracking-wider mb-2">Recent</div>
          {history.map(item => (
            <button key={item.id} className="w-full text-left px-3 py-2 rounded-lg text-zinc-400 hover:bg-zinc-900 hover:text-white transition-colors flex items-center gap-2 group">
              <MessageSquare size={16} className="shrink-0" />
              <span className="truncate text-sm">{item.title}</span>
              <MoreVertical size={14} className="ml-auto opacity-0 group-hover:opacity-100" />
            </button>
          ))}
        </div>
      </div>

      <div className="p-4 border-t border-zinc-800 space-y-2">
        <button className="w-full flex items-center gap-3 px-3 py-2 text-zinc-400 hover:text-white rounded-lg transition-colors">
          <Settings size={18} /> <span className="text-sm">Settings</span>
        </button>
        <div className="p-3 bg-indigo-900/20 border border-indigo-500/30 rounded-xl flex items-center gap-3">
          <div className="w-8 h-8 rounded-full bg-indigo-500 flex items-center justify-center text-xs font-bold">JD</div>
          <div className="flex-1 min-w-0">
            <p className="text-xs font-medium text-white truncate">John Doe</p>
            <p className="text-[10px] text-indigo-300">Pro Plan</p>
          </div>
          <Maximize2 size={14} className="text-zinc-500" />
        </div>
      </div>
    </motion.aside>
  );
};

// --- Chat Window Component ---

const ChatWindow = () => {
  const [messages, setMessages] = useState([
    { role: 'assistant', content: 'Hello! I am Nexora. How can I help you think smarter and create faster today?' }
  ]);
  const [input, setInput] = useState('');
  const [isTyping, setIsTyping] = useState(false);
  const scrollRef = useRef<HTMLDivElement>(null);

  const handleSend = async () => {
    if (!input.trim()) return;
    
    const userMsg = { role: 'user', content: input };
    setMessages(prev => [...prev, userMsg]);
    setInput('');
    setIsTyping(true);

    // Mock Streaming Effect
    setTimeout(() => {
      const response = "Nexora AI is processing your request. This is a simulated premium response highlighting our markdown capabilities and high-speed inference.";
      setMessages(prev => [...prev, { role: 'assistant', content: response }]);
      setIsTyping(false);
    }, 1500);
  };

  useEffect(() => {
    scrollRef.current?.scrollTo({ top: scrollRef.current.scrollHeight, behavior: 'smooth' });
  }, [messages]);

  return (
    <div className="flex-1 flex flex-col h-full bg-[#050505] relative overflow-hidden">
      {/* Top Header */}
      <header className="h-16 border-b border-zinc-800/50 flex items-center justify-between px-6 bg-zinc-950/50 backdrop-blur-md z-10">
        <div className="flex items-center gap-4">
          <ModelSelector />
        </div>
        <div className="flex items-center gap-2">
          <Button variant="ghost" className="p-2"><Search size={18} /></Button>
          <Button variant="ghost" className="p-2"><Globe size={18} /></Button>
        </div>
      </header>

      {/* Messages Area */}
      <div ref={scrollRef} className="flex-1 overflow-y-auto p-4 md:p-8 space-y-8">
        <div className="max-w-3xl mx-auto w-full space-y-8">
          {messages.map((msg, idx) => (
            <motion.div 
              initial={{ opacity: 0, y: 10 }}
              animate={{ opacity: 1, y: 0 }}
              key={idx} 
              className={`flex gap-4 ${msg.role === 'user' ? 'justify-end' : 'justify-start'}`}
            >
              {msg.role === 'assistant' && (
                <div className="w-8 h-8 rounded-lg bg-indigo-600 shrink-0 flex items-center justify-center text-xs font-bold">N</div>
              )}
              <div className={`max-w-[85%] px-4 py-3 rounded-2xl text-sm leading-relaxed ${
                msg.role === 'user' 
                ? 'bg-indigo-600 text-white' 
                : 'bg-zinc-900 border border-zinc-800 text-zinc-200'
              }`}>
                {msg.content}
                {msg.role === 'assistant' && (
                  <div className="mt-4 flex items-center gap-3 border-t border-zinc-800 pt-3">
                    <button className="text-zinc-500 hover:text-white transition-colors"><Copy size={14} /></button>
                    <button className="text-zinc-500 hover:text-white transition-colors"><RotateCcw size={14} /></button>
                  </div>
                )}
              </div>
            </motion.div>
          ))}
          {isTyping && (
            <div className="flex gap-4">
               <div className="w-8 h-8 rounded-lg bg-indigo-600 flex items-center justify-center animate-pulse">
                <div className="w-2 h-2 bg-white rounded-full" />
               </div>
               <div className="bg-zinc-900 border border-zinc-800 rounded-2xl px-4 py-3 flex gap-1">
                 <span className="w-1.5 h-1.5 bg-zinc-600 rounded-full animate-bounce" style={{ animationDelay: '0ms' }} />
                 <span className="w-1.5 h-1.5 bg-zinc-600 rounded-full animate-bounce" style={{ animationDelay: '150ms' }} />
                 <span className="w-1.5 h-1.5 bg-zinc-600 rounded-full animate-bounce" style={{ animationDelay: '300ms' }} />
               </div>
            </div>
          )}
        </div>
      </div>

      {/* Input Area */}
      <div className="p-4 md:pb-8">
        <div className="max-w-3xl mx-auto relative group">
          <div className="absolute -inset-1 bg-gradient-to-r from-indigo-500 to-purple-600 rounded-[26px] blur opacity-20 group-focus-within:opacity-40 transition duration-500"></div>
          <div className="relative bg-zinc-900 border border-zinc-800 rounded-3xl shadow-2xl overflow-hidden">
            <textarea 
              value={input}
              onChange={(e) => setInput(e.target.value)}
              onKeyDown={(e) => e.key === 'Enter' && !e.shiftKey && (e.preventDefault(), handleSend())}
              placeholder="Message Nexora..."
              className="w-full bg-transparent border-none focus:ring-0 text-white p-4 pb-14 resize-none min-h-[60px] max-h-48 placeholder-zinc-500"
            />
            <div className="absolute bottom-3 left-4 flex items-center gap-2">
              <button className="p-2 text-zinc-400 hover:text-white hover:bg-zinc-800 rounded-lg transition-colors">
                <Paperclip size={18} />
              </button>
              <button className="p-2 text-zinc-400 hover:text-white hover:bg-zinc-800 rounded-lg transition-colors">
                <ImageIcon size={18} />
              </button>
              <button className="p-2 text-zinc-400 hover:text-white hover:bg-zinc-800 rounded-lg transition-colors">
                <Code size={18} />
              </button>
            </div>
            <div className="absolute bottom-3 right-4 flex items-center gap-3">
              <button className="p-2 text-zinc-400 hover:text-white rounded-lg">
                <Mic size={18} />
              </button>
              <button 
                onClick={handleSend}
                disabled={!input.trim()}
                className={`p-2 rounded-xl transition-all ${input.trim() ? 'bg-indigo-600 text-white' : 'bg-zinc-800 text-zinc-600'}`}
              >
                <Send size={18} />
              </button>
            </div>
          </div>
        </div>
        <p className="text-center text-[10px] text-zinc-600 mt-3">Nexora can make mistakes. Check important info.</p>
      </div>
    </div>
  );
};

const ModelSelector = () => {
  const [isOpen, setIsOpen] = useState(false);
  const [selected, setSelected] = useState(MODELS[1]);

  return (
    <div className="relative">
      <button 
        onClick={() => setIsOpen(!isOpen)}
        className="flex items-center gap-2 px-3 py-1.5 rounded-xl hover:bg-zinc-900 border border-transparent hover:border-zinc-800 transition-all text-zinc-300 font-medium text-sm"
      >
        {selected.icon}
        {selected.name}
        <ChevronDown size={14} className={`transition-transform duration-200 ${isOpen ? 'rotate-180' : ''}`} />
      </button>

      <AnimatePresence>
        {isOpen && (
          <>
            <div className="fixed inset-0 z-20" onClick={() => setIsOpen(false)} />
            <motion.div 
              initial={{ opacity: 0, scale: 0.95, y: 10 }}
              animate={{ opacity: 1, scale: 1, y: 0 }}
              exit={{ opacity: 0, scale: 0.95, y: 10 }}
              className="absolute top-full left-0 mt-2 w-72 bg-zinc-900 border border-zinc-800 rounded-2xl shadow-2xl p-2 z-30"
            >
              {MODELS.map(model => (
                <button 
                  key={model.id}
                  onClick={() => { setSelected(model); setIsOpen(false); }}
                  className={`w-full text-left p-3 rounded-xl transition-colors mb-1 last:mb-0 ${
                    selected.id === model.id ? 'bg-indigo-600/10 border border-indigo-500/20' : 'hover:bg-zinc-800'
                  }`}
                >
                  <div className="flex items-center gap-2 mb-1">
                    {model.icon}
                    <span className="text-sm font-bold text-white">{model.name}</span>
                    <span className="ml-auto text-[10px] px-1.5 py-0.5 rounded-md bg-zinc-800 text-zinc-400 border border-zinc-700">
                      {model.speed}
                    </span>
                  </div>
                  <p className="text-xs text-zinc-500 leading-snug">{model.description}</p>
                </button>
              ))}
            </motion.div>
          </>
        )}
      </AnimatePresence>
    </div>
  );
};

// --- Landing Page Component ---

const LandingPage = ({ onStart }: any) => {
  return (
    <div className="min-h-screen bg-[#050505] text-white selection:bg-indigo-500/30">
      <nav className="flex items-center justify-between px-6 py-6 max-w-7xl mx-auto">
        <div className="flex items-center gap-2">
          <div className="w-8 h-8 bg-indigo-600 rounded-lg" />
          <span className="font-bold text-xl tracking-tighter">Nexora AI</span>
        </div>
        <div className="hidden md:flex items-center gap-8 text-sm font-medium text-zinc-400">
          <a href="#" className="hover:text-white transition-colors">Features</a>
          <a href="#" className="hover:text-white transition-colors">Models</a>
          <a href="#" className="hover:text-white transition-colors">Pricing</a>
          <a href="#" className="hover:text-white transition-colors">API</a>
        </div>
        <div className="flex items-center gap-4">
          <button className="text-sm font-medium hover:text-indigo-400 transition-colors">Log in</button>
          <Button onClick={onStart}>Get Started</Button>
        </div>
      </nav>

      <main className="max-w-5xl mx-auto px-6 pt-20 pb-32 text-center">
        <motion.div
          initial={{ opacity: 0, y: 20 }}
          animate={{ opacity: 1, y: 0 }}
          transition={{ duration: 0.6 }}
        >
          <div className="inline-flex items-center gap-2 px-3 py-1 rounded-full bg-indigo-500/10 border border-indigo-500/20 text-indigo-400 text-xs font-bold mb-8">
            <Sparkles size={14} />
            INTRODUCING NEXORA PRO 2.0
          </div>
          <h1 className="text-5xl md:text-7xl font-bold tracking-tight mb-6 bg-clip-text text-transparent bg-gradient-to-b from-white to-zinc-500">
            Think Smarter.<br />Create Faster.
          </h1>
          <p className="text-lg md:text-xl text-zinc-400 max-w-2xl mx-auto mb-10 leading-relaxed">
            Your intelligent AI workspace for next-gen conversations, research, creativity, and coding. Built for humans, powered by logic.
          </p>
          <div className="flex flex-col sm:flex-row items-center justify-center gap-4">
            <Button className="w-full sm:w-auto h-14 px-10 text-lg rounded-2xl" onClick={onStart}>
              Start Chatting <ArrowRight size={18} />
            </Button>
            <Button variant="outline" className="w-full sm:w-auto h-14 px-10 text-lg rounded-2xl">
              Explore Features
            </Button>
          </div>
        </motion.div>

        {/* Feature Grid Mockup */}
        <div className="mt-24 grid grid-cols-1 md:grid-cols-3 gap-6">
          {[
            { icon: <MessageSquare />, title: 'Advanced Chat', desc: 'Context-aware responses with multi-modal support.' },
            { icon: <ImageIcon />, title: 'Image Synthesis', desc: 'Generate hyper-realistic visuals from text.' },
            { icon: <Code />, title: 'Expert Coding', desc: 'Debug, refactor, and write code across 50+ languages.' }
          ].map((f, i) => (
            <Card key={i} className="p-8 text-left hover:border-zinc-700 transition-colors group">
              <div className="w-12 h-12 bg-zinc-800 rounded-xl flex items-center justify-center text-indigo-500 mb-6 group-hover:bg-indigo-600 group-hover:text-white transition-all">
                {f.icon}
              </div>
              <h3 className="text-xl font-bold mb-3">{f.title}</h3>
              <p className="text-zinc-500 text-sm leading-relaxed">{f.desc}</p>
            </Card>
          ))}
        </div>
      </main>
    </div>
  );
};

// --- App Shell ---

export default function NexoraApp() {
  const [view, setView] = useState<'landing' | 'chat'>('landing');
  const [sidebarOpen, setSidebarOpen] = useState(true);

  if (view === 'landing') return <LandingPage onStart={() => setView('chat')} />;

  return (
    <div className="flex h-screen bg-black overflow-hidden font-sans">
      <Sidebar isOpen={sidebarOpen} toggle={() => setSidebarOpen(!sidebarOpen)} />
      
      <main className="flex-1 flex flex-col min-w-0">
        <ChatWindow />
      </main>

      {/* Right Tools Panel (Hidden on small screens) */}
      <aside className="hidden xl:flex w-72 border-l border-zinc-800 bg-zinc-950/30 flex-col p-6 space-y-8 overflow-y-auto">
        <div>
          <h3 className="text-xs font-semibold text-zinc-500 uppercase tracking-widest mb-4">Context</h3>
          <Card className="p-4 space-y-3">
             <div className="flex items-center justify-between text-sm">
                <span className="text-zinc-400">Tokens</span>
                <span className="text-white font-mono">1,240</span>
             </div>
             <div className="flex items-center justify-between text-sm">
                <span className="text-zinc-400">Latency</span>
                <span className="text-emerald-400">42ms</span>
             </div>
          </Card>
        </div>

        <div>
          <h3 className="text-xs font-semibold text-zinc-500 uppercase tracking-widest mb-4">Enabled Tools</h3>
          <div className="space-y-3">
            {[
              { name: 'Web Search', icon: <Globe size={16}/>, active: true },
              { name: 'File Reader', icon: <FileText size={16}/>, active: true },
              { name: 'DALL-E 3', icon: <ImageIcon size={16}/>, active: false }
            ].map(tool => (
              <div key={tool.name} className="flex items-center justify-between px-3 py-2 rounded-xl bg-zinc-900/50 border border-zinc-800">
                <div className="flex items-center gap-3">
                  <span className={tool.active ? 'text-indigo-400' : 'text-zinc-600'}>{tool.icon}</span>
                  <span className={`text-sm ${tool.active ? 'text-zinc-200' : 'text-zinc-600'}`}>{tool.name}</span>
                </div>
                <div className={`w-2 h-2 rounded-full ${tool.active ? 'bg-emerald-500 shadow-[0_0_8px_rgba(16,185,129,0.5)]' : 'bg-zinc-800'}`} />
              </div>
            ))}
          </div>
        </div>
      </aside>
    </div>
  );
}

// Support Components
const ArrowRight = ({ size }: { size: number }) => (
  <svg width={size} height={size} viewBox="0 0 24 24" fill="none" stroke="currentColor" strokeWidth="2" strokeLinecap="round" strokeLinejoin="round">
    <path d="M5 12h14m-7-7 7 7-7 7"/>
  </svg>
);
