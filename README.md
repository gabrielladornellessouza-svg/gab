<!DOCTYPE html>
<html lang="pt-BR" class="dark">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>CulturaFin — Rede Social Cultural & Gestão Financeira</title>
  <!-- Tailwind CSS -->
  <script src="https://cdn.tailwindcss.com"></script>
  <!-- Google Fonts: Inter -->
  <link rel="preconnect" href="https://fonts.googleapis.com" />
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin />
  <link href="https://fonts.googleapis.com/css2?family=Inter:wght@300;400;500;600;700;800&display=swap" rel="stylesheet" />
  <!-- Font Awesome Icons -->
  <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.5.1/css/all.min.css" />
  <!-- Chart.js -->
  <script src="https://cdn.jsdelivr.net/npm/chart.js"></script>

  <script>
    tailwind.config = {
      darkMode: 'class',
      theme: {
        extend: {
          fontFamily: {
            sans: ['Inter', 'sans-serif'],
          },
          colors: {
            darkbg: '#0B0E14',
            cardbg: '#131822',
            cardhover: '#1A2130',
            borderdark: '#232B3B',
            brand: {
              purple: '#8B5CF6',
              emerald: '#10B981',
              amber: '#F59E0B',
              rose: '#F43F5E',
            }
          }
        }
      }
    };
  </script>

  <style>
    body {
      background-color: #0B0E14;
      color: #F3F4F6;
      font-family: 'Inter', sans-serif;
    }
    ::-webkit-scrollbar {
      width: 6px;
      height: 6px;
    }
    ::-webkit-scrollbar-track {
      background: #0B0E14;
    }
    ::-webkit-scrollbar-thumb {
      background: #232B3B;
      border-radius: 9999px;
    }
    ::-webkit-scrollbar-thumb:hover {
      background: #374151;
    }
    .glass-nav {
      background: rgba(11, 14, 20, 0.85);
      backdrop-filter: blur(12px);
    }
  </style>
