<!DOCTYPE html>
<html lang="ko">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>밤의 서가와 영사실 — 고민 맞춤 작품 큐레이션</title>
  <script src="https://cdn.tailwindcss.com"></script>
  <!-- Pretendard & Noto Serif KR -->
  <link rel="stylesheet" as="style" crossorigin href="https://cdn.jsdelivr.net/gh/orioncactus/pretendard@v1.3.9/dist/web/variable/pretendardvariable.min.css" />
  <link rel="preconnect" href="https://fonts.googleapis.com" />
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin />
  <link href="https://fonts.googleapis.com/css2?family=Noto+Serif+KR:wght@400;600;700&display=swap" rel="stylesheet" />

  <style>
    :root {
      /* 기본(홈/성적 전) 뉴트럴 딥 페이퍼 테마 */
      --bg-base: #15171c;
      --bg-gradient: radial-gradient(circle at 18% 15%, rgba(99, 115, 148, 0.18), transparent 45%),
                     radial-gradient(circle at 82% 85%, rgba(180, 152, 114, 0.12), transparent 50%),
                     linear-gradient(160deg, #14161b 0%, #1c1f26 100%);
      --card-bg: rgba(255, 255, 255, 0.055);
      --card-hover: rgba(255, 255, 255, 0.095);
      --card-border: rgba(255, 255, 255, 0.12);
      --accent: #e0b973;
      --accent-soft: rgba(224, 185, 115, 0.16);
      --accent-text: #181613;
      --text-main: #f3f1ec;
      --text-sub: #b6b2a9;
      --text-muted: #7f7c75;
      --quote-bg: rgba(0, 0, 0, 0.28);
      --glow-color: rgba(224, 185, 115, 0.14);
    }

    /* 1. 성적 테마: 새벽 스탠드 불빛 & 딥 미드나잇 블루 */
    body[data-theme="grades"] {
      --bg-base: #101726;
      --bg-gradient: radial-gradient(circle at 20% 12%, rgba(235, 179, 86, 0.16), transparent 42%),
                     radial-gradient(circle at 85% 80%, rgba(92, 138, 158, 0.2), transparent 52%),
                     linear-gradient(165deg, #0d1320 0%, #162136 55%, #111927 100%);
      --card-bg: rgba(23, 34, 56, 0.72);
      --card-hover: rgba(32, 47, 77, 0.85);
      --card-border: rgba(235, 179, 86, 0.24);
      --accent: #ebb356;
      --accent-soft: rgba(235, 179, 86, 0.16);
      --accent-text: #15120c;
      --text-main: #f4f2ed;
      --text-sub: #bdc5d4;
      --text-muted: #7e8a9e;
      --quote-bg: rgba(9, 14, 24, 0.55);
      --glow-color: rgba(235, 179, 86, 0.16);
    }

    /* 2. 진로 테마: 지평선과 나침반 & 딥 포레스트 틸 / 테라코타 */
    body[data-theme="career"] {
      --bg-base: #101f1d;
      --bg-gradient: radial-gradient(circle at 80% 18%, rgba(217, 127, 90, 0.18), transparent 45%),
                     radial-gradient(circle at 15% 82%, rgba(56, 130, 122, 0.24), transparent 52%),
                     linear-gradient(160deg, #0e1b1a 0%, #152b29 52%, #11211f 100%);
      --card-bg: rgba(20, 42, 40, 0.72);
      --card-hover: rgba(28, 57, 54, 0.86);
      --card-border: rgba(217, 127, 90, 0.26);
      --accent: #e58e69;
      --accent-soft: rgba(229, 142, 105, 0.18);
      --accent-text: #1b110d;
      --text-main: #f4f1ea;
      --text-sub: #b7cbc7;
      --text-muted: #78918c;
      --quote-bg: rgba(9, 20, 19, 0.55);
      --glow-color: rgba(229, 142, 105, 0.16);
    }

    /* 3. 인간관계 테마: 해 질 녘 차 한 잔 & 뮤트 플럼 / 웜 코랄 */
    body[data-theme="relationships"] {
      --bg-base: #21161b;
      --bg-gradient: radial-gradient(circle at 22% 20%, rgba(232, 145, 132, 0.19), transparent 46%),
                     radial-gradient(circle at 82% 78%, rgba(143, 86, 112, 0.22), transparent 50%),
                     linear-gradient(165deg, #1d1317 0%, #2b1c23 55%, #1f1519 100%);
      --card-bg: rgba(46, 30, 37, 0.74);
      --card-hover: rgba(61, 40, 49, 0.88);
      --card-border: rgba(238, 162, 148, 0.25);
      --accent: #eea294;
      --accent-soft: rgba(238, 162, 148, 0.17);
      --accent-text: #1e1211;
      --text-main: #f7f1ef;
      --text-sub: #d3bfc4;
      --text-muted: #967f86;
      --quote-bg: rgba(22, 13, 17, 0.55);
      --glow-color: rgba(238, 162, 148, 0.16);
    }

    /* 4. 외모 테마: 옅은 안개와 거울 빛 & 더스티 라벤더 / 오트 로즈골드 */
    body[data-theme="appearance"] {
      --bg-base: #1b1924;
      --bg-gradient: radial-gradient(circle at 75% 15%, rgba(214, 174, 187, 0.2), transparent 45%),
                     radial-gradient(circle at 20% 85%, rgba(139, 147, 196, 0.2), transparent 52%),
                     linear-gradient(160deg, #181620 0%, #242130 55%, #1b1923 100%);
      --card-bg: rgba(38, 35, 51, 0.72);
      --card-hover: rgba(50, 46, 66, 0.86);
      --card-border: rgba(219, 182, 194, 0.26);
      --accent: #dfb7c4;
      --accent-soft: rgba(223, 183, 196, 0.17);
      --accent-text: #1c1518;
      --text-main: #f5f2f6;
      --text-sub: #c8c3d4;
      --text-muted: #8a8499;
      --quote-bg: rgba(17, 15, 24, 0.55);
      --glow-color: rgba(223, 183, 196, 0.16);
    }

    * {
      box-sizing: border-box;
    }

    body {
      font-family: 'Pretendard Variable', 'Pretendard', -apple-system, BlinkMacSystemFont, sans-serif;
      background-color: var(--bg-base);
      background-image: var(--bg-gradient);
      color: var(--text-main);
      transition: background-color 0.6s ease, color 0.4s ease;
      -webkit-font-smoothing: antialiased;
      overflow-x: hidden;
    }

    .font-serif-kr {
      font-family: 'Noto Serif KR', serif;
    }

    /* 배경 은은한 노이즈 텍스처 & 앰비언트 글로우 */
    .ambient-orb {
      position: fixed;
      top: -10%;
      right: -8%;
      width: 420px;
      height: 420px;
      border-radius: 9999px;
      background: var(--glow-color);
      filter: blur(90px);
      pointer-events: none;
      z-index: 0;
      transition: background 0.7s ease;
    }

    .glass-card {
      background-color: var(--card-bg);
      border: 1px solid var(--card-border);
      backdrop-filter: blur(14px);
      -webkit-backdrop-filter: blur(14px);
      transition: transform 0.24s cubic-bezier(0.22, 1, 0.36, 1),
                  background-color 0.24s ease,
                  border-color 0.35s ease,
                  box-shadow 0.24s ease;
    }

    .option-btn:hover {
      background-color: var(--card-hover);
      border-color: var(--accent);
      transform: translateY(-2px);
      box-shadow: 0 12px 28px -10px rgba(0, 0, 0, 0.45);
    }

    .option-btn:active {
      transform: translateY(0) scale(0.99);
    }

    .accent-badge {
      background-color: var(--accent-soft);
      color: var(--accent);
      border: 1px solid var(--card-border);
    }

    .accent-btn {
      background-color: var(--accent);
      color: var(--accent-text);
      transition: filter 0.2s ease, transform 0.18s ease, background-color 0.4s ease;
    }

    .accent-btn:hover {
      filter: brightness(1.06);
      transform: translateY(-1px);
    }

    .accent-btn:active {
      transform: scale(0.985);
    }

    .quote-box {
      background-color: var(--quote-bg);
      border-left: 3px solid var(--accent);
    }

    /* 화면 & 카드 전환 애니메이션 */
    @keyframes fadeSlideIn {
      from {
        opacity: 0;
        transform: translateY(14px);
      }
      to {
        opacity: 1;
        transform: translateY(0);
      }
    }

    @keyframes cardFlipSwap {
      0% {
        opacity: 0;
        transform: translateX(18px) scale(0.985);
      }
      100% {
        opacity: 1;
        transform: translateX(0) scale(1);
      }
    }

    .animate-step {
      animation: fadeSlideIn 0.42s cubic-bezier(0.22, 1, 0.36, 1) forwards;
    }

    .animate-swap {
      animation: cardFlipSwap 0.36s cubic-bezier(0.22, 1, 0.36, 1) forwards;
    }
  </style>
</head>
<body class="min-h-screen flex flex-col justify-between relative" data-theme="default">
  <div class="ambient-orb" aria-hidden="true"></div>

  <!-- 상단 네비게이션 및 진행도 바 -->
  <header class="relative z-10 w-full max-w-2xl mx-auto px-5 pt-7 pb-3">
    <div class="flex items-center justify-between gap-3">
      <button id="logoResetBtn" type="button" class="text-left group focus:outline-none">
        <span id="themeMoodCaption" class="block text-[11px] tracking-[0.16em] uppercase" style="color: var(--accent);">
          Midnight Curation Room
        </span>
        <h1 class="font-serif-kr text-lg sm:text-xl font-bold tracking-tight group-hover:opacity-80 transition-opacity">
          오늘의 마음, 한 편의 처방
        </h1>
      </button>

      <div class="flex items-center gap-2">
        <span id="stepBadge" class="accent-badge text-xs font-semibold px-3 py-1 rounded-full">
          1 / 3단계
        </span>
      </div>
    </div>

    <!-- 3단계 프로그레스 바 -->
    <div class="mt-4 grid grid-cols-3 gap-2" aria-label="진행 단계">
      <div class="h-1 rounded-full overflow-hidden bg-white/10">
        <div id="prog1" class="h-full w-full transition-all duration-500" style="background-color: var(--accent);"></div>
      </div>
      <div class="h-1 rounded-full overflow-hidden bg-white/10">
        <div id="prog2" class="h-full w-0 transition-all duration-500" style="background-color: var(--accent);"></div>
      </div>
      <div class="h-1 rounded-full overflow-hidden bg-white/10">
        <div id="prog3" class="h-full w-0 transition-all duration-500" style="background-color: var(--accent);"></div>
      </div>
    </div>
  </header>

  <!-- 메인 콘텐츠 영역 -->
  <main class="relative z-10 w-full max-w-2xl mx-auto px-5 py-5 flex-1 flex flex-col justify-center">

    <!-- STEP 1: 1차 질문 (핵심 고민 4가지) -->
    <section id="step1" class="animate-step">
      <div class="mb-7">
        <p class="text-xs sm:text-sm mb-2" style="color: var(--text-sub);">
          고민에 따라 방의 조명과 온도가 달라집니다.
        </p>
        <h2 class="font-serif-kr text-2xl sm:text-3xl font-bold leading-snug">
          요즘 머릿속을 가장 자주<br class="sm:hidden" /> 무겁게 누르는 건 뭐예요?
        </h2>
      </div>

      <div id="worryOptionsGrid" class="grid grid-cols-1 sm:grid-cols-2 gap-3.5"></div>
    </section>

    <!-- STEP 2: 2차 질문 (선택한 고민별 세부 상황) -->
    <section id="step2" class="hidden">
      <div class="mb-6">
        <button id="backToStep1" type="button" class="inline-flex items-center gap-1.5 text-xs font-medium mb-4 py-1.5 px-2.5 -ml-2.5 rounded-lg hover:bg-white/10 transition-colors" style="color: var(--text-sub);">
          <span>← 이전으로</span>
        </button>

        <div class="flex items-center gap-2 mb-2.5">
          <span id="step2WorryTag" class="accent-badge text-xs font-semibold px-3 py-1 rounded-full"></span>
        </div>

        <h2 id="step2QuestionTitle" class="font-serif-kr text-2xl sm:text-3xl font-bold leading-snug"></h2>
        <p class="text-xs sm:text-sm mt-2" style="color: var(--text-sub);">
          지금 마음에 가장 가까운 결을 하나 골라주세요.
        </p>
      </div>

      <div id="subWorryList" class="space-y-3"></div>
    </section>

    <!-- STEP 3: 3차 질문 (매체 선택: 음악, 책, 영화, 드라마) -->
    <section id="step3" class="hidden">
      <div class="mb-6">
        <button id="backToStep2" type="button" class="inline-flex items-center gap-1.5 text-xs font-medium mb-4 py-1.5 px-2.5 -ml-2.5 rounded-lg hover:bg-white/10 transition-colors" style="color: var(--text-sub);">
          <span>← 이전으로</span>
        </button>

        <div class="flex flex-wrap items-center gap-2 mb-2.5">
          <span id="step3WorryTag" class="accent-badge text-xs font-semibold px-3 py-1 rounded-full"></span>
          <span id="step3SubTag" class="text-xs px-2.5 py-1 rounded-full bg-white/10" style="color: var(--text-sub);"></span>
        </div>

        <h2 class="font-serif-kr text-2xl sm:text-3xl font-bold leading-snug">
          오늘 밤엔 어떤 방식으로<br class="sm:hidden" /> 건네받으면 좋을까요?
        </h2>
        <p class="text-xs sm:text-sm mt-2" style="color: var(--text-sub);">
          음악, 책, 영화, 드라마 중 지금 가장 손이 가는 매체를 골라보세요.
        </p>
      </div>

      <div id="mediumGrid" class="grid grid-cols-2 gap-3.5"></div>
    </section>

    <!-- RESULT: 추천 작품 카드 -->
    <section id="resultScreen" class="hidden">
      <!-- 상단 뒤로가기 및 추천 카운터 -->
      <div class="flex items-center justify-between gap-2 mb-4">
        <button id="backToStep3" type="button" class="inline-flex items-center gap-1.5 text-xs font-medium py-1.5 px-2.5 -ml-2.5 rounded-lg hover:bg-white/10 transition-colors" style="color: var(--text-sub);">
          <span>← 매체 다시 고르기</span>
        </button>

        <div class="flex items-center gap-2">
          <span id="resultPoolBadge" class="text-xs px-2.5 py-1 rounded-full bg-white/10" style="color: var(--text-sub);"></span>
          <span id="resultCounter" class="accent-badge text-xs font-bold px-3 py-1 rounded-full">
            추천 1 / 3
          </span>
        </div>
      </div>

      <!-- 추천 카드 본문 -->
      <article id="workCard" class="glass-card rounded-3xl p-6 sm:p-8 shadow-2xl">
        <!-- 상단 태그 & 매체 아이콘 -->
        <div class="flex items-start justify-between gap-4 pb-5 border-b border-white/10">
          <div>
            <div class="flex flex-wrap items-center gap-2 mb-2.5">
              <span id="cardWorryPill" class="accent-badge text-[11px] font-semibold px-2.5 py-0.5 rounded-full"></span>
              <span id="cardSubMatchPill" class="text-[11px] px-2.5 py-0.5 rounded-full bg-white/10" style="color: var(--text-sub);"></span>
            </div>
            <h3 id="cardTitle" class="font-serif-kr text-2xl sm:text-3xl font-bold tracking-tight leading-tight"></h3>
            <p id="cardCreator" class="text-xs sm:text-sm mt-1.5 font-medium" style="color: var(--text-sub);"></p>
          </div>

          <div id="cardMediumIcon" class="shrink-0 w-12 h-12 rounded-2xl flex items-center justify-center text-2xl bg-white/10 border border-white/10" aria-hidden="true">
            🎧
          </div>
        </div>

        <!-- 큐레이터의 진심 어린 감상 노트 -->
        <div class="mt-5">
          <p id="cardCuratorNote" class="text-sm sm:text-[15px] leading-[1.8] whitespace-pre-line" style="color: var(--text-main);"></p>
        </div>

        <!-- 기억해둘 장면 / 구절 / 가사 -->
        <div class="quote-box mt-6 p-4 sm:p-5 rounded-r-2xl">
          <span id="cardQuoteLabel" class="block text-[11px] font-semibold tracking-wider uppercase mb-1.5" style="color: var(--accent);">
            기억해둘 한 줄
          </span>
          <p id="cardQuoteText" class="font-serif-kr text-sm sm:text-[15px] leading-relaxed" style="color: var(--text-main);"></p>
        </div>

        <!-- 감상 팁 -->
        <div class="mt-5 pt-4 border-t border-white/10 flex items-center gap-2.5 text-xs sm:text-sm" style="color: var(--text-sub);">
          <span class="shrink-0 font-semibold" style="color: var(--accent);">추천 타이밍</span>
          <span class="opacity-40">|</span>
          <span id="cardTip"></span>
        </div>
      </article>

      <!-- 한 바퀴 순환 안내 메시지 -->
      <div id="cycleToast" class="hidden mt-3 py-2.5 px-4 rounded-2xl text-xs text-center bg-white/10 border border-white/15" style="color: var(--text-sub);">
        준비된 추천작을 한 바퀴 다 둘러봤어요. 첫 번째 추천부터 다시 이어집니다.
      </div>

      <!-- 하단 액션 버튼 영역 -->
      <div class="mt-5 flex flex-col sm:flex-row gap-3">
        <!-- 핵심 유지 버튼: 다른 추천작 보기 -->
        <button id="nextWorkBtn" type="button" class="accent-btn flex-1 py-3.5 px-5 rounded-2xl font-bold text-sm sm:text-base shadow-lg flex items-center justify-center gap-2 cursor-pointer">
          <svg class="w-4 h-4" fill="none" stroke="currentColor" stroke-width="2.2" viewBox="0 0 24 24">
            <path stroke-linecap="round" stroke-linejoin="round" d="M4 4v5h.582m15.356 2A8.001 8.001 0 004.582 9m0 0H9m11 11v-5h-.581m0 0a8.003 8.003 0 01-15.357-2m15.357 2H15" />
          </svg>
          <span>다른 추천작 보기</span>
        </button>

        <!-- 카드 내용 복사 -->
        <button id="copyBtn" type="button" class="glass-card option-btn py-3.5 px-5 rounded-2xl font-medium text-sm flex items-center justify-center gap-1.5 cursor-pointer">
          <span id="copyBtnLabel">처방전 복사</span>
        </button>
      </div>

      <!-- 처음부터 다시 고르기 -->
      <div class="mt-4 text-center">
        <button id="restartAllBtn" type="button" class="text-xs underline underline-offset-4 py-2 hover:opacity-80 transition-opacity" style="color: var(--text-muted);">
          처음부터 다시 고르기
        </button>
      </div>
    </section>

  </main>

  <footer class="relative z-10 w-full max-w-2xl mx-auto px-5 py-6 text-center text-xs" style="color: var(--text-muted);">
    지나가는 밤을 조금 덜 외롭게 건너는 법
  </footer>

  <textarea id="copyHelper" class="sr-only" aria-hidden="true"></textarea>

  <script>
    /**
     * =========================================================================
     * 1. 기본 메타데이터: 고민 4종 + 세부 질문 + 매체 4종
     * =========================================================================
     */
    const WORRIES = [
      {
        id: 'grades',
        label: '성적',
        emoji: '🕯️',
        themeCaption: 'Late Night Desk · 새벽 책상과 스탠드 불빛',
        shortDesc: '점수표 앞의 허탈감, 남들과의 속도 차이, 책상에 앉기조차 버거운 날들',
        step2Title: '성적 때문에 유독 마음이 무거워지는 순간은 언제인가요?',
        subOptions: [
          { id: 'effort', label: '노력한 만큼 안 나와서 허탈할 때', desc: '밤새워 외우고 풀었는데 결과가 제자리라 억울하고 맥이 빠질 때' },
          { id: 'compare', label: '남들과 비교하며 조급해질 때', desc: '친구들 성적 이야기만 들려도 숨이 막히고 나만 뒤처진 기분이 들 때' },
          { id: 'burnout', label: '아예 손에 안 잡히고 무기력할 때', desc: '해야 한다는 건 아는데 책장을 넘길 힘조차 남아있지 않을 때' }
        ]
      },
      {
        id: 'career',
        label: '진로',
        emoji: '🧭',
        themeCaption: 'Horizon & Compass · 안개 낀 지평선과 나침반',
        shortDesc: '내가 뭘 좋아하는지 모르겠는 막막함, 꿈과 현실 사이의 거리감',
        step2Title: '진로를 떠올릴 때 가장 먼저 올라오는 감정은 어떤 쪽인가요?',
        subOptions: [
          { id: 'unknown', label: '뭘 좋아하는지조차 모르겠을 때', desc: '남들은 꿈이 뚜렷해 보이는데 나만 백지 위에 서 있는 것 같을 때' },
          { id: 'reality', label: '하고 싶은 건 있는데 현실이 막막할 때', desc: '마음 가는 길은 있지만 실패나 현실적인 벽이 자꾸 발목을 잡을 때' },
          { id: 'behind', label: '남들 다 앞서가는 것 같아 불안할 때', desc: '다들 제 자리를 찾아가는 것 같은데 나만 제자리걸음인 기분이 들 때' }
        ]
      },
      {
        id: 'relationships',
        label: '인간관계',
        emoji: '🍵',
        themeCaption: 'Warm Dusk & Tea · 해 질 녘 식어가는 차 한 잔',
        shortDesc: '가까운 사람에게 받은 상처, 무리 속의 고립감, 눈치 보느라 닳아버린 마음',
        step2Title: '사람 사이에서 지금 어떤 피로가 가장 크게 쌓였나요?',
        subOptions: [
          { id: 'hurt', label: '가까운 사람에게 서운하거나 상처받았을 때', desc: '믿었던 말 한마디, 무심한 태도가 자꾸 머릿속에서 맴돌 때' },
          { id: 'lonely', label: '무리 속에서 혼자 겉도는 기분이 들 때', desc: '같이 웃고 떠들다가도 집에 돌아오는 길에 공허함이 밀려올 때' },
          { id: 'people_pleasing', label: '거절 못 하고 눈치 보느라 지쳤을 때', desc: '상대 기분 맞추느라 정작 내 마음은 뒷전으로 미뤄두고 있을 때' }
        ]
      },
      {
        id: 'appearance',
        label: '외모',
        emoji: '🪞',
        themeCaption: 'Soft Mist & Mirror · 새벽 안개와 거울 앞의 시선',
        shortDesc: '거울 속 단점만 확대되는 날, 끝없는 비교, 꾸미는 것조차 지친 순간',
        step2Title: '거울이나 화면을 볼 때 어떤 생각이 가장 먼저 드나요?',
        subOptions: [
          { id: 'flaws', label: '거울 볼 때마다 단점만 크게 보일 때', desc: '남들은 신경도 안 쓸 작은 부분까지 유독 못나 보이고 신경 쓰일 때' },
          { id: 'sns_compare', label: 'SNS 속 타인과 비교하며 위축될 때', desc: '예쁘고 멋진 사람들 피드를 내리다가 내 모습이 초라하게 느껴질 때' },
          { id: 'exhausted', label: '꾸미고 관리하는 것조차 피곤하고 지칠 때', desc: '남들 시선에 맞춰 나를 가꾸는 일 자체가 숙제처럼 버거워졌을 때' }
        ]
      }
    ];

    const MEDIUMS = [
      { id: 'music', label: '음악', icon: '🎧', desc: '이어폰을 꽂고 3분 만에 공기 바꾸기' },
      { id: 'book', label: '책', icon: '📖', desc: '밑줄 긋고 싶은 문장 천천히 씹어 삼키기' },
      { id: 'movie', label: '영화', icon: '🎬', desc: '두 시간 동안 다른 사람의 세계에 잠기기' },
      { id: 'drama', label: '드라마', icon: '📺', desc: '인물들의 시간과 호흡을 곁에 두고 따라가기' }
    ];

    /**
     * =========================================================================
     * 2. 큐레이션 데이터베이스 (고민 4종 × 매체 4종 × 각 3편 = 총 48편)
     * - ai 클리셰 없이 실제 작품의 장면, 가사, 문장, 질감을 살려 작성
     * =========================================================================
     */
    const CURATIONS = {
      /* ===================== [1] 성적 (grades) ===================== */
      grades: {
        music: [
          {
            subMatch: 'effort',
            subLabel: '노력한 만큼 안 나와서 허탈할 때',
            title: '달리기',
            creator: '윤상 (또는 S.E.S. / 옥상달빛 버전) · 1996',
            note: '책상 위에 채점 끝난 시험지를 엎어두고 아무것도 하기 싫을 때 틀어보면 이상하게 목이 메는 곡이에요. "지겨운가요 힘든가요 숨이 턱까지 찼나요" 하고 담담하게 묻는 첫 소절이 억지로 힘내라는 말보다 훨씬 솔직하게 들립니다. 완주하라는 다그침이 아니라, 숨이 턱까지 차오른 지금 이 상태 그대로 이미 충분히 달려왔다고 인정해 주는 목소리가 담겨 있어요.',
            quoteLabel: '기억해둘 가사',
            quote: '“단 한 가지 약속은 틀림없이 끝이 있다는 것 / 끝난 뒤엔 지겨울 만큼 오랫동안 쉴 수 있다는 것”',
            tip: '책상 스탠드만 켜두고 의자 등받이에 기대 눈 감고 들을 때'
          },
          {
            subMatch: 'compare',
            subLabel: '남들과 비교하며 조급해질 때',
            title: 'Square (2017)',
            creator: '백예린 · 2019',
            note: '남들 속도에 맞춰 뛰느라 내 호흡을 완전히 잃어버렸을 때, 경쾌한 기타 리프와 흔들림 없는 보컬이 공기부터 환기해 줍니다. 라이브 영상 속 백예린이 바람을 맞으며 자유롭게 웃는 표정을 떠올리면서 들으면, 숫자 몇 점으로 내 크기가 정해지는 게 아니라는 사실이 피부로 와닿아요. 조급함으로 뻣뻣해진 어깨를 가볍게 풀어주는 곡입니다.',
            quoteLabel: '기억해둘 가사',
            quote: '“I’m not afraid of being different / 네모난 틀 안에 나를 가두지 마”',
            tip: '독서실이나 학원 마치고 집으로 걸어오는 밤길에 볼륨 높여서'
          },
          {
            subMatch: 'burnout',
            subLabel: '아예 손에 안 잡히고 무기력할 때',
            title: '한숨',
            creator: '이하이 · 2016',
            note: '펜을 쥐고 있는데 한 글자도 머리에 안 들어오고 가슴만 답답할 때, 참았던 숨을 길게 내뱉게 만드는 노래예요. 후반부로 갈수록 높게 뻗어 올라가는 보컬이 꽉 막혀 있던 체증을 대신 뚫어주는 느낌을 줍니다. 오늘 하루 공부를 망쳤다는 자책 대신, 그냥 크게 한숨 한 번 쉬고 잠들어도 괜찮다고 등을 쓸어내려 줘요.',
            quoteLabel: '기억해둘 가사',
            quote: '“숨이 벅차올라도 괜찮아요 / 아무도 그댈 탓하진 않아 / 가끔은 실수해도 돼 누구든 그랬으니까”',
            tip: '침대에 눕기 직전, 불을 다 끄고 천장을 보며'
          }
        ],
        book: [
          {
            subMatch: 'effort',
            subLabel: '노력한 만큼 안 나와서 허탈할 때',
            title: '모모',
            creator: '미하엘 엔데 · 1973',
            note: '시간을 아껴서 저축하라는 회색 신사들의 말에 쫓겨 모두가 조급해질 때, 모모는 그저 곁에 앉아 상대의 이야기를 끝까지 들어줍니다. 성적표의 숫자로만 오늘의 가치가 매겨지는 것 같아 허탈할 때 이 책을 펼치면, 우리가 진짜 잃어버리고 있던 건 점수가 아니라 ‘나만의 시간의 감각’이었다는 걸 깨닫게 돼요. 어른이 되어 다시 읽을수록 더 서늘하고 따뜻하게 남는 이야기입니다.',
            quoteLabel: '기억해둘 문장',
            quote: '“한 번에 도로 전체를 생각해서는 안 돼. 다음에 내디딜 한 걸음, 다음에 쉴 한 번의 호흡, 다음에 쓸 비질 한 번만 생각해야 하는 거야.”',
            tip: '문제집을 잠시 덮고 주말 오후 햇볕 드는 창가에서'
          },
          {
            subMatch: 'compare',
            subLabel: '남들과 비교하며 조급해질 때',
            title: '데미안',
            creator: '헤르만 헤세 · 1919',
            note: '남들이 정해놓은 기준과 등수 안에서 ‘좋은 학생’으로 살아가려다 속이 곪아가던 싱클레어가 자기만의 알을 깨고 나오는 과정을 따라갑니다. 친구들의 성적과 내 성적을 저울질하느라 밤잠을 설치는 시기라면, 데미안이 싱클레어에게 건네는 서늘하면서도 단단한 질문들이 큰 울림을 줄 거예요. 남의 궤도가 아니라 내 안의 목소리를 따라가는 용기를 조용히 심어줍니다.',
            quoteLabel: '기억해둘 문장',
            quote: '“새는 알에서 나오려고 투쟁한다. 알은 세계이다. 태어나려는 자는 하나의 세계를 깨뜨려야 한다.”',
            tip: '잠들기 전 30분, 휴대폰을 다른 방에 두고 한 챕터씩'
          },
          {
            subMatch: 'burnout',
            subLabel: '아예 손에 안 잡히고 무기력할 때',
            title: '아몬드',
            creator: '손원평 · 2017',
            note: '감정을 느끼지 못하는 소년 윤재와 거칠게 분노를 터뜨리는 곤이가 서툴게 서로를 이해해 가는 속도가 참 담백하고 빠릅니다. 활자가 눈에 안 들어오는 무기력한 상태에서도 페이지가 술술 넘어갈 만큼 문장이 간결하고 힘이 있어요. 무감각해진 마음에도 결국 작은 온기가 스며드는 순간을 보며 굳어 있던 감각을 다시 깨울 수 있습니다.',
            quoteLabel: '기억해둘 문장',
            quote: '“멀면 먼 대로 할 수 있는 게 있고, 가까우면 가까운 대로 할 수 있는 게 있는 법이다.”',
            tip: '공부가 도저히 안 잡히는 날, 가벼운 에세이 대신 몰입해서'
          }
        ],
        movie: [
          {
            subMatch: 'effort',
            subLabel: '노력한 만큼 안 나와서 허탈할 때',
            title: '빌리 엘리어트',
            creator: '스티븐 달드리 감독 · 2000',
            note: '권투 글러브 대신 발레 슈즈를 신은 빌리가 좁은 골목길과 벽을 향해 숨이 차도록 발을 구르고 도약하는 장면들은, 결과와 상관없이 무언가에 온몸을 던져본 사람만이 아는 벅참을 건넵니다. 당장 성적이 안 나와서 내가 헛수고한 건 아닐까 싶을 때, 서툰 몸짓이 단단한 도약으로 바뀌는 과정을 지켜보세요. 억눌렸던 감정이 한꺼번에 터져 나오는 카타르시스가 있습니다.',
            quoteLabel: '기억해둘 장면',
            quote: '“춤을 출 때면 전 다 잊어버려요. 마치 사라지는 것 같아요. 몸 전체가 변하면서 불이 붙은 것처럼요.”',
            tip: '시험이 끝난 날 밤, 혼자 방에서 소리 키우고 볼 때'
          },
          {
            subMatch: 'compare',
            subLabel: '남들과 비교하며 조급해질 때',
            title: '세 얼간이',
            creator: '라지쿠마르 히라니 감독 · 2009',
            note: '1등부터 꼴등까지 줄 세우고 성적표로 사람의 등급을 매기는 공대 기숙사 한복판에서, 란초는 엉뚱한 질문과 유쾌한 장난으로 그 견고한 벽을 허물어버립니다. 경쟁에 지쳐 웃음기마저 사라진 날, 배꼽 잡고 웃다가 마지막엔 코끝이 찡해지는 이 영화만큼 확실한 처방이 없어요. 점수보다 ‘배우는 즐거움’ 자체가 무엇이었는지 다시 기억나게 합니다.',
            quoteLabel: '기억해둘 대사',
            quote: '“알 이즈 웰(All is well). 마음은 쉽게 겁을 먹으니까, 괜찮다고 속여주는 거야.”',
            tip: '스트레스가 극에 달해 웃음이 절실한 주말 저녁에'
          },
          {
            subMatch: 'burnout',
            subLabel: '아예 손에 안 잡히고 무기력할 때',
            title: '리틀 포레스트',
            creator: '임순례 감독 · 2018',
            note: '임용고시에 떨어지고 편의점 도시락으로 끼니를 때우던 혜원이 고향으로 내려와 직접 배추를 뽑고 밤조림을 만드는 사계절을 그립니다. 아무것도 못 하고 멈춰 서 있는 것 같아 죄책감이 들 때, 사각사각 썰리는 채소 소리와 김이 모락모락 나는 밥상을 보고 있으면 쫓기던 호흡이 자연스레 느려져요. 잠깐 멈춰 서서 내 끼니부터 챙기는 시간이 결코 낭비가 아님을 보여줍니다.',
            quoteLabel: '기억해둘 대사',
            quote: '“남들보다 조금 늦으면 어때. 나만의 작은 숲을 찾으면 되지.”',
            tip: '맛있는 야식이나 따뜻한 차 한 잔 옆에 두고'
          }
        ],
        drama: [
          {
            subMatch: 'effort',
            subLabel: '노력한 만큼 안 나와서 허탈할 때',
            title: '스물다섯 스물하나',
            creator: '정지현 연출 · 권도은 극본 · 2022',
            note: '매번 졌지만 패배를 쌓아 올려 자기만의 계단을 만들어가는 나희도의 치열함이 유독 오래 남는 드라마입니다. 노력해도 벽에 부딪혀 좌절하는 밤, 비를 맞으며 공중전화 부스에서 울다가도 다음 날 다시 칼을 쥐는 희도의 태도가 묘한 오기를 불러일으켜요. 지는 법을 배운 사람만이 결국 단단해질 수 있다는 걸 청춘의 여름 냄새와 함께 건넵니다.',
            quoteLabel: '기억해둘 대사',
            quote: '“너는 매번 졌지만, 그 패배들을 모아서 계단을 만들었어. 이제 네 계단이 제일 높아.”',
            tip: '마음이 꺾여 다시 책상 앞에 앉기 싫을 때 1~4화 몰아보기'
          },
          {
            subMatch: 'compare',
            subLabel: '남들과 비교하며 조급해질 때',
            title: '일타 스캔들',
            creator: '유제원 연출 · 양희승 극본 · 2023',
            note: '치열한 입시 전쟁터 한복판에서도 반찬가게 사장 행선과 딸 해이가 서로를 챙기는 다정한 온기가 중심을 잡아줍니다. 성적과 등급 때문에 가족이나 친구와 날이 서 있을 때, 이 드라마 속 사람 냄새 나는 식탁 풍경이 뾰족해진 마음을 누그러뜨려 줘요. 1등이 아니어도 떳떳하고 단단하게 살아가는 사람들의 얼굴이 큰 위안이 됩니다.',
            quoteLabel: '기억해둘 대사',
            quote: '“인생이 수학 문제처럼 정답이 딱 떨어지면 얼마나 좋겠니. 틀려도 다시 풀면 되는 거지.”',
            tip: '저녁 식사하면서 가볍고 따뜻하게 웃고 싶을 때'
          },
          {
            subMatch: 'burnout',
            subLabel: '아예 손에 안 잡히고 무기력할 때',
            title: '멜로가 체질',
            creator: '이병헌 연출·극본 · 2019',
            note: '각자의 상처와 슬럼프를 안고 한집에 모여 사는 서른 살 친구들의 말맛 나는 수다가 무기력한 공기를 단숨에 바꿔놓습니다. 거창한 성공 신화 대신, 오늘 하루 겨우 버텨낸 서로에게 농담을 건네며 안주를 나누는 장면들이 참 현실적이고 유쾌해요. 아무것도 하기 싫어 누워만 있는 날, 툭툭 던지는 대사들을 듣다 보면 피식 웃음이 새어 나옵니다.',
            quoteLabel: '기억해둘 대사',
            quote: '“힘들 때 힘내라는 말은 너무 무책임하잖아. 그냥 오늘 하루 잘 버텼다고 해줘.”',
            tip: '아무 생각 없이 누워 킬킬거리며 기분 전환하고 싶을 때'
          }
        ]
      },

      /* ===================== [2] 진로 (career) ===================== */
      career: {
        music: [
          {
            subMatch: 'unknown',
            subLabel: '뭘 좋아하는지조차 모르겠을 때',
            title: '항해',
            creator: '악동뮤지션 (AKMU) · 2019',
            note: '지도도 나침반도 없이 망망대해에 떠 있는 것 같을 때, 웅장한 파도 소리처럼 밀려오는 첼로와 어쿠스틱 기타 선율이 마음을 붙들어 줍니다. 목적지가 아직 안 보여도 배가 물 위에 떠 있다는 사실 자체가 이미 항해의 시작이라는 걸 담담하게 노래해요. 답을 당장 못 찾았어도 괜찮다는 여백을 선물하는 곡입니다.',
            quoteLabel: '기억해둘 가사',
            quote: '“이유는 묻지 마 그냥 가고 싶으니까 / 저 수평선 너머엔 뭐가 있을까”',
            tip: '창밖 풍경이 스쳐 지나가는 버스나 지하철 창가 자리에서'
          },
          {
            subMatch: 'reality',
            subLabel: '하고 싶은 건 있는데 현실이 막막할 때',
            title: '뜨거운 여름밤은 가고 남은 건 볼품없지만',
            creator: '잔나비 · 2016',
            note: '현실적인 조건과 실패할까 봐 두려운 마음 사이에서 자꾸 꿈을 접으려 할 때, 서툰 진심 하나만으로 버텼던 기억을 깨워주는 곡이에요. 투박하지만 진심이 꾹꾹 눌러 담긴 보컬이 계산기를 두드리느라 식어버린 가슴에 다시 불씨를 지핍니다. 볼품없어 보여도 내가 진짜 원했던 그 마음을 쉽게 버리지 말자고 다짐하게 돼요.',
            quoteLabel: '기억해둘 가사',
            quote: '“그리워하면 언젠간 만나게 되는 / 어느 영화와 같은 일들이 이루어져 가기를”',
            tip: '밤공기 마시며 혼자 오래 걷고 싶은 저녁에'
          },
          {
            subMatch: 'behind',
            subLabel: '남들 다 앞서가는 것 같아 불안할 때',
            title: '달팽이',
            creator: '패닉 · 1995',
            note: '빠르게 질주하는 세상 속에서 나만 느리게 기어가는 것 같아 초조할 때, 이적의 깊고 차분한 목소리가 느린 보폭의 가치를 일깨워 줍니다. 남들보다 늦게 출발해도, 돌아가도 결국 나만의 바다에 닿을 수 있다는 믿음이 담담한 멜로디 위에 얹혀 있어요. 조급함을 내려놓고 내 속도를 인정하게 만드는 오래된 명곡입니다.',
            quoteLabel: '기억해둘 가사',
            quote: '“언젠간 나도 저 바다로 갈 거야 / 거기서 난 모든 걸 잊고 숨 쉴 거야”',
            tip: '이력서나 진로 고민 노트를 덮고 조용히 숨 고를 때'
          }
        ],
        book: [
          {
            subMatch: 'unknown',
            subLabel: '뭘 좋아하는지조차 모르겠을 때',
            title: '나는 나로 살기로 했다',
            creator: '김수현 · 2016',
            note: '남들이 정해놓은 ‘그럴듯한 어른의 조건’에 나를 끼워 맞추느라 정작 내가 뭘 원했는지 잊어버린 사람들에게 명쾌한 기준선을 그어줍니다. 일러스트와 함께 호흡이 짧게 끊어지는 구성이라, 머릿속이 복잡해서 긴 글이 안 읽힐 때도 부담 없이 펼칠 수 있어요. 남의 시선이 아니라 내 취향과 결을 먼저 존중하는 연습을 돕습니다.',
            quoteLabel: '기억해둘 문장',
            quote: '“어른이 된다는 건, 누구의 정답도 아닌 나만의 오답 노트를 만들어가는 일이다.”',
            tip: '카페 구석 자리에서 밑줄 그을 펜 하나 챙겨 읽을 때'
          },
          {
            subMatch: 'reality',
            subLabel: '하고 싶은 건 있는데 현실이 막막할 때',
            title: '연금술사',
            creator: '파울로 코엘료 · 1988',
            note: '안정적인 양치기 생활을 뒤로하고 피라미드를 향해 떠난 산티아고가 사막에서 숱한 실패와 두려움을 겪으며 자기만의 ‘자아의 신화’를 찾아가는 여정입니다. 현실적인 벽 앞에서 한 발짝 내딛기가 망설여질 때, 길 위에서 만나는 우연과 표지들을 믿어보게 만드는 힘이 있어요. 무모해 보이는 선택조차 결국 나를 성장시키는 재료가 된다는 걸 보여줍니다.',
            quoteLabel: '기억해둘 문장',
            quote: '“자네가 무언가를 간절히 원할 때, 온 우주는 자네의 소망이 실현되도록 도와준다네.”',
            tip: '중요한 선택이나 도전을 앞두고 마음이 흔들릴 때'
          },
          {
            subMatch: 'behind',
            subLabel: '남들 다 앞서가는 것 같아 불안할 때',
            title: '불안 세대 (또는 모리와 함께한 화요일)',
            creator: '미치 앨봄 · 1997',
            note: '성공과 속도에 쫓겨 살던 제자 미치가 죽음을 앞둔 옛 스승 모리 교수를 매주 화요일마다 찾아가 나누는 대화를 담았습니다. 남들보다 뒤처질까 봐 전전긍긍하던 시선을 잠시 거두고, 내 인생에서 진짜 중요한 우선순위가 무엇인지 차분히 돌아보게 해요. 다 읽고 나면 조급함 대신 단단한 평온함이 남습니다.',
            quoteLabel: '기억해둘 문장',
            quote: '“남들과 비교하는 순간, 너는 네 삶의 주인이 아니라 구경꾼이 되어버린다.”',
            tip: '주말 아침, 따뜻한 커피와 함께 천천히 완독하기'
          }
        ],
        movie: [
          {
            subMatch: 'unknown',
            subLabel: '뭘 좋아하는지조차 모르겠을 때',
            title: '소울',
            creator: '피트 닥터 감독 · 2020',
            note: '거창한 꿈과 재능이 있어야만 가치 있는 삶이라고 믿었던 조 가드너가, 떨어지는 단풍잎 씨앗과 피자 한 조각, 지하철의 노랫소리 속에서 ‘살아있음의 감각’을 발견하는 순간이 압권입니다. 아직 뚜렷한 진로나 꿈을 찾지 못해 스스로가 텅 빈 것처럼 느껴질 때, 지금 내 일상을 채우는 작은 설렘들부터 들여다보게 해줘요.',
            quoteLabel: '기억해둘 대사',
            quote: '“목적지가 아니라, 지금 이 순간 숨 쉬고 걷는 감각 자체가 삶의 불꽃이야.”',
            tip: '불 꺼진 거실에서 이어폰 끼고 사운드에 집중하며'
          },
          {
            subMatch: 'reality',
            subLabel: '하고 싶은 건 있는데 현실이 막막할 때',
            title: '월터의 상상은 현실이 된다',
            creator: '벤 스틸러 감독 · 2013',
            note: '16년 동안 현상소 지하실에서 남들의 모험 사진만 인화하던 월터가 잃어버린 25번 필름을 찾아 그린란드와 아이슬란드로 뛰어드는 순간, 화면이 탁 트이며 가슴까지 시원해집니다. 머릿속으로만 걱정하느라 첫발을 떼지 못하고 있다면, 일단 몸을 움직여 부딪혀보는 설렘을 이 영화가 대신 전염시켜 줄 거예요.',
            quoteLabel: '기억해둘 대사',
            quote: '“세상을 보고 무수한 장애물을 넘어 벽을 허물고 더 가까이 다가가 느끼는 것. 그것이 인생의 목적이다.”',
            tip: '답답한 방 안에서 벗어나 광활한 풍경이 보고 싶을 때'
          },
          {
            subMatch: 'behind',
            subLabel: '남들 다 앞서가는 것 같아 불안할 때',
            title: '패터슨',
            creator: '짐 자무쉬 감독 · 2016',
            note: '매일 같은 시각에 일어나 시리얼을 먹고 버스를 운전하며, 틈틈이 비밀 노트에 시를 적는 패터슨의 일주일을 조용히 따라갑니다. 화려한 성취나 빠른 성공은 없지만, 자기만의 리듬으로 하루를 성실히 건너는 사람의 단단한 품격이 고스란히 전해져요. 남들 속도에 휘둘리지 않고 내 자리를 지키는 힘을 얻게 됩니다.',
            quoteLabel: '기억해둘 장면',
            quote: '“백지 위에 한 줄씩 적어 내려가는 순간, 평범한 하루는 세상에 단 하나뿐인 시가 된다.”',
            tip: '조용한 새벽이나 비 오는 오후, 혼자 차분히 감상할 때'
          }
        ],
        drama: [
          {
            subMatch: 'unknown',
            subLabel: '뭘 좋아하는지조차 모르겠을 때',
            title: '브람스를 좋아하세요?',
            creator: '조영민 연출 · 류보리 극본 · 2020',
            note: '경영학과를 졸업하고 다시 음대에 진학했지만 재능의 한계와 현실 앞에서 망설이는 채송아의 조용한 걸음을 따라갑니다. 요란하게 꿈을 외치는 대신, 좋아한다는 마음 하나를 조심스럽게 확인하고 자기만의 결론을 내려가는 과정이 참 섬세해요. 아직 확신이 서지 않아 머뭇거리는 사람에게 다정한 동행이 되어줍니다.',
            quoteLabel: '기억해둘 대사',
            quote: '“좋아하는 마음이 꼭 재능과 비례하지 않아도, 그 시간들이 나를 헛되게 만들지는 않아요.”',
            tip: '클래식 선율이 흐르는 밤, 혼자 조용히 몰입하고 싶을 때'
          },
          {
            subMatch: 'reality',
            subLabel: '하고 싶은 건 있는데 현실이 막막할 때',
            title: '이태원 클라쓰',
            creator: '김성윤 연출 · 조광진 극본 · 2020',
            note: '아무것도 가진 것 없는 바닥에서 시작해 자기만의 원칙과 고집으로 작은 포차 ‘단밤’을 키워내는 박새로이의 직진이 속을 뻥 뚫어줍니다. 현실적인 조건 때문에 시작조차 겁이 날 때, 계산보다 소신을 밀어붙이는 에너지가 뜨거운 추진력을 불어넣어 줘요. 막막한 안개를 뚫고 나아갈 뚝심이 필요할 때 꺼내 보기 좋습니다.',
            quoteLabel: '기억해둘 대사',
            quote: '“지금 당장 좀 힘들어도, 내 소신에 대가가 없는 그런 삶을 살고 싶습니다.”',
            tip: '망설임을 깨고 뜨거운 에너지를 충전하고 싶을 때'
          },
          {
            subMatch: 'behind',
            subLabel: '남들 다 앞서가는 것 같아 불안할 때',
            title: '미생',
            creator: '김원석 연출 · 정윤정 극본 · 2014',
            note: '바둑 프로 입단에 실패하고 스펙 하나 없이 종합상사 인턴으로 들어간 장그래가 서툴게 복사기 앞에서 버텨내는 모든 날들이 생생하게 살아 있습니다. 남들보다 늦게 시작해 매일 벽에 부딪히는 것 같을 때, 결국 자신만의 방식으로 한 수씩 바둑돌을 놓아가는 장면들이 깊은 울림을 줘요. 늦은 출발이 결코 패배가 아님을 증명하는 작품입니다.',
            quoteLabel: '기억해둘 대사',
            quote: '“길이란 걷는 것이 아니라, 걸으면서 나아가는 것이 중요하다. 나아가지 못하면 길은 없다.”',
            tip: '퇴근길이나 공부 마친 밤, 내일의 버팀목이 필요할 때'
          }
        ]
      },

      /* ===================== [3] 인간관계 (relationships) ===================== */
      relationships: {
        music: [
          {
            subMatch: 'hurt',
            subLabel: '가까운 사람에게 서운하거나 상처받았을 때',
            title: '그때 헤어지면 돼',
            creator: '로이킴 · 2018',
            note: '가까운 사람과의 어긋남 앞에서 내 마음이 좁은 건지, 상대가 변한 건지 밤새 곱씹게 될 때 조용히 곁을 지켜주는 곡이에요. 담담한 어쿠스틱 기타 반주 위에 얹힌 솔직한 고백이, 억지로 쿨한 척하며 삼켰던 서운함을 자연스럽게 풀어줍니다. 관계의 끝을 미리 걱정하기보다 지금 내 상처받은 마음부터 먼저 다독이게 해요.',
            quoteLabel: '기억해둘 가사',
            quote: '“남들이 뭐라 하는 게 뭐가 중요해요 / 서로가 없으면 죽을 것 같은데”',
            tip: '메시지 창을 열었다 닫았다 하며 밤잠 설칠 때'
          },
          {
            subMatch: 'lonely',
            subLabel: '무리 속에서 혼자 겉도는 기분이 들 때',
            title: '밤편지',
            creator: '아이유 · 2017',
            note: '사람들 틈에서 실컷 웃고 돌아왔는데 막상 현관문을 닫자마자 서늘한 공허함이 밀려올 때, 반딧불이처럼 은은하게 방 안을 채워주는 노래입니다. 누군가에게 거창한 말로 설명하지 않아도, 조용히 내 안부를 묻고 잠자리를 챙겨주는 다정한 온기가 담겨 있어요. 혼자 있는 밤이 외로움이 아니라 고요한 휴식으로 바뀌는 순간을 경험할 수 있습니다.',
            quoteLabel: '기억해둘 가사',
            quote: '“이 밤 그날의 반딧불을 당신의 창 가까이 보낼게요 / 음 사랑한다는 말이에요”',
            tip: '모임이 끝난 뒤 혼자 집으로 돌아가는 밤길에'
          },
          {
            subMatch: 'people_pleasing',
            subLabel: '거절 못 하고 눈치 보느라 지쳤을 때',
            title: '나에게로의 초대',
            creator: '정경화 · 1997',
            note: '남들 기분 맞추고 착한 사람으로 남으려 애쓰느라 정작 내 안의 목소리를 꾹 눌러왔다면, 이 곡의 시원하고 단단한 에너지가 막힌 속을 뚫어줍니다. 타인의 시선에서 벗어나 오롯이 ‘나’를 중심에 세우는 당당함이 멜로디 전체에 흐르고 있어요. 이제는 눈치 보지 말고 내 마음의 문부터 먼저 열자고 외치게 됩니다.',
            quoteLabel: '기억해둘 가사',
            quote: '“너에게 나를 보낸다 / 진정한 나를 찾기 위해”',
            tip: '거절하지 못해 후회되는 날, 이어폰 볼륨을 한 칸 높이고'
          }
        ],
        book: [
          {
            subMatch: 'hurt',
            subLabel: '가까운 사람에게 서운하거나 상처받았을 때',
            title: '우리가 빛의 속도로 갈 수 없다면',
            creator: '김초엽 · 2019',
            note: '서로 다른 감각과 언어를 가진 존재들이 끝내 서로를 이해하려고 손을 뻗는 SF 단편집입니다. 가까운 사람에게 오해를 받거나 마음이 닿지 않아 서운할 때, 우리가 원래부터 얼마나 다른 우주에서 온 존재들인지 떠올리게 해줘요. 상대를 원망하는 마음을 잠시 내려놓고 관계의 거리를 서늘하면서도 따뜻하게 바라보게 합니다.',
            quoteLabel: '기억해둘 문장',
            quote: '“우리가 서로를 완전히 이해할 수는 없더라도, 이해하려 애쓰는 그 기울기만큼은 진심이었으니까.”',
            tip: '서운한 마음을 차분히 가라앉히고 싶은 비 오는 저녁에'
          },
          {
            subMatch: 'lonely',
            subLabel: '무리 속에서 혼자 겉도는 기분이 들 때',
            title: '편의점 인간',
            creator: '무라타 사야카 · 2016',
            note: '세상이 정해놓은 ‘평범한 관계와 소속감’의 틀에 맞추지 못해 겉돌던 주인공 게이코가 자기만의 방식으로 세상과 호흡하는 이야기입니다. 무리 속에서 억지로 대화를 이어가며 소외감을 느꼈던 사람이라면, 게이코의 서늘하고 명쾌한 시선에 묘한 해방감을 느끼게 될 거예요. 모두와 똑같이 어울리지 않아도 괜찮다는 당당함을 건넵니다.',
            quoteLabel: '기억해둘 문장',
            quote: '“나는 내가 편안하게 숨 쉴 수 있는 나만의 부품 자리를 찾았을 뿐이다.”',
            tip: '사람들에게 지쳐 혼자만의 시간이 간절한 주말에'
          },
          {
            subMatch: 'people_pleasing',
            subLabel: '거절 못 하고 눈치 보느라 지쳤을 때',
            title: '미움받을 용기',
            creator: '기시미 이치로, 고가 후미타케 · 2013',
            note: '타인의 기대를 충족시키기 위해 내 감정을 억누르는 것이 곧 ‘타인의 과제’를 짊어지는 일이라는 아들러 심리학의 통찰이 대화 형식으로 명쾌하게 펼쳐집니다. 거절하면 미움받을까 봐 늘 웃으며 고개를 끄덕였던 습관을 객관적으로 돌아보게 해줘요. 읽고 나면 관계의 무게중심을 남이 아닌 나에게로 옮길 수 있습니다.',
            quoteLabel: '기억해둘 문장',
            quote: '“남이 나를 어떻게 생각할지는 그 사람의 과제이지, 내가 통제할 수 있는 일이 아니다.”',
            tip: '무리한 부탁을 또 들어주고 난 뒤 현타가 올 때'
          }
        ],
        movie: [
          {
            subMatch: 'hurt',
            subLabel: '가까운 사람에게 서운하거나 상처받았을 때',
            title: '윤희에게',
            creator: '임대형 감독 · 2019',
            note: '하얀 눈이 소복이 쌓인 오타루의 골목길을 조용히 걸으며, 오랫동안 마음속에 묻어두었던 안부를 꺼내는 두 사람의 이야기가 수채화처럼 번집니다. 가까운 사람과의 관계에서 상처받고 마음을 닫아버렸을 때, 소리 높여 따지지 않고도 진심이 닿는 다정한 방식이 마음을 녹여줘요. 엔딩 크레딧이 올라갈 때쯤 얼어 있던 마음이 한결 부드러워집니다.',
            quoteLabel: '기억해둘 대사',
            quote: '“나도 네 꿈을 꿔. 오랫동안 잊고 지냈던 나를 다시 만나는 꿈을.”',
            tip: '조용한 밤, 따뜻한 차 한 잔과 함께 혼자 감상할 때'
          },
          {
            subMatch: 'lonely',
            subLabel: '무리 속에서 혼자 겉도는 기분이 들 때',
            title: '비포 선라이즈',
            creator: '리처드 링클레이터 감독 · 1995',
            note: '기차에서 우연히 만난 두 사람이 비엔나의 밤거리를 함께 걸으며 음악, 죽음, 외로움에 대해 밤새 솔직한 대화를 나눕니다. 겉도는 일상 대화에 지쳐 ‘진짜 내 이야기를 들어줄 사람’이 그리울 때, 두 사람의 눈빛과 호흡을 따라가다 보면 마치 내가 그 밤 산책에 함께한 것처럼 충만해져요. 연결된다는 감각이 무엇인지 가장 아름답게 보여줍니다.',
            quoteLabel: '기억해둘 대사',
            quote: '“이 세상에 마법이 있다면, 그건 누군가를 이해하려고 온전히 귀 기울이는 순간일 거야.”',
            tip: '가슴 트이는 진솔한 대화가 고픈 밤에'
          },
          {
            subMatch: 'people_pleasing',
            subLabel: '거절 못 하고 눈치 보느라 지쳤을 때',
            title: '프란시스 하',
            creator: '노아 바움백 감독 · 2012',
            note: '가장 친한 친구 소피와의 관계가 예전 같지 않다는 걸 깨닫고 홀로서기를 시작하는 프란시스의 좌충우돌 일상이 흑백 화면 속에서 경쾌하게 펼쳐집니다. 남에게 맞추느라 정작 내 삶의 중심을 잃어버렸을 때, 서툴지만 자기만의 리듬을 찾아 뉴욕 거리를 춤추듯 내달리는 프란시스의 모습이 통쾌한 해방감을 줍니다.',
            quoteLabel: '기억해둘 장면',
            quote: '“사람들로 가득 찬 방 안에서, 설명하지 않아도 통하는 한 사람과 눈이 마주치는 순간.”',
            tip: '관계의 피로감을 털어내고 산뜻하게 기분 전환할 때'
          }
        ],
        drama: [
          {
            subMatch: 'hurt',
            subLabel: '가까운 사람에게 서운하거나 상처받았을 때',
            title: '우리들의 블루스',
            creator: '김규태 연출 · 노희경 극본 · 2022',
            note: '제주 오일장을 배경으로 가족, 친구, 연인 사이에서 가장 깊은 상처를 주고받으면서도 끝내 서로를 외면하지 못하는 사람들의 이야기를 옴니버스로 풀어냅니다. 가까울수록 더 서툴고 모진 말을 내뱉게 되는 인간의 연약함을 있는 그대로 비춰주어, 서운했던 마음을 조금 더 넓은 시선으로 이해하게 돼요. 실컷 울고 나면 마음이 맑아지는 작품입니다.',
            quoteLabel: '기억해둘 대사',
            quote: '“우리가 언제부터 그렇게 완벽했다고, 서툰 거 조금씩 봐주면서 살면 안 되나.”',
            tip: '가까운 사람과 다투고 마음이 꽉 막혀 있을 때'
          },
          {
            subMatch: 'lonely',
            subLabel: '무리 속에서 혼자 겉도는 기분이 들 때',
            title: '나의 해방일지',
            creator: '김석윤 연출 · 박해영 극본 · 2022',
            note: '서울로 출퇴근하는 삼 남매와 말수 적은 구씨가 각자의 고립감 속에서 ‘추앙’이라는 낯선 단어로 서로의 존재를 확인해 가는 과정이 압권입니다. 여럿이 함께 있어도 채워지지 않던 공허함을 정확히 짚어내는 대사들이 마치 내 일기장을 들킨 것처럼 서늘하고 먹먹해요. 외로움을 억지로 지우려 하지 않고 그 자체로 존중받게 해주는 드라마입니다.',
            quoteLabel: '기억해둘 대사',
            quote: '“나를 추앙해요. 가득 채워지게. 나는 한 번도 채워진 적이 없어.”',
            tip: '늦은 밤, 혼자 조용히 대사 하나하나 곱씹으며 볼 때'
          },
          {
            subMatch: 'people_pleasing',
            subLabel: '거절 못 하고 눈치 보느라 지쳤을 때',
            title: '청춘시대',
            creator: '이태곤 연출 · 박연선 극본 · 2016',
            note: '거절하지 못해 늘 손해 보고 눈치만 보던 새내기 유은재가 셰어하우스 벨에포크에 입주해 저마다 개성 강한 하우스메이트들과 부딪히며 자기 목소리를 내기 시작합니다. 착한 아이 콤플렉스 때문에 속으로만 삭이던 사람이 처음으로 “싫다”고 말하는 순간의 통쾌함이 생생하게 그려져요. 관계 속에서 나를 지키는 연습을 함께 하게 됩니다.',
            quoteLabel: '기억해둘 대사',
            quote: '“참는 게 착한 게 아니더라. 내가 망가지면서까지 맞춰줄 필요는 없었어.”',
            tip: '눈치 보느라 지친 하루 끝에 통쾌한 대리만족이 필요할 때'
          }
        ]
      },

      /* ===================== [4] 외모 (appearance) ===================== */
      appearance: {
        music: [
          {
            subMatch: 'flaws',
            subLabel: '거울 볼 때마다 단점만 크게 보일 때',
            title: 'Palette (Feat. G-DRAGON)',
            creator: '아이유 · 2017',
            note: '거울 속 내 모습이 어색하고 못나 보일 때, 스물다섯의 아이유가 자기 자신의 취향과 생김새를 하나씩 인정해 가는 담담한 목소리가 큰 힘이 됩니다. 남들의 기준에 맞춘 화려함 대신, 내가 좋아하는 색깔과 내 얼굴의 선을 차분히 받아들이는 태도가 곡 전체에 배어 있어요. 거울 앞의 날 선 시선을 부드럽게 거두게 해주는 노래입니다.',
            quoteLabel: '기억해둘 가사',
            quote: '“이제 조금 알 것 같아 날 / 긴 머리보다 반듯이 자른 단발이 좋아”',
            tip: '외출 준비하며 거울 앞에서 자꾸 옷을 갈아입게 될 때'
          },
          {
            subMatch: 'sns_compare',
            subLabel: 'SNS 속 타인과 비교하며 위축될 때',
            title: 'Scars To Your Beautiful',
            creator: 'Alessia Cara · 2015',
            note: '보정된 사진과 완벽한 몸매의 기준 속에서 스스로를 깎아내리고 있을 때, 힘 있는 비트와 직설적인 가사가 정신을 번쩍 들게 합니다. 세상이 정해놓은 미의 기준을 따르기 위해 너 자신을 바꾸지 말라는 메시지가 군더더기 없이 담겨 있어요. 스마트폰 화면을 끄고 고개를 꼿꼿이 들게 만드는 에너지를 줍니다.',
            quoteLabel: '기억해둘 가사',
            quote: '“You don’t have to change a thing, the world could change its heart”',
            tip: 'SNS를 보다가 기분이 가라앉았을 때, 앱을 닫고 바로 재생'
          },
          {
            subMatch: 'exhausted',
            subLabel: '꾸미고 관리하는 것조차 피곤하고 지칠 때',
            title: '어푸 (Ah puh)',
            creator: '아이유 · 2021',
            note: '매일 완벽하게 세팅하고 관리하느라 숨이 턱까지 찼을 때, 시원한 파도 소리처럼 톡톡 튀는 리듬이 모든 긴장을 날려버립니다. 조금 헝클어지고 망가지면 어떠냐는 장난스러운 태도가 ‘늘 예쁘고 단정해야 한다’는 강박을 가볍게 비웃어 줘요. 세수만 하고 편한 티셔츠 차림으로 춤추고 싶어지는 곡입니다.',
            quoteLabel: '기억해둘 가사',
            quote: '“이 파도에 날 맡겨볼래 / 어푸 어푸 숨을 크게 쉬고”',
            tip: '화장을 지우고 편한 잠옷으로 갈아입은 직후에'
          }
        ],
        book: [
          {
            subMatch: 'flaws',
            subLabel: '거울 볼 때마다 단점만 크게 보일 때',
            title: '어린 왕자',
            creator: '앙투안 드 생텍쥐페리 · 1943',
            note: '수천 송이의 똑같은 장미꽃들 사이에서 어린 왕자가 자기 별의 장미를 특별하게 여긴 건, 완벽해서가 아니라 함께 보낸 시간과 돌봄 때문이었습니다. 거울 속 내 작은 결점들만 확대해서 바라보느라 나 전체를 미워하고 있을 때, 진짜 가치 있는 건 겉으로 드러난 윤곽이 아니라 내 안의 고유한 결이라는 걸 다시 일깨워 줍니다.',
            quoteLabel: '기억해둘 문장',
            quote: '“가장 중요한 것은 눈에 보이지 않아. 마음으로 보아야만 잘 볼 수 있단다.”',
            tip: '스스로에게 유독 가혹해지는 밤, 머리맡에서 천천히'
          },
          {
            subMatch: 'sns_compare',
            subLabel: 'SNS 속 타인과 비교하며 위축될 때',
            title: '빨강 머리 앤',
            creator: '루시 모드 몽고메리 · 1908',
            note: '자신의 주근깨와 빨간 머리카락을 콤플렉스로 여겨 염색약 사고까지 치던 앤이, 결국 그 주근깨와 함께 당당하고 사랑스러운 자신만의 세계를 피워내는 과정이 유쾌하게 그려집니다. 남들과 똑같은 예쁨이 아니라, 나만의 엉뚱함과 생기가 사람을 얼마나 매력적으로 만드는지 앤의 수다를 따라가다 보면 자연스레 깨닫게 돼요.',
            quoteLabel: '기억해둘 문장',
            quote: '“내일은 아직 아무것도 실수하지 않은 새로운 날이라고 생각하면 기분이 좋아지지 않나요?”',
            tip: '비교하는 마음 때문에 위축된 주말 오후, 기분 전환용으로'
          },
          {
            subMatch: 'exhausted',
            subLabel: '꾸미고 관리하는 것조차 피곤하고 지칠 때',
            title: '그냥, 사람',
            creator: '홍은전 · 2020',
            note: '완벽하고 매끈한 몸만이 정상인 것처럼 여겨지는 시선 너머에서, 저마다의 몸과 속도로 살아가는 존재들의 이야기를 기록한 에세이입니다. 외모를 가꾸고 평가받는 피로감에 지쳤을 때 이 책을 읽으면, 내 몸이 남에게 보여주기 위한 전시품이 아니라 오늘 하루를 살아낸 소중한 집이라는 사실이 깊이 와닿아요.',
            quoteLabel: '기억해둘 문장',
            quote: '“모든 몸은 그 자체로 이미 완성된 하나의 세계이며, 누구의 허락도 필요하지 않다.”',
            tip: '겉모습에 대한 강박을 내려놓고 마음을 쉬게 하고 싶을 때'
          }
        ],
        movie: [
          {
            subMatch: 'flaws',
            subLabel: '거울 볼 때마다 단점만 크게 보일 때',
            title: '미스 리틀 선샤인',
            creator: '조나단 데이턴, 발레리 페리스 감독 · 2006',
            note: '큰 뿔테안경에 통통한 배를 가진 일곱 살 올리브가 ‘미스 리틀 선샤인’ 미인대회 무대 위에서 세상의 기준 따윈 아랑곳하지 않고 막춤을 추는 클라이맥스는 볼 때마다 짜릿합니다. 남들이 정한 예쁨의 기준에 맞추려 애쓰느라 주눅 들어 있었다면, 올리브와 가족들의 엉뚱하고 당당한 무대가 모든 콤플렉스를 한 방에 날려버릴 거예요.',
            quoteLabel: '기억해둘 대사',
            quote: '“진짜 루저는 실패할까 봐 두려워서 아예 시도조차 하지 않는 사람이야.”',
            tip: '주눅 든 어깨를 펴고 통쾌하게 웃고 싶은 날에'
          },
          {
            subMatch: 'sns_compare',
            subLabel: 'SNS 속 타인과 비교하며 위축될 때',
            title: '아이 필 프리티',
            creator: '애비 콘, 마크 실버스테인 감독 · 2018',
            note: '외모 콤플렉스 때문에 늘 구석에 숨어 지내던 르네가 머리를 부딪친 뒤 자신이 세상에서 가장 아름다운 여자가 되었다고 착각하면서 벌어지는 소동극입니다. 겉모습은 단 1밀리미터도 바뀌지 않았지만, 스스로를 사랑하고 당당하게 걷기 시작하자 주변의 시선과 기회가 완전히 달라지는 모습이 유쾌하면서도 묵직한 메시지를 남깁니다.',
            quoteLabel: '기억해둘 대사',
            quote: '“나를 가장 못나게 보던 건 다른 사람이 아니라 바로 나 자신이었어.”',
            tip: '거울 앞에서 자꾸 작아지는 날, 가볍고 유쾌하게 볼 때'
          },
          {
            subMatch: 'exhausted',
            subLabel: '꾸미고 관리하는 것조차 피곤하고 지칠 때',
            title: '카모메 식당',
            creator: '오기가미 나오코 감독 · 2006',
            note: '핀란드 헬싱키의 작은 식당에서 매일 단정한 파란 앞치마를 두르고 정성껏 주먹밥을 쥐는 사치에의 담백한 일상이 펼쳐집니다. 화려한 치장이나 과시 없이도, 자기 자신을 단정하게 돌보고 맛있는 음식을 나누는 사람의 얼굴이 얼마나 편안하고 아름다운지 보여줘요. 겉치레에 지친 마음을 차분히 씻어주는 영화입니다.',
            quoteLabel: '기억해둘 대사',
            quote: '“하고 싶지 않은 일은 하지 않을 뿐이에요. 그러다 보면 자연스러운 얼굴이 나오죠.”',
            tip: '화려한 자극 대신 담백하고 고요한 휴식이 필요할 때'
          }
        ],
        drama: [
          {
            subMatch: 'flaws',
            subLabel: '거울 볼 때마다 단점만 크게 보일 때',
            title: '내 아이디는 강남미인',
            creator: '최성범 연출 · 최수영 극본 · 2018',
            note: '외모 때문에 겪었던 상처를 지우고 싶어 성형을 택했지만, 여전히 남들의 시선과 점수 매기기 속에서 불안해하는 미래가 진짜 자존감을 찾아가는 이야기입니다. 겉모습이 바뀌어도 결국 내 안의 두려움을 마주하고 스스로를 긍정해야 비로소 자유로워진다는 과정을 솔직하게 그려내어 깊은 공감을 줍니다.',
            quoteLabel: '기억해둘 대사',
            quote: '“남들이 정한 기준에 나를 맞추려다 보면, 평생 내 얼굴을 사랑할 수 없게 돼.”',
            tip: '외모에 대한 시선 때문에 마음이 위축될 때'
          },
          {
            subMatch: 'sns_compare',
            subLabel: 'SNS 속 타인과 비교하며 위축될 때',
            title: '그 해 우리는',
            creator: '김윤진 연출 · 이나은 극본 · 2021',
            note: '완벽해 보이는 겉모습 뒤에 각자의 결핍과 콤플렉스를 숨기고 살던 최웅과 국연수가 서로의 가장 솔직하고 서툰 민낯을 마주하며 화해하는 시간들이 풋풋하게 담겨 있습니다. SNS 속 보정된 타인의 삶과 나를 비교하며 초라해질 때, 조금 부족하고 찌질한 모습까지도 사랑스러워 보이는 두 사람의 시선이 따뜻한 위로를 건넵니다.',
            quoteLabel: '기억해둘 대사',
            quote: '“네가 대단해서가 아니라, 그냥 너라서 충분히 괜찮아.”',
            tip: '초여름 바람 부는 저녁, 설레고 따뜻한 여운이 필요할 때'
          },
          {
            subMatch: 'exhausted',
            subLabel: '꾸미고 관리하는 것조차 피곤하고 지칠 때',
            title: '술꾼도시여자들',
            creator: '김정식 연출 · 위소영 극본 · 2021',
            note: '퇴근 후 화장 번진 얼굴로 산발이 된 채 소주잔을 기울이며 거침없이 웃고 우는 세 친구의 에너지가 압도적입니다. 예쁘게 보여야 한다는 긴장을 1도 남겨두지 않고 온몸으로 감정을 터뜨리는 장면들을 보고 있으면, 남들 시선 의식하느라 뻣뻣하게 굳어 있던 마음이 통쾌하게 풀려요.',
            quoteLabel: '기억해둘 대사',
            quote: '“남 눈치 보면서 예쁘게 살 바엔, 내 맘대로 못생기게 웃으면서 살래!”',
            tip: '꾸미는 것도, 착한 척도 다 귀찮아진 금요일 밤에'
          }
        ]
      }
    };

    /**
     * =========================================================================
     * 3. 상태 관리 및 렌더링 엔진
     * =========================================================================
     */
    const state = {
      worryId: null,
      subWorryId: null,
      mediumId: null,
      queue: [],       // 현재 (worryId + mediumId) 풀에서 정렬된 추천작 배열
      pointer: 0       // queue 내 현재 인덱스
    };

    const dom = {
      body: document.body,
      themeMoodCaption: document.getElementById('themeMoodCaption'),
      stepBadge: document.getElementById('stepBadge'),
      prog1: document.getElementById('prog1'),
      prog2: document.getElementById('prog2'),
      prog3: document.getElementById('prog3'),

      step1: document.getElementById('step1'),
      step2: document.getElementById('step2'),
      step3: document.getElementById('step3'),
      resultScreen: document.getElementById('resultScreen'),

      worryOptionsGrid: document.getElementById('worryOptionsGrid'),
      step2WorryTag: document.getElementById('step2WorryTag'),
      step2QuestionTitle: document.getElementById('step2QuestionTitle'),
      subWorryList: document.getElementById('subWorryList'),

      step3WorryTag: document.getElementById('step3WorryTag'),
      step3SubTag: document.getElementById('step3SubTag'),
      mediumGrid: document.getElementById('mediumGrid'),

      resultPoolBadge: document.getElementById('resultPoolBadge'),
      resultCounter: document.getElementById('resultCounter'),
      workCard: document.getElementById('workCard'),
      cardWorryPill: document.getElementById('cardWorryPill'),
      cardSubMatchPill: document.getElementById('cardSubMatchPill'),
      cardTitle: document.getElementById('cardTitle'),
      cardCreator: document.getElementById('cardCreator'),
      cardMediumIcon: document.getElementById('cardMediumIcon'),
      cardCuratorNote: document.getElementById('cardCuratorNote'),
      cardQuoteLabel: document.getElementById('cardQuoteLabel'),
      cardQuoteText: document.getElementById('cardQuoteText'),
      cardTip: document.getElementById('cardTip'),
      cycleToast: document.getElementById('cycleToast')
    };

    // 초기화
    function init() {
      renderStep1();
      renderStep3Mediums();
      bindEvents();
    }

    // 테마 전환 (고민 ID에 따라 body[data-theme] 변경)
    function applyWorryTheme(worryId) {
      if (!worryId) {
        dom.body.setAttribute('data-theme', 'default');
        dom.themeMoodCaption.textContent = 'Midnight Curation Room';
        return;
      }
      const worry = WORRIES.find(w => w.id === worryId);
      dom.body.setAttribute('data-theme', worry.id);
      dom.themeMoodCaption.textContent = worry.themeCaption;
    }

    // 1단계 카드 렌더링
    function renderStep1() {
      dom.worryOptionsGrid.innerHTML = '';
      WORRIES.forEach(worry => {
        const btn = document.createElement('button');
        btn.type = 'button';
        btn.className = 'glass-card option-btn text-left p-5 sm:p-6 rounded-3xl flex flex-col justify-between min-h-[138px] cursor-pointer focus:outline-none';
        btn.innerHTML = `
          <div class="flex items-center justify-between mb-3">
            <span class="text-2xl sm:text-3xl" aria-hidden="true">${worry.emoji}</span>
            <span class="text-xs px-2.5 py-0.5 rounded-full bg-white/10" style="color: var(--text-sub);">선택하기 →</span>
          </div>
          <div>
            <h3 class="font-serif-kr text-xl font-bold mb-1.5">${worry.label}</h3>
            <p class="text-xs sm:text-[13px] leading-relaxed" style="color: var(--text-sub);">${worry.shortDesc}</p>
          </div>
        `;
        btn.addEventListener('click', () => {
          state.worryId = worry.id;
          applyWorryTheme(worry.id);
          renderStep2(worry);
          goToScreen(2);
        });
        dom.worryOptionsGrid.appendChild(btn);
      });
    }

    // 2단계 세부 질문 렌더링
    function renderStep2(worry) {
      dom.step2WorryTag.textContent = `${worry.emoji} ${worry.label}`;
      dom.step2QuestionTitle.textContent = worry.step2Title;
      dom.subWorryList.innerHTML = '';

      worry.subOptions.forEach(sub => {
        const btn = document.createElement('button');
        btn.type = 'button';
        btn.className = 'glass-card option-btn w-full text-left p-5 rounded-2xl flex items-center justify-between gap-4 cursor-pointer focus:outline-none';
        btn.innerHTML = `
          <div>
            <h3 class="font-bold text-base sm:text-lg mb-1">${sub.label}</h3>
            <p class="text-xs sm:text-sm leading-relaxed" style="color: var(--text-sub);">${sub.desc}</p>
          </div>
          <span class="shrink-0 text-sm" style="color: var(--accent);">→</span>
        `;
        btn.addEventListener('click', () => {
          state.subWorryId = sub.id;
          dom.step3WorryTag.textContent = `${worry.emoji} ${worry.label}`;
          dom.step3SubTag.textContent = sub.label;
          goToScreen(3);
        });
        dom.subWorryList.appendChild(btn);
      });
    }

    // 3단계 매체 카드 렌더링
    function renderStep3Mediums() {
      dom.mediumGrid.innerHTML = '';
      MEDIUMS.forEach(medium => {
        const btn = document.createElement('button');
        btn.type = 'button';
        btn.className = 'glass-card option-btn text-left p-5 sm:p-6 rounded-3xl flex flex-col justify-between min-h-[144px] cursor-pointer focus:outline-none';
        btn.innerHTML = `
          <div class="flex items-center justify-between mb-3">
            <span class="text-3xl" aria-hidden="true">${medium.icon}</span>
            <span class="text-xs" style="color: var(--accent);">추천 보기 →</span>
          </div>
          <div>
            <h3 class="font-serif-kr text-xl font-bold mb-1">${medium.label}</h3>
            <p class="text-xs leading-relaxed" style="color: var(--text-sub);">${medium.desc}</p>
          </div>
        `;
        btn.addEventListener('click', () => {
          state.mediumId = medium.id;
          prepareQueueAndShowResult();
        });
        dom.mediumGrid.appendChild(btn);
      });
    }

    // 선택한 (고민 + 매체) 풀에서 2단계 세부 상황에 맞는 작품을 1순위로 배치하고 나머지 순환 큐 구성
    function prepareQueueAndShowResult() {
      const pool = CURATIONS[state.worryId][state.mediumId] || [];
      const primary = pool.filter(item => item.subMatch === state.subWorryId);
      const secondary = pool.filter(item => item.subMatch !== state.subWorryId);

      state.queue = [...primary, ...secondary];
      state.pointer = 0;
      dom.cycleToast.classList.add('hidden');

      renderResultCard(false);
      goToScreen(4);
    }

    // 결과 카드 렌더링
    function renderResultCard(animateSwap = true) {
      const worry = WORRIES.find(w => w.id === state.worryId);
      const medium = MEDIUMS.find(m => m.id === state.mediumId);
      const work = state.queue[state.pointer];
      const total = state.queue.length;

      if (animateSwap) {
        dom.workCard.classList.remove('animate-swap');
        void dom.workCard.offsetWidth;
        dom.workCard.classList.add('animate-swap');
      }

      dom.resultPoolBadge.textContent = `${worry.label} · ${medium.label}`;
      dom.resultCounter.textContent = `추천 ${state.pointer + 1} / ${total}`;

      dom.cardWorryPill.textContent = `${worry.emoji} ${worry.label} 처방`;
      dom.cardSubMatchPill.textContent = work.subLabel;
      dom.cardTitle.textContent = work.title;
      dom.cardCreator.textContent = work.creator;
      dom.cardMediumIcon.textContent = medium.icon;
      dom.cardCuratorNote.textContent = work.note;
      dom.cardQuoteLabel.textContent = work.quoteLabel;
      dom.cardQuoteText.textContent = work.quote;
      dom.cardTip.textContent = work.tip;
    }

    // '다른 추천작 보기' 클릭 시 중복 없이 순환
    function handleNextWork() {
      const total = state.queue.length;
      if (total <= 1) return;

      if (state.pointer + 1 >= total) {
        state.pointer = 0;
        dom.cycleToast.classList.remove('hidden');
      } else {
        state.pointer += 1;
        dom.cycleToast.classList.add('hidden');
      }
      renderResultCard(true);
    }

    // 화면 전환 및 상단 프로그레스 업데이트
    function goToScreen(stepNumber) {
      const sections = [dom.step1, dom.step2, dom.step3, dom.resultScreen];
      sections.forEach(sec => {
        sec.classList.add('hidden');
        sec.classList.remove('animate-step');
      });

      const target = sections[stepNumber - 1];
      target.classList.remove('hidden');
      void target.offsetWidth;
      target.classList.add('animate-step');

      if (stepNumber === 1) {
        dom.stepBadge.textContent = '1 / 3단계';
        dom.prog1.style.width = '100%';
        dom.prog2.style.width = '0%';
        dom.prog3.style.width = '0%';
      } else if (stepNumber === 2) {
        dom.stepBadge.textContent = '2 / 3단계';
        dom.prog1.style.width = '100%';
        dom.prog2.style.width = '100%';
        dom.prog3.style.width = '0%';
      } else if (stepNumber === 3) {
        dom.stepBadge.textContent = '3 / 3단계';
        dom.prog1.style.width = '100%';
        dom.prog2.style.width = '100%';
        dom.prog3.style.width = '100%';
      } else {
        dom.stepBadge.textContent = '처방 완료';
        dom.prog1.style.width = '100%';
        dom.prog2.style.width = '100%';
        dom.prog3.style.width = '100%';
      }

      window.scrollTo({ top: 0, behavior: 'smooth' });
    }

    // 추천 카드 클립보드 복사
    function handleCopyCard() {
      const worry = WORRIES.find(w => w.id === state.worryId);
      const medium = MEDIUMS.find(m => m.id === state.mediumId);
      const work = state.queue[state.pointer];

      const text = `[오늘의 마음, 한 편의 처방]\n고민: ${worry.label} (${work.subLabel})\n추천 ${medium.label}: ${work.title} — ${work.creator}\n\n${work.note}\n\n${work.quoteLabel}: ${work.quote}\n추천 타이밍: ${work.tip}`;

      const helper = document.getElementById('copyHelper');
      helper.value = text;
      helper.select();
      try {
        document.execCommand('copy');
        const label = document.getElementById('copyBtnLabel');
        label.textContent = '복사 완료!';
        setTimeout(() => {
          label.textContent = '처방전 복사';
        }, 1800);
      } catch (e) {
        console.error(e);
      }
    }

    function resetAll() {
      state.worryId = null;
      state.subWorryId = null;
      state.mediumId = null;
      applyWorryTheme(null);
      goToScreen(1);
    }

    function bindEvents() {
      document.getElementById('logoResetBtn').addEventListener('click', resetAll);
      document.getElementById('restartAllBtn').addEventListener('click', resetAll);

      document.getElementById('backToStep1').addEventListener('click', () => {
        applyWorryTheme(null);
        goToScreen(1);
      });
      document.getElementById('backToStep2').addEventListener('click', () => goToScreen(2));
      document.getElementById('backToStep3').addEventListener('click', () => goToScreen(3));

      document.getElementById('nextWorkBtn').addEventListener('click', handleNextWork);
      document.getElementById('copyBtn').addEventListener('click', handleCopyCard);
    }

    window.addEventListener('DOMContentLoaded', init);
  </script>
</body>
</html>
