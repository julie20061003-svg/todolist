<!DOCTYPE html>
<html lang="zh-TW">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>四步驟智慧課表與待辦事項排程器</title>
    <!-- Tailwind CSS -->
    <script src="https://cdn.tailwindcss.com"></script>
    <!-- FontAwesome Icons -->
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.4.0/css/all.min.css">
    <!-- Google Fonts: Inter -->
    <link href="https://fonts.googleapis.com/css2?family=Inter:wght@300;400;500;600;700&display=swap" rel="stylesheet">
    <style>
        body {
            font-family: 'Inter', sans-serif;
            background-color: #FAF6F0; /* 暖象牙白背景 */
            color: #2D3748;
        }
        .glass-card {
            background: rgba(255, 255, 255, 0.9);
            backdrop-filter: blur(10px);
            border: 1px solid #F2E3D5;
        }
        /* 自定義捲軸 */
        ::-webkit-scrollbar {
            width: 6px;
            height: 6px;
        }
        ::-webkit-scrollbar-track {
            background: #FAF6F0;
        }
        ::-webkit-scrollbar-thumb {
            background: #F2E3D5;
            border-radius: 3px;
        }
        ::-webkit-scrollbar-thumb:hover {
            background: #E87A68;
        }
    </style>
</head>
<body class="min-h-screen flex flex-col justify-between selection:bg-[#F29653] selection:text-white">

    <!-- TOP HEADER -->
    <header class="bg-white/80 backdrop-blur-md sticky top-0 z-40 border-b border-[#F2E3D5] shadow-xs">
        <div class="max-w-7xl mx-auto px-4 py-3 flex flex-wrap justify-between items-center gap-4">
            <div class="flex items-center space-x-3">
                <div class="w-10 h-10 rounded-xl bg-gradient-to-tr from-[#F29653] via-[#F9D074] to-[#E87A68] flex items-center justify-center text-white text-xl shadow-md">
                    <i class="fa-solid fa-calendar-check"></i>
                </div>
                <div>
                    <h1 class="font-bold text-lg text-[#2D3748] flex items-center gap-2">
                        四步驟智慧時間排程器
                        <span id="headerTimeBadge" class="text-xs font-normal px-2 py-0.5 rounded-full bg-[#8AA8C7]/20 text-[#2C4A70] border border-[#8AA8C7]/30">10:00 - 23:00 專用</span>
                    </h1>
                    <p class="text-xs text-[#718096]">課表匯入 ‧ 排程設定 ‧ 拖曳微調 ‧ AI 顧問</p>
                </div>
            </div>

            <div class="flex items-center space-x-2">
                <button onclick="openAiAssistantModal()" class="px-3.5 py-1.5 bg-gradient-to-r from-[#F29653] to-[#E87A68] hover:opacity-90 text-white text-xs font-bold rounded-lg shadow transition-all flex items-center gap-1.5">
                    <i class="fa-solid fa-wand-magic-sparkles"></i> AI 智慧顧問
                </button>
                <button onclick="openTimeSettingsModal()" class="px-3.5 py-1.5 bg-[#8AA8C7] hover:bg-[#7292B4] text-white text-xs font-bold rounded-lg shadow transition-all flex items-center gap-1.5">
                    <i class="fa-solid fa-clock"></i> 運作時段設定
                </button>
                <button onclick="clearAllData()" class="px-3 py-1.5 bg-[#F2E3D5] hover:bg-[#E87A68]/20 text-[#2D3748] hover:text-[#E87A68] text-xs rounded-lg transition-colors border border-[#E2D0C0] flex items-center gap-1.5">
                    <i class="fa-solid fa-trash-can"></i> 全部清空
                </button>
            </div>
        </div>
    </header>

    <!-- STEP NAVIGATION TABS -->
    <nav class="max-w-7xl w-full mx-auto px-4 pt-6">
        <div class="grid grid-cols-2 md:grid-cols-4 gap-2">
            <button onclick="switchTab('tabImport')" id="tabImportBtn" class="tab-btn flex items-center gap-3 p-3.5 rounded-xl bg-[#F29653] text-white shadow-md font-medium text-xs md:text-sm transition-all text-left">
                <span class="w-7 h-7 rounded-lg bg-white/20 flex items-center justify-center font-bold">1</span>
                <div>
                    <div class="font-bold">步驟一</div>
                    <div class="text-[11px] opacity-90">匯入學校課表</div>
                </div>
            </button>
            <button onclick="switchTab('tabFixed')" id="tabFixedBtn" class="tab-btn flex items-center gap-3 p-3.5 rounded-xl bg-white text-[#718096] border border-[#F2E3D5] font-medium text-xs md:text-sm transition-all text-left hover:border-[#8AA8C7]">
                <span class="w-7 h-7 rounded-lg bg-[#FAF6F0] text-[#8AA8C7] flex items-center justify-center font-bold">2</span>
                <div>
                    <div class="font-bold">步驟二</div>
                    <div class="text-[11px] opacity-90">輸入固定行程</div>
                </div>
            </button>
            <button onclick="switchTab('tabTodos')" id="tabTodosBtn" class="tab-btn flex items-center gap-3 p-3.5 rounded-xl bg-white text-[#718096] border border-[#F2E3D5] font-medium text-xs md:text-sm transition-all text-left hover:border-[#F29653]">
                <span class="w-7 h-7 rounded-lg bg-[#FAF6F0] text-[#F29653] flex items-center justify-center font-bold">3</span>
                <div>
                    <div class="font-bold">步驟三</div>
                    <div class="text-[11px] opacity-90">輸入代辦事項</div>
                </div>
            </button>
            <button onclick="switchTab('tabSchedule')" id="tabScheduleBtn" class="tab-btn flex items-center gap-3 p-3.5 rounded-xl bg-white text-[#718096] border border-[#F2E3D5] font-medium text-xs md:text-sm transition-all text-left hover:border-[#2F855A]">
                <span class="w-7 h-7 rounded-lg bg-[#FAF6F0] text-[#2F855A] flex items-center justify-center font-bold">4</span>
                <div>
                    <div class="font-bold">步驟四</div>
                    <div class="text-[11px] opacity-90">一週總覽與微調</div>
                </div>
            </button>
        </div>
    </nav>

    <!-- MAIN CONTENT AREA -->
    <main class="flex-1 max-w-7xl w-full mx-auto p-4 md:p-6 space-y-6">

        <!-- STEP 1: IMPORT TIMETABLE -->
        <section id="tabImport" class="tab-content space-y-6">
            <div class="flex justify-between items-center">
                <div>
                    <span class="text-xs font-bold px-2.5 py-1 rounded-full bg-[#8AA8C7]/20 text-[#2C4A70] border border-[#8AA8C7]/40">步驟 1 / 4</span>
                    <h2 class="text-xl font-bold text-[#2D3748] mt-1">匯入您的學校課表（圖片或 PDF）</h2>
                </div>
                <button onclick="switchTab('tabFixed')" class="px-4 py-2 bg-[#8AA8C7] hover:bg-[#7292B4] text-white text-xs font-bold rounded-lg shadow transition-all">下一步：輸入固定行程 <i class="fa-solid fa-arrow-right"></i></button>
            </div>

            <div class="glass-card rounded-2xl p-6 md:p-10 text-center space-y-4 border-2 border-dashed border-[#8AA8C7]/50 hover:border-[#8AA8C7] transition-all">
                <div class="w-16 h-16 rounded-2xl bg-[#8AA8C7]/20 text-[#2C4A70] flex items-center justify-center text-2xl mx-auto shadow-sm">
                    <i class="fa-solid fa-cloud-arrow-up"></i>
                </div>
                <div class="space-y-1">
                    <h3 class="text-base font-bold text-[#2D3748]">上傳課表檔案</h3>
                    <p class="text-xs text-[#718096]">支援上傳學校教務系統截圖（PNG / JPG）或 PDF 課表檔案供系統記錄參考。</p>
                </div>
                <div>
                    <label class="inline-block px-5 py-2.5 bg-[#8AA8C7] hover:bg-[#7292B4] text-white font-medium text-xs rounded-xl shadow cursor-pointer transition-all">
                        <i class="fa-solid fa-file-arrow-up mr-1.5"></i> 選擇檔案上傳
                        <input type="file" id="timetableFile" accept="image/*,.pdf" class="hidden" onchange="handleFileImport(event)">
                    </label>
                </div>
                <div id="importStatus" class="text-xs text-[#2F855A] font-semibold hidden pt-2"></div>
            </div>

            <!-- 已匯入預覽區 -->
            <div id="previewContainer" class="glass-card rounded-2xl p-4 hidden space-y-3">
                <h3 class="text-xs font-bold text-[#718096] uppercase tracking-wider">已儲存之課表檔案</h3>
                <div id="filePreviewArea" class="flex items-center justify-between p-3 rounded-xl bg-[#FAF6F0] border border-[#F2E3D5]"></div>
            </div>
        </section>

        <!-- STEP 2: FIXED EVENTS -->
        <section id="tabFixed" class="tab-content hidden space-y-6">
            <div class="flex justify-between items-center">
                <div>
                    <span class="text-xs font-bold px-2.5 py-1 rounded-full bg-[#E87A68]/20 text-[#A33D2D] border border-[#E87A68]/40">步驟 2 / 4</span>
                    <h2 class="text-xl font-bold text-[#2D3748] mt-1">輸入其他固定行程（打工、社團、聚會）</h2>
                </div>
                <div class="flex gap-2">
                    <button onclick="switchTab('tabImport')" class="px-3 py-2 bg-[#F2E3D5] hover:bg-[#E2D0C0] text-[#2D3748] text-xs rounded-lg">上一步</button>
                    <button onclick="switchTab('tabTodos')" class="px-4 py-2 bg-[#8AA8C7] hover:bg-[#7292B4] text-white text-xs font-bold rounded-lg shadow">下一步：輸入代辦事項 <i class="fa-solid fa-arrow-right"></i></button>
                </div>
            </div>

            <div class="grid grid-cols-1 lg:grid-cols-3 gap-6">
                <!-- 新增行程表單 -->
                <div class="glass-card rounded-2xl p-5 space-y-4 h-fit">
                    <h3 class="text-base font-bold text-[#2D3748] flex items-center gap-2">
                        <i class="fa-solid fa-plus-circle text-[#E87A68]"></i> 新增固定行程
                    </h3>
                    
                    <form id="fixedEventForm" onsubmit="addFixedEvent(event)" class="space-y-3">
                        <div>
                            <label class="block text-xs text-[#718096] mb-1">行程名稱</label>
                            <input type="text" id="evtTitle" required placeholder="例如：兼職打工、社團活動" class="w-full bg-[#FAF6F0] text-[#2D3748] rounded-lg p-2.5 border border-[#F2E3D5] text-sm focus:border-[#E87A68] focus:outline-none">
                        </div>

                        <div>
                            <label class="block text-xs text-[#718096] mb-1">星期</label>
                            <select id="evtDay" class="w-full bg-[#FAF6F0] text-[#2D3748] rounded-lg p-2.5 border border-[#F2E3D5] text-sm">
                                <option value="1">星期一</option>
                                <option value="2">星期二</option>
                                <option value="3">星期三</option>
                                <option value="4">星期四</option>
                                <option value="5">星期五</option>
                                <option value="6">星期六</option>
                                <option value="0">星期日</option>
                            </select>
                        </div>

                        <div class="grid grid-cols-2 gap-2">
                            <div>
                                <label class="block text-xs text-[#718096] mb-1">開始時間</label>
                                <input type="time" id="evtStart" value="10:00" required class="w-full bg-[#FAF6F0] text-[#2D3748] rounded-lg p-2.5 border border-[#F2E3D5] text-sm">
                            </div>
                            <div>
                                <label class="block text-xs text-[#718096] mb-1">結束時間</label>
                                <input type="time" id="evtEnd" value="12:00" required class="w-full bg-[#FAF6F0] text-[#2D3748] rounded-lg p-2.5 border border-[#F2E3D5] text-sm">
                            </div>
                        </div>

                        <button type="submit" class="w-full py-2.5 bg-[#E87A68] hover:bg-[#D56B59] text-white rounded-lg font-medium text-sm transition-all shadow-md">
                            <i class="fa-solid fa-plus mr-1"></i> 加入行程
                        </button>
                    </form>
                </div>

                <!-- 清單展示 -->
                <div class="glass-card rounded-2xl p-5 lg:col-span-2 space-y-4">
                    <div class="flex justify-between items-center pb-2 border-b border-[#F2E3D5]">
                        <h3 class="text-base font-bold text-[#2D3748] flex items-center gap-2">
                            <i class="fa-solid fa-list-check text-[#E87A68]"></i> 已登錄的固定行程清單
                        </h3>
                        <span id="fixedCount" class="text-xs font-medium px-2.5 py-0.5 rounded-full bg-[#FAF6F0] text-[#718096] border border-[#F2E3D5]">共 0 項</span>
                    </div>

                    <div id="fixedList" class="space-y-2 max-h-[350px] overflow-y-auto pr-1">
                        <div class="text-center py-8 text-[#718096] text-sm">目前尚無其他固定行程。</div>
                    </div>
                </div>
            </div>
        </section>

        <!-- STEP 3: TODOS -->
        <section id="tabTodos" class="tab-content hidden space-y-6">
            <div class="flex justify-between items-center">
                <div>
                    <span class="text-xs font-bold px-2.5 py-1 rounded-full bg-[#F29653]/20 text-[#B85E1A] border border-[#F29653]/40">步驟 3 / 4</span>
                    <h2 class="text-xl font-bold text-[#2D3748] mt-1">輸入待辦事項（自動安排於每日運作時段）</h2>
                </div>
                <div class="flex gap-2">
                    <button onclick="switchTab('tabFixed')" class="px-3 py-2 bg-[#F2E3D5] hover:bg-[#E2D0C0] text-[#2D3748] text-xs rounded-lg">上一步</button>
                    <button onclick="runAutoScheduler(); switchTab('tabSchedule')" class="px-4 py-2 bg-gradient-to-r from-[#F29653] to-[#8AA8C7] text-white text-xs font-bold rounded-lg shadow">下一步：產生週行程與微調 <i class="fa-solid fa-wand-magic-sparkles"></i></button>
                </div>
            </div>

            <div class="glass-card rounded-2xl p-4 bg-[#F2E3D5]/30 border border-[#F29653]/30 flex flex-wrap justify-between items-center gap-4">
                <div class="flex items-center gap-3">
                    <div class="w-10 h-10 rounded-xl bg-[#F29653] text-white flex items-center justify-center text-lg shadow">
                        <i class="fa-solid fa-clock-rotate-left"></i>
                    </div>
                    <div>
                        <div class="text-sm font-bold text-[#2D3748]">目前排程運作時段：<span id="step3TimeRangeDisplay" class="text-[#F29653]">10:00 - 23:00</span></div>
                        <div class="text-xs text-[#718096]">系統將在此時間範圍內自動幫您填入待辦任務。若需更改，請點擊右側按鈕。</div>
                    </div>
                </div>
                <button onclick="openTimeSettingsModal()" class="px-4 py-2 bg-[#F29653] hover:bg-[#DE8240] text-white text-xs font-bold rounded-lg shadow transition-all flex items-center gap-1.5">
                    <i class="fa-solid fa-gear"></i> 更改每日運作時段
                </button>
            </div>

            <div class="grid grid-cols-1 lg:grid-cols-3 gap-6">
                <!-- 新增待辦表單 -->
                <div class="glass-card rounded-2xl p-5 space-y-4 h-fit">
                    <h3 class="text-base font-bold text-[#2D3748] flex items-center gap-2">
                        <i class="fa-solid fa-plus-circle text-[#F29653]"></i> 新增待辦任務
                    </h3>
                    
                    <form id="todoForm" onsubmit="addTodoItem(event)" class="space-y-3">
                        <div>
                            <label class="block text-xs text-[#718096] mb-1">任務名稱</label>
                            <input type="text" id="todoTitle" required placeholder="例如：寫微積分作業、英文簡報製作" class="w-full bg-[#FAF6F0] text-[#2D3748] rounded-lg p-2.5 border border-[#F2E3D5] text-sm focus:border-[#F29653] focus:outline-none">
                        </div>

                        <div class="grid grid-cols-2 gap-2">
                            <div>
                                <label class="block text-xs text-[#718096] mb-1">優先順序</label>
                                <select id="todoPriority" class="w-full bg-[#FAF6F0] text-[#2D3748] rounded-lg p-2.5 border border-[#F2E3D5] text-sm">
                                    <option value="high">🔥 高優先</option>
                                    <option value="medium" selected>⚡ 中優先</option>
                                    <option value="low">🌱 低優先</option>
                                </select>
                            </div>
                            <div>
                                <label class="block text-xs text-[#718096] mb-1">所需總時數 (hr)</label>
                                <input type="number" id="todoHours" value="2" min="0.5" step="0.5" required class="w-full bg-[#FAF6F0] text-[#2D3748] rounded-lg p-2.5 border border-[#F2E3D5] text-sm">
                            </div>
                        </div>

                        <div>
                            <label class="block text-xs text-[#718096] mb-1">截止日期 (Deadline)</label>
                            <input type="date" id="todoDeadline" required class="w-full bg-[#FAF6F0] text-[#2D3748] rounded-lg p-2.5 border border-[#F2E3D5] text-sm">
                        </div>

                        <button type="submit" class="w-full py-2.5 bg-[#F29653] hover:bg-[#DE8240] text-white rounded-lg font-medium text-sm transition-all shadow-md">
                            <i class="fa-solid fa-plus mr-1"></i> 加入待辦清單
                        </button>
                    </form>
                </div>

                <!-- 待辦清單展示 -->
                <div class="glass-card rounded-2xl p-5 lg:col-span-2 space-y-4">
                    <div class="flex justify-between items-center pb-2 border-b border-[#F2E3D5]">
                        <h3 class="text-base font-bold text-[#2D3748] flex items-center gap-2">
                            <i class="fa-solid fa-list-check text-[#F29653]"></i> 待辦事項清單
                        </h3>
                        <span id="totalTodoHours" class="text-xs font-medium px-2.5 py-0.5 rounded-full bg-[#FAF6F0] text-[#718096] border border-[#F2E3D5]">總所需時數：0 小時</span>
                    </div>

                    <div id="todoList" class="space-y-2 max-h-[350px] overflow-y-auto pr-1">
                        <div class="text-center py-8 text-[#718096] text-sm">目前尚無待辦事項。</div>
                    </div>
                </div>
            </div>
        </section>

        <!-- STEP 4: SCHEDULE & WEEKLY MATRIX -->
        <section id="tabSchedule" class="tab-content hidden space-y-6">
            <div class="glass-card rounded-2xl p-6">
                <div class="flex flex-wrap justify-between items-center gap-4 mb-6">
                    <div>
                        <span class="text-xs font-bold px-2.5 py-1 rounded-full bg-[#8AA8C7]/20 text-[#2C4A70] border border-[#8AA8C7]/40">步驟 4 / 4</span>
                        <h2 id="scheduleTitleHeading" class="text-xl font-bold text-[#2D3748] mt-1 flex items-center gap-2">
                            <i class="fa-solid fa-calendar-week text-[#F29653]"></i> 一週行程總覽與拖曳微調 (10:00 - 23:00)
                        </h2>
                        <p class="text-xs text-[#718096] mt-1">使用下方日期箭頭可回朔或瀏覽前後行程與待辦（最多支援回朔 7 天）。</p>
                    </div>

                    <div class="flex items-center gap-2">
                        <button onclick="openAiAssistantModal()" class="px-3.5 py-2 bg-gradient-to-r from-[#F29653] to-[#E87A68] hover:opacity-90 text-white text-xs font-bold rounded-lg shadow flex items-center gap-1.5">
                            <i class="fa-solid fa-robot"></i> AI 讀取行程分析
                        </button>
                        <button onclick="openTimeSettingsModal()" class="px-3.5 py-2 bg-[#F29653] hover:bg-[#DE8240] text-white text-xs font-bold rounded-lg shadow flex items-center gap-1.5" title="更改每日運作時段">
                            <i class="fa-solid fa-clock"></i> 更改時段
                        </button>
                        <button onclick="switchTab('tabTodos')" class="px-3 py-2 bg-[#F2E3D5] hover:bg-[#E2D0C0] text-[#2D3748] text-xs rounded-lg">上一步</button>
                        <button onclick="runDailyReschedule()" class="px-3.5 py-2 bg-gradient-to-r from-[#F29653] to-[#8AA8C7] text-white text-xs font-bold rounded-lg shadow-md flex items-center gap-1.5" title="未完成項目自動順延至隔天並重新排程">
                            <i class="fa-solid fa-rotate"></i> 每日重新排程
                        </button>
                        <button onclick="copyScheduleAsText()" class="px-3.5 py-2 bg-[#FAF6F0] hover:bg-[#F2E3D5] text-[#2D3748] text-xs font-medium rounded-lg border border-[#F2E3D5] transition-all flex items-center gap-1.5">
                            <i class="fa-regular fa-copy"></i> 複製文字版
                        </button>
                    </div>
                </div>

                <!-- 日期導覽列 (改成一次跳一天) -->
                <div class="flex flex-wrap items-center justify-between gap-3 bg-[#FAF6F0] p-3 rounded-xl border border-[#F2E3D5] mb-6">
                    <div class="flex items-center gap-2">
                        <button onclick="changeDayOffset(-1)" class="px-3 py-1.5 bg-white hover:bg-[#F2E3D5] text-[#2D3748] rounded-lg border border-[#F2E3D5] text-xs font-bold shadow-xs flex items-center gap-1 transition-all" title="前一天">
                            <i class="fa-solid fa-chevron-left"></i> 前一天
                        </button>
                        <button onclick="changeDayOffset(1)" class="px-3 py-1.5 bg-white hover:bg-[#F2E3D5] text-[#2D3748] rounded-lg border border-[#F2E3D5] text-xs font-bold shadow-xs flex items-center gap-1 transition-all" title="後一天">
                            後一天 <i class="fa-solid fa-chevron-right"></i>
                        </button>
                        <button onclick="resetDayOffset()" class="px-3 py-1.5 bg-[#8AA8C7] hover:bg-[#7292B4] text-white rounded-lg text-xs font-bold shadow-xs transition-all">
                            回到今天
                        </button>
                    </div>
                    <div id="weekRangeLabel" class="text-xs font-bold text-[#2D3748]">
                        <!-- 動態顯示當前檢視週區間 -->
                    </div>
                </div>

                <!-- 統計區 -->
                <div class="grid grid-cols-2 md:grid-cols-3 gap-4 mb-6">
                    <div class="bg-[#FAF6F0] p-3.5 rounded-xl border border-[#F2E3D5]">
                        <div class="text-xs text-[#718096]">排程達成率</div>
                        <div id="statCompleteRate" class="text-xl font-bold text-[#F29653] mt-1">0%</div>
                    </div>
                    <div class="bg-[#FAF6F0] p-3.5 rounded-xl border border-[#F2E3D5]">
                        <div class="text-xs text-[#718096]">已排入時間之任務</div>
                        <div id="statScheduledCount" class="text-xl font-bold text-[#8AA8C7] mt-1">0 / 0</div>
                    </div>
                    <div class="bg-[#FAF6F0] p-3.5 rounded-xl border border-[#F2E3D5]">
                        <div class="text-xs text-[#718096]">每日運作區間</div>
                        <div id="statTimeRangeDisplay" class="text-xl font-bold text-[#2F855A] mt-1">10:00 - 23:00</div>
                    </div>
                </div>

                <!-- 一週矩陣大表 (Grid View) -->
                <div class="overflow-x-auto pb-4">
                    <div class="min-w-[1000px] grid grid-cols-8 gap-2 bg-[#FAF6F0] p-4 rounded-xl border border-[#F2E3D5]">
                        <div class="text-xs font-bold text-[#718096] text-center py-2 border-b border-[#F2E3D5]">時段</div>
                        <div id="colDayHeader1" class="text-xs font-bold text-[#2D3748] text-center py-2 border-b border-[#F2E3D5]">星期一</div>
                        <div id="colDayHeader2" class="text-xs font-bold text-[#2D3748] text-center py-2 border-b border-[#F2E3D5]">星期二</div>
                        <div id="colDayHeader3" class="text-xs font-bold text-[#2D3748] text-center py-2 border-b border-[#F2E3D5]">星期三</div>
                        <div id="colDayHeader4" class="text-xs font-bold text-[#2D3748] text-center py-2 border-b border-[#F2E3D5]">星期四</div>
                        <div id="colDayHeader5" class="text-xs font-bold text-[#2D3748] text-center py-2 border-b border-[#F2E3D5]">星期五</div>
                        <div id="colDayHeader6" class="text-xs font-bold text-[#2D3748] text-center py-2 border-b border-[#F2E3D5]">星期六</div>
                        <div id="colDayHeader0" class="text-xs font-bold text-[#2D3748] text-center py-2 border-b border-[#F2E3D5]">星期日</div>

                        <div id="weeklyGridBody" class="col-span-8 space-y-2 mt-2"></div>
                    </div>
                </div>

                <!-- 每日代辦總覽與勾選區 -->
                <div class="mt-8 pt-6 border-t border-[#F2E3D5] space-y-4">
                    <div class="flex justify-between items-center">
                        <div>
                            <h3 class="text-base font-bold text-[#2D3748] flex items-center gap-2">
                                <i class="fa-solid fa-square-check text-[#2F855A]"></i> 每日代辦總覽與完成打勾（依所選日期同步）
                            </h3>
                            <p class="text-xs text-[#718096]">在此勾選或檢視對應日期的代辦事項與順延狀態。</p>
                        </div>
                    </div>

                    <div id="dailyChecklistArea" class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-4 gap-4">
                        <!-- 動態生成每天的代辦勾選清單 -->
                    </div>
                </div>
            </div>
        </section>

    </main>

    <!-- FOOTER -->
    <footer class="bg-white/80 border-t border-[#F2E3D5] py-4 text-center text-xs text-[#718096] mt-10">
        <p>四步驟智慧課表與待辦事項排程器 ｜ 支援動態日期旋轉排序、拖曳微調與 AI 顧問</p>
    </footer>

    <!-- Edit Modal -->
    <div id="editModal" class="fixed inset-0 z-50 bg-[#2D3748]/50 backdrop-blur-sm hidden flex items-center justify-center p-4">
        <div class="glass-card rounded-2xl p-6 max-w-md w-full space-y-4 border border-[#F2E3D5] bg-white">
            <h3 class="text-lg font-bold text-[#2D3748] flex items-center gap-2">
                <i class="fa-solid fa-pen-to-square text-[#F29653]"></i> 微調或刪除排程時段
            </h3>
            <input type="hidden" id="editDayKey">
            <input type="hidden" id="editItemIdx">
            <div class="space-y-3">
                <div>
                    <label class="block text-xs text-[#718096] mb-1">行程名稱</label>
                    <input type="text" id="editTitle" class="w-full bg-[#FAF6F0] text-[#2D3748] rounded-lg p-2.5 border border-[#F2E3D5] text-sm">
                </div>
                <div class="grid grid-cols-2 gap-2">
                    <div>
                        <label class="block text-xs text-[#718096] mb-1">開始時間</label>
                        <input type="time" id="editStart" class="w-full bg-[#FAF6F0] text-[#2D3748] rounded-lg p-2.5 border border-[#F2E3D5] text-sm">
                    </div>
                    <div>
                        <label class="block text-xs text-[#718096] mb-1">結束時間</label>
                        <input type="time" id="editEnd" class="w-full bg-[#FAF6F0] text-[#2D3748] rounded-lg p-2.5 border border-[#F2E3D5] text-sm">
                    </div>
                </div>
                <div>
                    <label class="block text-xs text-[#718096] mb-1">移至星期</label>
                    <select id="editDaySelect" class="w-full bg-[#FAF6F0] text-[#2D3748] rounded-lg p-2.5 border border-[#F2E3D5] text-sm">
                        <option value="1">星期一</option>
                        <option value="2">星期二</option>
                        <option value="3">星期三</option>
                        <option value="4">星期四</option>
                        <option value="5">星期五</option>
                        <option value="6">星期六</option>
                        <option value="0">星期日</option>
                    </select>
                </div>
            </div>
            <div class="flex justify-between pt-2">
                <button onclick="deleteScheduleItem()" class="px-4 py-2 bg-[#E87A68]/20 hover:bg-[#E87A68] text-[#A33D2D] hover:text-white text-sm rounded-lg transition-colors">刪除此排程</button>
                <div class="space-x-2">
                    <button onclick="closeEditModal()" class="px-4 py-2 bg-[#F2E3D5] hover:bg-[#E2D0C0] text-[#2D3748] text-sm rounded-lg">取消</button>
                    <button onclick="saveManualEdit()" class="px-4 py-2 bg-[#F29653] hover:bg-[#DE8240] text-white font-bold text-sm rounded-lg">儲存修改</button>
                </div>
            </div>
        </div>
    </div>

    <!-- Time Settings Modal -->
    <div id="timeSettingsModal" class="fixed inset-0 z-50 bg-[#2D3748]/50 backdrop-blur-sm hidden flex items-center justify-center p-4">
        <div class="glass-card rounded-2xl p-6 max-w-md w-full space-y-4 border border-[#F2E3D5] bg-white">
            <h3 class="text-lg font-bold text-[#2D3748] flex items-center gap-2">
                <i class="fa-solid fa-clock text-[#F29653]"></i> 設定每日運作時段
            </h3>
            <p class="text-xs text-[#718096]">請設定您每天開始與結束排程的時間範圍（例如：10:00 至 23:00）。</p>
            <div class="grid grid-cols-2 gap-3">
                <div>
                    <label class="block text-xs text-[#718096] mb-1">每日開始時間</label>
                    <input type="time" id="settingsStartHour" class="w-full bg-[#FAF6F0] text-[#2D3748] rounded-lg p-2.5 border border-[#F2E3D5] text-sm">
                </div>
                <div>
                    <label class="block text-xs text-[#718096] mb-1">每日結束時間</label>
                    <input type="time" id="settingsEndHour" class="w-full bg-[#FAF6F0] text-[#2D3748] rounded-lg p-2.5 border border-[#F2E3D5] text-sm">
                </div>
            </div>
            <div class="flex justify-end space-x-2 pt-2">
                <button onclick="closeTimeSettingsModal()" class="px-4 py-2 bg-[#F2E3D5] hover:bg-[#E2D0C0] text-[#2D3748] text-sm rounded-lg">取消</button>
                <button onclick="saveTimeSettings()" class="px-4 py-2 bg-[#F29653] hover:bg-[#DE8240] text-white font-bold text-sm rounded-lg">儲存設定</button>
            </div>
        </div>
    </div>

    <!-- AI Assistant Modal -->
    <div id="aiAssistantModal" class="fixed inset-0 z-50 bg-[#2D3748]/50 backdrop-blur-sm hidden flex items-center justify-center p-4">
        <div class="glass-card rounded-2xl p-6 max-w-2xl w-full space-y-4 border border-[#F29653] bg-white flex flex-col max-h-[90vh]">
            <div class="flex justify-between items-center pb-3 border-b border-[#F2E3D5]">
                <h3 class="text-lg font-bold text-[#2D3748] flex items-center gap-2">
                    <i class="fa-solid fa-wand-magic-sparkles text-[#F29653]"></i> Gemini AI 智慧排程顧問
                </h3>
                <button onclick="closeAiAssistantModal()" class="text-[#718096] hover:text-[#2D3748] text-lg font-bold px-2">&times;</button>
            </div>
            
            <div id="aiChatHistory" class="flex-1 overflow-y-auto space-y-3 p-3 bg-[#FAF6F0] rounded-xl border border-[#F2E3D5] min-h-[250px] max-h-[350px]">
                <div class="flex gap-2 items-start">
                    <div class="w-8 h-8 rounded-full bg-[#F29653] text-white flex items-center justify-center flex-shrink-0 text-xs font-bold">AI</div>
                    <div class="bg-white p-3 rounded-xl rounded-tl-none border border-[#F2E3D5] text-xs text-[#2D3748] shadow-sm">
                        你好！我是你的 Gemini 智慧排程顧問。我可以幫你分析目前的排程、檢查衝突或提供讀書效率建議！
                    </div>
                </div>
            </div>

            <div class="flex gap-2">
                <button onclick="aiAnalyzeSchedule()" class="px-3 py-2 bg-[#8AA8C7]/20 hover:bg-[#8AA8C7]/30 text-[#2C4A70] text-xs rounded-lg border border-[#8AA8C7]/40 font-medium transition-colors">
                    <i class="fa-solid fa-brain mr-1"></i> 分析我的目前排程
                </button>
                <button onclick="aiStudyTips()" class="px-3 py-2 bg-[#F9D074]/30 hover:bg-[#F9D074]/50 text-[#8F6B00] text-xs rounded-lg border border-[#F9D074]/50 font-medium transition-colors">
                    <i class="fa-solid fa-lightbulb mr-1"></i> 提供專注讀書建議
                </button>
            </div>

            <div class="flex gap-2 pt-2 border-t border-[#F2E3D5]">
                <input type="text" id="aiUserInput" placeholder="輸入你想問 AI 的問題..." class="flex-1 bg-[#FAF6F0] text-[#2D3748] rounded-xl p-3 border border-[#F2E3D5] text-sm focus:outline-none focus:border-[#F29653]" onkeypress="if(event.key==='Enter') sendAiMessage()">
                <button onclick="sendAiMessage()" class="px-5 py-3 bg-[#F29653] hover:bg-[#DE8240] text-white font-bold text-sm rounded-xl shadow transition-all flex items-center gap-1.5">
                    <i class="fa-solid fa-paper-plane"></i> 發送
                </button>
            </div>
        </div>
    </div>

    <!-- Toast Container -->
    <div id="toastContainer" class="fixed bottom-5 right-5 z-50 flex flex-col gap-2 pointer-events-none"></div>

    <script>
        const DAYS_MAP = { 1: "星期一", 2: "星期二", 3: "星期三", 4: "星期四", 5: "星期五", 6: "星期六", 0: "星期日" };

        let appData = {
            importedFile: null,
            fixedEvents: [],
            todos: [],
            scheduledResults: {},
            dayStart: "10:00",
            dayEnd: "23:00"
        };

        let currentDayOffset = 0; // 0 表示今天，負數表示過去（最多 -7 天），正數表示未來（最多 +7 天）

        function getRelativeDateStr(daysAhead) {
            const d = new Date();
            d.setDate(d.getDate() + daysAhead);
            return d.toISOString().split('T')[0];
        }

        window.onload = function() {
            loadSavedData();
            const dl = document.getElementById('todoDeadline');
            if (dl) dl.value = getRelativeDateStr(3);
            updateTimeRangeUI();
            renderFixedList();
            renderTodoList();
        };

        function updateTimeRangeUI() {
            const badge = document.getElementById('headerTimeBadge');
            if (badge) badge.innerText = `${appData.dayStart} - ${appData.dayEnd} 專用`;
            const heading = document.getElementById('scheduleTitleHeading');
            if (heading) heading.innerHTML = `<i class="fa-solid fa-calendar-week text-[#F29653]"></i> 一週行程總覽與拖曳微調 (${appData.dayStart} - ${appData.dayEnd})`;
            const step3Range = document.getElementById('step3TimeRangeDisplay');
            if (step3Range) step3Range.innerText = `${appData.dayStart} - ${appData.dayEnd}`;
            const statRange = document.getElementById('statTimeRangeDisplay');
            if (statRange) statRange.innerText = `${appData.dayStart} - ${appData.dayEnd}`;
        }

        function openTimeSettingsModal() {
            const startInput = document.getElementById('settingsStartHour');
            const endInput = document.getElementById('settingsEndHour');
            if (startInput) startInput.value = appData.dayStart;
            if (endInput) endInput.value = appData.dayEnd;
            const modal = document.getElementById('timeSettingsModal');
            if (modal) modal.classList.remove('hidden');
        }

        function closeTimeSettingsModal() {
            const modal = document.getElementById('timeSettingsModal');
            if (modal) modal.classList.add('hidden');
        }

        function saveTimeSettings() {
            const startInput = document.getElementById('settingsStartHour');
            const endInput = document.getElementById('settingsEndHour');
            if (!startInput || !endInput) return;

            const start = startInput.value;
            const end = endInput.value;
            if (start >= end) {
                showToast("開始時間必須早於結束時間！", "amber");
                return;
            }
            appData.dayStart = start;
            appData.dayEnd = end;
            saveData();
            updateTimeRangeUI();
            closeTimeSettingsModal();
            showToast("已更新每日運作時段！", "success");
            if (Object.keys(appData.scheduledResults).length > 0) {
                runAutoScheduler();
            }
        }

        function openAiAssistantModal() {
            const modal = document.getElementById('aiAssistantModal');
            if (modal) modal.classList.remove('hidden');
        }

        function closeAiAssistantModal() {
            const modal = document.getElementById('aiAssistantModal');
            if (modal) modal.classList.add('hidden');
        }

        async function callGeminiApi(prompt, systemInstructionText = "你是一位專業的時間管理與排程顧問，說話溫暖、精煉且實用。") {
            const apiKey = "";
            const apiUrl = `https://generativelanguage.googleapis.com/v1beta/models/gemini-3-flash-preview:generateContent?key=${apiKey}`;
            const payload = {
                contents: [{ parts: [{ text: prompt }] }],
                systemInstruction: { parts: [{ text: systemInstructionText }] }
            };

            for (let attempt = 0; attempt < 3; attempt++) {
                try {
                    const response = await fetch(apiUrl, {
                        method: 'POST',
                        headers: { 'Content-Type': 'application/json' },
                        body: JSON.stringify(payload)
                    });
                    const result = await response.json();
                    const candidate = result.candidates?.[0];
                    if (candidate && candidate.content?.parts?.[0]?.text) {
                        return candidate.content.parts[0].text;
                    }
                } catch (e) {
                    await new Promise(r => setTimeout(r, Math.pow(2, attempt) * 1000));
                }
            }
            return "抱歉，目前無法連線至 Gemini AI，請稍後再試！";
        }

        async function sendAiMessage() {
            const inputEl = document.getElementById('aiUserInput');
            const historyEl = document.getElementById('aiChatHistory');
            const text = inputEl.value.trim();
            if (!text) return;

            historyEl.innerHTML += `
                <div class="flex gap-2 items-start justify-end">
                    <div class="bg-[#F29653] text-white p-3 rounded-xl rounded-tr-none text-xs shadow-sm max-w-[80%]">${text}</div>
                    <div class="w-8 h-8 rounded-full bg-[#2D3748] text-white flex items-center justify-center flex-shrink-0 text-xs font-bold">你</div>
                </div>
            `;
            inputEl.value = '';
            historyEl.scrollTop = historyEl.scrollHeight;

            const loadingId = 'loading_' + Date.now();
            historyEl.innerHTML += `
                <div id="${loadingId}" class="flex gap-2 items-start">
                    <div class="w-8 h-8 rounded-full bg-[#F29653] text-white flex items-center justify-center flex-shrink-0 text-xs font-bold">AI</div>
                    <div class="bg-white p-3 rounded-xl rounded-tl-none border border-[#F2E3D5] text-xs text-[#718096] shadow-sm animate-pulse">Gemini 正在思考中...</div>
                </div>
            `;
            historyEl.scrollTop = historyEl.scrollHeight;

            const contextSummary = `目前使用者的運作時段是 ${appData.dayStart} 到 ${appData.dayEnd}。固定行程有 ${appData.fixedEvents.length} 項，待辦事項有 ${appData.todos.length} 項。`;
            const reply = await callGeminiApi(`使用者背景資訊：${contextSummary}\n\n使用者問題：${text}`);

            document.getElementById(loadingId).remove();
            historyEl.innerHTML += `
                <div class="flex gap-2 items-start">
                    <div class="w-8 h-8 rounded-full bg-[#F29653] text-white flex items-center justify-center flex-shrink-0 text-xs font-bold">AI</div>
                    <div class="bg-white p-3 rounded-xl rounded-tl-none border border-[#F2E3D5] text-xs text-[#2D3748] shadow-sm whitespace-pre-line">${reply}</div>
                </div>
            `;
            historyEl.scrollTop = historyEl.scrollHeight;
        }

        async function aiAnalyzeSchedule() {
            const historyEl = document.getElementById('aiChatHistory');
            openAiAssistantModal();
            historyEl.innerHTML += `
                <div class="flex gap-2 items-start justify-end">
                    <div class="bg-[#F29653] text-white p-3 rounded-xl rounded-tr-none text-xs shadow-sm">請分析我的目前排程</div>
                    <div class="w-8 h-8 rounded-full bg-[#2D3748] text-white flex items-center justify-center flex-shrink-0 text-xs font-bold">你</div>
                </div>
            `;
            const loadingId = 'loading_' + Date.now();
            historyEl.innerHTML += `
                <div id="${loadingId}" class="flex gap-2 items-start">
                    <div class="w-8 h-8 rounded-full bg-[#F29653] text-white flex items-center justify-center flex-shrink-0 text-xs font-bold">AI</div>
                    <div class="bg-white p-3 rounded-xl rounded-tl-none border border-[#F2E3D5] text-xs text-[#718096] shadow-sm animate-pulse">Gemini 正在分析您的排程資料...</div>
                </div>
            `;
            historyEl.scrollTop = historyEl.scrollHeight;

            const dataPayload = JSON.stringify({
                timeRange: `${appData.dayStart} - ${appData.dayEnd}`,
                fixedEvents: appData.fixedEvents,
                todos: appData.todos
            });

            const reply = await callGeminiApi(`請幫我分析以下排程資料，給予專業的時間配置建議：\n${dataPayload}`);

            document.getElementById(loadingId).remove();
            historyEl.innerHTML += `
                <div class="flex gap-2 items-start">
                    <div class="w-8 h-8 rounded-full bg-[#F29653] text-white flex items-center justify-center flex-shrink-0 text-xs font-bold">AI</div>
                    <div class="bg-white p-3 rounded-xl rounded-tl-none border border-[#F2E3D5] text-xs text-[#2D3748] shadow-sm whitespace-pre-line">${reply}</div>
                </div>
            `;
            historyEl.scrollTop = historyEl.scrollHeight;
        }

        async function aiStudyTips() {
            const historyEl = document.getElementById('aiChatHistory');
            openAiAssistantModal();
            historyEl.innerHTML += `
                <div class="flex gap-2 items-start justify-end">
                    <div class="bg-[#F29653] text-white p-3 rounded-xl rounded-tr-none text-xs shadow-sm">提供專注讀書建議</div>
                    <div class="w-8 h-8 rounded-full bg-[#2D3748] text-white flex items-center justify-center flex-shrink-0 text-xs font-bold">你</div>
                </div>
            `;
            const loadingId = 'loading_' + Date.now();
            historyEl.innerHTML += `
                <div id="${loadingId}" class="flex gap-2 items-start">
                    <div class="w-8 h-8 rounded-full bg-[#F29653] text-white flex items-center justify-center flex-shrink-0 text-xs font-bold">AI</div>
                    <div class="bg-white p-3 rounded-xl rounded-tl-none border border-[#F2E3D5] text-xs text-[#718096] shadow-sm animate-pulse">Gemini 正在生成專注讀書建議...</div>
                </div>
            `;
            historyEl.scrollTop = historyEl.scrollHeight;

            const reply = await callGeminiApi(`請針對每日運作時段在 ${appData.dayStart} 到 ${appData.dayEnd} 的學生，給出 3 個實用的專注力與時間管理技巧。`);

            document.getElementById(loadingId).remove();
            historyEl.innerHTML += `
                <div class="flex gap-2 items-start">
                    <div class="w-8 h-8 rounded-full bg-[#F29653] text-white flex items-center justify-center flex-shrink-0 text-xs font-bold">AI</div>
                    <div class="bg-white p-3 rounded-xl rounded-tl-none border border-[#F2E3D5] text-xs text-[#2D3748] shadow-sm whitespace-pre-line">${reply}</div>
                </div>
            `;
            historyEl.scrollTop = historyEl.scrollHeight;
        }

        function showToast(msg, type = 'info') {
            const container = document.getElementById('toastContainer');
            if (!container) return;
            const toast = document.createElement('div');
            toast.className = `px-4 py-3 rounded-xl shadow-lg border text-sm font-medium transition-all transform translate-y-2 opacity-0 pointer-events-auto flex items-center gap-2 ${
                type === 'success' ? 'bg-[#2F855A] text-white border-[#276749]' :
                type === 'amber' ? 'bg-[#F29653] text-white border-[#DE8240]' :
                'bg-[#2D3748] text-white border-[#1A202C]'
            }`;
            toast.innerHTML = `<i class="fa-solid fa-info-circle"></i> <span>${msg}</span>`;
            container.appendChild(toast);
            setTimeout(() => toast.classList.remove('translate-y-2', 'opacity-0'), 10);
            setTimeout(() => {
                toast.classList.add('opacity-0', 'translate-y-2');
                setTimeout(() => toast.remove(), 300);
            }, 3000);
        }

        function saveData() {
            localStorage.setItem('step_planner_data_sunset', JSON.stringify(appData));
        }

        function loadSavedData() {
            const saved = localStorage.getItem('step_planner_data_sunset');
            if (saved) {
                try { appData = { ...appData, ...JSON.parse(saved) }; } catch(e) {}
            }
            if (appData.importedFile) {
                showImportedFileUI(appData.importedFile);
            }
        }

        function clearAllData() {
            if (confirm("確定要清空所有資料重新開始嗎？")) {
                localStorage.removeItem('step_planner_data_sunset');
                location.reload();
            }
        }

        function switchTab(tabId) {
            document.querySelectorAll('.tab-content').forEach(el => el.classList.add('hidden'));
            document.querySelectorAll('.tab-btn').forEach(btn => {
                btn.classList.remove('bg-[#F29653]', 'text-white', 'shadow-md');
                btn.classList.add('bg-white', 'text-[#718096]', 'border', 'border-[#F2E3D5]');
            });
            const targetTab = document.getElementById(tabId);
            if (targetTab) targetTab.classList.remove('hidden');

            const activeBtn = document.getElementById(tabId + 'Btn');
            if (activeBtn) {
                activeBtn.classList.remove('bg-white', 'text-[#718096]', 'border', 'border-[#F2E3D5]');
                activeBtn.classList.add('bg-[#F29653]', 'text-white', 'shadow-md');
            }
            window.scrollTo({ top: 0, behavior: 'smooth' });
        }

        function handleFileImport(e) {
            const file = e.target.files[0];
            if (!file) return;

            const reader = new FileReader();
            reader.onload = function(event) {
                appData.importedFile = {
                    name: file.name,
                    type: file.type,
                    data: event.target.result
                };
                saveData();
                showImportedFileUI(appData.importedFile);
                showToast(`成功匯入課表檔案：${file.name}`, "success");
            };
            reader.readAsDataURL(file);
        }

        function showImportedFileUI(fileObj) {
            const statusEl = document.getElementById('importStatus');
            const previewContainer = document.getElementById('previewContainer');
            const previewArea = document.getElementById('filePreviewArea');
            if (!statusEl || !previewContainer || !previewArea) return;

            statusEl.innerText = `已成功載入檔案：${fileObj.name}`;
            statusEl.classList.remove('hidden');
            previewContainer.classList.remove('hidden');

            let previewHtml = `<div class="flex items-center gap-3"><i class="fa-solid fa-file-lines text-2xl text-[#F29653]"></i><div><div class="text-sm font-semibold text-[#2D3748]">${fileObj.name}</div><div class="text-xs text-[#718096]">已儲存至系統紀錄</div></div></div>`;
            if (fileObj.type.startsWith('image/')) {
                previewHtml = `<div class="flex items-center gap-3"><img src="${fileObj.data}" class="w-16 h-16 object-cover rounded-lg border border-[#F2E3D5]"><div><div class="text-sm font-semibold text-[#2D3748]">${fileObj.name}</div><div class="text-xs text-[#718096]">圖片格式課表</div></div></div>`;
            }
            previewArea.innerHTML = previewHtml + `<button onclick="removeImportedFile()" class="text-[#718096] hover:text-[#E87A68] text-xs px-3 py-1 bg-[#F2E3D5] rounded">移除檔案</button>`;
        }

        function removeImportedFile() {
            appData.importedFile = null;
            saveData();
            const pc = document.getElementById('previewContainer');
            const is = document.getElementById('importStatus');
            if (pc) pc.classList.add('hidden');
            if (is) is.classList.add('hidden');
            showToast("已移除匯入的課表檔案");
        }

        function addFixedEvent(e) {
            e.preventDefault();
            const title = document.getElementById('evtTitle').value.trim();
            const day = parseInt(document.getElementById('evtDay').value);
            const start = document.getElementById('evtStart').value;
            const end = document.getElementById('evtEnd').value;

            if (start < appData.dayStart || end > appData.dayEnd) {
                showToast(`行程時間必須在 ${appData.dayStart} 至 ${appData.dayEnd} 之間！`, "amber");
                return;
            }
            if (start >= end) {
                showToast("開始時間必須早於結束時間！", "amber");
                return;
            }

            appData.fixedEvents.push({ id: Date.now().toString(), title, day, start, end });
            saveData();
            renderFixedList();
            document.getElementById('evtTitle').value = '';
            showToast(`已新增行程「${title}」`, "success");
        }

        function deleteFixedEvent(id) {
            appData.fixedEvents = appData.fixedEvents.filter(e => e.id !== id);
            saveData();
            renderFixedList();
            showToast("已刪除固定行程");
        }

        function renderFixedList() {
            const listEl = document.getElementById('fixedList');
            const countEl = document.getElementById('fixedCount');
            if (!listEl) return;
            if (countEl) countEl.innerText = `共 ${appData.fixedEvents.length} 項`;

            if (appData.fixedEvents.length === 0) {
                listEl.innerHTML = `<div class="text-center py-8 text-[#718096] text-sm">目前尚無其他固定行程。</div>`;
                return;
            }
            const sorted = [...appData.fixedEvents].sort((a,b) => (a.day - b.day) || a.start.localeCompare(b.start));
            listEl.innerHTML = sorted.map(evt => `
                <div class="flex items-center justify-between p-3 rounded-xl bg-[#FAF6F0] border border-[#F2E3D5]">
                    <div>
                        <div class="text-sm font-semibold text-[#2D3748]">${evt.title}</div>
                        <div class="text-xs text-[#718096] flex items-center gap-2 mt-0.5">
                            <span class="text-[#F29653] font-semibold">${DAYS_MAP[evt.day]}</span>
                            <span class="font-mono">${evt.start} - ${evt.end}</span>
                        </div>
                    </div>
                    <button onclick="deleteFixedEvent('${evt.id}')" class="text-[#718096] hover:text-[#E87A68] p-1.5"><i class="fa-solid fa-xmark"></i></button>
                </div>
            `).join('');
        }

        function addTodoItem(e) {
            e.preventDefault();
            const title = document.getElementById('todoTitle').value.trim();
            const priority = document.getElementById('todoPriority').value;
            const hours = parseFloat(document.getElementById('todoHours').value);
            const deadline = document.getElementById('todoDeadline').value;

            appData.todos.push({ id: Date.now().toString(), title, priority, hours, deadline, done: false, postponed: false });
            saveData();
            renderTodoList();
            document.getElementById('todoTitle').value = '';
            showToast(`已新增待辦事項「${title}」`, "success");
        }

        function deleteTodo(id) {
            appData.todos = appData.todos.filter(t => t.id !== id);
            saveData();
            renderTodoList();
            showToast("已刪除待辦事項");
        }

        function renderTodoList() {
            const listEl = document.getElementById('todoList');
            const totalHoursEl = document.getElementById('totalTodoHours');
            if (!listEl) return;

            const totalHrs = appData.todos.reduce((acc, cur) => acc + cur.hours, 0);
            if (totalHoursEl) totalHoursEl.innerText = `總所需時數：${totalHrs} 小時`;

            if (appData.todos.length === 0) {
                listEl.innerHTML = `<div class="text-center py-8 text-[#718096] text-sm">目前尚無待辦事項。</div>`;
                return;
            }

            listEl.innerHTML = appData.todos.map(t => `
                <div class="flex items-center justify-between p-3 rounded-xl bg-[#FAF6F0] border border-[#F2E3D5]">
                    <div>
                        <div class="text-sm font-semibold text-[#2D3748] flex items-center gap-2">
                            ${t.title}
                            ${t.postponed ? '<span class="text-[10px] px-1.5 py-0.5 rounded bg-[#F9D074]/30 text-[#8F6B00] border border-[#F9D074]">已順延</span>' : ''}
                        </div>
                        <div class="flex flex-wrap items-center gap-2 mt-1 text-xs text-[#718096]">
                            <span><i class="fa-regular fa-clock mr-1"></i>${t.hours} hr</span>
                            <span>Deadline: ${t.deadline}</span>
                        </div>
                    </div>
                    <button onclick="deleteTodo('${t.id}')" class="text-[#718096] hover:text-[#E87A68] p-1.5"><i class="fa-solid fa-trash-can"></i></button>
                </div>
            `).join('');
        }

        function parseTimeToMins(timeStr) {
            const [h, m] = timeStr.split(':').map(Number);
            return h * 60 + m;
        }

        function formatMinsToTime(mins) {
            const h = Math.floor(mins / 60);
            const m = mins % 60;
            return `${String(h).padStart(2, '0')}:${String(m).padStart(2, '0')}`;
        }

        function runAutoScheduler() {
            const days = [1, 2, 3, 4, 5, 6, 0];
            let scheduleResult = {};
            days.forEach(day => { scheduleResult[day] = []; });

            appData.fixedEvents.forEach(evt => {
                scheduleResult[evt.day].push({
                    id: 'fixed_' + Math.random(),
                    title: evt.title,
                    type: 'fixed',
                    startMins: parseTimeToMins(evt.start),
                    endMins: parseTimeToMins(evt.end),
                    timeLabel: `${evt.start} - ${evt.end}`
                });
            });

            let scheduledCount = 0;
            const startLimitMins = parseTimeToMins(appData.dayStart);
            const endLimitMins = parseTimeToMins(appData.dayEnd);

            appData.todos.forEach(todo => {
                let neededMins = todo.hours * 60;
                let allocated = false;

                for (let dIdx = 0; dIdx < days.length; dIdx++) {
                    const day = days[dIdx];
                    if (allocated) break;

                    let occupied = [...scheduleResult[day]].sort((a,b) => a.startMins - b.startMins);

                    for (let t = startLimitMins; t + 30 <= endLimitMins; t += 30) {
                        const blockEnd = t + Math.min(neededMins, 120);
                        const overlaps = occupied.some(b => Math.max(t, b.startMins) < Math.min(blockEnd, b.endMins));

                        if (!overlaps) {
                            scheduleResult[day].push({
                                id: 'task_' + todo.id + '_' + t,
                                todoId: todo.id,
                                title: todo.title + (todo.postponed ? ' (順延)' : ''),
                                type: 'task',
                                startMins: t,
                                endMins: blockEnd,
                                timeLabel: `${formatMinsToTime(t)} - ${formatMinsToTime(blockEnd)}`
                            });
                            neededMins -= (blockEnd - t);
                            if (neededMins <= 0) {
                                allocated = true;
                                scheduledCount++;
                                break;
                            }
                        }
                    }
                }
            });

            appData.scheduledResults = scheduleResult;
            renderWeeklyGrid(scheduledCount, appData.todos.length);
            renderDailyChecklist();
            showToast("已成功自動排程！", "success");
        }

        function runDailyReschedule() {
            appData.todos.forEach(t => {
                if (!t.done) {
                    t.postponed = true;
                }
            });
            saveData();
            runAutoScheduler();
            showToast("已執行每日重新排程：未完成項目已順延至隔天！", "amber");
        }

        function toggleTodoDone(todoId) {
            const todo = appData.todos.find(t => t.id === todoId);
            if (todo) {
                todo.done = !todo.done;
                saveData();
                renderDailyChecklist();
                renderTodoList();
            }
        }

        function changeDayOffset(delta) {
            const newOffset = currentDayOffset + delta;
            // 限制最多回朔或預覽前後 7 天 (一週)
            if (newOffset >= -7 && newOffset <= 7) {
                currentDayOffset = newOffset;
                renderWeeklyGrid(appData.todos.length, appData.todos.length);
                renderDailyChecklist();
            } else {
                showToast("最多僅支援回朔或瀏覽前後 7 天！", "amber");
            }
        }

        function resetDayOffset() {
            currentDayOffset = 0;
            renderWeeklyGrid(appData.todos.length, appData.todos.length);
            renderDailyChecklist();
            showToast("已回到今天");
        }

        function getDynamicDaysOrder() {
            const today = new Date();
            // 根據 dayOffset 調整基準日（以選擇的那一天為第一欄，往後顯示 7 天）
            today.setDate(today.getDate() + currentDayOffset);
            let daysList = [];
            for (let i = 0; i < 7; i++) {
                let d = new Date(today);
                d.setDate(today.getDate() + i);
                let jsDay = d.getDay();
                let appDayKey = jsDay;
                daysList.push({
                    dayKey: appDayKey,
                    name: DAYS_MAP[appDayKey],
                    dateStr: `${d.getMonth() + 1}/${d.getDate()}`,
                    fullDate: d.toISOString().split('T')[0]
                });
            }
            return daysList;
        }

        function renderDailyChecklist() {
            const area = document.getElementById('dailyChecklistArea');
            if (!area) return;
            const dynamicDays = getDynamicDaysOrder();
            // 顯示目前第一欄（選定那一天）的待辦清單
            const targetDayInfo = dynamicDays[0];

            if (appData.todos.length === 0) {
                area.innerHTML = `<div class="text-[#718096] text-sm col-span-full py-4">目前尚無待辦事項可供檢視。</div>`;
                return;
            }

            area.innerHTML = `
                <div class="bg-white p-4 rounded-xl border border-[#F2E3D5] space-y-2 shadow-xs col-span-full">
                    <div class="text-xs font-bold text-[#F29653] flex justify-between items-center pb-1 border-b border-[#F2E3D5]">
                        <span>${targetDayInfo.name} (${targetDayInfo.dateStr}) 待辦總覽</span>
                        <span class="text-[10px] text-[#718096]">${appData.dayStart} - ${appData.dayEnd}</span>
                    </div>
                    <div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-4 gap-3 pt-2">
                        ${appData.todos.map(t => `
                            <label class="flex items-start gap-2.5 p-2.5 rounded-lg bg-[#FAF6F0] hover:bg-[#F2E3D5]/30 cursor-pointer border border-[#F2E3D5] transition-all">
                                <input type="checkbox" ${t.done ? 'checked' : ''} onchange="toggleTodoDone('${t.id}')" class="mt-1 rounded bg-white border-[#F2E3D5] text-[#F29653] focus:ring-0">
                                <div class="flex-1 text-xs">
                                    <div class="font-medium ${t.done ? 'line-through text-[#A0AEC0]' : 'text-[#2D3748]'}">
                                        ${t.title}
                                        ${t.postponed ? '<span class="ml-1 px-1 rounded bg-[#F9D074]/30 text-[#8F6B00] text-[10px]">順延</span>' : ''}
                                    </div>
                                    <div class="text-[10px] text-[#718096] mt-0.5">${t.hours} 小時 ｜ DL: ${t.deadline}</div>
                                </div>
                            </label>
                        `).join('')}
                    </div>
                </div>
            `;
        }

        function renderWeeklyGrid(scheduledCount, totalTodos) {
            const gridBody = document.getElementById('weeklyGridBody');
            if (!gridBody) return;
            const results = appData.scheduledResults;
            const dynamicDays = getDynamicDaysOrder();

            const rangeLabelEl = document.getElementById('weekRangeLabel');
            if (rangeLabelEl && dynamicDays.length > 0) {
                rangeLabelEl.innerHTML = `目前檢視起始日：<span class="text-[#F29653] font-bold">${dynamicDays[0].name} (${dynamicDays[0].dateStr})</span> ${currentDayOffset === 0 ? '(今天)' : currentDayOffset > 0 ? `(未來 +${currentDayOffset}天)` : `(過去 ${currentDayOffset}天)`}`;
            }

            dynamicDays.forEach((dInfo, index) => {
                const colHeaderByIdx = document.querySelectorAll('#tabSchedule .grid-cols-8 > div')[index + 1];
                if (colHeaderByIdx) {
                    colHeaderByIdx.innerHTML = `<div class="text-xs font-bold text-[#2D3748]">${dInfo.name}</div><div class="text-[10px] text-[#718096] font-normal">${dInfo.dateStr}</div>`;
                }
            });

            const rateEl = document.getElementById('statCompleteRate');
            const countEl = document.getElementById('statScheduledCount');
            if (rateEl) rateEl.innerText = totalTodos > 0 ? `${Math.round((scheduledCount / totalTodos) * 100 || 100)}%` : '100%';
            if (countEl) countEl.innerText = `${scheduledCount} / ${totalTodos}`;

            const startHour = parseInt(appData.dayStart.split(':')[0]);
            const endHour = parseInt(appData.dayEnd.split(':')[0]);

            let html = '';
            for (let hour = startHour; hour <= endHour; hour++) {
                const hourMins = hour * 60;
                html += `<div class="grid grid-cols-8 gap-2 items-start min-h-[90px] border-b border-[#F2E3D5]/60 pb-2">`;
                
                html += `<div class="text-xs font-mono text-[#718096] text-center pt-2">${String(hour).padStart(2,'0')}:00</div>`;

                dynamicDays.forEach(dInfo => {
                    const day = dInfo.dayKey;
                    const dayItems = (results[day] || []).filter(item => {
                        return item.startMins <= hourMins + 30 && item.endMins > hourMins - 30;
                    });

                    html += `<div ondragover="allowDrop(event)" ondrop="dropItem(event, ${day}, ${hourMins})" class="bg-white rounded-lg p-1.5 min-h-[85px] border border-[#F2E3D5] hover:border-[#8AA8C7] transition-all flex flex-col gap-1.5 overflow-y-auto shadow-xs">`;
                    
                    dayItems.forEach(item => {
                        let badgeStyle = "bg-[#FAF6F0] border-[#F2E3D5] text-[#2D3748]";
                        if (item.type === 'fixed') badgeStyle = "bg-[#8AA8C7]/20 border-[#8AA8C7]/50 text-[#2C4A70]";
                        if (item.type === 'task') badgeStyle = "bg-[#F9D074]/30 border-[#F9D074] text-[#8F6B00]";

                        html += `
                            <div draggable="true" ondragstart="dragItem(event, ${day}, '${item.id}')" 
                                 onclick="openEditModal(${day}, '${item.id}')"
                                 class="p-2 rounded border text-xs shadow-xs cursor-grab active:cursor-grabbing transition-all hover:scale-[1.02] ${badgeStyle}">
                                <div class="font-mono text-[10px] opacity-75">${item.timeLabel}</div>
                                <div class="font-semibold truncate mt-0.5">${item.title}</div>
                            </div>
                        `;
                    });

                    html += `</div>`;
                });

                html += `</div>`;
            }

            gridBody.innerHTML = html;
        }

        let draggedData = null;

        function dragItem(e, fromDay, itemId) {
            draggedData = { fromDay, itemId };
            e.dataTransfer.setData('text/plain', itemId);
        }

        function allowDrop(e) {
            e.preventDefault();
        }

        function dropItem(e, targetDay, targetHourMins) {
            e.preventDefault();
            if (!draggedData) return;

            const { fromDay, itemId } = draggedData;
            const items = appData.scheduledResults[fromDay];
            if (!items) return;
            const itemIdx = items.findIndex(i => i.id === itemId);

            if (itemIdx !== -1) {
                const item = items[itemIdx];
                const duration = item.endMins - item.startMins;
                
                let newStart = targetHourMins;
                let newEnd = newStart + duration;
                const endLimitMins = parseTimeToMins(appData.dayEnd);
                if (newEnd > endLimitMins) newEnd = endLimitMins;

                item.startMins = newStart;
                item.endMins = newEnd;
                item.timeLabel = `${formatMinsToTime(newStart)} - ${formatMinsToTime(newEnd)}`;

                if (fromDay !== targetDay) {
                    items.splice(itemIdx, 1);
                    if (!appData.scheduledResults[targetDay]) appData.scheduledResults[targetDay] = [];
                    appData.scheduledResults[targetDay].push(item);
                }

                saveData();
                renderWeeklyGrid(appData.todos.length, appData.todos.length);
                showToast("已成功拖曳移動行程！", "success");
            }
            draggedData = null;
        }

        function openEditModal(dayKey, itemId) {
            const item = (appData.scheduledResults[dayKey] || []).find(i => i.id === itemId);
            if (!item) return;

            document.getElementById('editDayKey').value = dayKey;
            document.getElementById('editItemIdx').value = itemId;
            document.getElementById('editTitle').value = item.title;
            document.getElementById('editStart').value = formatMinsToTime(item.startMins);
            document.getElementById('editEnd').value = formatMinsToTime(item.endMins);
            document.getElementById('editDaySelect').value = dayKey;
            document.getElementById('editModal').classList.remove('hidden');
        }

        function closeEditModal() {
            document.getElementById('editModal').classList.add('hidden');
        }

        function saveManualEdit() {
            const dayKey = parseInt(document.getElementById('editDayKey').value);
            const itemId = document.getElementById('editItemIdx').value;
            const newTitle = document.getElementById('editTitle').value;
            const newStart = document.getElementById('editStart').value;
            const newEnd = document.getElementById('editEnd').value;
            const targetDay = parseInt(document.getElementById('editDaySelect').value);

            if (newStart < appData.dayStart || newEnd > appData.dayEnd) {
                showToast(`時間必須在 ${appData.dayStart} 至 ${appData.dayEnd} 之間！`, "amber");
                return;
            }
            if (newStart >= newEnd) {
                showToast("開始時間必須早於結束時間！", "amber");
                return;
            }

            const item = (appData.scheduledResults[dayKey] || []).find(i => i.id === itemId);
            if (item) {
                item.title = newTitle;
                item.startMins = parseTimeToMins(newStart);
                item.endMins = parseTimeToMins(newEnd);
                item.timeLabel = `${newStart} - ${newEnd}`;

                if (dayKey !== targetDay) {
                    appData.scheduledResults[dayKey] = appData.scheduledResults[dayKey].filter(i => i.id !== itemId);
                    if (!appData.scheduledResults[targetDay]) appData.scheduledResults[targetDay] = [];
                    appData.scheduledResults[targetDay].push(item);
                }
            }

            saveData();
            closeEditModal();
            renderWeeklyGrid(appData.todos.length, appData.todos.length);
            showToast("修改已儲存！", "success");
        }

        function deleteScheduleItem() {
            const dayKey = parseInt(document.getElementById('editDayKey').value);
            const itemId = document.getElementById('editItemIdx').value;

            appData.scheduledResults[dayKey] = (appData.scheduledResults[dayKey] || []).filter(i => i.id !== itemId);
            saveData();
            closeEditModal();
            renderWeeklyGrid(appData.todos.length, appData.todos.length);
            showToast("已移除此排程項目");
        }

        function copyScheduleAsText() {
            let output = `📅 一週行事曆與排程總覽 (${appData.dayStart} - ${appData.dayEnd})\n================================\n`;
            [1, 2, 3, 4, 5, 6, 0].forEach(day => {
                output += `【${DAYS_MAP[day]}】\n`;
                (appData.scheduledResults[day] || []).sort((a,b)=>a.startMins - b.startMins).forEach(it => {
                    output += ` • ${it.timeLabel} ｜ ${it.title}\n`;
                });
                output += `\n`;
            });
            const area = document.createElement('textarea');
            area.value = output;
            document.body.appendChild(area);
            area.select();
            document.execCommand('copy');
            document.body.removeChild(area);
            showToast("已成功複製一週排程至剪貼簿！", "success");
        }
    </script>
</body>
</html>