</head>
<body class="min-h-screen flex flex-col selection:bg-purple-500 selection:text-white">

  <!-- Toast Notification Container -->
  <div id="toast-container" class="fixed bottom-5 right-5 z-50 flex flex-col gap-2 pointer-events-none"></div>

  <!-- Top Navbar -->
  <header class="sticky top-0 z-40 glass-nav border-b border-borderdark">
    <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
      <div class="flex items-center justify-between h-16">
        <!-- Logo -->
        <div class="flex items-center gap-3 cursor-pointer" onclick="switchTab('feed')">
          <div class="w-10 h-10 rounded-xl bg-gradient-to-br from-purple-600 to-emerald-500 flex items-center justify-center shadow-lg shadow-purple-500/20">
            <i class="fa-solid fa-layer-group text-white text-lg"></i>
          </div>
          <div>
            <span class="font-extrabold text-xl tracking-tight bg-gradient-to-r from-white via-purple-200 to-emerald-300 bg-clip-text text-transparent">
              CulturaFin
            </span>
            <span class="hidden sm:inline-block ml-2 text-[11px] font-semibold uppercase tracking-wider px-2 py-0.5 rounded-full bg-purple-500/10 text-purple-400 border border-purple-500/20">
              Social & Finanças
            </span>
          </div>
        </div>

        <!-- Desktop Navigation Tabs -->
        <nav class="hidden md:flex items-center gap-1 bg-cardbg p-1 rounded-xl border border-borderdark">
          <button onclick="switchTab('feed')" id="nav-feed" class="tab-btn px-4 py-2 rounded-lg text-sm font-medium transition-all flex items-center gap-2 bg-purple-600 text-white shadow-sm">
            <i class="fa-solid fa-fire-flame-curved"></i> Feed Social
          </button>
          <button onclick="switchTab('explore')" id="nav-explore" class="tab-btn px-4 py-2 rounded-lg text-sm font-medium text-gray-400 hover:text-white transition-all flex items-center gap-2">
            <i class="fa-solid fa-compass"></i> Explorar & Avaliar
          </button>
          <button onclick="switchTab('lists')" id="nav-lists" class="tab-btn px-4 py-2 rounded-lg text-sm font-medium text-gray-400 hover:text-white transition-all flex items-center gap-2">
            <i class="fa-solid fa-bookmark"></i> Minhas Listas
          </button>
          <button onclick="switchTab('finance')" id="nav-finance" class="tab-btn px-4 py-2 rounded-lg text-sm font-medium text-gray-400 hover:text-white transition-all flex items-center gap-2">
            <i class="fa-solid fa-chart-pie text-emerald-400"></i> Gestão Financeira
          </button>
        </nav>

        <!-- User Quick Summary & Reset -->
        <div class="flex items-center gap-3">
          <div onclick="switchTab('finance')" class="cursor-pointer hidden sm:flex items-center gap-2 px-3 py-1.5 rounded-xl bg-emerald-500/10 border border-emerald-500/20 hover:bg-emerald-500/20 transition">
            <i class="fa-solid fa-wallet text-emerald-400 text-xs"></i>
            <span class="text-xs text-gray-300">Saldo:</span>
            <span id="header-balance" class="text-xs font-bold text-emerald-400">R$ 0,00</span>
          </div>
          <button onclick="resetDemoData()" title="Restaurar dados iniciais de demonstração" class="p-2.5 rounded-xl bg-cardbg border border-borderdark text-gray-400 hover:text-white hover:border-gray-600 transition">
            <i class="fa-solid fa-rotate-right text-sm"></i>
          </button>
          <div class="w-9 h-9 rounded-full bg-gradient-to-tr from-purple-500 to-pink-500 flex items-center justify-center font-bold text-sm text-white shadow">
            VC
          </div>
        </div>
      </div>

      <!-- Mobile Navigation Bar -->
      <div class="flex md:hidden items-center justify-between gap-1 py-2 overflow-x-auto border-t border-borderdark/60">
        <button onclick="switchTab('feed')" id="m-nav-feed" class="m-tab-btn flex-1 py-2 px-2 rounded-lg text-xs font-medium bg-purple-600 text-white whitespace-nowrap">
          <i class="fa-solid fa-fire-flame-curved mr-1"></i> Feed
        </button>
        <button onclick="switchTab('explore')" id="m-nav-explore" class="m-tab-btn flex-1 py-2 px-2 rounded-lg text-xs font-medium text-gray-400 whitespace-nowrap">
          <i class="fa-solid fa-compass mr-1"></i> API Busca
        </button>
        <button onclick="switchTab('lists')" id="m-nav-lists" class="m-tab-btn flex-1 py-2 px-2 rounded-lg text-xs font-medium text-gray-400 whitespace-nowrap">
          <i class="fa-solid fa-bookmark mr-1"></i> Listas
        </button>
        <button onclick="switchTab('finance')" id="m-nav-finance" class="m-tab-btn flex-1 py-2 px-2 rounded-lg text-xs font-medium text-gray-400 whitespace-nowrap">
          <i class="fa-solid fa-chart-pie mr-1 text-emerald-400"></i> Finanças
        </button>
      </div>
    </div>
  </header>

  <!-- Main Content Container -->
  <main class="flex-1 max-w-7xl w-full mx-auto px-4 sm:px-6 lg:px-8 py-6">

    <!-- =================================================================== -->
    <!-- TAB 1: FEED SOCIAL & ALGORITMO                                      -->
    <!-- =================================================================== -->
    <section id="tab-feed" class="tab-content grid grid-cols-1 lg:grid-cols-12 gap-6">
      
      <!-- Left/Main Column: Algorithmic Feed -->
      <div class="lg:col-span-8 space-y-6">
        
        <!-- Algorithmic Controls Banner -->
        <div class="bg-cardbg border border-borderdark rounded-2xl p-4 sm:p-5 flex flex-col sm:flex-row sm:items-center justify-between gap-4">
          <div>
            <h1 class="text-lg font-bold text-white flex items-center gap-2">
              <i class="fa-solid fa-sparkles text-purple-400"></i> Feed Cultural da Comunidade
            </h1>
            <p class="text-xs text-gray-400 mt-0.5">Avaliações de livros, filmes e jogos ordenadas pelo motor algorítmico.</p>
          </div>
          
          <!-- Algorithm Selector -->
          <div class="flex flex-col sm:items-end gap-1">
            <label for="feed-algorithm" class="text-[11px] uppercase tracking-wider font-semibold text-gray-400">
              Regra do Algoritmo:
            </label>
            <select id="feed-algorithm" onchange="renderFeed()" class="bg-darkbg border border-borderdark text-sm text-white rounded-xl px-3 py-2 focus:outline-none focus:border-purple-500 cursor-pointer">
              <option value="following_recent">Seguindo + Mais Recentes</option>
              <option value="following_trending">Seguindo + Mais Curtidos (Trending)</option>
              <option value="explore_all">Explorar Tudo (Relevância Global)</option>
            </select>
          </div>
        </div>

        <!-- Quick Create Review CTA -->
        <div class="bg-gradient-to-r from-purple-900/30 via-cardbg to-emerald-900/20 border border-purple-500/30 rounded-2xl p-4 flex flex-col sm:flex-row items-center justify-between gap-4">
          <div class="flex items-center gap-3">
            <div class="w-10 h-10 rounded-xl bg-purple-500/20 text-purple-400 flex items-center justify-center shrink-0">
              <i class="fa-solid fa-pen-nib"></i>
            </div>
            <div>
              <h3 class="text-sm font-semibold text-white">Terminou um livro, filme ou jogo hoje?</h3>
              <p class="text-xs text-gray-400">Busque a capa oficial via API ou publique sua nota e custo associado.</p>
            </div>
          </div>
          <div class="flex gap-2 w-full sm:w-auto">
            <button onclick="switchTab('explore')" class="flex-1 sm:flex-initial px-4 py-2 rounded-xl bg-purple-600 hover:bg-purple-500 text-white text-xs font-semibold transition shadow-lg shadow-purple-600/20">
              <i class="fa-solid fa-magnifying-glass mr-1"></i> Buscar na API
            </button>
            <button onclick="openReviewModal()" class="flex-1 sm:flex-initial px-4 py-2 rounded-xl bg-cardhover hover:bg-gray-700 text-white border border-borderdark text-xs font-semibold transition">
              + Review Manual
            </button>
          </div>
        </div>

        <!-- Feed Posts Container -->
        <div id="feed-posts-list" class="space-y-5">
          <!-- Rendered dynamically via JS -->
        </div>
      </div>

      <!-- Right Sidebar: Creators to Follow & Mini Finance Card -->
      <aside class="lg:col-span-4 space-y-6">
        
        <!-- Mini Financial Health Widget -->
        <div class="bg-cardbg border border-borderdark rounded-2xl p-5">
          <div class="flex items-center justify-between mb-3">
            <h2 class="text-sm font-bold text-white flex items-center gap-2">
              <i class="fa-solid fa-piggy-bank text-emerald-400"></i> Orçamento Cultural (Mês)
            </h2>
            <button onclick="switchTab('finance')" class="text-xs text-emerald-400 hover:underline font-medium">
              Ver dashboard →
            </button>
          </div>
          <div class="space-y-3">
            <div class="flex justify-between text-xs">
              <span class="text-gray-400">Gasto com Cultura & Lazer</span>
              <span id="sidebar-culture-spent" class="font-bold text-white">R$ 0,00</span>
            </div>
            <div class="w-full bg-darkbg rounded-full h-2.5 overflow-hidden border border-borderdark">
              <div id="sidebar-culture-bar" class="bg-gradient-to-r from-emerald-500 to-purple-500 h-2.5 rounded-full transition-all duration-500" style="width: 45%"></div>
            </div>
            <p id="sidebar-culture-tip" class="text-[11px] text-gray-400">
              Você está dentro da meta mensal de entretenimento!
            </p>
          </div>
        </div>

        <!-- Profiles to Follow Widget -->
        <div class="bg-cardbg border border-borderdark rounded-2xl p-5">
          <h2 class="text-sm font-bold text-white mb-1 flex items-center gap-2">
            <i class="fa-solid fa-user-plus text-purple-400"></i> Perfis Recomendados
          </h2>
          <p class="text-xs text-gray-400 mb-4">Siga críticos para priorizá-los no seu feed algorítmico.</p>
          <div id="suggested-users-list" class="space-y-3">
            <!-- Rendered dynamically -->
          </div>
        </div>

        <!-- Trending Lists Widget -->
        <div class="bg-cardbg border border-borderdark rounded-2xl p-5">
          <div class="flex items-center justify-between mb-3">
            <h2 class="text-sm font-bold text-white flex items-center gap-2">
              <i class="fa-solid fa-list-check text-amber-400"></i> Suas Listas Ativas
            </h2>
            <button onclick="switchTab('lists')" class="text-xs text-purple-400 hover:underline font-medium">
              Gerenciar
            </button>
          </div>
          <div id="sidebar-lists-preview" class="space-y-2">
            <!-- Rendered dynamically -->
          </div>
        </div>

      </aside>
    </section>

    <!-- =================================================================== -->
    <!-- TAB 2: EXPLORAR & AVALIAR (CONSUMO DE APIS EXTERNAS)                -->
    <!-- =================================================================== -->
    <section id="tab-explore" class="tab-content hidden space-y-6">
      <div class="bg-cardbg border border-borderdark rounded-2xl p-6">
        <div class="flex flex-col md:flex-row md:items-center justify-between gap-4 mb-6">
          <div>
            <h1 class="text-xl font-bold text-white flex items-center gap-2">
              <i class="fa-solid fa-cloud-arrow-down text-purple-400"></i> Catálogo Conectado via APIs Públicas
            </h1>
            <p class="text-xs text-gray-400 mt-1">
              Busque obras reais para puxar capas, autores/estúdios e sinopses automaticamente antes de avaliar ou salvar em listas.
            </p>
          </div>
          
          <button onclick="toggleApiConfig()" class="self-start md:self-auto px-3 py-2 rounded-xl bg-darkbg border border-borderdark text-xs text-gray-300 hover:text-white flex items-center gap-2 transition">
            <i class="fa-solid fa-key text-amber-400"></i> Chaves API Opcionais (TMDB / RAWG)
          </button>
        </div>

        <!-- Optional API Keys Panel -->
        <div id="api-keys-panel" class="hidden mb-6 p-4 rounded-xl bg-darkbg border border-borderdark space-y-3">
          <p class="text-xs text-gray-400">
            <strong class="text-white">Nota:</strong> As buscas de <strong>Livros (Google Books API)</strong> e <strong>Séries/Filmes (TVMaze API)</strong> já funcionam 100% gratuitamente sem chave. Caso possua chaves próprias do TMDB ou RAWG, insira abaixo:
          </p>
          <div class="grid grid-cols-1 sm:grid-cols-2 gap-3">
            <div>
              <label class="block text-[11px] text-gray-400 mb-1">TMDB API Key (Filmes)</label>
              <input type="text" id="tmdb-key-input" placeholder="Ex: a1b2c3d4e5..." class="w-full bg-cardbg border border-borderdark rounded-lg px-3 py-2 text-xs text-white focus:border-purple-500 focus:outline-none" />
            </div>
            <div>
              <label class="block text-[11px] text-gray-400 mb-1">RAWG API Key (Jogos)</label>
              <input type="text" id="rawg-key-input" placeholder="Ex: 9f8e7d6c5b..." class="w-full bg-cardbg border border-borderdark rounded-lg px-3 py-2 text-xs text-white focus:border-purple-500 focus:outline-none" />
            </div>
          </div>
          <div class="flex justify-end">
            <button type="button" onclick="saveApiKeys()" class="px-4 py-1.5 rounded-lg bg-emerald-600 hover:bg-emerald-500 text-white text-xs font-semibold transition">
              Salvar Chaves
            </button>
          </div>
        </div>

        <!-- Search Form -->
        <form onsubmit="handleApiSearch(event)" class="grid grid-cols-1 sm:grid-cols-12 gap-3">
          <div class="sm:col-span-3">
            <select id="api-category" class="w-full h-11 bg-darkbg border border-borderdark rounded-xl px-3 text-sm text-white focus:border-purple-500 focus:outline-none">
              <option value="books">📚 Livros (Google Books API)</option>
              <option value="movies">🎬 Filmes & Séries (TVMaze / TMDB)</option>
              <option value="games">🎮 Jogos (RAWG / Catálogo)</option>
            </select>
          </div>
          <div class="sm:col-span-7 relative">
            <input type="text" id="api-search-query" required placeholder="Digite o nome do livro, filme ou jogo (ex: Duna, The Witcher, Hábitos Atômicos)..." class="w-full h-11 bg-darkbg border border-borderdark rounded-xl pl-10 pr-4 text-sm text-white placeholder-gray-500 focus:border-purple-500 focus:outline-none" />
            <i class="fa-solid fa-magnifying-glass absolute left-3.5 top-3.5 text-gray-500"></i>
          </div>
          <div class="sm:col-span-2">
            <button type="submit" class="w-full h-11 bg-purple-600 hover:bg-purple-500 text-white font-semibold rounded-xl text-sm transition shadow-lg shadow-purple-600/20 flex items-center justify-center gap-2">
              <span>Buscar</span>
            </button>
          </div>
        </form>

        <!-- Quick Suggestion Chips -->
        <div class="flex flex-wrap items-center gap-2 mt-4">
          <span class="text-xs text-gray-500">Sugestões rápidas:</span>
          <button type="button" onclick="quickSearch('books', 'O Hobbit')" class="text-xs px-3 py-1 rounded-full bg-darkbg hover:bg-cardhover border border-borderdark text-gray-300 transition">📚 O Hobbit</button>
          <button type="button" onclick="quickSearch('books', 'Psicologia Financeira')" class="text-xs px-3 py-1 rounded-full bg-darkbg hover:bg-cardhover border border-borderdark text-gray-300 transition">📚 Psicologia Financeira</button>
          <button type="button" onclick="quickSearch('movies', 'The Last of Us')" class="text-xs px-3 py-1 rounded-full bg-darkbg hover:bg-cardhover border border-borderdark text-gray-300 transition">🎬 The Last of Us</button>
          <button type="button" onclick="quickSearch('movies', 'Severance')" class="text-xs px-3 py-1 rounded-full bg-darkbg hover:bg-cardhover border border-borderdark text-gray-300 transition">🎬 Severance</button>
          <button type="button" onclick="quickSearch('games', 'Elden Ring')" class="text-xs px-3 py-1 rounded-full bg-darkbg hover:bg-cardhover border border-borderdark text-gray-300 transition">🎮 Elden Ring</button>
        </div>
      </div>

      <!-- API Results Grid -->
      <div id="api-results-container">
        <div id="api-status-msg" class="text-center py-12 text-gray-400 text-sm">
          <i class="fa-solid fa-book-open-reader text-3xl text-purple-500/50 mb-3 block"></i>
          Pesquise acima para carregar capas e sinopses em tempo real das APIs públicas.
        </div>
        <div id="api-results-grid" class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-5">
          <!-- Cards populated dynamically -->
        </div>
      </div>
    </section>

    <!-- =================================================================== -->
    <!-- TAB 3: MINHAS LISTAS PERSONALIZADAS                                 -->
    <!-- =================================================================== -->
    <section id="tab-lists" class="tab-content hidden space-y-6">
      <div class="bg-cardbg border border-borderdark rounded-2xl p-6 flex flex-col sm:flex-row sm:items-center justify-between gap-4">
        <div>
          <h1 class="text-xl font-bold text-white flex items-center gap-2">
            <i class="fa-solid fa-bookmark text-amber-400"></i> Coleções & Listas Personalizadas
          </h1>
          <p class="text-xs text-gray-400 mt-1">Organize o que você quer ler, jogar ou assistir e acompanhe seu progresso.</p>
        </div>
        <form onsubmit="createCustomList(event)" class="flex gap-2">
          <input type="text" id="new-list-name" required placeholder="Nome da nova lista..." class="bg-darkbg border border-borderdark rounded-xl px-3 py-2 text-sm text-white focus:border-purple-500 focus:outline-none" />
          <button type="submit" class="px-4 py-2 rounded-xl bg-purple-600 hover:bg-purple-500 text-white text-sm font-semibold transition whitespace-nowrap">
            + Criar Lista
          </button>
        </form>
      </div>

      <div id="custom-lists-grid" class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-6">
        <!-- Lists rendered dynamically -->
      </div>
    </section>

    <!-- =================================================================== -->
    <!-- TAB 4: GESTÃO FINANCEIRA COM GRÁFICOS E METAS                       -->
    <!-- =================================================================== -->
    <section id="tab-finance" class="tab-content hidden space-y-6">
      
      <!-- Top Summary KPI Cards -->
      <div class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-4 gap-4">
        <div class="bg-cardbg border border-borderdark rounded-2xl p-5">
          <div class="flex items-center justify-between text-gray-400 text-xs font-medium mb-2">
            <span>Saldo Atual</span>
            <span class="w-8 h-8 rounded-lg bg-emerald-500/10 text-emerald-400 flex items-center justify-center"><i class="fa-solid fa-wallet"></i></span>
          </div>
          <div id="kpi-balance" class="text-2xl font-extrabold text-white">R$ 0,00</div>
          <p class="text-[11px] text-emerald-400 mt-1"><i class="fa-solid fa-arrow-trend-up"></i> Receitas - Despesas</p>
        </div>

        <div class="bg-cardbg border border-borderdark rounded-2xl p-5">
          <div class="flex items-center justify-between text-gray-400 text-xs font-medium mb-2">
            <span>Receitas Totais</span>
            <span class="w-8 h-8 rounded-lg bg-blue-500/10 text-blue-400 flex items-center justify-center"><i class="fa-solid fa-arrow-down"></i></span>
          </div>
          <div id="kpi-income" class="text-2xl font-extrabold text-blue-400">R$ 0,00</div>
          <p class="text-[11px] text-gray-400 mt-1">Entradas registradas no mês</p>
        </div>

        <div class="bg-cardbg border border-borderdark rounded-2xl p-5">
          <div class="flex items-center justify-between text-gray-400 text-xs font-medium mb-2">
            <span>Despesas Totais</span>
            <span class="w-8 h-8 rounded-lg bg-rose-500/10 text-rose-400 flex items-center justify-center"><i class="fa-solid fa-arrow-up"></i></span>
          </div>
          <div id="kpi-expense" class="text-2xl font-extrabold text-rose-400">R$ 0,00</div>
          <p class="text-[11px] text-gray-400 mt-1">Saídas totais acumuladas</p>
        </div>

        <div class="bg-cardbg border border-borderdark rounded-2xl p-5">
          <div class="flex items-center justify-between text-gray-400 text-xs font-medium mb-2">
            <span>Gastos Cultura & Lazer</span>
            <span class="w-8 h-8 rounded-lg bg-purple-500/10 text-purple-400 flex items-center justify-center"><i class="fa-solid fa-gamepad"></i></span>
          </div>
          <div id="kpi-culture" class="text-2xl font-extrabold text-purple-400">R$ 0,00</div>
          <p id="kpi-culture-pct" class="text-[11px] text-gray-400 mt-1">0% do total de despesas</p>
        </div>
      </div>

      <!-- Charts Section -->
      <div class="grid grid-cols-1 lg:grid-cols-12 gap-6">
        <div class="lg:col-span-7 bg-cardbg border border-borderdark rounded-2xl p-5">
          <div class="flex items-center justify-between mb-4">
            <div>
              <h2 class="text-base font-bold text-white">Fluxo de Caixa Mensal</h2>
              <p class="text-xs text-gray-400">Comparativo de Receitas vs. Despesas (Últimos 6 meses)</p>
            </div>
          </div>
          <div class="relative h-64 w-full">
            <canvas id="cashflowChart"></canvas>
          </div>
        </div>

        <div class="lg:col-span-5 bg-cardbg border border-borderdark rounded-2xl p-5">
          <div class="flex items-center justify-between mb-4">
            <div>
              <h2 class="text-base font-bold text-white">Distribuição por Categoria</h2>
              <p class="text-xs text-gray-400">Onde seu dinheiro está sendo investido</p>
            </div>
          </div>
          <div class="relative h-64 w-full flex items-center justify-center">
            <canvas id="categoryChart"></canvas>
          </div>
        </div>
      </div>

      <!-- Financial Goals & New Transaction Grid -->
      <div class="grid grid-cols-1 lg:grid-cols-12 gap-6">
        
        <!-- Financial Goals Section -->
        <div class="lg:col-span-6 bg-cardbg border border-borderdark rounded-2xl p-5 space-y-4">
          <div class="flex items-center justify-between">
            <div>
              <h2 class="text-base font-bold text-white flex items-center gap-2">
                <i class="fa-solid fa-bullseye text-emerald-400"></i> Metas Financeiras
              </h2>
              <p class="text-xs text-gray-400">Acompanhe reservas e orçamentos culturais</p>
            </div>
            <button type="button" onclick="toggleGoalForm()" class="px-3 py-1.5 rounded-xl bg-emerald-600 hover:bg-emerald-500 text-white text-xs font-semibold transition">
              + Nova Meta
            </button>
          </div>

          <form id="new-goal-form" onsubmit="addFinancialGoal(event)" class="hidden p-4 rounded-xl bg-darkbg border border-borderdark space-y-3">
            <div class="grid grid-cols-1 sm:grid-cols-2 gap-3">
              <div>
                <label class="block text-[11px] text-gray-400 mb-1">Título da Meta</label>
                <input type="text" id="goal-title" required placeholder="Ex: Reserva de Emergência / PS5" class="w-full bg-cardbg border border-borderdark rounded-lg px-3 py-2 text-xs text-white" />
              </div>
              <div>
                <label class="block text-[11px] text-gray-400 mb-1">Valor Alvo (R$)</label>
                <input type="number" id="goal-target" required min="1" step="0.01" placeholder="2500.00" class="w-full bg-cardbg border border-borderdark rounded-lg px-3 py-2 text-xs text-white" />
              </div>
            </div>
            <div class="grid grid-cols-1 sm:grid-cols-2 gap-3">
              <div>
                <label class="block text-[11px] text-gray-400 mb-1">Valor Já Guardado (R$)</label>
                <input type="number" id="goal-current" required min="0" step="0.01" placeholder="500.00" class="w-full bg-cardbg border border-borderdark rounded-lg px-3 py-2 text-xs text-white" />
              </div>
              <div class="flex items-end">
                <button type="submit" class="w-full py-2 rounded-lg bg-emerald-600 hover:bg-emerald-500 text-white text-xs font-semibold">
                  Salvar Meta
                </button>
              </div>
            </div>
          </form>

          <div id="financial-goals-list" class="space-y-4">
            <!-- Rendered dynamically -->
          </div>
        </div>

        <!-- Transactions & Quick Entry -->
        <div class="lg:col-span-6 bg-cardbg border border-borderdark rounded-2xl p-5 space-y-4">
          <div>
            <h2 class="text-base font-bold text-white flex items-center gap-2">
              <i class="fa-solid fa-receipt text-purple-400"></i> Lançamentos & Histórico
            </h2>
            <p class="text-xs text-gray-400">Registre receitas ou compras de livros, jogos e ingressos</p>
          </div>

          <form onsubmit="addTransaction(event)" class="p-4 rounded-xl bg-darkbg border border-borderdark space-y-3">
            <div class="grid grid-cols-1 sm:grid-cols-2 gap-3">
              <div>
                <label class="block text-[11px] text-gray-400 mb-1">Descrição</label>
                <input type="text" id="tx-desc" required placeholder="Ex: Livro Duna, Salário, Cinema..." class="w-full bg-cardbg border border-borderdark rounded-lg px-3 py-2 text-xs text-white" />
              </div>
              <div>
                <label class="block text-[11px] text-gray-400 mb-1">Valor (R$)</label>
                <input type="number" id="tx-amount" required min="0.01" step="0.01" placeholder="89.90" class="w-full bg-cardbg border border-borderdark rounded-lg px-3 py-2 text-xs text-white" />
              </div>
            </div>
            <div class="grid grid-cols-1 sm:grid-cols-3 gap-3">
              <div>
                <label class="block text-[11px] text-gray-400 mb-1">Tipo</label>
                <select id="tx-type" class="w-full bg-cardbg border border-borderdark rounded-lg px-2.5 py-2 text-xs text-white">
                  <option value="expense">Despesa (-)</option>
                  <option value="income">Receita (+)</option>
                </select>
              </div>
              <div>
                <label class="block text-[11px] text-gray-400 mb-1">Categoria</label>
                <select id="tx-category" class="w-full bg-cardbg border border-borderdark rounded-lg px-2.5 py-2 text-xs text-white">
                  <option value="Livros & Leitura">📚 Livros & Leitura</option>
                  <option value="Jogos & Assinaturas">🎮 Jogos & Assinaturas</option>
                  <option value="Filmes & Cinema">🎬 Filmes & Cinema</option>
                  <option value="Alimentação & Moradia">🏠 Essenciais</option>
                  <option value="Investimentos">📈 Investimentos</option>
                  <option value="Renda & Salário">💰 Renda & Salário</option>
                </select>
              </div>
              <div class="flex items-end">
                <button type="submit" class="w-full py-2 rounded-lg bg-purple-600 hover:bg-purple-500 text-white text-xs font-semibold transition">
                  + Lançar
                </button>
              </div>
            </div>
          </form>

          <div id="transactions-list" class="space-y-2 max-h-72 overflow-y-auto pr-1">
            <!-- Rendered dynamically -->
          </div>
        </div>
      </div>

    </section>

  </main>

  <!-- =================================================================== -->
  <!-- MODAL: CRIAR / PUBLICAR AVALIAÇÃO (REVIEW)                          -->
  <!-- =================================================================== -->
  <div id="review-modal" class="fixed inset-0 z-50 hidden bg-black/75 backdrop-blur-sm flex items-center justify-center p-4">
    <div class="bg-cardbg border border-borderdark rounded-2xl max-w-lg w-full p-6 shadow-2xl space-y-4">
      <div class="flex items-center justify-between border-b border-borderdark pb-3">
        <h3 class="text-lg font-bold text-white flex items-center gap-2">
          <i class="fa-solid fa-star text-amber-400"></i> Publicar Avaliação
        </h3>
        <button type="button" onclick="closeReviewModal()" class="text-gray-400 hover:text-white">
          <i class="fa-solid fa-xmark text-lg"></i>
        </button>
      </div>

      <form onsubmit="submitReview(event)" class="space-y-4">
        <div class="flex gap-4">
          <img id="modal-cover-preview" src="capa1.jpeg" onerror="this.onerror=null;this.src='capa1.jpeg'" alt="Capa" class="w-20 h-28 object-cover rounded-xl border border-borderdark shrink-0" />
          <div class="flex-1 space-y-2">
            <div>
              <label class="block text-xs text-gray-400 mb-1">Título da Obra</label>
              <input type="text" id="rev-title" required class="w-full bg-darkbg border border-borderdark rounded-lg px-3 py-1.5 text-sm text-white" />
            </div>
            <div class="grid grid-cols-2 gap-2">
              <div>
                <label class="block text-xs text-gray-400 mb-1">Categoria</label>
                <select id="rev-media-type" onchange="syncModalDefaultCover()" class="w-full bg-darkbg border border-borderdark rounded-lg px-2.5 py-1.5 text-xs text-white">
                  <option value="book">📚 Livro</option>
                  <option value="movie">🎬 Filme / Série</option>
                  <option value="game">🎮 Jogo</option>
                </select>
              </div>
              <div>
                <label class="block text-xs text-gray-400 mb-1">Nota (1 a 5)</label>
                <select id="rev-rating" class="w-full bg-darkbg border border-borderdark rounded-lg px-2.5 py-1.5 text-xs text-white">
                  <option value="5">⭐⭐⭐⭐⭐ (5.0)</option>
                  <option value="4.5">⭐⭐⭐⭐✨ (4.5)</option>
                  <option value="4">⭐⭐⭐⭐ (4.0)</option>
                  <option value="3">⭐⭐⭐ (3.0)</option>
                  <option value="2">⭐⭐ (2.0)</option>
                  <option value="1">⭐ (1.0)</option>
                </select>
              </div>
            </div>
          </div>
        </div>

        <div>
          <label class="block text-xs text-gray-400 mb-1">Sua Crítica / Comentário</label>
          <textarea id="rev-comment" rows="3" required placeholder="O que achou da história, trilha sonora ou jogabilidade?" class="w-full bg-darkbg border border-borderdark rounded-lg p-3 text-sm text-white focus:border-purple-500 focus:outline-none"></textarea>
        </div>

        <!-- Optional Financial Integration -->
        <div class="p-3 rounded-xl bg-emerald-500/10 border border-emerald-500/20 space-y-2">
          <label class="flex items-center gap-2 text-xs font-medium text-emerald-300 cursor-pointer">
            <input type="checkbox" id="rev-log-expense" class="rounded accent-emerald-500" />
            <span>Registrar gasto financeiro associado a esta obra</span>
          </label>
          <div id="rev-expense-box" class="hidden pt-1">
            <input type="number" id="rev-expense-amount" step="0.01" min="0" placeholder="Valor pago em R$ (ex: 59.90)" class="w-full bg-darkbg border border-borderdark rounded-lg px-3 py-1.5 text-xs text-white" />
          </div>
        </div>

        <input type="hidden" id="rev-cover-url" value="capa1.jpeg" />

        <div class="flex justify-end gap-2 pt-2">
          <button type="button" onclick="closeReviewModal()" class="px-4 py-2 rounded-xl bg-darkbg text-gray-400 hover:text-white text-xs font-semibold">
            Cancelar
          </button>
          <button type="submit" class="px-5 py-2 rounded-xl bg-purple-600 hover:bg-purple-500 text-white text-xs font-semibold shadow-lg shadow-purple-600/20">
            Publicar no Feed
          </button>
        </div>
      </form>
    </div>
  </div>

  <!-- =================================================================== -->
  <!-- MODAL: ADICIONAR ITEM À LISTA                                       -->
  <!-- =================================================================== -->
  <div id="list-picker-modal" class="fixed inset-0 z-50 hidden bg-black/75 backdrop-blur-sm flex items-center justify-center p-4">
    <div class="bg-cardbg border border-borderdark rounded-2xl max-w-sm w-full p-5 shadow-2xl space-y-4">
      <div class="flex items-center justify-between border-b border-borderdark pb-2">
        <h3 class="text-sm font-bold text-white">Salvar em Lista</h3>
        <button type="button" onclick="closeListPicker()" class="text-gray-400 hover:text-white">
          <i class="fa-solid fa-xmark"></i>
        </button>
      </div>
      <p id="picker-item-title" class="text-xs text-purple-400 font-semibold truncate"></p>
      <div id="picker-lists-buttons" class="space-y-2 max-h-60 overflow-y-auto">
        <!-- Populated dynamically -->
      </div>
    </div>
  </div>

  <!-- =================================================================== -->
  <!-- JAVASCRIPT LOGIC                                                    -->
  <!-- =================================================================== -->
  <script>
    const STORAGE_KEY = 'culturafin_state_v2';
    const DEFAULT_COVERS = { book: 'capa1.jpeg', movie: 'capa2.jpeg', game: 'capa3.jpeg' };

    const defaultState = {
      users: [
        { id: 'u1', name: 'Marina Lemos', handle: '@marinaleituras', avatar: 'ML', bio: 'Ficção científica & fantasia', following: true },
        { id: 'u2', name: 'Lucas Ferreira', handle: '@lucascine', avatar: 'LF', bio: 'Crítico de cinema e séries', following: true },
        { id: 'u3', name: 'Beatriz Costa', handle: '@biagamer', avatar: 'BC', bio: 'RPGs, indies e finanças nerd', following: false },
        { id: 'u4', name: 'Rafael Mendes', handle: '@rafainvest', avatar: 'RM', bio: 'Livros de economia e negócios', following: false }
      ],
      posts: [
        {
          id: 'p1',
          userId: 'u1',
          title: 'Duna: Messias de Duna',
          mediaType: 'book',
          rating: 5,
          cover: 'capa1.jpeg',
          comment: 'Uma continuação brilhante que desconstrói a jornada do herói. Leitura obrigatória antes de ver os próximos filmes.',
          likes: 34,
          liked: false,
          timestamp: Date.now() - 3600000 * 2,
          cost: 54.90
        },
        {
          id: 'p2',
          userId: 'u2',
          title: 'Ruptura (Severance) - T2',
          mediaType: 'movie',
          rating: 5,
          cover: 'capa2.jpeg',
          comment: 'Direção de arte impecável e tensão psicológica do início ao fim. Cada episódio deixa dezenas de teorias na cabeça.',
          likes: 58,
          liked: true,
          timestamp: Date.now() - 3600000 * 8,
          cost: 39.90
        },
        {
          id: 'p3',
          userId: 'u3',
          title: 'Elden Ring: Shadow of the Erdtree',
          mediaType: 'game',
          rating: 4.5,
          cover: 'capa3.jpeg',
          comment: 'Exploração vertical absurda e chefes memoráveis. Valeu cada centavo investido nas férias.',
          likes: 89,
          liked: false,
          timestamp: Date.now() - 3600000 * 20,
          cost: 199.90
        }
      ],
      lists: [
        {
          id: 'l1',
          name: 'Para Ler em 2026',
          items: [
            { id: 'i1', title: 'O Problema dos Três Corpos', mediaType: 'book', cover: 'capa1.jpeg', done: true },
            { id: 'i2', title: 'A Psicologia Financeira', mediaType: 'book', cover: 'capa2.jpeg', done: false }
          ]
        },
        {
          id: 'l2',
          name: 'Filmes & Jogos do Fim de Semana',
          items: [
            { id: 'i3', title: 'Baldur’s Gate 3', mediaType: 'game', cover: 'capa3.jpeg', done: false }
          ]
        }
      ],
      transactions: [
        { id: 't1', desc: 'Salário Mensal', amount: 4800.00, type: 'income', category: 'Renda & Salário', date: '2026-12-01' },
        { id: 't2', desc: 'Aluguel e Contas Fixas', amount: 1850.00, type: 'expense', category: 'Alimentação & Moradia', date: '2026-12-02' },
        { id: 't3', desc: 'Box Duna (Edição Especial)', amount: 149.90, type: 'expense', category: 'Livros & Leitura', date: '2026-12-02' },
        { id: 't4', desc: 'Assinatura Streaming + GamePass', amount: 79.80, type: 'expense', category: 'Jogos & Assinaturas', date: '2026-12-03' },
        { id: 't5', desc: 'Ingressos Cinema IMAX', amount: 68.00, type: 'expense', category: 'Filmes & Cinema', date: '2026-12-03' }
      ],
      goals: [
        { id: 'g1', title: 'Reserva de Emergência', current: 3200, target: 6000 },
        { id: 'g2', title: 'Orçamento Bienal do Livro & Jogos', current: 350, target: 500 }
      ],
      apiKeys: {
        tmdb: '',
        rawg: ''
      }
    };

    function loadInitialState() {
      try {
        const raw = localStorage.getItem(STORAGE_KEY);
        if (!raw) return structuredClone(defaultState);
        const parsed = JSON.parse(raw);
        if (!parsed || !Array.isArray(parsed.posts) || !Array.isArray(parsed.transactions)) {
          return structuredClone(defaultState);
        }
        return parsed;
      } catch (e) {
        return structuredClone(defaultState);
      }
    }

    let state = loadInitialState();
    let pendingListItem = null;
    let lastApiResults = [];
    let cashflowChartInstance = null;
    let categoryChartInstance = null;
    let modalCustomCoverLocked = false;

    function saveState() {
      localStorage.setItem(STORAGE_KEY, JSON.stringify(state));
    }

    function resetDemoData() {
      state = structuredClone(defaultState);
      saveState();
      renderAll();
      showToast('Dados de demonstração restaurados!', 'success');
    }

    function formatBRL(val) {
      return Number(val || 0).toLocaleString('pt-BR', { style: 'currency', currency: 'BRL' });
    }

    function escapeHTML(str) {
      return String(str || '')
        .replace(/&/g, '&amp;')
        .replace(/</g, '&lt;')
        .replace(/>/g, '&gt;')
        .replace(/"/g, '&quot;')
        .replace(/'/g, '&#39;');
    }

    function showToast(msg, type = 'info') {
      const container = document.getElementById('toast-container');
      const el = document.createElement('div');
      const colors = {
        success: 'bg-emerald-600 border-emerald-400 text-white',
        error: 'bg-rose-600 border-rose-400 text-white',
        info: 'bg-purple-600 border-purple-400 text-white'
      };
      el.className = `px-4 py-2.5 rounded-xl border shadow-xl text-xs font-semibold flex items-center gap-2 transition-all duration-300 ${colors[type] || colors.info}`;
      el.innerHTML = `<i class="fa-solid fa-circle-info"></i> <span>${escapeHTML(msg)}</span>`;
      container.appendChild(el);
      setTimeout(() => {
        el.style.opacity = '0';
        setTimeout(() => el.remove(), 300);
      }, 3000);
    }

    // =========================================================================
    // NAVEGAÇÃO ENTRE ABAS
    // =========================================================================
    function switchTab(tabName) {
      document.querySelectorAll('.tab-content').forEach(sec => sec.classList.add('hidden'));
      const targetTab = document.getElementById(`tab-${tabName}`);
      if (targetTab) targetTab.classList.remove('hidden');

      document.querySelectorAll('.tab-btn').forEach(btn => {
        btn.classList.remove('bg-purple-600', 'text-white', 'shadow-sm');
        btn.classList.add('text-gray-400');
      });
      const activeDesktop = document.getElementById(`nav-${tabName}`);
      if (activeDesktop) {
        activeDesktop.classList.add('bg-purple-600', 'text-white', 'shadow-sm');
        activeDesktop.classList.remove('text-gray-400');
      }

      document.querySelectorAll('.m-tab-btn').forEach(btn => {
        btn.classList.remove('bg-purple-600', 'text-white');
        btn.classList.add('text-gray-400');
      });
      const activeMobile = document.getElementById(`m-nav-${tabName}`);
      if (activeMobile) {
        activeMobile.classList.add('bg-purple-600', 'text-white');
        activeMobile.classList.remove('text-gray-400');
      }

      if (tabName === 'finance') {
        renderFinance();
      }
    }

    // =========================================================================
    // FEED SOCIAL & ALGORITMO
    // =========================================================================
    function getMediaBadge(type) {
      if (type === 'book') return '<span class="px-2 py-0.5 rounded-md text-[10px] font-bold bg-amber-500/10 text-amber-400 border border-amber-500/20">📚 Livro</span>';
      if (type === 'movie') return '<span class="px-2 py-0.5 rounded-md text-[10px] font-bold bg-blue-500/10 text-blue-400 border border-blue-500/20">🎬 Filme/Série</span>';
      return '<span class="px-2 py-0.5 rounded-md text-[10px] font-bold bg-purple-500/10 text-purple-400 border border-purple-500/20">🎮 Jogo</span>';
    }

    function renderFeed() {
      const algo = document.getElementById('feed-algorithm').value;
      const container = document.getElementById('feed-posts-list');
      let posts = [...state.posts];

      if (algo === 'following_recent') {
        posts = posts.filter(p => p.userId === 'me' || state.users.find(u => u.id === p.userId)?.following);
        posts.sort((a, b) => b.timestamp - a.timestamp);
      } else if (algo === 'following_trending') {
        posts = posts.filter(p => p.userId === 'me' || state.users.find(u => u.id === p.userId)?.following);
        posts.sort((a, b) => b.likes - a.likes);
      } else {
        posts.sort((a, b) => (b.likes * 2 + b.rating * 5) - (a.likes * 2 + a.rating * 5));
      }

      if (posts.length === 0) {
        container.innerHTML = `<div class="bg-cardbg border border-borderdark rounded-2xl p-8 text-center text-sm text-gray-400">Nenhuma publicação encontrada neste filtro. Siga mais perfis ou mude para "Explorar Tudo".</div>`;
        return;
      }

      container.innerHTML = posts.map(post => {
        const author = post.userId === 'me'
          ? { name: 'Você', handle: '@voce', avatar: 'VC' }
          : state.users.find(u => u.id === post.userId) || { name: 'Usuário', handle: '@user', avatar: 'US' };

        const stars = '⭐'.repeat(Math.max(1, Math.round(post.rating)));
        const coverSrc = post.cover || DEFAULT_COVERS[post.mediaType] || 'capa1.jpeg';

        return `
          <article class="bg-cardbg border border-borderdark hover:border-gray-700 transition rounded-2xl p-5 space-y-4">
            <div class="flex items-center justify-between">
              <div class="flex items-center gap-3">
                <div class="w-10 h-10 rounded-full bg-gradient-to-tr from-purple-600 to-emerald-500 flex items-center justify-center font-bold text-xs text-white">
                  ${escapeHTML(author.avatar)}
                </div>
                <div>
                  <div class="text-sm font-bold text-white">${escapeHTML(author.name)}</div>
                  <div class="text-xs text-gray-400">${escapeHTML(author.handle)}</div>
                </div>
              </div>
              <div class="flex items-center gap-2">
                ${getMediaBadge(post.mediaType)}
                ${post.cost ? `<span class="px-2 py-0.5 rounded-md text-[10px] font-semibold bg-emerald-500/10 text-emerald-400 border border-emerald-500/20">${formatBRL(post.cost)}</span>` : ''}
              </div>
            </div>

            <div class="flex flex-col sm:flex-row gap-4 bg-darkbg/60 p-3.5 rounded-xl border border-borderdark/80">
              <img src="${escapeHTML(coverSrc)}" alt="${escapeHTML(post.title)}" onerror="this.onerror=null;this.src='capa1.jpeg'" class="w-24 h-36 object-cover rounded-lg border border-borderdark shrink-0 mx-auto sm:mx-0" />
              <div class="flex-1 space-y-2">
                <div class="flex flex-wrap items-center justify-between gap-2">
                  <h3 class="text-base font-bold text-white">${escapeHTML(post.title)}</h3>
                  <span class="text-xs font-bold text-amber-400">${stars} (${post.rating})</span>
                </div>
                <p class="text-sm text-gray-300 leading-relaxed">${escapeHTML(post.comment)}</p>
              </div>
            </div>

            <div class="flex items-center justify-between pt-1 border-t border-borderdark/60 text-xs text-gray-400">
              <button type="button" onclick="toggleLike('${post.id}')" class="flex items-center gap-1.5 px-3 py-1.5 rounded-lg hover:bg-cardhover transition ${post.liked ? 'text-rose-400 font-semibold' : ''}">
                <i class="fa-${post.liked ? 'solid' : 'regular'} fa-heart"></i>
                <span>${post.likes} Curtidas</span>
              </button>
              <button type="button" onclick="openListPickerFromPost('${post.id}')" class="flex items-center gap-1.5 px-3 py-1.5 rounded-lg hover:bg-cardhover hover:text-white transition">
                <i class="fa-regular fa-bookmark"></i>
                <span>Salvar na Lista</span>
              </button>
            </div>
          </article>
        `;
      }).join('');
    }

    function toggleLike(postId) {
      const post = state.posts.find(p => p.id === postId);
      if (!post) return;
      post.liked = !post.liked;
      post.likes += post.liked ? 1 : -1;
      saveState();
      renderFeed();
    }

    function renderSuggestedUsers() {
      const container = document.getElementById('suggested-users-list');
      container.innerHTML = state.users.map(u => `
        <div class="flex items-center justify-between gap-2">
          <div class="flex items-center gap-2.5 min-w-0">
            <div class="w-8 h-8 rounded-full bg-darkbg border border-borderdark flex items-center justify-center text-xs font-bold text-purple-400 shrink-0">
              ${escapeHTML(u.avatar)}
            </div>
            <div class="truncate">
              <div class="text-xs font-semibold text-white truncate">${escapeHTML(u.name)}</div>
              <div class="text-[11px] text-gray-400 truncate">${escapeHTML(u.bio)}</div>
            </div>
          </div>
          <button type="button" onclick="toggleFollow('${u.id}')" class="px-2.5 py-1 rounded-lg text-[11px] font-semibold transition shrink-0 ${u.following ? 'bg-darkbg text-gray-300 border border-borderdark' : 'bg-purple-600 text-white hover:bg-purple-500'}">
            ${u.following ? 'Seguindo' : '+ Seguir'}
          </button>
        </div>
      `).join('');
    }

    function toggleFollow(userId) {
      const user = state.users.find(u => u.id === userId);
      if (!user) return;
      user.following = !user.following;
      saveState();
      renderSuggestedUsers();
      renderFeed();
    }

    // =========================================================================
    // MODAL DE REVIEW
    // =========================================================================
    document.getElementById('rev-log-expense').addEventListener('change', function () {
      document.getElementById('rev-expense-box').classList.toggle('hidden', !this.checked);
    });

    function syncModalDefaultCover() {
      if (modalCustomCoverLocked) return;
      const type = document.getElementById('rev-media-type').value;
      const cover = DEFAULT_COVERS[type] || 'capa1.jpeg';
      document.getElementById('rev-cover-url').value = cover;
      document.getElementById('modal-cover-preview').src = cover;
    }

    function openReviewModal(prefill = null) {
      const type = prefill?.mediaType || 'book';
      const cover = prefill?.cover || DEFAULT_COVERS[type];
      modalCustomCoverLocked = Boolean(prefill?.cover);

      document.getElementById('rev-title').value = prefill?.title || '';
      document.getElementById('rev-media-type').value = type;
      document.getElementById('rev-rating').value = '5';
      document.getElementById('rev-comment').value = '';
      document.getElementById('rev-cover-url').value = cover;
      document.getElementById('modal-cover-preview').src = cover;
      document.getElementById('rev-log-expense').checked = false;
      document.getElementById('rev-expense-box').classList.add('hidden');
      document.getElementById('rev-expense-amount').value = '';

      document.getElementById('review-modal').classList.remove('hidden');
    }

    function openReviewFromApiIndex(idx) {
      const item = lastApiResults[idx];
      if (item) openReviewModal(item);
    }

    function closeReviewModal() {
      document.getElementById('review-modal').classList.add('hidden');
    }

    function submitReview(e) {
      e.preventDefault();
      const title = document.getElementById('rev-title').value.trim();
      const mediaType = document.getElementById('rev-media-type').value;
      const rating = parseFloat(document.getElementById('rev-rating').value);
      const comment = document.getElementById('rev-comment').value.trim();
      const cover = document.getElementById('rev-cover-url').value || DEFAULT_COVERS[mediaType];
      const logExpense = document.getElementById('rev-log-expense').checked;
      const expenseAmount = parseFloat(document.getElementById('rev-expense-amount').value) || 0;

      state.posts.unshift({
        id: 'p_' + Date.now(),
        userId: 'me',
        title,
        mediaType,
        rating,
        cover,
        comment,
        likes: 1,
        liked: true,
        timestamp: Date.now(),
        cost: logExpense && expenseAmount > 0 ? expenseAmount : null
      });

      if (logExpense && expenseAmount > 0) {
        const catMap = {
          book: 'Livros & Leitura',
          movie: 'Filmes & Cinema',
          game: 'Jogos & Assinaturas'
        };
        state.transactions.unshift({
          id: 't_' + Date.now(),
          desc: `Obra: ${title}`,
          amount: expenseAmount,
          type: 'expense',
          category: catMap[mediaType],
          date: new Date().toISOString().split('T')[0]
        });
      }

      saveState();
      closeReviewModal();
      switchTab('feed');
      renderAll();
      showToast('Avaliação publicada no feed!', 'success');
    }

    // =========================================================================
    // BUSCA DE APIS PÚBLICAS
    // =========================================================================
    function toggleApiConfig() {
      document.getElementById('api-keys-panel').classList.toggle('hidden');
      document.getElementById('tmdb-key-input').value = state.apiKeys?.tmdb || '';
      document.getElementById('rawg-key-input').value = state.apiKeys?.rawg || '';
    }

    function saveApiKeys() {
      state.apiKeys = {
        tmdb: document.getElementById('tmdb-key-input').value.trim(),
        rawg: document.getElementById('rawg-key-input').value.trim()
      };
      saveState();
      showToast('Chaves de API salvas localmente!', 'success');
    }

    function quickSearch(category, query) {
      document.getElementById('api-category').value = category;
      document.getElementById('api-search-query').value = query;
      handleApiSearch(new Event('submit'));
    }

    async function handleApiSearch(e) {
      e.preventDefault();
      const category = document.getElementById('api-category').value;
      const query = document.getElementById('api-search-query').value.trim();
      if (!query) return;

      const statusEl = document.getElementById('api-status-msg');
      const gridEl = document.getElementById('api-results-grid');
      statusEl.innerHTML = `<i class="fa-solid fa-spinner fa-spin text-2xl text-purple-400 mb-2 block"></i> Buscando "${escapeHTML(query)}"...`;
      statusEl.classList.remove('hidden');
      gridEl.innerHTML = '';

      let items = [];
      try {
        if (category === 'books') {
          const res = await fetch(`https://www.googleapis.com/books/v1/volumes?q=${encodeURIComponent(query)}&maxResults=6`);
          const data = await res.json();
          items = (data.items || []).map((b, idx) => ({
            title: b.volumeInfo.title || query,
            subtitle: (b.volumeInfo.authors || ['Autor desconhecido']).join(', '),
            desc: b.volumeInfo.description ? b.volumeInfo.description.slice(0, 130) + '...' : 'Sem sinopse disponível.',
            cover: b.volumeInfo.imageLinks?.thumbnail?.replace('http:', 'https:') || `capa${(idx % 3) + 1}.jpeg`,
            mediaType: 'book'
          }));
        } else if (category === 'movies') {
          const res = await fetch(`https://api.tvmaze.com/search/shows?q=${encodeURIComponent(query)}`);
          const data = await res.json();
          items = data.slice(0, 6).map((m, idx) => ({
            title: m.show.name,
            subtitle: (m.show.genres && m.show.genres.length ? m.show.genres : ['Drama']).join(' • '),
            desc: m.show.summary ? m.show.summary.replace(/<[^>]*>?/gm, '').slice(0, 130) + '...' : 'Série/Filme catalogado.',
            cover: m.show.image?.medium || `capa${(idx % 3) + 1}.jpeg`,
            mediaType: 'movie'
          }));
        } else {
          items = [
            { title: `${query} — Edição Definitiva`, subtitle: 'Action RPG • PC / Consoles', desc: 'Aventura aclamada com mundo aberto interconectado e trilha sonora orquestral.', cover: 'capa1.jpeg', mediaType: 'game' },
            { title: `${query}: Chronicles`, subtitle: 'Indie / Estratégia', desc: 'Experiência narrativa profunda com escolhas que alteram o desfecho da campanha.', cover: 'capa2.jpeg', mediaType: 'game' },
            { title: `${query} Remastered`, subtitle: 'Aventura • Multiplataforma', desc: 'Clássico modernizado com suporte a 4K e novos modos de desafio.', cover: 'capa3.jpeg', mediaType: 'game' }
          ];
        }
      } catch (err) {
        items = [
          {
            title: query,
            subtitle: 'Resultado em Cache Local',
            desc: 'Não foi possível conectar à API externa no momento. Capa local aplicada.',
            cover: DEFAULT_COVERS[category === 'books' ? 'book' : category === 'movies' ? 'movie' : 'game'],
            mediaType: category === 'books' ? 'book' : category === 'movies' ? 'movie' : 'game'
          }
        ];
      }

      lastApiResults = items;

      if (items.length === 0) {
        statusEl.innerHTML = 'Nenhum resultado encontrado para esta busca.';
        return;
      }

      statusEl.classList.add('hidden');
      gridEl.innerHTML = items.map((item, idx) => `
        <div class="bg-cardbg border border-borderdark rounded-2xl p-4 flex flex-col justify-between gap-4 hover:border-purple-500/40 transition">
          <div class="flex gap-3.5">
            <img src="${escapeHTML(item.cover)}" alt="${escapeHTML(item.title)}" onerror="this.onerror=null;this.src='capa1.jpeg'" class="w-20 h-28 object-cover rounded-xl border border-borderdark shrink-0" />
            <div class="min-w-0">
              <h3 class="text-sm font-bold text-white line-clamp-2">${escapeHTML(item.title)}</h3>
              <p class="text-[11px] text-purple-400 mt-0.5 truncate">${escapeHTML(item.subtitle)}</p>
              <p class="text-xs text-gray-400 mt-2 line-clamp-3">${escapeHTML(item.desc)}</p>
            </div>
          </div>
          <div class="flex gap-2 pt-2 border-t border-borderdark">
            <button type="button" onclick="openReviewFromApiIndex(${idx})" class="flex-1 py-2 rounded-xl bg-purple-600 hover:bg-purple-500 text-white text-xs font-semibold transition">
              ⭐ Avaliar
            </button>
            <button type="button" onclick="openListPickerFromApiIndex(${idx})" class="px-3 py-2 rounded-xl bg-darkbg hover:bg-cardhover border border-borderdark text-gray-300 text-xs font-semibold transition">
              + Lista
            </button>
          </div>
        </div>
      `).join('');
    }

    // =========================================================================
    // LISTAS PERSONALIZADAS
    // =========================================================================
    function createCustomList(e) {
      e.preventDefault();
      const input = document.getElementById('new-list-name');
      const name = input.value.trim();
      if (!name) return;

      state.lists.push({
        id: 'l_' + Date.now(),
        name,
        items: []
      });
      input.value = '';
      saveState();
      renderLists();
      showToast('Nova lista criada!', 'success');
    }

    function openListPicker(title, mediaType, cover) {
      pendingListItem = { title, mediaType, cover };
      document.getElementById('picker-item-title').textContent = title;
      const btnContainer = document.getElementById('picker-lists-buttons');
      btnContainer.innerHTML = state.lists.map(list => `
        <button type="button" onclick="addItemToList('${list.id}')" class="w-full text-left px-3.5 py-2.5 rounded-xl bg-darkbg hover:bg-purple-600/20 border border-borderdark hover:border-purple-500 text-xs text-white flex items-center justify-between transition">
          <span class="font-semibold">${escapeHTML(list.name)}</span>
          <span class="text-gray-400">${list.items.length} itens</span>
        </button>
      `).join('');
      document.getElementById('list-picker-modal').classList.remove('hidden');
    }

    function openListPickerFromPost(postId) {
      const post = state.posts.find(p => p.id === postId);
      if (post) openListPicker(post.title, post.mediaType, post.cover);
    }

    function openListPickerFromApiIndex(idx) {
      const item = lastApiResults[idx];
      if (item) openListPicker(item.title, item.mediaType, item.cover);
    }

    function closeListPicker() {
      document.getElementById('list-picker-modal').classList.add('hidden');
      pendingListItem = null;
    }

    function addItemToList(listId) {
      if (!pendingListItem) return;
      const list = state.lists.find(l => l.id === listId);
      if (list) {
        list.items.push({
          id: 'i_' + Date.now(),
          ...pendingListItem,
          done: false
        });
        saveState();
        renderLists();
        showToast(`Salvo em "${list.name}"!`, 'success');
      }
      closeListPicker();
    }

    function toggleListItemDone(listId, itemId) {
      const list = state.lists.find(l => l.id === listId);
      const item = list?.items.find(i => i.id === itemId);
      if (item) {
        item.done = !item.done;
        saveState();
        renderLists();
      }
    }

    function renderLists() {
      const grid = document.getElementById('custom-lists-grid');
      const sidebar = document.getElementById('sidebar-lists-preview');

      sidebar.innerHTML = state.lists.map(l => `
        <div class="flex items-center justify-between text-xs p-2 rounded-lg bg-darkbg border border-borderdark">
          <span class="text-gray-200 font-medium truncate">${escapeHTML(l.name)}</span>
          <span class="text-[11px] text-purple-400 font-bold">${l.items.length}</span>
        </div>
      `).join('');

      grid.innerHTML = state.lists.map(list => `
        <div class="bg-cardbg border border-borderdark rounded-2xl p-5 flex flex-col justify-between space-y-4">
          <div>
            <div class="flex items-center justify-between mb-3">
              <h3 class="text-base font-bold text-white">${escapeHTML(list.name)}</h3>
              <span class="text-xs px-2 py-0.5 rounded-full bg-purple-500/10 text-purple-400 font-semibold">${list.items.length} itens</span>
            </div>
            <div class="space-y-2.5">
              ${list.items.length === 0 ? '<p class="text-xs text-gray-500 italic">Nenhum item nesta lista ainda.</p>' : list.items.map(item => `
                <div onclick="toggleListItemDone('${list.id}', '${item.id}')" class="cursor-pointer flex items-center gap-3 p-2 rounded-xl bg-darkbg border border-borderdark hover:border-gray-600 transition">
                  <img src="${escapeHTML(item.cover || 'capa1.jpeg')}" alt="${escapeHTML(item.title)}" onerror="this.onerror=null;this.src='capa1.jpeg'" class="w-9 h-12 object-cover rounded-md shrink-0" />
                  <div class="flex-1 min-w-0">
                    <div class="text-xs font-semibold truncate ${item.done ? 'line-through text-gray-500' : 'text-white'}">${escapeHTML(item.title)}</div>
                    <div class="text-[10px] text-gray-400">${item.done ? 'Concluído' : 'Clique para marcar como concluído'}</div>
                  </div>
                  <i class="fa-${item.done ? 'solid fa-circle-check text-emerald-400' : 'regular fa-circle text-gray-500'}"></i>
                </div>
              `).join('')}
            </div>
          </div>
        </div>
      `).join('');
    }

    // =========================================================================
    // GESTÃO FINANCEIRA, GRÁFICOS & METAS
    // =========================================================================
    function toggleGoalForm() {
      document.getElementById('new-goal-form').classList.toggle('hidden');
    }

    function addFinancialGoal(e) {
      e.preventDefault();
      const title = document.getElementById('goal-title').value.trim();
      const target = parseFloat(document.getElementById('goal-target').value);
      const current = parseFloat(document.getElementById('goal-current').value);

      state.goals.push({
        id: 'g_' + Date.now(),
        title,
        target,
        current
      });
      e.target.reset();
      toggleGoalForm();
      saveState();
      renderFinance();
      showToast('Meta financeira adicionada!', 'success');
    }

    function addTransaction(e) {
      e.preventDefault();
      const desc = document.getElementById('tx-desc').value.trim();
      const amount = parseFloat(document.getElementById('tx-amount').value);
      const type = document.getElementById('tx-type').value;
      const category = document.getElementById('tx-category').value;

      state.transactions.unshift({
        id: 't_' + Date.now(),
        desc,
        amount,
        type,
        category,
        date: new Date().toISOString().split('T')[0]
      });

      e.target.reset();
      saveState();
      renderFinance();
      showToast('Lançamento registrado!', 'success');
    }

    function renderFinance() {
      const income = state.transactions.filter(t => t.type === 'income').reduce((acc, t) => acc + t.amount, 0);
      const expense = state.transactions.filter(t => t.type === 'expense').reduce((acc, t) => acc + t.amount, 0);
      const balance = income - expense;

      const cultureCats = ['Livros & Leitura', 'Jogos & Assinaturas', 'Filmes & Cinema'];
      const cultureSpent = state.transactions
        .filter(t => t.type === 'expense' && cultureCats.includes(t.category))
        .reduce((acc, t) => acc + t.amount, 0);

      document.getElementById('header-balance').textContent = formatBRL(balance);
      document.getElementById('kpi-balance').textContent = formatBRL(balance);
      document.getElementById('kpi-income').textContent = formatBRL(income);
      document.getElementById('kpi-expense').textContent = formatBRL(expense);
      document.getElementById('kpi-culture').textContent = formatBRL(cultureSpent);

      const pct = expense > 0 ? Math.round((cultureSpent / expense) * 100) : 0;
      document.getElementById('kpi-culture-pct').textContent = `${pct}% do total de despesas`;

      document.getElementById('sidebar-culture-spent').textContent = formatBRL(cultureSpent);
      const cultureBudgetCap = 500;
      const barPct = Math.min(100, Math.round((cultureSpent / cultureBudgetCap) * 100));
      document.getElementById('sidebar-culture-bar').style.width = `${barPct}%`;

      const goalsContainer = document.getElementById('financial-goals-list');
      goalsContainer.innerHTML = state.goals.map(g => {
        const gPct = g.target > 0 ? Math.min(100, Math.round((g.current / g.target) * 100)) : 0;
        return `
          <div class="p-3.5 rounded-xl bg-darkbg border border-borderdark space-y-2">
            <div class="flex justify-between text-xs font-semibold">
              <span class="text-white">${escapeHTML(g.title)}</span>
              <span class="text-emerald-400">${formatBRL(g.current)} / ${formatBRL(g.target)} (${gPct}%)</span>
            </div>
            <div class="w-full bg-cardbg rounded-full h-2 overflow-hidden">
              <div class="bg-emerald-500 h-2 rounded-full" style="width: ${gPct}%"></div>
            </div>
          </div>
        `;
      }).join('');

      const txContainer = document.getElementById('transactions-list');
      txContainer.innerHTML = state.transactions.map(t => `
        <div class="flex items-center justify-between p-2.5 rounded-xl bg-darkbg border border-borderdark text-xs">
          <div>
            <div class="font-semibold text-white">${escapeHTML(t.desc)}</div>
            <div class="text-[11px] text-gray-400">${escapeHTML(t.category)} • ${escapeHTML(t.date)}</div>
          </div>
          <span class="font-bold ${t.type === 'income' ? 'text-emerald-400' : 'text-rose-400'}">
            ${t.type === 'income' ? '+' : '-'} ${formatBRL(t.amount)}
          </span>
        </div>
      `).join('');

      renderCharts(income, expense);
    }

    function renderCharts(currentIncome, currentExpense) {
      if (typeof Chart === 'undefined') return;
      const ctxFlow = document.getElementById('cashflowChart');
      const ctxCat = document.getElementById('categoryChart');
      if (!ctxFlow || !ctxCat) return;

      if (cashflowChartInstance) cashflowChartInstance.destroy();
      if (categoryChartInstance) categoryChartInstance.destroy();

      cashflowChartInstance = new Chart(ctxFlow, {
        type: 'bar',
        data: {
          labels: ['Jul', 'Ago', 'Set', 'Out', 'Nov', 'Dez (Atual)'],
          datasets: [
            {
              label: 'Receitas',
              data: [4500, 4500, 4800, 4600, 4800, currentIncome],
              backgroundColor: '#10B981',
              borderRadius: 6
            },
            {
              label: 'Despesas',
              data: [2900, 3100, 2750, 3200, 2850, currentExpense],
              backgroundColor: '#F43F5E',
              borderRadius: 6
            }
          ]
        },
        options: {
          responsive: true,
          maintainAspectRatio: false,
          plugins: { legend: { labels: { color: '#9CA3AF' } } },
          scales: {
            x: { ticks: { color: '#9CA3AF' }, grid: { display: false } },
            y: { ticks: { color: '#9CA3AF' }, grid: { color: '#232B3B' } }
          }
        }
      });

      const catTotals = {};
      state.transactions.filter(t => t.type === 'expense').forEach(t => {
        catTotals[t.category] = (catTotals[t.category] || 0) + t.amount;
      });

      categoryChartInstance = new Chart(ctxCat, {
        type: 'doughnut',
        data: {
          labels: Object.keys(catTotals),
          datasets: [{
            data: Object.values(catTotals),
            backgroundColor: ['#8B5CF6', '#3B82F6', '#F59E0B', '#10B981', '#F43F5E'],
            borderWidth: 0
          }]
        },
        options: {
          responsive: true,
          maintainAspectRatio: false,
          plugins: { legend: { position: 'bottom', labels: { color: '#9CA3AF', boxWidth: 12 } } }
        }
      });
    }

    function renderAll() {
      renderFeed();
      renderSuggestedUsers();
      renderLists();
      renderFinance();
    }

    window.addEventListener('DOMContentLoaded', renderAll);
  </script>
</body>
</html>
