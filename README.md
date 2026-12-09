<!DOCTYPE html>
<html lang="pt-BR">
  <head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>BINGO SHOW - Sorteador de TV</title>
    <!-- Tailwind CSS -->
    <script src="https://cdn.tailwindcss.com"></script>
    <!-- Google Fonts: Fredoka + Inter -->
    <link rel="preconnect" href="https://fonts.googleapis.com">
    <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
    <link href="https://fonts.googleapis.com/css2?family=Fredoka:wght@600;700&family=Inter:wght@500;600;700;800;900&display=swap" rel="stylesheet">
    <style>
        /* Garante ocupação exata de 100vw x 100vh sem qualquer barra de rolagem */
        html, body {
            width: 100vw;
            height: 100vh;
            margin: 0;
            padding: 0;
            overflow: hidden;
            font-family: 'Inter', sans-serif;
            background: radial-gradient(ellipse at 50% 0%, #1e1b4b 0%, #090d1e 55%, #04060e 100%);
            color: #f8fafc;
            user-select: none;
        }

        /* Luzes de palco decorativas no topo */
        .stage-spotlight {
            position: fixed;
            top: -15vh;
            width: 45vw;
            height: 65vh;
            background: radial-gradient(ellipse at top, rgba(250, 204, 21, 0.14) 0%, rgba(59, 130, 246, 0.05) 45%, transparent 75%);
            pointer-events: none;
            z-index: 0;
        }

        .font-bingo {
            font-family: 'Fredoka', sans-serif;
        }

        /* Bolinha 3D Gigante Sorteada */
        .hero-ball-3d {
            position: relative;
            border-radius: 50%;
            box-shadow: 
                inset -12px -12px 24px rgba(0, 0, 0, 0.45),
                inset 10px 10px 20px rgba(255, 255, 255, 0.5),
                0 12px 32px rgba(0, 0, 0, 0.75);
            transition: transform 0.35s cubic-bezier(0.34, 1.56, 0.64, 1);
        }

        .hero-ball-3d::before {
            content: '';
            position: absolute;
            top: 8%;
            left: 16%;
            width: 32%;
            height: 18%;
            border-radius: 50%;
            background: radial-gradient(ellipse at center, rgba(255,255,255,0.8) 0%, rgba(255,255,255,0) 75%);
            transform: rotate(-28deg);
            pointer-events: none;
        }

        .hero-ball-inner {
            background: radial-gradient(circle at 35% 35%, #ffffff, #e2e8f0);
            box-shadow: inset 0 2px 6px rgba(0,0,0,0.28), 0 0 0 3px rgba(255,255,255,0.4);
        }

        /* Paleta de Cores B-I-N-G-O */
        .theme-B { background: radial-gradient(circle at 30% 30%, #60a5fa, #2563eb 70%, #1e3a8a); }
        .theme-I { background: radial-gradient(circle at 30% 30%, #f87171, #dc2626 70%, #7f1d1d); }
        .theme-N { background: radial-gradient(circle at 30% 30%, #fbbf24, #d97706 70%, #78350f); }
        .theme-G { background: radial-gradient(circle at 30% 30%, #34d399, #059669 70%, #064e3b); }
        .theme-O { background: radial-gradient(circle at 30% 30%, #c084fc, #7e22ce 70%, #4c1d95); }
        .theme-idle { background: radial-gradient(circle at 30% 30%, #475569, #1e293b 70%, #0f172a); }

        @keyframes popReveal {
            0% { transform: scale(0.35) rotate(-15deg); opacity: 0; }
            65% { transform: scale(1.1) rotate(3deg); opacity: 1; }
            100% { transform: scale(1) rotate(0deg); opacity: 1; }
        }

        .anim-reveal {
            animation: popReveal 0.5s cubic-bezier(0.22, 1, 0.36, 1) forwards;
        }

        @keyframes pulseGold {
            0%, 100% {
                box-shadow: 0 0 0 2px #ffffff, 0 0 14px 3px rgba(250, 204, 21, 0.95);
                transform: scale(1.07);
            }
            50% {
                box-shadow: 0 0 0 2px #fde047, 0 0 6px 1px rgba(250, 204, 21, 0.45);
                transform: scale(1.01);
            }
        }

        .last-drawn-cell {
            animation: pulseGold 1.4s infinite ease-in-out;
            z-index: 10;
        }

        #confetti-canvas {
            position: fixed;
            inset: 0;
            width: 100vw;
            height: 100vh;
            pointer-events: none;
            z-index: 90;
        }
    </style>
  </head>
  <body class="flex flex-col justify-between p-2 sm:p-3 gap-2 relative">
    <!-- Feixes de luz de auditório -->
    <div class="stage-spotlight" style="left: 5%; transform: rotate(-14deg);">
    </div>
    <div class="stage-spotlight" style="right: 5%; transform: rotate(14deg);">
    </div>
    <!-- Canvas de Confetes -->
    <canvas id="confetti-canvas">
    </canvas>
    <!-- 1. CABEÇALHO COMPACTO DE TV -->
    <header class="relative z-10 h-[8vh] min-h-[54px] max-h-[72px] w-full bg-slate-900/85 backdrop-blur-md border border-amber-500/30 rounded-2xl px-3 sm:px-5 flex items-center justify-between shadow-lg">
      <!-- Logo e Título Editável -->
      <div class="flex items-center gap-2.5 min-w-0">
        <div class="w-9 h-9 sm:w-10 sm:h-10 rounded-xl bg-gradient-to-br from-amber-300 via-amber-500 to-orange-600 flex items-center justify-center text-slate-950 font-bingo font-bold text-lg sm:text-xl shadow-md flex-shrink-0 ring-2 ring-amber-200/50">
          ★
        </div>
        <div class="truncate">
          <h1 id="board-title" contenteditable="true" spellcheck="false" title="Clique para editar o nome do programa"
            class="font-bingo text-xl sm:text-2xl lg:text-3xl font-bold tracking-wider bg-gradient-to-r from-amber-200 via-yellow-400 to-amber-300 bg-clip-text text-transparent outline-none focus:bg-slate-800 focus:text-white focus:px-2 rounded cursor-text truncate">
            BINGO SHOW
          </h1>
        </div>
      </div>
      <!-- Placar e Barra de Ferramentas -->
      <div class="flex items-center gap-1.5 sm:gap-2.5 flex-shrink-0">
        <!-- Contador de Bolas -->
        <div class="flex items-center gap-2 bg-slate-950/90 border border-slate-700/80 rounded-xl px-3 py-1.5">
          <span class="text-[11px] uppercase tracking-wider text-slate-400 font-bold hidden md:inline">Sorteadas:</span>
          <span id="count-drawn" class="font-bingo text-lg sm:text-2xl font-bold text-emerald-400 leading-none">0</span>
          <span class="text-slate-500 font-bold text-xs sm:text-sm">/ 75</span>
        </div>
        <!-- Botão Celebrar -->
        <button onclick="launchConfetti()" title="Comemorar vencedor com confetes"
          class="px-2.5 sm:px-3 py-2 rounded-xl bg-gradient-to-r from-amber-500 to-orange-500 hover:from-amber-400 hover:to-orange-400 text-slate-950 font-extrabold text-xs sm:text-sm shadow transition-transform active:scale-95 flex items-center gap-1.5">
          <span>🎉</span>
          <span class="hidden lg:inline">Bingo!</span>
        </button>
        <!-- Botão Conferir Cartela -->
        <button onclick="openVerifyModal()" title="Conferir números de uma cartela"
          class="px-2.5 sm:px-3 py-2 rounded-xl bg-indigo-600 hover:bg-indigo-500 text-white font-bold text-xs sm:text-sm shadow transition-transform active:scale-95 flex items-center gap-1.5">
          <span>🔍</span>
          <span class="hidden sm:inline">Conferir</span>
        </button>
        <!-- Botão Som -->
        <button id="btn-sound" onclick="toggleSound()" title="Ligar/Desligar Som"
          class="px-2.5 sm:px-3 py-2 rounded-xl bg-slate-800 hover:bg-slate-700 border border-slate-700 text-slate-200 font-semibold text-xs sm:text-sm transition-colors flex items-center gap-1">
          <span id="sound-icon" class="text-base">🔊</span>
        </button>
        <!-- Botão Tela Cheia (Fullscreen API) -->
        <button id="btn-fullscreen" onclick="toggleFullscreen()" title="Alternar Modo Tela Cheia"
          class="px-2.5 sm:px-3 py-2 rounded-xl bg-slate-800 hover:bg-slate-700 border border-slate-700 text-amber-300 font-bold text-xs sm:text-sm transition-colors flex items-center gap-1.5">
          <span id="fullscreen-icon">⛶</span>
          <span id="fullscreen-label" class="hidden md:inline">Tela Cheia</span>
        </button>
        <!-- Botão Resetar (com contagem regressiva de 5s) -->
        <button onclick="openResetModal()" title="Reiniciar partida (com proteção de 5 segundos)"
          class="px-2.5 sm:px-3 py-2 rounded-xl bg-rose-950/90 hover:bg-rose-800 border border-rose-700/80 text-rose-200 font-bold text-xs sm:text-sm transition-colors flex items-center gap-1.5">
          <span>🔄</span>
          <span class="hidden sm:inline">Resetar</span>
        </button>
      </div>
    </header>
    <!-- 2. CORPO PRINCIPAL (90vh - 2 colunas lado a lado) -->
    <main class="relative z-10 flex-1 min-h-0 w-full grid grid-cols-1 lg:grid-cols-12 gap-2.5 sm:gap-3">
      <!-- COLUNA ESQUERDA (~42% / 5 colunas): GLOBO DE TV + BOLA SORTEADA + BOTÃO SORTEAR -->
      <section class="lg:col-span-5 h-full min-h-0 bg-slate-900/80 backdrop-blur-md border border-slate-700/70 rounded-3xl p-3 sm:p-4 flex flex-col justify-between items-center shadow-2xl">
        <!-- Área Visual Central: Globo de Vidro Animado + Bola Sorteada em Destaque -->
        <div class="w-full flex-1 min-h-0 flex flex-col sm:flex-row lg:flex-col xl:flex-row items-center justify-around gap-2 overflow-hidden">
          <!-- Container Responsivo do Canvas do Globo -->
          <div id="globe-wrapper" class="relative flex-1 w-full h-full min-h-[160px] max-h-[52vh] flex items-center justify-center">
            <canvas id="bingo-globe-canvas" class="w-full h-full block">
            </canvas>
          </div>
          <!-- Destaque da Bola Sorteada Atual -->
          <div class="flex flex-col items-center justify-center flex-shrink-0 px-2">
            <span class="text-[11px] uppercase tracking-widest text-amber-300/90 font-extrabold mb-1.5">Bola Sorteada</span>
            <div id="hero-ball" class="hero-ball-3d theme-idle w-28 h-28 sm:w-32 sm:h-32 xl:w-36 xl:h-36 flex items-center justify-center">
              <div class="hero-ball-inner rounded-full flex flex-col items-center justify-center text-slate-900" style="width: 72%; height: 72%;">
                <span id="hero-ball-letter" class="font-bingo text-lg sm:text-xl font-bold tracking-widest text-slate-500 leading-none">
                  BINGO
                </span>
                <span id="hero-ball-number" class="font-bingo text-4xl sm:text-5xl xl:text-6xl font-bold leading-none text-slate-900">
                  --
                </span>
              </div>
            </div>
            <p id="ball-status-text" class="mt-2 text-xs sm:text-sm font-bold text-slate-300 text-center max-w-[170px] leading-tight">
              Pronto para sortear!
            </p>
          </div>
        </div>
        <!-- Botão Principal de Sorteio -->
        <div class="w-full pt-2 flex flex-col gap-1.5 flex-shrink-0">
          <button id="btn-draw" onclick="triggerTVDraw()"
            class="w-full py-3 sm:py-3.5 px-5 rounded-2xl bg-gradient-to-r from-emerald-500 via-teal-400 to-cyan-500 hover:from-emerald-400 hover:to-cyan-400 disabled:from-slate-800 disabled:to-slate-800 disabled:text-slate-500 disabled:cursor-not-allowed text-slate-950 font-bingo font-bold text-xl sm:text-2xl tracking-wider shadow-lg shadow-emerald-500/25 transition-all active:scale-[0.98] flex items-center justify-center gap-2.5">
            <span>🎱</span>
            <span id="btn-draw-text">SORTEAR BOLA</span>
          </button>
          <div class="flex items-center justify-between text-[11px] text-slate-400 px-1">
            <span>Atalho: <strong class="text-slate-200">Espaço</strong> ou <strong class="text-slate-200">Enter</strong>
          </span>
          <button id="btn-undo" onclick="undoLastBall()" disabled
            class="text-amber-400 hover:text-amber-300 disabled:opacity-30 disabled:pointer-events-none font-semibold flex items-center gap-1">
            <span>↩️ Desfazer última</span>
          </button>
        </div>
      </div>
    </section>
    <!-- COLUNA DIREITA (~58% / 7 colunas): ÚLTIMAS 5 BOLAS + QUADRO GERAL (1 A 75) -->
    <section class="lg:col-span-7 h-full min-h-0 bg-slate-900/80 backdrop-blur-md border border-slate-700/70 rounded-3xl p-3 sm:p-4 flex flex-col justify-between shadow-2xl">
      <!-- Faixa Superior: Últimas 5 Bolas Sorteadas -->
      <div class="w-full flex items-center justify-between gap-2 pb-2.5 mb-2 border-b border-slate-800 flex-shrink-0">
        <div class="flex items-center gap-2">
          <span class="text-xs sm:text-sm font-extrabold uppercase tracking-wider text-amber-300">Últimas 5:</span>
          <div id="recent-balls-strip" class="flex items-center gap-2">
            <span class="text-xs text-slate-500 italic">Aguardando 1º sorteio...</span>
          </div>
        </div>
        <div class="hidden sm:flex items-center gap-3 text-[11px] text-slate-400 font-semibold">
          <span class="flex items-center gap-1">
            <span class="w-2.5 h-2.5 rounded-full bg-slate-800 border border-slate-600 inline-block">
            </span> Restante</span>
            <span class="flex items-center gap-1">
              <span class="w-2.5 h-2.5 rounded-full bg-emerald-500 inline-block">
              </span> Sorteada</span>
              <span class="flex items-center gap-1">
                <span class="w-2.5 h-2.5 rounded-full bg-amber-400 ring-1 ring-white inline-block">
                </span> Atual</span>
              </div>
            </div>
            <!-- Quadro Geral B-I-N-G-O (5 linhas x 16 colunas, preenchimento fluido 100% da altura) -->
            <div id="bingo-board-grid" class="flex-1 min-h-0 grid grid-rows-5 gap-1.5 sm:gap-2">
              <!-- Preenchido via JS -->
            </div>
            <!-- Rodapé Compacto com Faixas Numéricas e Dica de Ajuste Manual -->
            <div class="pt-2 mt-2 border-t border-slate-800/80 flex flex-wrap justify-between items-center gap-2 text-[11px] sm:text-xs text-slate-400 font-semibold flex-shrink-0">
              <div class="flex items-center gap-2.5 sm:gap-4">
                <span>
                  <strong class="text-blue-400">B</strong> 01–15</span>
                  <span>
                    <strong class="text-red-400">I</strong> 16–30</span>
                    <span>
                      <strong class="text-amber-400">N</strong> 31–45</span>
                      <span>
                        <strong class="text-emerald-400">G</strong> 46–60</span>
                        <span>
                          <strong class="text-purple-400">O</strong> 61–75</span>
                        </div>
                        <span class="text-[10px] sm:text-[11px] text-slate-400/90 italic">💡 Clique em qualquer número para marcar/remover manualmente</span>
                      </div>
                    </section>
                  </main>
                  <!-- MODAL 1: CONFERIR CARTELA DO ALUNO -->
                  <div id="verify-modal" class="fixed inset-0 bg-slate-950/85 backdrop-blur-sm z-50 hidden items-center justify-center p-4">
                    <div class="bg-slate-900 border border-slate-700 rounded-3xl max-w-lg w-full p-6 shadow-2xl">
                      <div class="flex items-center justify-between pb-3 border-b border-slate-800">
                        <h3 class="font-bingo text-2xl font-bold text-white flex items-center gap-2">
                          <span>🔍</span>
                          <span>Conferir Cartela</span>
                        </h3>
                        <button onclick="closeVerifyModal()" class="text-slate-400 hover:text-white text-2xl font-bold px-2">&times;</button>
                      </div>
                      <p class="text-xs sm:text-sm text-slate-300 mt-3">
                        Digite os números da cartela separados por espaço ou vírgula:
                      </p>
                      <input id="verify-input" type="text" placeholder="Ex: 4, 19, 33, 48, 62, 74"
                      oninput="checkCardNumbers()"
                      class="mt-3 w-full bg-slate-950 border border-slate-700 focus:border-indigo-500 rounded-xl px-4 py-3 text-lg font-bold text-white outline-none tracking-wider">
                      <div id="verify-results" class="mt-4 min-h-[84px] bg-slate-950/80 border border-slate-800 rounded-2xl p-3 flex flex-wrap gap-2 items-center justify-center">
                        <span class="text-xs text-slate-500">Os números aparecerão em verde (já saiu) ou vermelho (não saiu).</span>
                      </div>
                      <div id="verify-summary" class="mt-3 text-center font-bold text-sm min-h-[22px]">
                      </div>
                      <div class="mt-4 flex justify-end gap-2.5">
                        <button onclick="clearVerifyInput()" class="px-4 py-2 rounded-xl bg-slate-800 hover:bg-slate-700 text-slate-300 font-semibold text-sm">
                          Limpar
                        </button>
                        <button onclick="closeVerifyModal()" class="px-5 py-2 rounded-xl bg-indigo-600 hover:bg-indigo-500 text-white font-bold text-sm">
                          Fechar
                        </button>
                      </div>
                    </div>
                  </div>
                  <!-- MODAL 2: RESETAR COM CONTAGEM REGRESSIVA DE 5 SEGUNDOS -->
                  <div id="reset-modal" class="fixed inset-0 bg-slate-950/85 backdrop-blur-sm z-50 hidden items-center justify-center p-4">
                    <div class="bg-slate-900 border-2 border-rose-500/40 rounded-3xl max-w-md w-full p-6 shadow-2xl text-center">
                      <!-- Anel Circular de Contagem Regressiva -->
                      <div class="relative w-24 h-24 mx-auto mb-3 flex items-center justify-center">
                        <svg class="w-24 h-24 -rotate-90" viewBox="0 0 100 100">
                          <circle cx="50" cy="50" r="42" stroke="#1e293b" stroke-width="8" fill="none" />
                          <circle id="reset-progress-ring" cx="50" cy="50" r="42" stroke="#f43f5e" stroke-width="8" fill="none"
                            stroke-dasharray="263.89" stroke-dashoffset="0" stroke-linecap="round"
                            style="transition: stroke-dashoffset 0.25s linear;" />
                          </svg>
                          <span id="reset-countdown-number" class="absolute font-bingo text-4xl font-bold text-rose-400">5</span>
                        </div>
                        <h3 class="font-bingo text-2xl font-bold text-white">Reiniciar o Bingo?</h3>
                        <p class="text-xs sm:text-sm text-slate-300 mt-1.5">
                          Por segurança contra cliques acidentais, aguarde a contagem de <strong class="text-rose-400">5 segundos</strong> para liberar o botão de reinício.
                        </p>
                        <!-- Barra Linear Complementar -->
                        <div class="w-full h-2 bg-slate-800 rounded-full overflow-hidden mt-4">
                          <div id="reset-progress-bar" class="h-full bg-gradient-to-r from-rose-500 to-amber-500 w-0 transition-all duration-200">
                          </div>
                        </div>
                        <div class="mt-5 grid grid-cols-2 gap-3">
                          <button onclick="closeResetModal()"
                            class="py-3 px-4 rounded-xl bg-slate-800 hover:bg-slate-700 border border-slate-600 text-white font-bold text-sm transition-colors">
                            Cancelar
                          </button>
                          <button id="btn-confirm-reset" onclick="confirmResetGame()" disabled
                            class="py-3 px-4 rounded-xl bg-rose-600 hover:bg-rose-500 disabled:bg-slate-800 disabled:text-slate-500 disabled:border disabled:border-slate-700 disabled:cursor-not-allowed text-white font-bold text-sm shadow-lg transition-all">
                            Aguarde 5s...
                          </button>
                        </div>
                      </div>
                    </div>
                    <!-- MODAL 3: CONFIRMAÇÃO RÁPIDA DE ALTERAÇÃO MANUAL (ADICIONAR / REMOVER PEDRINHA) -->
                    <div id="manual-toggle-modal" class="fixed inset-0 bg-slate-950/85 backdrop-blur-sm z-50 hidden items-center justify-center p-4">
                      <div class="bg-slate-900 border-2 border-amber-500/40 rounded-3xl max-w-sm w-full p-6 shadow-2xl text-center transform transition-all">
                        <!-- Mini Bolinha 3D do Número Clicado -->
                        <div id="manual-ball-preview" class="hero-ball-3d theme-B w-20 h-20 mx-auto mb-3 flex items-center justify-center">
                          <div class="hero-ball-inner rounded-full flex flex-col items-center justify-center text-slate-900" style="width: 72%; height: 72%;">
                            <span id="manual-ball-letter" class="font-bingo text-xs font-bold tracking-widest text-slate-600 leading-none">B</span>
                            <span id="manual-ball-number" class="font-bingo text-3xl font-bold leading-none text-slate-900">01</span>
                          </div>
                        </div>
                        <h3 id="manual-modal-title" class="font-bingo text-xl sm:text-2xl font-bold text-white">
                          Marcar como sorteado?
                        </h3>
                        <p id="manual-modal-desc" class="text-xs sm:text-sm text-slate-300 mt-1.5 leading-relaxed">
                          A bolinha será removida do globo para não ser sorteada novamente.
                        </p>
                        <div class="mt-5 grid grid-cols-2 gap-3">
                          <button onclick="closeManualToggleModal()"
                            class="py-2.5 px-4 rounded-xl bg-slate-800 hover:bg-slate-700 border border-slate-600 text-slate-200 font-bold text-sm transition-colors">
                            Cancelar (Esc)
                          </button>
                          <button id="btn-confirm-manual" onclick="confirmManualToggle()"
                            class="py-2.5 px-4 rounded-xl bg-emerald-600 hover:bg-emerald-500 text-white font-bold text-sm shadow-lg transition-all">
                            Confirmar (Enter)
                          </button>
                        </div>
                      </div>
                    </div>
                    <!-- TOAST DE NOTIFICAÇÃO -->
                    <div id="toast-message" class="fixed bottom-4 left-1/2 -translate-x-1/2 bg-slate-800 border border-amber-400/50 text-white px-5 py-2.5 rounded-2xl shadow-2xl font-semibold text-xs sm:text-sm opacity-0 pointer-events-none transition-opacity duration-300 z-50">
                    </div>
                    <script>
        /**
         * ============================================================================
         * CONFIGURAÇÕES E ESTADO DO JOGO
         * ============================================================================
         */
        const TOTAL_BALLS = 75;
        const STORAGE_KEY = 'bingo_show_tv_v2';

        let drawnNumbers = [];       // Lista cronológica dos números já sorteados (Fonte única da verdade)
        let isDrawing = false;       // Bloqueia novo sorteio e cliques manuais enquanto a turbina roda
        let soundEnabled = true;     // Estado do áudio
        let audioCtx = null;         // Contexto Web Audio API

        // Controle da Alteração Manual (Clique nos quadradinhos)
        let pendingManualNumber = null;

        // Controle da Contagem Regressiva de 5 segundos do Reset
        let resetTimerInterval = null;
        let resetSecondsLeft = 5;

        // Metadados das 5 colunas do Bingo
        const BINGO_COLUMNS = [
            { letter: 'B', min: 1,  max: 15, colorHex: '#2563eb', lightHex: '#93c5fd', darkHex: '#1e3a8a', badgeBg: 'bg-blue-600',    cellBg: 'bg-blue-600',    border: 'border-blue-300',    theme: 'theme-B' },
            { letter: 'I', min: 16, max: 30, colorHex: '#dc2626', lightHex: '#fca5a5', darkHex: '#7f1d1d', badgeBg: 'bg-red-600',     cellBg: 'bg-red-600',     border: 'border-red-300',     theme: 'theme-I' },
            { letter: 'N', min: 31, max: 45, colorHex: '#d97706', lightHex: '#fde047', darkHex: '#78350f', badgeBg: 'bg-amber-500',   cellBg: 'bg-amber-500',   border: 'border-amber-200',   theme: 'theme-N' },
            { letter: 'G', min: 46, max: 60, colorHex: '#059669', lightHex: '#6ee7b7', darkHex: '#064e3b', badgeBg: 'bg-emerald-600', cellBg: 'bg-emerald-600', border: 'border-emerald-300', theme: 'theme-G' },
            { letter: 'O', min: 61, max: 75, colorHex: '#7e22ce', lightHex: '#d8b4fe', darkHex: '#4c1d95', badgeBg: 'bg-purple-600',  cellBg: 'bg-purple-600',  border: 'border-purple-300',  theme: 'theme-O' }
        ];

        function getBallInfo(num) {
            return BINGO_COLUMNS.find(col => num >= col.min && num <= col.max) || BINGO_COLUMNS[0];
        }

        function padZero(num) {
            return num < 10 ? `0${num}` : `${num}`;
        }

        /**
         * ============================================================================
         * SIMULAÇÃO FÍSICA DO GLOBO DE BINGO DE TV (HTML5 CANVAS)
         * ============================================================================
         */
        const globeCanvas = document.getElementById('bingo-globe-canvas');
        const gCtx = globeCanvas.getContext('2d');

        let globeBalls = [];         // Bolinhas físicas dentro da esfera
        let turbineSpeed = 0.015;    // Velocidade angular da turbina interna
        let isAgitating = false;     // Se o globo está em modo turbilhão de sorteio
        let suckedBall = null;       // Bolinha sendo sugada pelo tubo superior no final do sorteio
        let sparkles = [];           // Faíscas de luz de palco durante o sorteio
        let lastSoundTick = 0;

        /**
         * Ajusta resolução do Canvas ao tamanho do container sem distorção
         */
        function resizeGlobeCanvas() {
            const wrapper = document.getElementById('globe-wrapper');
            if (!wrapper) return;
            const rect = wrapper.getBoundingClientRect();
            const dpr = window.devicePixelRatio || 1;
            globeCanvas.width = Math.max(200, rect.width * dpr);
            globeCanvas.height = Math.max(200, rect.height * dpr);
            gCtx.setTransform(dpr, 0, 0, dpr, 0, 0);
        }

        /**
         * Sincroniza as bolinhas físicas dentro do globo com os números ainda não sorteados
         */
        function syncGlobeBalls() {
            const drawnSet = new Set(drawnNumbers);
            const remainingNums = [];
            for (let i = 1; i <= TOTAL_BALLS; i++) {
                if (!drawnSet.has(i)) remainingNums.push(i);
            }

            // Mantém bolinhas que continuam no globo e adiciona as que voltam ao globo
            const existingMap = new Map(globeBalls.map(b => [b.num, b]));
            globeBalls = remainingNums.map(num => {
                if (existingMap.has(num)) return existingMap.get(num);
                const info = getBallInfo(num);
                const angle = Math.random() * Math.PI * 2;
                const dist = Math.random() * 0.55;
                return {
                    num,
                    info,
                    // Quando devolvida ao globo, surge na parte superior e cai suavemente pela gravidade
                    nx: Math.cos(angle) * dist,
                    ny: -0.35 + Math.random() * 0.3,
                    vx: (Math.random() - 0.5) * 0.015,
                    vy: 0.01,
                    rot: Math.random() * Math.PI * 2
                };
            });
        }

        /**
         * Atualiza física de colisão elástica, gravidade e turbilhão de ar
         */
        function updateGlobePhysics() {
            const targetTurbine = isAgitating ? 0.24 : 0.012;
            turbineSpeed += (targetTurbine - turbineSpeed) * 0.08;

            const ballNormRadius = 0.115; // Raio relativo de cada bolinha dentro da esfera
            const maxDist = 1.0 - ballNormRadius;

            for (let i = 0; i < globeBalls.length; i++) {
                const b = globeBalls[i];

                if (isAgitating) {
                    if (b.ny > 0.35 && Math.abs(b.nx) < 0.45) {
                        b.vy -= 0.0085 + Math.random() * 0.005;
                        b.vx += (Math.random() - 0.5) * 0.014;
                    }
                    b.vx += -b.ny * 0.0045 + (Math.random() - 0.5) * 0.004;
                    b.vy += b.nx * 0.0045 + 0.0018;

                    const speed = Math.hypot(b.vx, b.vy);
                    if (speed > 0.075) {
                        b.vx = (b.vx / speed) * 0.075;
                        b.vy = (b.vy / speed) * 0.075;
                    }
                } else {
                    b.vy += 0.0022;
                    b.vx *= 0.96;
                    b.vy *= 0.96;

                    if (b.ny > 0.65 && Math.abs(b.nx) < 0.3) {
                        b.vx += Math.cos(performance.now() * 0.004 + b.num) * 0.0008;
                    }
                }

                b.nx += b.vx;
                b.ny += b.vy;
                b.rot += b.vx * 4;

                const d = Math.hypot(b.nx, b.ny);
                if (d > maxDist) {
                    const nx = b.nx / d;
                    const ny = b.ny / d;
                    b.nx = nx * maxDist;
                    b.ny = ny * maxDist;

                    const dot = b.vx * nx + b.vy * ny;
                    const restitution = isAgitating ? 0.88 : 0.35;
                    b.vx -= (1 + restitution) * dot * nx;
                    b.vy -= (1 + restitution) * dot * ny;
                }
            }

            // Colisões entre pares de bolinhas
            for (let i = 0; i < globeBalls.length; i++) {
                for (let j = i + 1; j < globeBalls.length; j++) {
                    const b1 = globeBalls[i];
                    const b2 = globeBalls[j];
                    const dx = b2.nx - b1.nx;
                    const dy = b2.ny - b1.ny;
                    const dist = Math.hypot(dx, dy);
                    const minSep = ballNormRadius * 1.65;

                    if (dist > 0 && dist < minSep) {
                        const overlap = (minSep - dist) * 0.5;
                        const ux = dx / dist;
                        const uy = dy / dist;
                        b1.nx -= ux * overlap;
                        b1.ny -= uy * overlap;
                        b2.nx += ux * overlap;
                        b2.ny += uy * overlap;

                        if (isAgitating) {
                            b1.vx -= ux * 0.004;
                            b1.vy -= uy * 0.004;
                            b2.vx += ux * 0.004;
                            b2.vy += uy * 0.004;
                        }
                    }
                }
            }

            if (suckedBall) {
                suckedBall.progress += 0.055;
                if (suckedBall.progress >= 1) {
                    suckedBall = null;
                }
            }

            if (isAgitating && Math.random() < 0.45) {
                sparkles.push({
                    angle: Math.random() * Math.PI * 2,
                    dist: 1.02,
                    speed: 0.015 + Math.random() * 0.02,
                    life: 1.0,
                    size: 2 + Math.random() * 3
                });
            }
            sparkles.forEach(s => {
                s.dist += s.speed;
                s.life -= 0.035;
            });
            sparkles = sparkles.filter(s => s.life > 0);
        }

        /**
         * Renderiza o Globo de TV completo no Canvas
         */
        function renderGlobeCanvas() {
            const wrapper = document.getElementById('globe-wrapper');
            if (!wrapper) return;
            const w = wrapper.clientWidth;
            const h = wrapper.clientHeight;
            gCtx.clearRect(0, 0, w, h);

            const cx = w * 0.5;
            const cy = h * 0.50;
            const R = Math.min(w * 0.40, h * 0.36);
            if (R <= 20) return;

            // 1. TUBO DE SAÍDA TRANSPARENTE NO TOPO
            const tubeW = R * 0.32;
            const tubeTop = cy - R * 1.32;
            const tubeBottom = cy - R * 0.85;

            gCtx.save();
            const tubeGrad = gCtx.createLinearGradient(cx - tubeW / 2, 0, cx + tubeW / 2, 0);
            tubeGrad.addColorStop(0, 'rgba(255,255,255,0.28)');
            tubeGrad.addColorStop(0.3, 'rgba(255,255,255,0.08)');
            tubeGrad.addColorStop(0.7, 'rgba(148,163,184,0.12)');
            tubeGrad.addColorStop(1, 'rgba(255,255,255,0.32)');
            gCtx.fillStyle = tubeGrad;
            gCtx.strokeStyle = 'rgba(251, 191, 36, 0.7)';
            gCtx.lineWidth = 2;

            gCtx.beginPath();
            gCtx.roundRect(cx - tubeW / 2, tubeTop, tubeW, tubeBottom - tubeTop, [10, 10, 0, 0]);
            gCtx.fill();
            gCtx.stroke();

            gCtx.fillStyle = '#f59e0b';
            gCtx.fillRect(cx - tubeW * 0.58, tubeTop - 3, tubeW * 1.16, 6);
            gCtx.restore();

            // 2. BASE DE SUPORTE DOURADA/METÁLICA
            gCtx.save();
            const baseTop = cy + R * 0.84;
            const baseHeight = R * 0.36;
            const baseGrad = gCtx.createLinearGradient(cx - R * 0.7, baseTop, cx + R * 0.7, baseTop + baseHeight);
            baseGrad.addColorStop(0, '#78350f');
            baseGrad.addColorStop(0.25, '#fbbf24');
            baseGrad.addColorStop(0.5, '#fef08a');
            baseGrad.addColorStop(0.75, '#d97706');
            baseGrad.addColorStop(1, '#451a03');

            gCtx.fillStyle = baseGrad;
            gCtx.beginPath();
            gCtx.moveTo(cx - R * 0.48, baseTop);
            gCtx.lineTo(cx + R * 0.48, baseTop);
            gCtx.lineTo(cx + R * 0.72, baseTop + baseHeight);
            gCtx.lineTo(cx - R * 0.72, baseTop + baseHeight);
            gCtx.closePath();
            gCtx.fill();

            const ledCount = 7;
            for (let i = 0; i < ledCount; i++) {
                const lx = cx - R * 0.45 + (i / (ledCount - 1)) * (R * 0.90);
                const ly = baseTop + baseHeight * 0.55;
                const isLit = isAgitating ? ((Math.floor(performance.now() / 90) + i) % 2 === 0) : true;
                gCtx.beginPath();
                gCtx.arc(lx, ly, 3.5, 0, Math.PI * 2);
                gCtx.fillStyle = isLit ? '#fef08a' : '#78350f';
                gCtx.fill();
            }
            gCtx.restore();

            // 3. INTERIOR DA ESFERA
            gCtx.save();
            gCtx.beginPath();
            gCtx.arc(cx, cy, R, 0, Math.PI * 2);
            gCtx.clip();

            const innerBg = gCtx.createRadialGradient(cx, cy - R * 0.3, R * 0.1, cx, cy, R);
            innerBg.addColorStop(0, isAgitating ? 'rgba(56, 189, 248, 0.22)' : 'rgba(30, 41, 59, 0.45)');
            innerBg.addColorStop(1, 'rgba(9, 13, 30, 0.82)');
            gCtx.fillStyle = innerBg;
            gCtx.fillRect(cx - R, cy - R, R * 2, R * 2);

            gCtx.save();
            gCtx.translate(cx, cy + R * 0.58);
            const bladeAngle = performance.now() * turbineSpeed * 0.08;
            gCtx.rotate(bladeAngle);
            gCtx.strokeStyle = 'rgba(251, 191, 36, 0.55)';
            gCtx.lineWidth = 4;
            for (let k = 0; k < 4; k++) {
                gCtx.rotate(Math.PI / 2);
                gCtx.beginPath();
                gCtx.moveTo(0, 0);
                gCtx.lineTo(R * 0.42, 0);
                gCtx.stroke();
            }
            gCtx.restore();

            const ballPixelR = R * 0.115;
            for (let i = 0; i < globeBalls.length; i++) {
                const b = globeBalls[i];
                const bx = cx + b.nx * R;
                const by = cy + b.ny * R;
                drawMini3DBall(gCtx, bx, by, ballPixelR, b.num, b.info);
            }

            const glassHighlight = gCtx.createRadialGradient(cx - R * 0.35, cy - R * 0.38, R * 0.05, cx - R * 0.25, cy - R * 0.25, R * 0.85);
            glassHighlight.addColorStop(0, 'rgba(255, 255, 255, 0.38)');
            glassHighlight.addColorStop(0.35, 'rgba(255, 255, 255, 0.08)');
            glassHighlight.addColorStop(1, 'rgba(255, 255, 255, 0)');
            gCtx.fillStyle = glassHighlight;
            gCtx.fillRect(cx - R, cy - R, R * 2, R * 2);

            gCtx.restore();

            // 4. BOLINHA SENDO SUGADA PELO TUBO SUPERIOR
            if (suckedBall) {
                const startY = cy - R * 0.5;
                const endY = tubeTop - R * 0.05;
                const sy = startY + (endY - startY) * suckedBall.progress;
                drawMini3DBall(gCtx, cx, sy, R * 0.13, suckedBall.num, suckedBall.info);
            }

            // 5. ARO METÁLICO EXTERNO
            gCtx.save();
            gCtx.beginPath();
            gCtx.arc(cx, cy, R, 0, Math.PI * 2);
            gCtx.strokeStyle = isAgitating ? '#fde047' : 'rgba(251, 191, 36, 0.85)';
            gCtx.lineWidth = isAgitating ? 5 : 3.5;
            if (isAgitating) {
                gCtx.shadowColor = '#facc15';
                gCtx.shadowBlur = 18;
            }
            gCtx.stroke();
            gCtx.restore();

            // 6. FAÍSCAS DE PALCO
            sparkles.forEach(s => {
                const sx = cx + Math.cos(s.angle) * (R * s.dist);
                const sy = cy + Math.sin(s.angle) * (R * s.dist);
                gCtx.save();
                gCtx.globalAlpha = s.life;
                gCtx.fillStyle = '#fef08a';
                gCtx.beginPath();
                gCtx.arc(sx, sy, s.size, 0, Math.PI * 2);
                gCtx.fill();
                gCtx.restore();
            });
        }

        function drawMini3DBall(ctx, x, y, r, num, info) {
            ctx.save();
            const grad = ctx.createRadialGradient(x - r * 0.3, y - r * 0.3, r * 0.1, x, y, r);
            grad.addColorStop(0, info.lightHex);
            grad.addColorStop(0.55, info.colorHex);
            grad.addColorStop(1, info.darkHex);

            ctx.fillStyle = grad;
            ctx.beginPath();
            ctx.arc(x, y, r, 0, Math.PI * 2);
            ctx.fill();

            ctx.fillStyle = '#ffffff';
            ctx.beginPath();
            ctx.arc(x, y, r * 0.62, 0, Math.PI * 2);
            ctx.fill();

            ctx.fillStyle = '#0f172a';
            ctx.font = `bold ${Math.max(8, Math.floor(r * 0.78))}px Fredoka, sans-serif`;
            ctx.textAlign = 'center';
            ctx.textBaseline = 'middle';
            ctx.fillText(num, x, y + 0.5);
            ctx.restore();
        }

        function globeAnimationLoop(timestamp) {
            updateGlobePhysics();
            renderGlobeCanvas();

            if (isAgitating && timestamp - lastSoundTick > 95) {
                playBallClackSound();
                lastSoundTick = timestamp;
            }

            requestAnimationFrame(globeAnimationLoop);
        }

        /**
         * ============================================================================
         * LÓGICA DO SORTEIO ESTILO PROGRAMA DE TV
         * ============================================================================
         */
        function triggerTVDraw() {
            if (isDrawing) return;

            if (drawnNumbers.length >= TOTAL_BALLS) {
                showToast('Todas as 75 bolas já foram sorteadas!');
                return;
            }

            const drawnSet = new Set(drawnNumbers);
            const available = [];
            for (let i = 1; i <= TOTAL_BALLS; i++) {
                if (!drawnSet.has(i)) available.push(i);
            }

            const chosenNumber = available[Math.floor(Math.random() * available.length)];
            const chosenInfo = getBallInfo(chosenNumber);

            isDrawing = true;
            isAgitating = true;

            const btnDraw = document.getElementById('btn-draw');
            const btnDrawText = document.getElementById('btn-draw-text');
            const statusText = document.getElementById('ball-status-text');

            btnDraw.disabled = true;
            btnDrawText.textContent = 'MISTURANDO O GLOBO...';
            statusText.textContent = 'Agitando as bolinhas...';
            document.getElementById('btn-undo').disabled = true;

            setTimeout(() => {
                suckedBall = {
                    num: chosenNumber,
                    info: chosenInfo,
                    progress: 0
                };
                playSuctionSound();
            }, 1850);

            setTimeout(() => {
                isAgitating = false;
                isDrawing = false;
                drawnNumbers.push(chosenNumber);
                saveStateToStorage();
                syncGlobeBalls();

                const heroBall = document.getElementById('hero-ball');
                heroBall.classList.remove('anim-reveal');
                void heroBall.offsetWidth;
                heroBall.classList.add('anim-reveal');

                playTVFanfareSound();
                updateUI();
            }, 2250);
        }

        /**
         * ============================================================================
         * EDIÇÃO MANUAL DE PEDRINHAS NO QUADRO (COM CONFIRMAÇÃO RÁPIDA)
         * ============================================================================
         */
        function openManualToggleModal(num) {
            if (isDrawing) {
                showToast('Aguarde o sorteio atual terminar antes de alterar o quadro.');
                return;
            }

            pendingManualNumber = num;
            const info = getBallInfo(num);
            const isAlreadyDrawn = drawnNumbers.includes(num);

            const modal = document.getElementById('manual-toggle-modal');
            const ballPreview = document.getElementById('manual-ball-preview');
            const ballLetter = document.getElementById('manual-ball-letter');
            const ballNumber = document.getElementById('manual-ball-number');
            const titleEl = document.getElementById('manual-modal-title');
            const descEl = document.getElementById('manual-modal-desc');
            const confirmBtn = document.getElementById('btn-confirm-manual');

            ballPreview.className = `hero-ball-3d ${info.theme} w-20 h-20 mx-auto mb-3 flex items-center justify-center`;
            ballLetter.textContent = info.letter;
            ballNumber.textContent = padZero(num);

            if (isAlreadyDrawn) {
                titleEl.textContent = `Remover ${info.letter}-${padZero(num)}?`;
                descEl.innerHTML = `O número <strong class="text-white">${info.letter}-${padZero(num)}</strong> será removido dos sorteados e <strong class="text-amber-300">devolvido ao globo</strong>.`;
                confirmBtn.className = 'py-2.5 px-4 rounded-xl bg-rose-600 hover:bg-rose-500 text-white font-bold text-sm shadow-lg transition-all';
                confirmBtn.textContent = 'Remover (Enter)';
            } else {
                titleEl.textContent = `Marcar ${info.letter}-${padZero(num)}?`;
                descEl.innerHTML = `O número <strong class="text-white">${info.letter}-${padZero(num)}</strong> será marcado como sorteado e <strong class="text-emerald-400">retirado do globo</strong>.`;
                confirmBtn.className = 'py-2.5 px-4 rounded-xl bg-emerald-600 hover:bg-emerald-500 text-white font-bold text-sm shadow-lg transition-all';
                confirmBtn.textContent = 'Confirmar (Enter)';
            }

            modal.classList.remove('hidden');
            modal.classList.add('flex');
        }

        function closeManualToggleModal() {
            pendingManualNumber = null;
            const modal = document.getElementById('manual-toggle-modal');
            modal.classList.add('hidden');
            modal.classList.remove('flex');
        }

        function confirmManualToggle() {
            if (pendingManualNumber === null || isDrawing) return;

            const num = pendingManualNumber;
            const info = getBallInfo(num);
            const idx = drawnNumbers.indexOf(num);

            closeManualToggleModal();

            if (idx !== -1) {
                // Estava marcado -> Remove dos sorteados e devolve ao globo
                drawnNumbers.splice(idx, 1);
                saveStateToStorage();
                syncGlobeBalls();
                updateUI();
                playBallClackSound();
                showToast(`Bola ${info.letter}-${padZero(num)} removida e devolvida ao globo.`);
            } else {
                // Não estava marcado -> Adiciona aos sorteados e retira do globo
                drawnNumbers.push(num);
                saveStateToStorage();
                syncGlobeBalls();

                const heroBall = document.getElementById('hero-ball');
                heroBall.classList.remove('anim-reveal');
                void heroBall.offsetWidth;
                heroBall.classList.add('anim-reveal');

                updateUI();
                playTVFanfareSound();
                showToast(`Bola ${info.letter}-${padZero(num)} marcada manualmente!`);
            }
        }

        /**
         * Atualiza todos os elementos visuais da tela
         */
        function updateUI() {
            const totalDrawn = drawnNumbers.length;
            const lastNumber = totalDrawn > 0 ? drawnNumbers[totalDrawn - 1] : null;

            document.getElementById('count-drawn').textContent = totalDrawn;

            const btnDraw = document.getElementById('btn-draw');
            const btnDrawText = document.getElementById('btn-draw-text');
            const btnUndo = document.getElementById('btn-undo');

            btnUndo.disabled = totalDrawn === 0 || isDrawing;

            if (totalDrawn >= TOTAL_BALLS) {
                btnDraw.disabled = true;
                btnDrawText.textContent = 'FIM DAS 75 BOLAS';
            } else if (!isDrawing) {
                btnDraw.disabled = false;
                btnDrawText.textContent = 'SORTEAR BOLA';
            }

            // Bola Sorteada em Destaque
            const heroBall = document.getElementById('hero-ball');
            const heroLetter = document.getElementById('hero-ball-letter');
            const heroNumber = document.getElementById('hero-ball-number');
            const statusText = document.getElementById('ball-status-text');

            if (lastNumber !== null) {
                const info = getBallInfo(lastNumber);
                heroBall.className = `hero-ball-3d ${info.theme} w-28 h-28 sm:w-32 sm:h-32 xl:w-36 xl:h-36 flex items-center justify-center`;
                heroLetter.textContent = info.letter;
                heroLetter.className = 'font-bingo text-lg sm:text-xl font-bold tracking-widest text-slate-700 leading-none';
                heroNumber.textContent = padZero(lastNumber);
                statusText.innerHTML = `<span class="text-amber-300 font-extrabold">Letra ${info.letter}</span> • Nº <span class="text-white font-extrabold">${padZero(lastNumber)}</span>`;
            } else {
                heroBall.className = 'hero-ball-3d theme-idle w-28 h-28 sm:w-32 sm:h-32 xl:w-36 xl:h-36 flex items-center justify-center';
                heroLetter.textContent = 'BINGO';
                heroLetter.className = 'font-bingo text-lg sm:text-xl font-bold tracking-widest text-slate-500 leading-none';
                heroNumber.textContent = '--';
                statusText.textContent = 'Pronto para sortear!';
            }

            renderRecentFiveStrip();

            // Quadro Geral (1 a 75) - Interativo com hover e cursor-pointer
            const drawnSet = new Set(drawnNumbers);
            for (let n = 1; n <= TOTAL_BALLS; n++) {
                const cell = document.getElementById(`board-cell-${n}`);
                if (!cell) continue;

                const info = getBallInfo(n);
                if (drawnSet.has(n)) {
                    const isLast = n === lastNumber;
                    cell.title = `${info.letter}-${padZero(n)} (Sorteado) — Clique para remover`;
                    cell.className = `w-full h-full rounded-lg sm:rounded-xl flex items-center justify-center font-bingo font-bold text-sm sm:text-base xl:text-xl ${info.cellBg} text-white border ${info.border} shadow-md cursor-pointer hover:brightness-110 active:scale-95 transition-all duration-200 ${isLast ? 'last-drawn-cell' : ''}`;
                } else {
                    cell.title = `${info.letter}-${padZero(n)} (No globo) — Clique para marcar`;
                    cell.className = 'w-full h-full rounded-lg sm:rounded-xl flex items-center justify-center font-bingo font-bold text-sm sm:text-base xl:text-xl bg-slate-950/80 hover:bg-slate-800 text-slate-600 hover:text-slate-200 border border-slate-800/80 hover:border-slate-500 cursor-pointer active:scale-95 transition-all duration-200';
                }
            }
        }

        function renderRecentFiveStrip() {
            const strip = document.getElementById('recent-balls-strip');
            if (drawnNumbers.length === 0) {
                strip.innerHTML = '<span class="text-xs text-slate-500 italic">Aguardando 1º sorteio...</span>';
                return;
            }

            const lastFive = [...drawnNumbers].reverse().slice(0, 5);
            strip.innerHTML = '';

            lastFive.forEach((num, idx) => {
                const info = getBallInfo(num);
                const item = document.createElement('div');
                item.className = `w-8 h-8 sm:w-9 sm:h-9 rounded-full ${info.theme} flex items-center justify-center shadow ${idx === 0 ? 'ring-2 ring-amber-300 scale-105' : 'opacity-85'}`;
                item.innerHTML = `
                    <div class="w-6 h-6 sm:w-7 sm:h-7 rounded-full bg-white text-slate-900 flex flex-col items-center justify-center leading-none">
                        <span class="text-[8px] font-black text-slate-600">${info.letter}</span>
                        <span class="font-bingo font-bold text-xs">${padZero(num)}</span>
                    </div>
                `;
                strip.appendChild(item);
            });
        }

        function buildBoardGrid() {
            const gridContainer = document.getElementById('bingo-board-grid');
            gridContainer.innerHTML = '';

            BINGO_COLUMNS.forEach(col => {
                const row = document.createElement('div');
                row.className = 'grid gap-1 sm:gap-1.5 items-stretch h-full';
                row.style.gridTemplateColumns = 'repeat(16, minmax(0, 1fr))';

                const letterBadge = document.createElement('div');
                letterBadge.className = `${col.badgeBg} text-white font-bingo font-bold text-base sm:text-xl xl:text-2xl rounded-lg sm:rounded-xl flex items-center justify-center shadow-md`;
                letterBadge.textContent = col.letter;
                row.appendChild(letterBadge);

                for (let n = col.min; n <= col.max; n++) {
                    const cell = document.createElement('button');
                    cell.type = 'button';
                    cell.id = `board-cell-${n}`;
                    cell.textContent = padZero(n);
                    cell.onclick = () => openManualToggleModal(n);
                    row.appendChild(cell);
                }

                gridContainer.appendChild(row);
            });
        }

        function undoLastBall() {
            if (drawnNumbers.length === 0 || isDrawing) return;
            const removed = drawnNumbers.pop();
            const info = getBallInfo(removed);
            saveStateToStorage();
            syncGlobeBalls();
            updateUI();
            showToast(`Bola ${info.letter}-${padZero(removed)} devolvida ao globo.`);
        }

        /**
         * ============================================================================
         * MODO TELA CHEIA (FULLSCREEN API)
         * ============================================================================
         */
        function toggleFullscreen() {
            if (!document.fullscreenElement) {
                document.documentElement.requestFullscreen().catch(() => {
                    showToast('Seu navegador bloqueou a tela cheia automática.');
                });
            } else {
                document.exitFullscreen().catch(() => {});
            }
        }

        document.addEventListener('fullscreenchange', () => {
            const isFs = Boolean(document.fullscreenElement);
            document.getElementById('fullscreen-icon').textContent = isFs ? '🗗' : '⛶';
            document.getElementById('fullscreen-label').textContent = isFs ? 'Sair Tela Cheia' : 'Tela Cheia';
            setTimeout(resizeGlobeCanvas, 100);
        });

        /**
         * ============================================================================
         * BOTÃO DE RESETAR COM CONTAGEM REGRESSIVA DE 5 SEGUNDOS (ANTI-ERRO)
         * ============================================================================
         */
        function openResetModal() {
            if (isDrawing) return;
            const modal = document.getElementById('reset-modal');
            modal.classList.remove('hidden');
            modal.classList.add('flex');

            clearInterval(resetTimerInterval);
            resetSecondsLeft = 5;

            const btnConfirm = document.getElementById('btn-confirm-reset');
            const numDisplay = document.getElementById('reset-countdown-number');
            const ring = document.getElementById('reset-progress-ring');
            const bar = document.getElementById('reset-progress-bar');

            const circumference = 263.89;

            btnConfirm.disabled = true;
            btnConfirm.textContent = `Aguarde ${resetSecondsLeft}s...`;
            numDisplay.textContent = resetSecondsLeft;
            ring.style.strokeDashoffset = '0';
            bar.style.width = '0%';

            resetTimerInterval = setInterval(() => {
                resetSecondsLeft--;

                if (resetSecondsLeft > 0) {
                    numDisplay.textContent = resetSecondsLeft;
                    btnConfirm.textContent = `Aguarde ${resetSecondsLeft}s...`;
                    const elapsedRatio = (5 - resetSecondsLeft) / 5;
                    ring.style.strokeDashoffset = `${circumference * elapsedRatio}`;
                    bar.style.width = `${elapsedRatio * 100}%`;
                } else {
                    clearInterval(resetTimerInterval);
                    numDisplay.textContent = '✓';
                    ring.style.strokeDashoffset = `${circumference}`;
                    bar.style.width = '100%';
                    btnConfirm.disabled = false;
                    btnConfirm.textContent = 'Confirmar Novo Jogo';
                }
            }, 1000);
        }

        function closeResetModal() {
            clearInterval(resetTimerInterval);
            const modal = document.getElementById('reset-modal');
            modal.classList.add('hidden');
            modal.classList.remove('flex');
        }

        function confirmResetGame() {
            drawnNumbers = [];
            saveStateToStorage();
            syncGlobeBalls();
            updateUI();
            closeResetModal();
            showToast('Novo jogo iniciado! Globo preenchido com as 75 bolas.');
        }

        /**
         * ============================================================================
         * MODAL DE CONFERÊNCIA DE CARTELA
         * ============================================================================
         */
        function openVerifyModal() {
            const modal = document.getElementById('verify-modal');
            modal.classList.remove('hidden');
            modal.classList.add('flex');
            const input = document.getElementById('verify-input');
            input.focus();
            checkCardNumbers();
        }

        function closeVerifyModal() {
            const modal = document.getElementById('verify-modal');
            modal.classList.add('hidden');
            modal.classList.remove('flex');
        }

        function clearVerifyInput() {
            const input = document.getElementById('verify-input');
            input.value = '';
            input.focus();
            checkCardNumbers();
        }

        function checkCardNumbers() {
            const raw = document.getElementById('verify-input').value;
            const resultsBox = document.getElementById('verify-results');
            const summaryBox = document.getElementById('verify-summary');

            const matches = raw.match(/\d+/g);
            if (!matches || matches.length === 0) {
                resultsBox.innerHTML = '<span class="text-xs text-slate-500">Os números aparecerão em verde (já saiu) ou vermelho (não saiu).</span>';
                summaryBox.textContent = '';
                return;
            }

            const uniqueNums = [...new Set(matches.map(n => parseInt(n, 10)))];
            const drawnSet = new Set(drawnNumbers);

            resultsBox.innerHTML = '';
            let validCount = 0;
            let invalidCount = 0;

            uniqueNums.forEach(num => {
                const chip = document.createElement('div');
                if (num < 1 || num > TOTAL_BALLS) {
                    chip.className = 'px-3 py-1 rounded-xl bg-slate-800 border border-slate-600 text-slate-400 font-bingo font-bold text-base';
                    chip.textContent = `${num} (Inválido)`;
                    invalidCount++;
                } else if (drawnSet.has(num)) {
                    const info = getBallInfo(num);
                    chip.className = 'px-3 py-1 rounded-xl bg-emerald-600 border border-emerald-300 text-white font-bingo font-bold text-base shadow flex items-center gap-1';
                    chip.innerHTML = `<span>✅</span><span>${info.letter}-${padZero(num)}</span>`;
                    validCount++;
                } else {
                    const info = getBallInfo(num);
                    chip.className = 'px-3 py-1 rounded-xl bg-rose-600 border border-rose-300 text-white font-bingo font-bold text-base shadow flex items-center gap-1';
                    chip.innerHTML = `<span>❌</span><span>${info.letter}-${padZero(num)}</span>`;
                    invalidCount++;
                }
                resultsBox.appendChild(chip);
            });

            if (invalidCount === 0 && validCount > 0) {
                summaryBox.className = 'mt-3 text-center font-extrabold text-base text-emerald-400';
                summaryBox.textContent = `🎉 CARTELA VÁLIDA! Todos os ${validCount} números já saíram!`;
            } else {
                summaryBox.className = 'mt-3 text-center font-bold text-xs sm:text-sm text-rose-400';
                summaryBox.textContent = `Atenção: ${invalidCount} número(s) conferido(s) ainda NÃO saiu/saíram.`;
            }
        }

        /**
         * ============================================================================
         * EFEITOS SONOROS DE TV (WEB AUDIO API)
         * ============================================================================
         */
        function ensureAudioContext() {
            if (!audioCtx) {
                const AudioContextClass = window.AudioContext || window.webkitAudioContext;
                if (AudioContextClass) audioCtx = new AudioContextClass();
            }
            if (audioCtx && audioCtx.state === 'suspended') audioCtx.resume();
        }

        function toggleSound() {
            soundEnabled = !soundEnabled;
            document.getElementById('sound-icon').textContent = soundEnabled ? '🔊' : '🔇';
            if (soundEnabled) {
                ensureAudioContext();
                playBallClackSound();
            }
        }

        function playBallClackSound() {
            if (!soundEnabled) return;
            ensureAudioContext();
            if (!audioCtx) return;

            const osc = audioCtx.createOscillator();
            const gain = audioCtx.createGain();
            const baseFreq = 650 + Math.random() * 450;

            osc.type = 'triangle';
            osc.frequency.setValueAtTime(baseFreq, audioCtx.currentTime);
            osc.frequency.exponentialRampToValueAtTime(220, audioCtx.currentTime + 0.035);

            gain.gain.setValueAtTime(0.09, audioCtx.currentTime);
            gain.gain.exponentialRampToValueAtTime(0.001, audioCtx.currentTime + 0.035);

            osc.connect(gain);
            gain.connect(audioCtx.destination);
            osc.start();
            osc.stop(audioCtx.currentTime + 0.04);
        }

        function playSuctionSound() {
            if (!soundEnabled) return;
            ensureAudioContext();
            if (!audioCtx) return;

            const osc = audioCtx.createOscillator();
            const gain = audioCtx.createGain();
            osc.type = 'sine';
            osc.frequency.setValueAtTime(280, audioCtx.currentTime);
            osc.frequency.exponentialRampToValueAtTime(880, audioCtx.currentTime + 0.35);

            gain.gain.setValueAtTime(0.12, audioCtx.currentTime);
            gain.gain.exponentialRampToValueAtTime(0.001, audioCtx.currentTime + 0.36);

            osc.connect(gain);
            gain.connect(audioCtx.destination);
            osc.start();
            osc.stop(audioCtx.currentTime + 0.37);
        }

        function playTVFanfareSound() {
            if (!soundEnabled) return;
            ensureAudioContext();
            if (!audioCtx) return;

            const chord = [523.25, 659.25, 783.99, 1046.50];
            chord.forEach((freq, idx) => {
                const osc = audioCtx.createOscillator();
                const gain = audioCtx.createGain();
                const start = audioCtx.currentTime + idx * 0.055;

                osc.type = 'triangle';
                osc.frequency.setValueAtTime(freq, start);

                gain.gain.setValueAtTime(0.16, start);
                gain.gain.exponentialRampToValueAtTime(0.001, start + 0.42);

                osc.connect(gain);
                gain.connect(audioCtx.destination);
                osc.start(start);
                osc.stop(start + 0.43);
            });
        }

        /**
         * ============================================================================
         * PERSISTÊNCIA, CONFETES E INICIALIZAÇÃO
         * ============================================================================
         */
        function saveStateToStorage() {
            try {
                localStorage.setItem(STORAGE_KEY, JSON.stringify({
                    drawnNumbers,
                    title: document.getElementById('board-title').textContent.trim()
                }));
            } catch (e) {}
        }

        function loadStateFromStorage() {
            try {
                const raw = localStorage.getItem(STORAGE_KEY);
                if (!raw) return;
                const data = JSON.parse(raw);
                if (Array.isArray(data.drawnNumbers)) {
                    drawnNumbers = data.drawnNumbers.filter(n => Number.isInteger(n) && n >= 1 && n <= TOTAL_BALLS);
                }
                if (data.title && typeof data.title === 'string') {
                    document.getElementById('board-title').textContent = data.title;
                }
            } catch (e) {}
        }

        let toastTimer = null;
        function showToast(msg) {
            const toast = document.getElementById('toast-message');
            toast.textContent = msg;
            toast.classList.remove('opacity-0');
            clearTimeout(toastTimer);
            toastTimer = setTimeout(() => toast.classList.add('opacity-0'), 3000);
        }

        function launchConfetti() {
            playTVFanfareSound();
            const canvas = document.getElementById('confetti-canvas');
            const ctx = canvas.getContext('2d');
            canvas.width = window.innerWidth;
            canvas.height = window.innerHeight;

            const colors = ['#3b82f6', '#ef4444', '#f59e0b', '#10b981', '#a855f7', '#fde047'];
            const particles = Array.from({ length: 150 }, () => ({
                x: Math.random() * canvas.width,
                y: Math.random() * canvas.height - canvas.height,
                w: Math.random() * 10 + 6,
                h: Math.random() * 6 + 4,
                color: colors[Math.floor(Math.random() * colors.length)],
                vx: (Math.random() - 0.5) * 4,
                vy: Math.random() * 4 + 3,
                rot: Math.random() * 360,
                vRot: (Math.random() - 0.5) * 10
            }));

            let frame = 0;
            function animateConfetti() {
                ctx.clearRect(0, 0, canvas.width, canvas.height);
                particles.forEach(p => {
                    p.x += p.vx;
                    p.y += p.vy;
                    p.rot += p.vRot;
                    ctx.save();
                    ctx.translate(p.x, p.y);
                    ctx.rotate((p.rot * Math.PI) / 180);
                    ctx.fillStyle = p.color;
                    ctx.fillRect(-p.w / 2, -p.h / 2, p.w, p.h);
                    ctx.restore();
                });
                frame++;
                if (frame < 180) requestAnimationFrame(animateConfetti);
                else ctx.clearRect(0, 0, canvas.width, canvas.height);
            }
            animateConfetti();
        }

        window.addEventListener('resize', resizeGlobeCanvas);

        window.addEventListener('DOMContentLoaded', () => {
            buildBoardGrid();
            loadStateFromStorage();
            syncGlobeBalls();
            updateUI();
            resizeGlobeCanvas();
            requestAnimationFrame(globeAnimationLoop);

            const titleEl = document.getElementById('board-title');
            titleEl.addEventListener('blur', saveStateToStorage);
            titleEl.addEventListener('keydown', (e) => {
                if (e.key === 'Enter') {
                    e.preventDefault();
                    titleEl.blur();
                }
            });

            // Atalhos globais de teclado (Sorteio e Modais)
            document.addEventListener('keydown', (e) => {
                const isVerifyOpen = !document.getElementById('verify-modal').classList.contains('hidden');
                const isResetOpen = !document.getElementById('reset-modal').classList.contains('hidden');
                const isManualOpen = !document.getElementById('manual-toggle-modal').classList.contains('hidden');
                const isEditingTitle = document.activeElement === titleEl;

                // Atalhos rápidos dentro do Modal de Confirmação Manual
                if (isManualOpen) {
                    if (e.key === 'Enter') {
                        e.preventDefault();
                        confirmManualToggle();
                    } else if (e.key === 'Escape') {
                        e.preventDefault();
                        closeManualToggleModal();
                    }
                    return;
                }

                if (isVerifyOpen) {
                    if (e.key === 'Escape') closeVerifyModal();
                    return;
                }

                if (isResetOpen) {
                    if (e.key === 'Escape') closeResetModal();
                    return;
                }

                if (isEditingTitle) return;

                if (e.code === 'Space' || e.code === 'Enter') {
                    e.preventDefault();
                    triggerTVDraw();
                }
            });
        });
    </script>
                  </body>
                </html>
