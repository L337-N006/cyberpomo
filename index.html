# <!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>NC Cyber Pomodoro & Tasks</title>
  
  <!-- Load Tailwind CSS -->
  <script src="https://cdn.tailwindcss.com"></script>
  <script>
    tailwind.config = {
      theme: {
        extend: {
          fontFamily: { mono: ['ui-monospace', 'SFMono-Regular', 'Menlo', 'Monaco', 'Consolas', '"Liberation Mono"', '"Courier New"', 'monospace'] }
        }
      }
    }
  </script>

  <!-- Load React & ReactDOM -->
  <script src="https://unpkg.com/react@18/umd/react.production.min.js" crossorigin></script>
  <script src="https://unpkg.com/react-dom@18/umd/react-dom.production.min.js" crossorigin></script>
  
  <!-- Load Babel to compile JSX in the browser -->
  <script src="https://unpkg.com/@babel/standalone/babel.min.js"></script>
  
  <!-- Load Google Identity Services SDK for direct client-side OAuth -->
  <script src="https://accounts.google.com/gsi/client" async defer></script>
  
  <style>
    /* Ensure the app fills the embed widget */
    body, html { margin: 0; padding: 0; height: 100%; width: 100%; background-color: #020617; }
    #root { height: 100%; overflow-y: auto; }
    
    /* Custom scrollbar for cyber aesthetic */
    ::-webkit-scrollbar { width: 6px; }
    ::-webkit-scrollbar-track { background: #020617; }
    ::-webkit-scrollbar-thumb { background: #1e293b; border-radius: 3px; }
    ::-webkit-scrollbar-thumb:hover { background: #334155; }
  </style>
</head>
<body>
  <div id="root"></div>

  <script type="text/babel">
    const { useState, useEffect, useRef } = React;

    // --- Safe LocalStorage Wrapper to prevent iframe block crashes ---
    const safeLocalStorage = {
      getItem: (key) => {
        try { return localStorage.getItem(key); } catch (e) { return null; }
      },
      setItem: (key, value) => {
        try { localStorage.setItem(key, value); } catch (e) {}
      },
      removeItem: (key) => {
        try { localStorage.removeItem(key); } catch (e) {}
      }
    };

    // --- Inlined SVG Icons ---
    const IconBase = ({ children, className }) => (
      <svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 24 24" fill="none" stroke="currentColor" strokeWidth="2" strokeLinecap="round" strokeLinejoin="round" className={className || "w-6 h-6"}>
        {children}
      </svg>
    );

    const Play = ({ className }) => <IconBase className={className}><polygon points="5 3 19 12 5 21 5 3" /></IconBase>;
    const Pause = ({ className }) => <IconBase className={className}><rect x="6" y="4" width="4" height="16" /><rect x="14" y="4" width="4" height="16" /></IconBase>;
    const RotateCcw = ({ className }) => <IconBase className={className}><polyline points="1 4 1 10 7 10" /><path d="M3.51 15a9 9 0 1 0 2.13-9.36L1 10" /></IconBase>;
    const Check = ({ className }) => <IconBase className={className}><polyline points="20 6 9 17 4 12" /></IconBase>;
    const Trash2 = ({ className }) => <IconBase className={className}><polyline points="3 6 5 6 21 6" /><path d="M19 6v14a2 2 0 0 1-2 2H7a2 2 0 0 1-2-2V6m3 0V4a2 2 0 0 1 2-2h4a2 2 0 0 1 2 2v2" /><line x1="10" y1="11" x2="10" y2="17" /><line x1="14" y1="11" x2="14" y2="17" /></IconBase>;
    const Plus = ({ className }) => <IconBase className={className}><line x1="12" y1="5" x2="12" y2="19" /><line x1="5" y1="12" x2="19" y2="12" /></IconBase>;
    const Music = ({ className }) => <IconBase className={className}><path d="M9 18V5l12-2v13" /><circle cx="6" cy="18" r="3" /><circle cx="18" cy="16" r="3" /></IconBase>;
    const ListTodo = ({ className }) => <IconBase className={className}><rect x="3" y="5" width="6" height="6" rx="1" /><path d="m3 17 2 2 4-4" /><path d="M13 6h8" /><path d="M13 12h8" /><path d="M13 18h8" /></IconBase>;
    const Shield = ({ className }) => <IconBase className={className}><path d="M12 22s8-4 8-10V5l-8-3-8 3v7c0 6 8 10 8 10z" /></IconBase>;
    const Terminal = ({ className }) => <IconBase className={className}><polyline points="4 17 10 11 4 5" /><line x1="12" y1="19" x2="20" y2="19" /></IconBase>;
    const ExternalLink = ({ className }) => <IconBase className={className}><path d="M18 13v6a2 2 0 0 1-2 2H5a2 2 0 0 1-2-2V8a2 2 0 0 1 2-2h6" /><polyline points="15 3 21 3 21 9" /><line x1="10" y1="14" x2="21" y2="3" /></IconBase>;
    const Radio = ({ className }) => <IconBase className={className}><circle cx="12" cy="12" r="2" /><path d="M4.9 19.1C1 15.2 1 8.8 4.9 4.9" /><path d="M7.8 16.2c-2.3-2.3-2.3-6.1 0-8.5" /><path d="M16.2 7.8c2.3 2.3 2.3 6.1 0 8.5" /><path d="M19.1 4.9C23 8.8 23 15.1 19.1 19" /></IconBase>;
    const RefreshCcw = ({ className }) => <IconBase className={className}><path d="M21.5 2v6h-6M21.34 15.57a10 10 0 1 1-.57-8.38l5.67-5.67" /></IconBase>;
    const Copy = ({ className }) => <IconBase className={className}><rect x="9" y="9" width="13" height="13" rx="2" ry="2" /><path d="M5 15H4a2 2 0 0 1-2-2V4a2 2 0 0 1 2-2h9a2 2 0 0 1 2 2v1" /></IconBase>;
    const Key = ({ className }) => <IconBase className={className}><path d="M21 2l-2 2m-7.61 7.61a5.5 5.5 0 1 1-7.778 7.778 5.5 5.5 0 0 1 7.777-7.777zm0 0L15.5 7.5m0 0l3 3L22 7l-3-3m-3.5 3.5L19 4" /></IconBase>;
    const AlertTriangle = ({ className }) => <IconBase className={className}><path d="M10.29 3.86L1.82 18a2 2 0 0 0 1.71 3h16.94a2 2 0 0 0 1.71-3L13.71 3.86a2 2 0 0 0-3.42 0z" /><line x1="12" y1="9" x2="12" y2="13" /><line x1="12" y1="17" x2="12.01" y2="17" /></IconBase>;

    // --- Main Application ---
    function App() {
      // --- State ---
      const WORK_TIME = 25 * 60;
      const BREAK_TIME = 5 * 60;

      const [timerState, setTimerState] = useState('WORK'); // WORK or BREAK
      const [timeLeft, setTimeLeft] = useState(WORK_TIME);
      const [isRunning, setIsRunning] = useState(false);
      const [sessionCount, setSessionCount] = useState(1);
      
      // Local Directives
      const [todos, setTodos] = useState([
        { id: 1, title: "Review CIPA compliance logs", done: false },
        { id: 2, title: "Block Roblox on Student VLAN", done: true },
        { id: 3, title: "Update firewall rules for lab 4", done: false }
      ]);
      const [newTodo, setNewTodo] = useState('');

      // Directive Tab Controller
      const [directiveMode, setDirectiveMode] = useState('LOCAL'); // 'LOCAL' or 'GOOGLE'

      // Real-time Google Tasks Integration State
      const [googleClientId, setGoogleClientId] = useState(safeLocalStorage.getItem('nc_cyber_pomo_gclientid') || '');
      const [googleAccessToken, setGoogleAccessToken] = useState('');
      const [gTaskLists, setGTaskLists] = useState([]);
      const [selectedGListId, setSelectedGListId] = useState('');
      const [gTasks, setGTasks] = useState([]);
      const [isLoadingGTasks, setIsLoadingGTasks] = useState(false);
      const [gTasksError, setGTasksError] = useState('');
      const [iframeOrigin, setIframeOrigin] = useState('');
      const [isCopied, setIsCopied] = useState(false);
      const [isForbiddenDomain, setIsForbiddenDomain] = useState(false);

      // Audio State
      const [audioMode, setAudioMode] = useState('DIRECT'); // 'YOUTUBE' or 'DIRECT'
      
      // YouTube State
      const [youtubeId, setYoutubeId] = useState(''); 
      const [inputUrl, setInputUrl] = useState('');

      // Direct Audio State
      const audioRef = useRef(null);
      const [isPlayingDirect, setIsPlayingDirect] = useState(false);
      const [directStreamUrl, setDirectStreamUrl] = useState('https://stream.nightride.fm/nightride.m4a');
      const [directStreamName, setDirectStreamName] = useState('Nightride FM (Synthwave)');

      // Fetch window origin & evaluate safety restrictions
      useEffect(() => {
        const origin = window.location.origin;
        setIframeOrigin(origin);
        
        // Detect if hosted on standard sandboxed Google Sites domains
        if (origin.includes('googleusercontent.com') || origin.includes('ggpht.com')) {
          setIsForbiddenDomain(true);
        }
      }, []);

      // --- Timer Logic ---
      useEffect(() => {
        let interval = null;
        if (isRunning && timeLeft > 0) {
          interval = setInterval(() => {
            setTimeLeft((prev) => prev - 1);
          }, 1000);
        } else if (isRunning && timeLeft <= 0) {
          if (timerState === 'WORK') {
            setTimerState('BREAK');
            setTimeLeft(BREAK_TIME);
          } else {
            setTimerState('WORK');
            setTimeLeft(WORK_TIME);
            setSessionCount((prev) => prev + 1);
          }
          setIsRunning(false);
        }
        return () => clearInterval(interval);
      }, [isRunning, timeLeft, timerState]);

      const toggleTimer = () => setIsRunning(!isRunning);
      
      const resetTimer = () => {
        setIsRunning(false);
        setTimeLeft(timerState === 'WORK' ? WORK_TIME : BREAK_TIME);
      };

      const formatTime = (seconds) => {
        const m = Math.floor(seconds / 60).toString().padStart(2, '0');
        const s = (seconds % 60).toString().padStart(2, '0');
        return `${m}:${s}`;
      };

      const getProgressWidth = () => {
        const total = timerState === 'WORK' ? WORK_TIME : BREAK_TIME;
        return `${((total - timeLeft) / total) * 100}%`;
      };

      // --- Todo Logic (Local) ---
      const handleAddTodo = (e) => {
        e.preventDefault();
        if (!newTodo.trim()) return;
        setTodos([{ id: Date.now(), title: newTodo, done: false }, ...todos]);
        setNewTodo('');
      };

      const toggleTodo = (id) => {
        setTodos(todos.map(t => t.id === id ? { ...t, done: !t.done } : t));
      };

      const deleteTodo = (id) => {
        setTodos(todos.filter(t => t.id !== id));
      };

      // --- Google Tasks Sync Engine ---
      const handleGoogleAuth = () => {
        setGTasksError('');
        if (!googleClientId.trim()) {
          setGTasksError("Client ID required. Please enter it in the console setup below.");
          return;
        }

        try {
          if (!window.google) {
            setGTasksError("Google API libraries are currently loading. Please retry in 3 seconds.");
            return;
          }

          // Initialize Implicit Grant client (perfect for browser-only sandboxes)
          const tokenClient = window.google.accounts.oauth2.initTokenClient({
            client_id: googleClientId.trim(),
            scope: 'https://www.googleapis.com/auth/tasks',
            callback: (tokenResponse) => {
              if (tokenResponse && tokenResponse.access_token) {
                setGoogleAccessToken(tokenResponse.access_token);
                safeLocalStorage.setItem('nc_cyber_pomo_gclientid', googleClientId.trim());
                fetchGoogleTaskLists(tokenResponse.access_token);
              } else {
                setGTasksError("Authentication failed: Access token missing.");
              }
            },
            error_callback: (err) => {
              setGTasksError("Auth handshake error: " + err.message);
            }
          });

          tokenClient.requestAccessToken({ prompt: 'consent' });
        } catch (err) {
          setGTasksError("Authorization runtime error: " + err.message);
        }
      };

      const fetchGoogleTaskLists = async (token) => {
        setIsLoadingGTasks(true);
        setGTasksError('');
        try {
          const res = await fetch('https://tasks.googleapis.com/tasks/v1/users/@me/lists', {
            headers: { Authorization: `Bearer ${token}` }
          });
          const data = await res.json();
          if (data.error) {
            setGTasksError(data.error.message);
          } else if (data.items && data.items.length > 0) {
            setGTaskLists(data.items);
            setSelectedGListId(data.items[0].id);
            fetchGoogleTasks(token, data.items[0].id);
          } else {
            setGTasksError("No task lists detected in this account.");
          }
        } catch (err) {
          setGTasksError("Task lists retrieval failed: " + err.message);
        } finally {
          setIsLoadingGTasks(false);
        }
      };

      const fetchGoogleTasks = async (token, listId) => {
        setIsLoadingGTasks(true);
        setGTasksError('');
        try {
          const res = await fetch(`https://tasks.googleapis.com/tasks/v1/lists/${listId}/tasks?showHidden=true&maxResults=100`, {
            headers: { Authorization: `Bearer ${token}` }
          });
          const data = await res.json();
          if (data.error) {
            setGTasksError(data.error.message);
          } else if (data.items) {
            const parsedTasks = data.items
              .filter(task => !task.deleted && task.title)
              .map(task => ({
                id: task.id,
                title: task.title,
                done: task.status === 'completed'
              }));
            setGTasks(parsedTasks);
          } else {
            setGTasks([]);
          }
        } catch (err) {
          setGTasksError("Tasks retrieval failed: " + err.message);
        } finally {
          setIsLoadingGTasks(false);
        }
      };

      const toggleGoogleTask = async (taskId, currentDoneState) => {
        // Optimistic State Update for ultra-responsive UI
        const nextDoneState = !currentDoneState;
        setGTasks(prev => prev.map(t => t.id === taskId ? { ...t, done: nextDoneState } : t));

        try {
          const res = await fetch(`https://tasks.googleapis.com/tasks/v1/lists/${selectedGListId}/tasks/${taskId}`, {
            method: 'PATCH',
            headers: {
              Authorization: `Bearer ${googleAccessToken}`,
              'Content-Type': 'application/json'
            },
            body: JSON.stringify({
              status: nextDoneState ? 'completed' : 'needsAction'
            })
          });
          const data = await res.json();
          if (data.error) {
            setGTasksError("Server sync error: " + data.error.message);
            // Revert state on fail
            setGTasks(prev => prev.map(t => t.id === taskId ? { ...t, done: currentDoneState } : t));
          }
        } catch (err) {
          setGTasksError("Failed to update status on Google server: " + err.message);
          setGTasks(prev => prev.map(t => t.id === taskId ? { ...t, done: currentDoneState } : t));
        }
      };

      const disconnectGoogle = () => {
        setGoogleAccessToken('');
        setGTasks([]);
        setGTaskLists([]);
        setSelectedGListId('');
      };

      const copyToClipboard = () => {
        try {
          const el = document.createElement('textarea');
          el.value = iframeOrigin;
          document.body.appendChild(el);
          el.select();
          document.execCommand('copy');
          document.body.removeChild(el);
          setIsCopied(true);
          setTimeout(() => setIsCopied(false), 2000);
        } catch (e) {
          setGTasksError("Clipboard copy blocked. Please copy the origin manually.");
        }
      };

      // Handle changing selected Google Task List
      const handleGListChange = (e) => {
        const listId = e.target.value;
        setSelectedGListId(listId);
        fetchGoogleTasks(googleAccessToken, listId);
      };

      // --- Music Logic ---
      const handleLoadVideo = (e) => {
        e.preventDefault();
        let vidId = inputUrl;
        const regExp = /^.*(youtu.be\/|v\/|u\/\w\/|embed\/|watch\?v=|&v=)([^#&?]*).*/;
        const match = inputUrl.match(regExp);
        if (match && match[2].length === 11) {
          vidId = match[2];
        }
        setYoutubeId(vidId);
        setInputUrl('');
      };

      const toggleDirectAudio = () => {
        if (audioRef.current) {
          if (isPlayingDirect) {
            audioRef.current.pause();
          } else {
            audioRef.current.play();
          }
          setIsPlayingDirect(!isPlayingDirect);
        }
      };

      const changeDirectStream = (url, name) => {
        setDirectStreamUrl(url);
        setDirectStreamName(name);
        setIsPlayingDirect(false);
        if (audioRef.current) {
          audioRef.current.pause();
          audioRef.current.load();
        }
      };

      return (
        <div className="min-h-screen bg-slate-950 text-cyan-50 font-mono p-4 md:p-8 flex flex-col items-center">
          
          {/* Header */}
          <div className="w-full max-w-5xl flex flex-wrap items-center justify-between mb-8 border-b border-cyan-800/50 pb-4 gap-4">
            <div className="flex items-center gap-3">
              <Shield className="text-cyan-400 w-8 h-8" />
              <h1 className="text-2xl font-bold tracking-wider text-transparent bg-clip-text bg-gradient-to-r from-cyan-400 to-blue-500">
                NC CYBER POMODORO
              </h1>
            </div>
            <div className="flex items-center gap-2 text-sm text-slate-400">
              <Terminal className="w-4 h-4" />
              <span>v2.2.0 // BYPASS_MODE</span>
            </div>
          </div>

          <div className="w-full max-w-5xl grid grid-cols-1 lg:grid-cols-2 gap-6 pb-12">
            
            {/* LEFT COLUMN: Pomodoro & Todos */}
            <div className="flex flex-col gap-6">
              
              {/* POMODORO WIDGET */}
              <div className="bg-slate-900 border border-cyan-800/50 rounded-xl overflow-hidden shadow-lg shadow-cyan-900/20">
                <div className="bg-slate-800/50 px-4 py-3 border-b border-cyan-800/50 flex justify-between items-center">
                  <span className="font-bold text-cyan-400 flex items-center gap-2">
                    <span className="w-2 h-2 rounded-full bg-cyan-400 animate-pulse"></span>
                    TIMER CONSOLE
                  </span>
                  <span className="text-xs text-slate-400 bg-slate-950 px-2 py-1 rounded">SESSION {sessionCount}</span>
                </div>
                
                <div className="p-6 flex flex-col items-center">
                  <h2 className={`text-sm font-bold tracking-[0.3em] mb-2 ${timerState === 'WORK' ? 'text-green-400' : 'text-blue-400'}`}>
                    {timerState} PHASE
                  </h2>
                  <div className="text-7xl font-light tracking-tight mb-8 font-sans">
                    {formatTime(timeLeft)}
                  </div>

                  {/* Cyber Progress Bar */}
                  <div className="w-full h-2 bg-slate-800 rounded-full mb-8 overflow-hidden">
                    <div 
                      className={`h-full transition-all duration-1000 ${timerState === 'WORK' ? 'bg-green-500 shadow-[0_0_10px_rgba(34,197,94,0.5)]' : 'bg-blue-500 shadow-[0_0_10px_rgba(59,130,246,0.5)]'}`}
                      style={{ width: getProgressWidth() }}
                    ></div>
                  </div>

                  {/* Controls */}
                  <div className="flex gap-4">
                    <button 
                      onClick={toggleTimer}
                      className={`flex items-center gap-2 px-6 py-3 rounded-lg font-bold transition-all ${
                        isRunning 
                          ? 'bg-amber-500/10 text-amber-400 border border-amber-500/50 hover:bg-amber-500/20' 
                          : 'bg-cyan-500/10 text-cyan-400 border border-cyan-500/50 hover:bg-cyan-500/20 shadow-[0_0_15px_rgba(6,182,212,0.15)] hover:shadow-[0_0_20px_rgba(6,182,212,0.3)]'
                      }`}
                    >
                      {isRunning ? <Pause className="w-5 h-5" /> : <Play className="w-5 h-5 ml-1" />}
                      {isRunning ? 'PAUSE' : 'START'}
                    </button>
                    <button 
                      onClick={resetTimer}
                      className="flex items-center gap-2 px-6 py-3 rounded-lg font-bold text-slate-400 bg-slate-800 hover:bg-slate-700 transition-colors border border-slate-700"
                    >
                      <RotateCcw className="w-5 h-5" />
                      RESET
                    </button>
                  </div>
                </div>
              </div>

              {/* DIRECTIVES CONTAINER */}
              <div className="bg-slate-900 border border-cyan-800/50 rounded-xl overflow-hidden shadow-lg flex-grow flex flex-col min-h-[400px]">
                
                {/* Mode Selector Tabs */}
                <div className="bg-slate-800/50 border-b border-cyan-800/50 flex">
                  <button 
                    onClick={() => setDirectiveMode('LOCAL')}
                    className={`flex-1 py-3 text-xs font-bold tracking-wider text-center border-r border-cyan-800/30 border-b-2 transition-all ${directiveMode === 'LOCAL' ? 'border-b-fuchsia-500 bg-slate-900 text-fuchsia-400' : 'border-b-transparent text-slate-400 hover:text-slate-300'}`}
                  >
                    LOCAL DIRECTIVES
                  </button>
                  <button 
                    onClick={() => setDirectiveMode('GOOGLE')}
                    className={`flex-1 py-3 text-xs font-bold tracking-wider text-center border-b-2 transition-all ${directiveMode === 'GOOGLE' ? 'border-b-cyan-500 bg-slate-900 text-cyan-400' : 'border-b-transparent text-slate-400 hover:text-slate-300'}`}
                  >
                    GOOGLE TASKS
                  </button>
                </div>
                
                {/* PANEL A: LOCAL DIRECTIVES */}
                {directiveMode === 'LOCAL' && (
                  <div className="p-4 flex-grow flex flex-col gap-4">
                    <form onSubmit={handleAddTodo} className="flex gap-2">
                      <input 
                        type="text" 
                        value={newTodo}
                        onChange={(e) => setNewTodo(e.target.value)}
                        placeholder="Enter new objective..."
                        className="flex-grow bg-slate-950 border border-slate-700 rounded-lg px-3 py-2 text-sm focus:outline-none focus:border-fuchsia-500 transition-colors text-white"
                      />
                      <button type="submit" className="bg-fuchsia-500/10 text-fuchsia-400 border border-fuchsia-500/50 p-2 rounded-lg hover:bg-fuchsia-500/20 transition-colors">
                        <Plus className="w-5 h-5" />
                      </button>
                    </form>

                    <div className="flex-grow overflow-y-auto space-y-2 pr-2" style={{ maxHeight: '300px' }}>
                      {todos.map(todo => (
                        <div 
                          key={todo.id} 
                          className={`group flex items-center justify-between p-3 rounded-lg border transition-all ${
                            todo.done 
                              ? 'bg-slate-950/50 border-slate-800/50 text-slate-500 line-through' 
                              : 'bg-slate-800/30 border-cyan-900/30 hover:border-cyan-500/50 text-cyan-50'
                          }`}
                        >
                          <button 
                            onClick={() => toggleTodo(todo.id)}
                            className={`flex items-center justify-center w-6 h-6 rounded mr-3 flex-shrink-0 border ${
                              todo.done ? 'bg-slate-800 border-slate-700 text-slate-500' : 'border-cyan-500 hover:bg-cyan-500/20 text-transparent'
                            }`}
                          >
                            {todo.done && <Check className="w-4 h-4" />}
                          </button>
                          <span className="flex-grow text-sm break-words">{todo.title}</span>
                          <button 
                            onClick={() => deleteTodo(todo.id)}
                            className="ml-2 text-slate-600 hover:text-red-400 opacity-0 group-hover:opacity-100 transition-opacity"
                          >
                            <Trash2 className="w-4 h-4" />
                          </button>
                        </div>
                      ))}
                    </div>
                  </div>
                )}

                {/* PANEL B: GOOGLE TASKS REAL-TIME SYNC */}
                {directiveMode === 'GOOGLE' && (
                  <div className="p-4 flex-grow flex flex-col gap-4">
                    
                    {/* Sandbox Security Warnings */}
                    {isForbiddenDomain && (
                      <div className="bg-red-950/40 border border-red-900/50 p-3 rounded-lg space-y-2 mb-2">
                        <div className="flex items-center gap-2 text-red-400 font-bold text-[10px] uppercase tracking-wider">
                          <AlertTriangle className="w-4 h-4 flex-shrink-0" />
                          <span>Google Sites Sandbox Limitation</span>
                        </div>
                        <p className="text-[10px] text-slate-300 leading-normal">
                          You are using Google Sites' <strong className="text-white">"Embed Code"</strong> widget. Google forbids whitelisting its sandboxed domain (<code className="bg-slate-950 px-1 rounded font-mono text-red-300">googleusercontent.com</code>) for security.
                        </p>
                        <div className="pt-1.5 border-t border-red-900/30 space-y-1">
                          <p className="text-[9px] text-slate-400 uppercase tracking-widest font-bold">Recommended Solutions:</p>
                          <ul className="list-disc pl-4 text-[9px] text-slate-300 space-y-1">
                            <li>
                              <strong className="text-cyan-400">Solution A (Easiest):</strong> Host this <code className="text-slate-300 font-mono">index.html</code> code on a free hosting option like GitHub Pages or Vercel, and use the Google Sites <strong className="text-white">"Embed URL"</strong> utility to load that clean address.
                            </li>
                            <li>
                              <strong className="text-cyan-400">Solution B (All-Google Native):</strong> Deploy this page inside your school domain as a Google Apps Script Web App. This utilizes standard Workspace authentication directly.
                            </li>
                          </ul>
                        </div>
                      </div>
                    )}

                    {googleAccessToken ? (
                      /* Authenticated View */
                      <div className="flex flex-col flex-grow gap-4">
                        <div className="flex justify-between items-center gap-2 border-b border-slate-800 pb-3">
                          {/* List Dropdown selector */}
                          <select 
                            value={selectedGListId}
                            onChange={handleGListChange}
                            className="bg-slate-950 border border-cyan-800/50 text-cyan-400 text-xs rounded px-3 py-1.5 focus:outline-none focus:border-cyan-500 flex-grow"
                          >
                            {gTaskLists.map(list => (
                              <option key={list.id} value={list.id}>{list.title}</option>
                            ))}
                          </select>

                          {/* Action Controls */}
                          <div className="flex gap-1">
                            <button 
                              onClick={() => fetchGoogleTasks(googleAccessToken, selectedGListId)} 
                              className="p-1.5 hover:bg-slate-800 text-cyan-400 rounded transition-colors"
                              title="Sync Feed"
                            >
                              <RefreshCcw className="w-4 h-4" />
                            </button>
                            <button 
                              onClick={disconnectGoogle} 
                              className="text-[10px] bg-red-950/40 hover:bg-red-950/80 border border-red-900 text-red-400 px-2 py-1.5 rounded transition-colors uppercase tracking-wider font-bold"
                            >
                              Disconnect
                            </button>
                          </div>
                        </div>

                        {/* Tasks Renderer */}
                        <div className="flex-grow overflow-y-auto space-y-2 pr-2" style={{ maxHeight: '250px' }}>
                          {isLoadingGTasks ? (
                            <div className="text-center py-12 text-xs text-cyan-400 animate-pulse uppercase tracking-wider">
                              Synchronizing Decrypted Feed...
                            </div>
                          ) : gTasks.length > 0 ? (
                            gTasks.map(task => (
                              <div 
                                key={task.id} 
                                className={`flex items-center p-3 rounded-lg border transition-all ${
                                  task.done 
                                    ? 'bg-slate-950/50 border-slate-800/50 text-slate-500 line-through' 
                                    : 'bg-slate-800/30 border-cyan-900/30 hover:border-cyan-500/50 text-cyan-50'
                                }`}
                              >
                                <button 
                                  onClick={() => toggleGoogleTask(task.id, task.done)}
                                  className={`flex items-center justify-center w-6 h-6 rounded mr-3 flex-shrink-0 border ${
                                    task.done ? 'bg-slate-800 border-slate-700 text-slate-500' : 'border-cyan-500 hover:bg-cyan-500/20 text-transparent'
                                  }`}
                                >
                                  {task.done && <Check className="w-4 h-4" />}
                                </button>
                                <span className="text-sm break-words">{task.title}</span>
                              </div>
                            ))
                          ) : (
                            <div className="text-center text-slate-500 text-xs py-8 italic">
                              No active tasks found in selected list.
                            </div>
                          )}
                        </div>
                      </div>
                    ) : (
                      /* Setup Console (Not Authenticated) */
                      <div className="flex flex-col gap-4 text-xs text-slate-300">
                        <div className="bg-slate-950 border border-cyan-950/60 p-3 rounded-lg flex gap-2 items-start">
                          <Terminal className="w-4 h-4 text-cyan-400 flex-shrink-0 mt-0.5" />
                          <p className="text-[11px] leading-relaxed text-slate-400">
                            Connect standard Google Tasks directly. Configure your Client ID below to trigger secure authentication.
                          </p>
                        </div>

                        {/* GCP Setup Instructions */}
                        <div className="border border-slate-800 bg-slate-900/40 p-3 rounded-lg space-y-3">
                          <h4 className="font-bold text-cyan-400 uppercase tracking-widest text-[10px] flex items-center gap-1">
                            <Key className="w-3.5 h-3.5" /> Configure Cloud Consent
                          </h4>
                          
                          <ol className="list-decimal pl-4 space-y-2 text-[10px] text-slate-400">
                            <li>Go to <a href="https://console.cloud.google.com" target="_blank" className="text-cyan-400 underline" rel="noopener noreferrer">Google Cloud Console</a>.</li>
                            <li>Enable the <strong className="text-slate-300">Google Tasks API</strong> on your project.</li>
                            <li>Under <strong className="text-slate-300">Credentials</strong>, create an <strong className="text-slate-300">OAuth Client ID</strong> for <strong className="text-slate-300">Web Application</strong>.</li>
                            <li className="break-all">
                              Add this specific sandbox origin under <strong>Authorized JavaScript Origins</strong>:
                              <div className="mt-1 flex items-center gap-1">
                                <span className="bg-slate-950 border border-slate-800 px-2 py-1 rounded text-cyan-300 font-mono text-[9px] truncate flex-grow">
                                  {iframeOrigin || 'Loading origin...'}
                                </span>
                                <button 
                                  onClick={copyToClipboard}
                                  className="p-1 bg-slate-800 hover:bg-slate-700 rounded transition-colors"
                                  title="Copy Frame Origin"
                                >
                                  {isCopied ? <Check className="w-3.5 h-3.5 text-green-400" /> : <Copy className="w-3.5 h-3.5 text-cyan-400" />}
                                </button>
                              </div>
                            </li>
                          </ol>
                        </div>

                        {/* Client ID input */}
                        <div className="flex flex-col gap-2">
                          <label className="text-slate-400 text-[10px] uppercase font-bold tracking-wider">GCP OAuth Web Client ID:</label>
                          <input 
                            type="text"
                            value={googleClientId}
                            onChange={(e) => setGoogleClientId(e.target.value)}
                            placeholder="xxxxxx-xxxxxxxx.apps.googleusercontent.com"
                            className="bg-slate-950 border border-slate-700 rounded px-3 py-2 text-xs text-cyan-300 focus:outline-none focus:border-cyan-500 font-mono"
                          />
                        </div>

                        {/* Sync Triggers */}
                        <button 
                          onClick={handleGoogleAuth}
                          className="w-full bg-cyan-500 text-slate-950 hover:bg-cyan-400 py-2.5 rounded font-bold uppercase tracking-widest text-[11px] transition-all shadow-[0_0_15px_rgba(6,182,212,0.15)] hover:shadow-[0_0_20px_rgba(6,182,212,0.3)]"
                        >
                          SYNC WITH GOOGLE
                        </button>
                      </div>
                    )}

                    {/* Display errors inside the console gracefully */}
                    {gTasksError && (
                      <div className="p-3 bg-red-950/20 border border-red-900/50 text-red-400 text-[10px] rounded break-words uppercase font-mono">
                        System Alarm: {gTasksError}
                      </div>
                    )}

                  </div>
                )}

              </div>

            </div>

            {/* RIGHT COLUMN: Audio Module */}
            <div className="bg-slate-900 border border-cyan-800/50 rounded-xl overflow-hidden shadow-lg flex flex-col min-h-[500px]">
              
              {/* Audio Header & Tabs */}
              <div className="bg-slate-800/50 border-b border-cyan-800/50 flex flex-wrap items-center justify-between">
                <div className="flex">
                  <button 
                    onClick={() => setAudioMode('DIRECT')}
                    className={`px-4 py-3 text-sm font-bold flex items-center gap-2 border-b-2 transition-colors ${audioMode === 'DIRECT' ? 'border-cyan-400 text-cyan-400 bg-slate-800' : 'border-transparent text-slate-500 hover:text-slate-300'}`}
                  >
                    <Radio className="w-4 h-4" />
                    RADIO STREAM
                  </button>
                  <button 
                    onClick={() => setAudioMode('YOUTUBE')}
                    className={`px-4 py-3 text-sm font-bold flex items-center gap-2 border-b-2 transition-colors ${audioMode === 'YOUTUBE' ? 'border-red-500 text-red-400 bg-slate-800' : 'border-transparent text-slate-500 hover:text-slate-300'}`}
                  >
                    <Music className="w-4 h-4" />
                    YOUTUBE
                  </button>
                </div>

                {audioMode === 'YOUTUBE' && youtubeId && (
                  <a 
                    href={`https://www.youtube.com/watch?v=${youtubeId}`}
                    target="_blank"
                    rel="noopener noreferrer"
                    className="flex items-center gap-1 text-[10px] bg-slate-800 hover:bg-slate-700 text-slate-300 px-3 py-1 mr-3 my-2 rounded transition-colors"
                  >
                    <ExternalLink className="w-3 h-3" />
                    POP-OUT
                  </a>
                )}
              </div>

              {/* MODE: DIRECT RADIO STREAM (NO IFRAME = NO ERRORS) */}
              {audioMode === 'DIRECT' && (
                <div className="flex-grow flex flex-col p-6 bg-black relative overflow-hidden">
                  <div className="absolute inset-0 opacity-20 pointer-events-none" style={{ backgroundImage: 'linear-gradient(0deg, transparent 24%, rgba(6, 182, 212, .3) 25%, rgba(6, 182, 212, .3) 26%, transparent 27%, transparent 74%, rgba(6, 182, 212, .3) 75%, rgba(6, 182, 212, .3) 76%, transparent 77%, transparent), linear-gradient(90deg, transparent 24%, rgba(6, 182, 212, .3) 25%, rgba(6, 182, 212, .3) 26%, transparent 27%, transparent 74%, rgba(6, 182, 212, .3) 75%, rgba(6, 182, 212, .3) 76%, transparent 77%, transparent)', backgroundSize: '30px 30px' }}></div>
                  
                  <div className="flex-grow flex flex-col items-center justify-center z-10 gap-6 text-center">
                    <div className={`w-24 h-24 rounded-full flex items-center justify-center border-4 ${isPlayingDirect ? 'border-cyan-400 shadow-[0_0_30px_rgba(6,182,212,0.5)]' : 'border-slate-700'} transition-all duration-500 bg-slate-900`}>
                      <Radio className={`w-10 h-10 ${isPlayingDirect ? 'text-cyan-400 animate-pulse' : 'text-slate-600'}`} />
                    </div>
                    
                    <div>
                      <h3 className="text-xl font-bold text-cyan-50 mb-2">{directStreamName}</h3>
                      <p className="text-sm text-cyan-400/70 tracking-widest uppercase">Direct Stream Encrypted Link</p>
                    </div>

                    <audio ref={audioRef} src={directStreamUrl} onEnded={() => setIsPlayingDirect(false)} />

                    <button 
                      onClick={toggleDirectAudio}
                      className={`mt-4 px-8 py-4 rounded-full font-bold tracking-wider transition-all flex items-center gap-3 ${
                        isPlayingDirect 
                          ? 'bg-slate-800 text-cyan-400 border border-cyan-500/50 hover:bg-slate-700' 
                          : 'bg-cyan-500 text-slate-950 hover:bg-cyan-400 hover:shadow-[0_0_20px_rgba(6,182,212,0.4)]'
                      }`}
                    >
                      {isPlayingDirect ? <Pause className="w-5 h-5" /> : <Play className="w-5 h-5 ml-1" />}
                      {isPlayingDirect ? 'PAUSE SIGNAL' : 'CONNECT FEED'}
                    </button>
                  </div>

                  <div className="z-10 mt-6 grid grid-cols-2 gap-2 text-xs">
                    <button 
                      onClick={() => changeDirectStream('https://stream.nightride.fm/nightride.m4a', 'Nightride FM (Synthwave)')}
                      className={`p-2 rounded border text-left transition-colors ${directStreamUrl.includes('nightride') ? 'bg-cyan-900/50 border-cyan-500 text-cyan-100' : 'bg-slate-900 border-slate-700 text-slate-400 hover:border-cyan-800'}`}
                    >
                      Nightride FM
                    </button>
                    <button 
                      onClick={() => changeDirectStream('https://stream.nightride.fm/chillsynth.m4a', 'Chillsynth FM (Chill)')}
                      className={`p-2 rounded border text-left transition-colors ${directStreamUrl.includes('chillsynth') ? 'bg-cyan-900/50 border-cyan-500 text-cyan-100' : 'bg-slate-900 border-slate-700 text-slate-400 hover:border-cyan-800'}`}
                    >
                      Chillsynth FM
                    </button>
                  </div>
                </div>
              )}

              {/* MODE: YOUTUBE IFRAME */}
              {audioMode === 'YOUTUBE' && (
                <div className="flex-grow flex flex-col relative bg-black">
                  <div className="p-4 bg-slate-950 border-b border-slate-800 z-10">
                    <form onSubmit={handleLoadVideo} className="flex gap-2 mb-3">
                      <input 
                        type="text" 
                        value={inputUrl}
                        onChange={(e) => setInputUrl(e.target.value)}
                        placeholder="Paste YouTube URL..."
                        className="flex-grow bg-slate-900 border border-slate-700 rounded-lg px-3 py-2 text-sm focus:outline-none focus:border-red-500 transition-colors text-white"
                      />
                      <button type="submit" className="bg-red-500/10 text-red-400 border border-red-500/50 px-4 py-2 rounded-lg hover:bg-red-500/20 transition-colors text-sm font-bold">
                        LOAD
                      </button>
                    </form>
                    
                    <div className="flex justify-between items-center text-xs">
                      <span className="text-slate-500">QUICK LINKS:</span>
                      <div className="flex gap-3">
                        <button onClick={() => setYoutubeId('jfKfPfyJRdk')} className="text-red-400 hover:text-red-300 underline underline-offset-2">Lofi Girl</button>
                        <button onClick={() => setYoutubeId('5yx6BWlEVcY')} className="text-red-400 hover:text-red-300 underline underline-offset-2">Chillhop</button>
                      </div>
                    </div>
                  </div>

                  <div className="flex-grow w-full relative">
                    {youtubeId ? (
                      <iframe
                        className="absolute top-0 left-0 w-full h-full"
                        src={`https://www.youtube-nocookie.com/embed/${youtubeId}?autoplay=1&mute=0&rel=0`}
                        title="YouTube video player"
                        frameBorder="0"
                        allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture"
                        allowFullScreen
                      ></iframe>
                    ) : (
                      <div className="w-full h-full flex flex-col items-center justify-center text-slate-500 gap-4 text-center border-2 border-dashed border-slate-800 rounded-lg bg-slate-950/50 p-4 m-4" style={{width: 'calc(100% - 2rem)', height: 'calc(100% - 2rem)', position: 'absolute'}}>
                        <Music className="w-12 h-12 text-slate-700" />
                        <div>
                          <p className="font-bold text-slate-400 mb-2">YOUTUBE MODULE</p>
                          <p className="text-xs text-slate-500">If YouTube blocks the player here, use the <strong className="text-cyan-400">RADIO STREAM</strong> tab above instead.</p>
                        </div>
                      </div>
                    )}
                  </div>
                </div>
              )}

            </div>

          </div>
        </div>
      );
    }

    const root = ReactDOM.createRoot(document.getElementById('root'));
    root.render(<App />);
  </script>
</body>
</html>
