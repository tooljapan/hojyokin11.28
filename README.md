<!DOCTYPE html>
<html lang="ja">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>補助金・助成金申請サポート｜営業パートナー専用 履修ダッシュボード</title>
  <script src="https://cdn.tailwindcss.com"></script>
  <link rel="preconnect" href="https://fonts.googleapis.com">
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
  <link href="https://fonts.googleapis.com/css2?family=Noto+Sans+JP:wght@400;500;700;900&display=swap" rel="stylesheet">
  <style>
    body {
      font-family: 'Noto Sans JP', sans-serif;
      background-color: #f8fafc;
      color: #0f172a;
    }
    .card-hover {
      transition: transform 0.2s ease, box-shadow 0.2s ease;
    }
    .card-hover:hover {
      transform: translateY(-2px);
      box-shadow: 0 12px 24px -8px rgba(15, 23, 42, 0.08);
    }
  </style>
</head>
<body class="min-h-screen flex flex-col">

  <!-- Header -->
  <header class="bg-gradient-to-r from-slate-900 via-blue-950 to-slate-900 text-white shadow-lg">
    <div class="max-w-5xl mx-auto px-4 sm:px-6 py-8 sm:py-10">
      <div class="flex flex-col md:flex-row md:items-center md:justify-between gap-6">
        <div>
          <div class="inline-flex items-center gap-2 px-3 py-1 rounded-full bg-blue-500/20 border border-blue-400/30 text-blue-200 text-xs font-bold tracking-wider mb-3">
            <span class="w-2 h-2 rounded-full bg-emerald-400 animate-pulse"></span>
            PARTNER ONBOARDING PORTAL
          </div>
          <h1 class="text-2xl sm:text-3xl font-black tracking-tight leading-snug">
            営業パートナー専用<br class="sm:hidden" />履修ダッシュボード
          </h1>
          <p class="text-slate-300 text-sm sm:text-base mt-2">
            全4本の解説動画を順番に視聴し、専用リンクを受け取って紹介活動をスタートしましょう。
          </p>
        </div>

        <!-- Progress Card -->
        <div class="bg-white/10 backdrop-blur-md border border-white/15 rounded-2xl p-5 min-w-[260px]">
          <div class="flex items-center justify-between text-xs font-bold text-blue-200 mb-1.5">
            <span>現在の履修進捗</span>
            <span id="progress-percent" class="text-base text-white font-black">0%</span>
          </div>
          <div class="w-full bg-slate-800/80 rounded-full h-3 overflow-hidden mb-2.5">
            <div id="progress-bar" class="bg-gradient-to-r from-emerald-400 to-teal-300 h-3 rounded-full transition-all duration-500" style="width: 0%"></div>
          </div>
          <div class="flex items-center justify-between text-xs text-slate-300">
            <span>完了：<strong id="completed-count" class="text-white">0</strong> / 4 講座</span>
            <button onclick="resetProgress()" class="text-slate-400 hover:text-white underline transition">リセット</button>
          </div>
        </div>
      </div>
    </div>
  </header>

  <!-- Main Content -->
  <main class="flex-1 max-w-5xl w-full mx-auto px-4 sm:px-6 py-8 space-y-10">

    <!-- Notice / Viewing Environment Guide -->
    <section class="grid grid-cols-1 md:grid-cols-2 gap-4">
      <div class="bg-white border border-slate-200 rounded-2xl p-5 shadow-sm flex items-start gap-4">
        <div class="w-11 h-11 rounded-xl bg-amber-50 border border-amber-200 flex items-center justify-center text-amber-600 shrink-0">
          <svg class="w-6 h-6" fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M13 10V3L4 14h7v7l9-11h-7z"/></svg>
        </div>
        <div>
          <span class="text-xs font-bold text-amber-600 uppercase tracking-wider">STEP TO START</span>
          <h2 class="text-base font-bold text-slate-900 mt-0.5">活動開始までの流れ</h2>
          <p class="text-xs sm:text-sm text-slate-600 mt-1.5 leading-relaxed">
            まずは全4本の動画をご視聴ください。すべて履修完了後、連絡手段より<strong>「専用リンク」</strong>とご依頼いただければ個別リンクを発行いたします。
          </p>
        </div>
      </div>

      <div class="bg-white border border-slate-200 rounded-2xl p-5 shadow-sm flex items-start gap-4">
        <div class="w-11 h-11 rounded-xl bg-blue-50 border border-blue-200 flex items-center justify-center text-blue-600 shrink-0">
          <svg class="w-6 h-6" fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M9.75 17L9 20l-1 1h8l-1-1-.75-3M3 13h18M5 17h14a2 2 0 002-2V5a2 2 0 00-2-2H5a2 2 0 00-2 2v10a2 2 0 002 2z"/></svg>
        </div>
        <div>
          <span class="text-xs font-bold text-blue-600 uppercase tracking-wider">VIEWING GUIDE</span>
          <h2 class="text-base font-bold text-slate-900 mt-0.5">動画の視聴環境について</h2>
          <p class="text-xs sm:text-sm text-slate-600 mt-1.5 leading-relaxed">
            PCからは『動画』として視聴可能です。スマホ端末で音声・文字起こしのみ表示される場合は、<strong>PC視聴</strong>または<strong>スライド資料</strong>をご活用ください。
          </p>
        </div>
      </div>
    </section>

    <!-- Curriculum Section -->
    <section>
      <div class="flex items-center justify-between mb-5">
        <div>
          <h2 class="text-xl font-black text-slate-900 flex items-center gap-2">
            <span class="w-1.5 h-6 bg-blue-600 rounded-full inline-block"></span>
            学習カリキュラム（全4本）
          </h2>
          <p class="text-xs sm:text-sm text-slate-500 mt-1">
            Day1から順番にご視聴ください。視聴が終わったら右側の「視聴完了にする」を押して進捗を記録できます。
          </p>
        </div>
      </div>

      <!-- Completion Banner (Hidden until all 4 are done) -->
      <div id="all-completed-banner" class="hidden mb-6 bg-gradient-to-r from-emerald-600 to-teal-600 text-white rounded-2xl p-6 shadow-md">
        <div class="flex flex-col sm:flex-row sm:items-center justify-between gap-4">
          <div class="flex items-start gap-4">
            <div class="w-12 h-12 rounded-full bg-white/20 flex items-center justify-center shrink-0 text-2xl">
              🎉
            </div>
            <div>
              <h3 class="text-lg font-black">全4講座の履修完了おめでとうございます！</h3>
              <p class="text-emerald-50 text-sm mt-1">
                下記の「専用リンク発行手順」に沿って、いまき宛に<strong>「専用リンク」</strong>とコメントして個別リンクをお受け取りください！
              </p>
            </div>
          </div>
          <a href="#link-issue-section" class="inline-flex items-center justify-center px-5 py-2.5 bg-white text-emerald-700 font-bold text-sm rounded-xl hover:bg-emerald-50 transition shrink-0 shadow-sm">
            リンク発行手順を見る ↓
          </a>
        </div>
      </div>

      <!-- Video Cards Container -->
      <div id="curriculum-list" class="space-y-4"></div>
    </section>

    <!-- Triple Reward System Section -->
    <section class="bg-white border border-slate-200 rounded-3xl p-6 sm:p-8 shadow-sm">
      <div class="flex flex-col sm:flex-row sm:items-center justify-between gap-2 mb-6">
        <div>
          <span class="inline-block px-3 py-1 rounded-full bg-amber-100 text-amber-800 text-xs font-black tracking-wide mb-2">
            REWARD SYSTEM UPGRADE
          </span>
          <h2 class="text-xl sm:text-2xl font-black text-slate-900 flex items-center gap-2">
            紹介報酬：【トリプル報酬】制度
          </h2>
          <p class="text-xs sm:text-sm text-slate-500 mt-1">
            従来のダブル報酬からパワーアップ！3つのタイミングごとに報酬が発生します。
          </p>
        </div>
      </div>

      <div class="grid grid-cols-1 md:grid-cols-3 gap-4">
        <!-- Step 1 Reward -->
        <div class="relative rounded-2xl border-2 border-blue-100 bg-blue-50/40 p-5 flex flex-col justify-between">
          <div>
            <div class="flex items-center justify-between mb-3">
              <span class="px-2.5 py-1 rounded-lg bg-blue-600 text-white text-xs font-black">① 申込時点</span>
              <span class="text-xs font-bold text-blue-700">受付 → Zoom対応後</span>
            </div>
            <p class="text-xs text-slate-600 leading-relaxed mb-4">
              ご紹介いただいた方が受付・Zoom対応を経てお申し込みされた時点で発生します。
            </p>
          </div>
          <div class="pt-3 border-t border-blue-200/60 flex items-baseline gap-1">
            <span class="text-2xl sm:text-3xl font-black text-blue-700">3,000</span>
            <span class="text-sm font-bold text-slate-700">円 / 件</span>
          </div>
        </div>

        <!-- Step 2 Reward -->
        <div class="relative rounded-2xl border-2 border-indigo-100 bg-indigo-50/40 p-5 flex flex-col justify-between">
          <div>
            <div class="flex items-center justify-between mb-3">
              <span class="px-2.5 py-1 rounded-lg bg-indigo-600 text-white text-xs font-black">② 交付決定時点</span>
              <span class="text-xs font-bold text-indigo-700">審査通過・交付決定</span>
            </div>
            <p class="text-xs text-slate-600 leading-relaxed mb-4">
              申請した補助金・助成金の交付が決定した段階で追加報酬が発生します。
            </p>
          </div>
          <div class="pt-3 border-t border-indigo-200/60 flex items-baseline gap-1">
            <span class="text-2xl sm:text-3xl font-black text-indigo-700">10,000</span>
            <span class="text-sm font-bold text-slate-700">円 / 件</span>
          </div>
        </div>

        <!-- Step 3 Reward -->
        <div class="relative rounded-2xl border-2 border-amber-200 bg-gradient-to-br from-amber-50 to-orange-50/50 p-5 flex flex-col justify-between">
          <div>
            <div class="flex items-center justify-between mb-3">
              <span class="px-2.5 py-1 rounded-lg bg-amber-600 text-white text-xs font-black">③ 利益確定時点</span>
              <span class="text-xs font-bold text-amber-800">成果報酬</span>
            </div>
            <p class="text-xs text-slate-600 leading-relaxed mb-4">
              補助金・助成金の受領により利益が確定した段階で成果報酬が発生します。
            </p>
          </div>
          <div class="pt-3 border-t border-amber-200 flex items-baseline gap-1">
            <span class="text-2xl sm:text-3xl font-black text-amber-700">10,000〜100,000</span>
            <span class="text-sm font-bold text-slate-700">円 / 件</span>
          </div>
        </div>
      </div>

      <!-- Self-Affiliate Notice -->
      <div class="mt-5 rounded-xl bg-slate-900 text-white px-4 py-3.5 flex items-center gap-3">
        <span class="text-lg shrink-0">💡</span>
        <p class="text-xs sm:text-sm text-slate-200 leading-relaxed">
          <strong class="text-amber-300">自己申込（自己アフィリエイト）もOK！</strong>：ご自身でお申し込みされた場合でも、上記とまったく同じ報酬額の対象となります。
        </p>
      </div>
    </section>

    <!-- Official LINE & Dedicated Link Issuance Section -->
    <section id="link-issue-section" class="grid grid-cols-1 lg:grid-cols-12 gap-6">
      <!-- Dedicated Link 3 Steps -->
      <div class="lg:col-span-7 bg-white border border-slate-200 rounded-3xl p-6 sm:p-8 shadow-sm">
        <span class="text-xs font-black text-blue-600 uppercase tracking-wider">HOW TO GET YOUR LINK</span>
        <h2 class="text-xl font-black text-slate-900 mt-1 mb-5">
          専用リンクの発行手順（3ステップ）
        </h2>

        <div class="space-y-4">
          <div class="flex items-start gap-4">
            <div class="w-8 h-8 rounded-full bg-slate-900 text-white font-black text-sm flex items-center justify-center shrink-0 mt-0.5">
              1
            </div>
            <div>
              <h3 class="text-sm sm:text-base font-bold text-slate-900">解説動画（Day1〜Day4）をすべて視聴完了する</h3>
              <p class="text-xs text-slate-500 mt-0.5">まずは上のカリキュラム4本の視聴を完了させてください。</p>
            </div>
          </div>

          <div class="flex items-start gap-4">
            <div class="w-8 h-8 rounded-full bg-blue-600 text-white font-black text-sm flex items-center justify-center shrink-0 mt-0.5">
              2
            </div>
            <div class="flex-1">
              <h3 class="text-sm sm:text-base font-bold text-slate-900">「専用リンク」とコメントして申請する</h3>
              <p class="text-xs text-slate-600 mt-0.5 leading-relaxed">
                <strong>いまきをメンション</strong>、または<strong>個人LINE</strong>にて下記キーワードをお送りください。
              </p>
              <div class="mt-2.5 inline-flex items-center gap-2 bg-slate-100 border border-slate-200 rounded-xl px-3.5 py-2">
                <code id="keyword-text" class="text-sm font-black text-slate-900">専用リンク</code>
                <button onclick="copyKeyword()" id="copy-btn" class="px-2.5 py-1 bg-white hover:bg-slate-50 border border-slate-300 rounded-lg text-xs font-bold text-slate-700 transition">
                  コピー
                </button>
              </div>
            </div>
          </div>

          <div class="flex items-start gap-4">
            <div class="w-8 h-8 rounded-full bg-emerald-600 text-white font-black text-sm flex items-center justify-center shrink-0 mt-0.5">
              3
            </div>
            <div>
              <h3 class="text-sm sm:text-base font-bold text-slate-900">個別にリンクを生成してお渡しします</h3>
              <p class="text-xs text-slate-500 mt-0.5">ご希望者お一人おひとりに専用リンクを発行いたします。受け取り次第、紹介活動・自己申込が可能です。</p>
            </div>
          </div>
        </div>
      </div>

      <!-- Customer Official LINE Card -->
      <div class="lg:col-span-5 bg-gradient-to-br from-emerald-50 to-teal-50 border border-emerald-200 rounded-3xl p-6 sm:p-8 flex flex-col justify-between">
        <div>
          <div class="inline-flex items-center gap-1.5 px-3 py-1 rounded-full bg-emerald-600 text-white text-xs font-bold mb-3">
            公式LINE構築完了
          </div>
          <h2 class="text-xl font-black text-slate-900">
            お客様向け 公式LINE
          </h2>
          <p class="text-xs sm:text-sm text-slate-600 mt-2 leading-relaxed">
            お客様へご案内する公式LINE窓口です。
          </p>

          <a href="https://kl6of4m8.autosns.app/line" target="_blank" rel="noopener noreferrer"
             class="mt-4 w-full inline-flex items-center justify-center gap-2 px-5 py-3.5 bg-[#06C755] hover:bg-[#05b34c] text-white font-bold text-sm rounded-xl shadow-sm transition">
            <span>お客様向けLINEを確認する</span>
            <svg class="w-4 h-4" fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M10 6H6a2 2 0 00-2 2v10a2 2 0 002 2h10a2 2 0 002-2v-4M14 4h6m0 0v6m0-6L10 14"/></svg>
          </a>
        </div>

        <!-- Important Caution -->
        <div class="mt-5 bg-white/90 border border-rose-200 rounded-2xl p-4">
          <div class="flex items-start gap-2.5">
            <span class="text-rose-600 font-black text-sm shrink-0">⚠️ 注意</span>
            <p class="text-xs text-slate-700 leading-relaxed">
              上記は<strong>専用リンクではありません</strong>。ご自身でも申し込んで報酬を受け取りたい方は、必ず<strong>専用リンクを受け取ってから</strong>そちら経由でご登録ください！
            </p>
          </div>
        </div>
      </div>
    </section>

    <!-- Support & Checklist Section -->
    <section class="grid grid-cols-1 lg:grid-cols-3 gap-6">
      <!-- Anonymous Question Box -->
      <div class="lg:col-span-2 bg-gradient-to-br from-indigo-900 to-slate-900 text-white rounded-2xl p-6 sm:p-7 shadow-md flex flex-col justify-between">
        <div>
          <div class="inline-flex items-center gap-1.5 px-3 py-1 rounded-full bg-indigo-500/30 border border-indigo-400/30 text-indigo-200 text-xs font-bold mb-3">
            質問・相談サポート
          </div>
          <h3 class="text-xl font-black">匿名質問BOX</h3>
          <p class="text-slate-300 text-sm mt-2 leading-relaxed">
            動画を視聴して気になった点や、紹介の進め方・報酬に関する疑問など、どんな些細なことでも匿名でお気軽にご質問ください。いただいたご質問には順次回答いたします。
          </p>
        </div>
        <div class="mt-6">
          <a href="https://pre-questionbox.netlify.app/" target="_blank" rel="noopener noreferrer"
             class="inline-flex items-center justify-center gap-2 px-6 py-3.5 bg-white text-indigo-950 font-bold text-sm rounded-xl hover:bg-indigo-50 transition shadow-sm w-full sm:w-auto">
            <span>匿名質問BOXを開く</span>
            <svg class="w-4 h-4" fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M10 6H6a2 2 0 00-2 2v10a2 2 0 002 2h10a2 2 0 002-2v-4M14 4h6m0 0v6m0-6L10 14"/></svg>
          </a>
        </div>
      </div>

      <!-- Quick Action Checklist -->
      <div class="bg-white border border-slate-200 rounded-2xl p-6 shadow-sm">
        <h3 class="text-base font-black text-slate-900 mb-3 flex items-center gap-2">
          <svg class="w-5 h-5 text-emerald-600" fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M9 12l2 2 4-4m6 2a9 9 0 11-18 0 9 9 0 0118 0z"/></svg>
          スタート前チェックリスト
        </h3>
        <ul class="space-y-3 text-xs sm:text-sm text-slate-600">
          <li class="flex items-start gap-2.5">
            <span class="w-5 h-5 rounded-full bg-slate-100 text-slate-700 font-bold text-xs flex items-center justify-center shrink-0 mt-0.5">1</span>
            <span>Day1〜Day4の動画4本をすべて視聴した</span>
          </li>
          <li class="flex items-start gap-2.5">
            <span class="w-5 h-5 rounded-full bg-slate-100 text-slate-700 font-bold text-xs flex items-center justify-center shrink-0 mt-0.5">2</span>
            <span>疑問点を「匿名質問BOX」またはLINEで解消した</span>
          </li>
          <li class="flex items-start gap-2.5">
            <span class="w-5 h-5 rounded-full bg-slate-100 text-slate-700 font-bold text-xs flex items-center justify-center shrink-0 mt-0.5">3</span>
            <span>メンションまたは個人LINEで「専用リンク」と送り、個別リンクを受け取った</span>
          </li>
        </ul>
      </div>
    </section>

  </main>

  <!-- Footer -->
  <footer class="bg-slate-900 text-slate-400 text-xs py-6 text-center mt-12">
    <p>補助金・助成金申請サポート 営業パートナー専用ポータル</p>
  </footer>

  <script>
    const lessons = [
      {
        id: 'day1',
        day: 'Day 1',
        title: '補助金・助成金概要',
        duration: '約15分',
        description: '補助金・助成金の基礎知識と、今回ご案内する申請サポートの全体像について解説しています。',
        videoUrl: 'https://app.notta.ai/share/906db9bc-1348-4b70-9b43-c959edf6ee05?lang=ja-JP&t=b44db513c12d58388e15f8c124e1f762',
        slideUrl: 'https://www.genspark.ai/slides?project_id=83d6d1ad-5c37-43eb-ae7e-88dab49cf050',
        note: 'スマホ視聴で動画が見られない場合は、あわせてスライド資料をご確認ください。'
      },
      {
        id: 'day2',
        day: 'Day 2',
        title: '他社サービス比較',
        duration: '解説動画',
        description: '競合となる他社サービスと比較した際の強みや、お客様にご提案しやすいポイントを解説しています。',
        videoUrl: 'https://app.notta.ai/share/0fc3ad9c-04f4-4a83-bc9b-506ba0cb5711?lang=ja-JP&t=1568a13f731b1a9dd1d23f8a1a5436e1',
        slideUrl: null,
        note: null
      },
      {
        id: 'day3',
        day: 'Day 3',
        title: '報酬イメージ',
        duration: '解説動画',
        description: 'パートナー様にお支払いする報酬体系と、紹介件数に応じた収益シミュレーションを解説しています（※最新はトリプル報酬制度にアップデートされています）。',
        videoUrl: 'https://app.notta.ai/share/a4c967d1-bb10-4b81-94d0-e5bf4e711e0e?lang=ja-JP&t=cd5de0badb95a9b9854671d27e3ea5ec',
        slideUrl: null,
        note: null
      },
      {
        id: 'day4',
        day: 'Day 4',
        title: 'お繋ぎ頂く際の流れ',
        duration: '解説動画',
        description: '興味をお持ちいただいたお客様を実際に窓口へお繋ぎいただく際の具体的な手順と注意点です。',
        videoUrl: 'https://app.notta.ai/share/4b556abb-fb73-4ff7-9380-1c38a9715c53?lang=ja-JP&t=a43f0f0acfa2582f27bbeb6203a28e3c',
        slideUrl: null,
        note: null
      }
    ];

    const STORAGE_KEY = 'subsidy_partner_progress_v2';

    function getCompletedIds() {
      try {
        const saved = localStorage.getItem(STORAGE_KEY);
        return saved ? JSON.parse(saved) : [];
      } catch (e) {
        return [];
      }
    }

    function saveCompletedIds(ids) {
      try {
        localStorage.setItem(STORAGE_KEY, JSON.stringify(ids));
      } catch (e) {
        console.error(e);
      }
    }

    function toggleComplete(id) {
      const completed = getCompletedIds();
      const index = completed.indexOf(id);
      if (index > -1) {
        completed.splice(index, 1);
      } else {
        completed.push(id);
      }
      saveCompletedIds(completed);
      render();
    }

    function resetProgress() {
      if (confirm('履修進捗をリセットしてもよろしいですか？')) {
        saveCompletedIds([]);
        render();
      }
    }

    function copyKeyword() {
      const text = document.getElementById('keyword-text').innerText;
      navigator.clipboard.writeText(text).then(() => {
        const btn = document.getElementById('copy-btn');
        btn.innerText = 'コピー完了！';
        btn.classList.add('bg-emerald-50', 'text-emerald-700', 'border-emerald-300');
        setTimeout(() => {
          btn.innerText = 'コピー';
          btn.classList.remove('bg-emerald-50', 'text-emerald-700', 'border-emerald-300');
        }, 2000);
      });
    }

    function render() {
      const completedIds = getCompletedIds();
      const container = document.getElementById('curriculum-list');
      container.innerHTML = '';

      lessons.forEach((lesson) => {
        const isDone = completedIds.includes(lesson.id);

        const card = document.createElement('div');
        card.className = `card-hover bg-white rounded-2xl border ${isDone ? 'border-emerald-300 bg-emerald-50/20' : 'border-slate-200'} p-5 sm:p-6 shadow-sm`;

        card.innerHTML = `
          <div class="flex flex-col lg:flex-row lg:items-center justify-between gap-5">
            <div class="space-y-2.5 flex-1">
              <div class="flex flex-wrap items-center gap-2">
                <span class="px-3 py-1 rounded-lg text-xs font-black tracking-wide ${isDone ? 'bg-emerald-600 text-white' : 'bg-blue-600 text-white'}">
                  ${lesson.day}
                </span>
                <span class="px-2.5 py-1 rounded-md bg-slate-100 text-slate-600 text-xs font-medium">
                  ${lesson.duration}
                </span>
                ${isDone ? '<span class="inline-flex items-center gap-1 text-xs font-bold text-emerald-700 bg-emerald-100 px-2.5 py-0.5 rounded-full">✓ 視聴完了</span>' : ''}
              </div>

              <h3 class="text-lg sm:text-xl font-black text-slate-900">
                ${lesson.title}
              </h3>

              <p class="text-xs sm:text-sm text-slate-600 leading-relaxed">
                ${lesson.description}
              </p>

              ${lesson.note ? `
                <div class="inline-flex items-center gap-1.5 text-xs text-amber-800 bg-amber-50 border border-amber-200/80 rounded-lg px-3 py-1.5">
                  <span>💡</span>
                  <span>${lesson.note}</span>
                </div>
              ` : ''}
            </div>

            <div class="flex flex-col sm:flex-row lg:flex-col items-stretch sm:items-center lg:items-end gap-2.5 shrink-0 pt-3 lg:pt-0 border-t lg:border-t-0 border-slate-100">
              <div class="flex flex-wrap items-center gap-2 w-full sm:w-auto">
                <a href="${lesson.videoUrl}" target="_blank" rel="noopener noreferrer"
                   class="flex-1 sm:flex-none inline-flex items-center justify-center gap-2 px-4 py-2.5 rounded-xl bg-slate-900 hover:bg-blue-700 text-white text-xs sm:text-sm font-bold transition shadow-sm">
                  <svg class="w-4 h-4" fill="currentColor" viewBox="0 0 20 20"><path d="M6.3 2.841A1.5 1.5 0 004 4.11V15.89a1.5 1.5 0 002.3 1.269l9.344-5.89a1.5 1.5 0 000-2.538L6.3 2.84z"/></svg>
                  <span>動画を視聴する</span>
                </a>

                ${lesson.slideUrl ? `
                  <a href="${lesson.slideUrl}" target="_blank" rel="noopener noreferrer"
                     class="flex-1 sm:flex-none inline-flex items-center justify-center gap-1.5 px-4 py-2.5 rounded-xl bg-blue-50 hover:bg-blue-100 text-blue-700 border border-blue-200 text-xs sm:text-sm font-bold transition">
                    <svg class="w-4 h-4" fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M7 21h10a2 2 0 002-2V9.414a1 1 0 00-.293-.707l-5.414-5.414A1 1 0 0012.586 3H7a2 2 0 00-2 2v14a2 2 0 002 2z"/></svg>
                    <span>スライド資料</span>
                  </a>
                ` : ''}
              </div>

              <button onclick="toggleComplete('${lesson.id}')"
                      class="w-full sm:w-auto inline-flex items-center justify-center gap-1.5 px-4 py-2 rounded-xl text-xs font-bold border transition ${
                        isDone
                          ? 'bg-emerald-50 text-emerald-700 border-emerald-300 hover:bg-emerald-100'
                          : 'bg-white text-slate-600 border-slate-300 hover:bg-slate-50'
                      }">
                <span class="w-4 h-4 rounded-full flex items-center justify-center text-[10px] ${isDone ? 'bg-emerald-600 text-white' : 'border border-slate-400'}">
                  ${isDone ? '✓' : ''}
                </span>
                <span>${isDone ? '完了済み（解除）' : '視聴完了にする'}</span>
              </button>
            </div>
          </div>
        `;

        container.appendChild(card);
      });

      const total = lessons.length;
      const doneCount = completedIds.length;
      const percent = Math.round((doneCount / total) * 100);

      document.getElementById('completed-count').textContent = doneCount;
      document.getElementById('progress-percent').textContent = `${percent}%`;
      document.getElementById('progress-bar').style.width = `${percent}%`;

      const banner = document.getElementById('all-completed-banner');
      if (doneCount === total) {
        banner.classList.remove('hidden');
      } else {
        banner.classList.add('hidden');
      }
    }

    render();
  </script>
</body>
</html>
