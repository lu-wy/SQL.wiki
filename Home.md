<!DOCTYPE html><html class="dark" lang="pl" style=""><head>
<meta charset="utf-8">
<meta content="width=device-width, initial-scale=1.0" name="viewport">
<title>Konfigurator Testów Regresji - QA Suite</title>
<script src="https://cdn.tailwindcss.com?plugins=forms,container-queries"></script>
<link href="https://fonts.googleapis.com/css2?family=Hanken+Grotesk:wght@400;600;700;800;900&amp;family=Inter:wght@400;600;700;800;900&amp;family=JetBrains+Mono:wght@400;500&amp;display=swap" rel="stylesheet">
<link href="https://fonts.googleapis.com/css2?family=Material+Symbols+Outlined:wght@100..700,0..1&amp;display=swap" rel="stylesheet">
<link href="https://fonts.googleapis.com/css2?family=Material+Symbols+Outlined:wght,FILL@100..700,0..1&amp;display=swap" rel="stylesheet">
<script id="tailwind-config">
  tailwind.config = {
    darkMode: "class",
    theme: {
      extend: {
        "colors": {
                "on-secondary": "#263143",
                "surface-container-highest": "#2d3449",
                "on-tertiary-fixed-variant": "#38485d",
                "secondary-container": "#3e495d",
                "outline": "#8c909f",
                "surface": "#0b1326",
                "on-tertiary-fixed": "#0b1c30",
                "inverse-on-surface": "#283044",
                "on-primary": "#002e6a",
                "outline-variant": "#424754",
                "on-background": "#dae2fd",
                "error-container": "#93000a",
                "surface-container-lowest": "#060e20",
                "on-tertiary-container": "#1a2b3e",
                "surface-variant": "#2d3449",
                "on-error-container": "#ffdad6",
                "error": "#ffb4ab",
                "primary-fixed-dim": "#adc6ff",
                "on-surface": "#dae2fd",
                "on-primary-fixed": "#001a42",
                "tertiary-container": "#8292aa",
                "surface-bright": "#31394d",
                "inverse-primary": "#005ac2",
                "tertiary-fixed": "#d3e4fe",
                "tertiary-fixed-dim": "#b7c8e1",
                "primary": "#adc6ff",
                "surface-container-high": "#222a3d",
                "on-secondary-fixed": "#111c2d",
                "on-secondary-fixed-variant": "#3c475a",
                "on-primary-fixed-variant": "#004395",
                "on-primary-container": "#00285d",
                "surface-container": "#171f33",
                "primary-container": "#4d8eff",
                "inverse-surface": "#dae2fd",
                "secondary": "#bcc7de",
                "on-error": "#690005",
                "tertiary": "#b7c8e1",
                "surface-container-low": "#131b2e",
                "primary-fixed": "#d8e2ff",
                "secondary-fixed-dim": "#bcc7de",
                "on-tertiary": "#213145",
                "on-surface-variant": "#c2c6d6",
                "on-secondary-container": "#aeb9d0",
                "background": "#0b1326",
                "surface-dim": "#0b1326",
                "surface-tint": "#adc6ff",
                "secondary-fixed": "#d8e3fb"
        },
        "borderRadius": {
                "DEFAULT": "0.125rem",
                "lg": "0.25rem",
                "xl": "0.5rem",
                "full": "0.75rem"
        },
        "spacing": {
                "margin-mobile": "16px",
                "gutter": "24px",
                "margin-desktop": "48px",
                "container-max": "1280px",
                "unit": "4px"
        },
        "fontFamily": {
                "headline-sm": [
                        "Hanken Grotesk"
                ],
                "body-lg": [
                        "Inter"
                ],
                "body-md": [
                        "Inter"
                ],
                "headline-md": [
                        "Hanken Grotesk"
                ],
                "body-sm": [
                        "Inter"
                ],
                "headline-lg": [
                        "Hanken Grotesk"
                ],
                "headline-lg-mobile": [
                        "Hanken Grotesk"
                ],
                "label-sm": [
                        "JetBrains Mono"
                ],
                "label-md": [
                        "JetBrains Mono"
                ]
        },
        "fontSize": {
                "headline-sm": [
                        "24px",
                        {
                                "lineHeight": "32px",
                                "fontWeight": "600"
                        }
                ],
                "body-lg": [
                        "18px",
                        {
                                "lineHeight": "28px",
                                "fontWeight": "400"
                        }
                ],
                "body-md": [
                        "16px",
                        {
                                "lineHeight": "24px",
                                "fontWeight": "400"
                        }
                ],
                "headline-md": [
                        "32px",
                        {
                                "lineHeight": "40px",
                                "letterSpacing": "-0.01em",
                                "fontWeight": "600"
                        }
                ],
                "body-sm": [
                        "14px",
                        {
                                "lineHeight": "20px",
                                "fontWeight": "400"
                        }
                ],
                "headline-lg": [
                        "48px",
                        {
                                "lineHeight": "56px",
                                "letterSpacing": "-0.02em",
                                "fontWeight": "700"
                        }
                ],
                "headline-lg-mobile": [
                        "32px",
                        {
                                "lineHeight": "40px",
                                "fontWeight": "700"
                        }
                ],
                "label-sm": [
                        "12px",
                        {
                                "lineHeight": "14px",
                                "letterSpacing": "0.05em",
                                "fontWeight": "500"
                        }
                ],
                "label-md": [
                        "14px",
                        {
                                "lineHeight": "16px",
                                "letterSpacing": "0.02em",
                                "fontWeight": "500"
                        }
                ]
        }
},
    },
  }
</script>
<style>
        body {
            background-color: #0b1326;
            color: #dae2fd;
            overflow: hidden; /* Prevent body scroll, let table scroll */
        }
        .material-symbols-outlined {
            font-variation-settings: 'FILL' 0, 'wght' 400, 'GRAD' 0, 'opsz' 24;
        }
        .custom-scrollbar::-webkit-scrollbar {
            width: 8px;
            height: 8px;
        }
        .custom-scrollbar::-webkit-scrollbar-track {
            background: #131b2e;
        }
        .custom-scrollbar::-webkit-scrollbar-thumb {
            background: #424754;
            border-radius: 4px;
        }
        .custom-scrollbar::-webkit-scrollbar-thumb:hover {
            background: #8c909f;
        }
        .modal-overlay {
            background: rgba(0,0,0,0.6);
            backdrop-filter: blur(4px);
        }
        /* Toggle Switch Styling */
        .toggle-switch {
            width: 32px;
            height: 18px;
            position: relative;
            display: inline-block;
        }
        .toggle-switch input { opacity: 0; width: 0; height: 0; }
        .slider {
            position: absolute; cursor: pointer; top: 0; left: 0; right: 0; bottom: 0;
            background-color: #424754; transition: .4s; border-radius: 18px;
        }
        .slider:before {
            position: absolute; content: ""; height: 14px; width: 14px; left: 2px; bottom: 2px;
            background-color: #dae2fd; transition: .4s; border-radius: 50%;
        }
        input:checked + .slider { background-color: #4d8eff; }
        input:checked + .slider:before { transform: translateX(14px); background-color: #002e6a; }

        /* Row Selection Styles */
        .selected-row, .selected-row td {
            background-color: rgba(59, 130, 246, 0.2) !important;
        }
    </style>
</head>
<body class="flex h-screen bg-background text-on-background font-body-md w-full">
<!-- Main Content Area -->
<main class="flex-1 flex flex-col min-w-0 w-full h-full overflow-hidden">
<!-- TopNavBar -->
<header class="flex flex-shrink-0 justify-between items-center w-full px-margin-desktop py-unit bg-surface-container-lowest border-b border-surface-variant">
<div class="flex items-center gap-gutter">
<h2 class="font-headline-sm text-headline-sm font-bold text-on-surface">Konfigurator Testów Regresji</h2>
<div class="hidden lg:flex items-center bg-surface-container px-margin-mobile py-unit rounded-full border border-outline-variant">
<span class="material-symbols-outlined text-on-surface-variant mr-unit">search</span>
<input class="bg-transparent border-none focus:ring-0 text-body-md text-on-surface w-64 p-0 placeholder-on-surface-variant" placeholder="Szukaj testów..." type="text">
</div>
</div>
<div class="flex items-center gap-margin-mobile">
<div class="flex items-center gap-unit mr-margin-mobile border-r border-outline-variant pr-margin-mobile">
<button class="p-unit hover:bg-surface-container rounded-full transition-colors relative">
<span class="material-symbols-outlined text-on-surface-variant">notifications</span>
<span class="absolute top-1 right-1 w-2 h-2 bg-error rounded-full"></span>
</button>
<button class="p-unit hover:bg-surface-container rounded-full transition-colors">
<span class="material-symbols-outlined text-on-surface-variant">settings</span>
</button>
<button class="p-unit hover:bg-surface-container rounded-full transition-colors">
<span class="material-symbols-outlined text-on-surface-variant">help_outline</span>
</button>
</div>
<button class="bg-primary hover:bg-primary-container text-on-primary px-gutter py-unit rounded-lg flex items-center gap-unit font-semibold transition-all active:scale-95" onclick="toggleModal(true)">
<span class="material-symbols-outlined">add</span>
                    Dodaj nowy test
                </button>
</div>
</header>
<!-- Dashboard Body -->
<div class="flex-1 w-full h-full flex flex-col overflow-hidden bg-surface-container-lowest">
<!-- Filter Bar -->
<div class="flex-shrink-0 px-gutter py-margin-mobile border-b border-surface-variant flex justify-between items-center bg-surface-container-low">
<div class="flex gap-margin-mobile">
<div class="flex items-center bg-surface-container rounded-full px-margin-mobile py-1 border border-surface-variant">
<span class="font-label-sm text-label-sm text-on-surface-variant uppercase mr-2">PRD</span>
<span class="font-label-md text-label-md font-bold text-primary">42</span>
</div>
<div class="flex items-center bg-surface-container rounded-full px-margin-mobile py-1 border border-surface-variant">
<span class="font-label-sm text-label-sm text-on-surface-variant uppercase mr-2">PrePRD</span>
<span class="font-label-md text-label-md font-bold text-primary">15</span>
</div>
<div class="flex items-center bg-surface-container rounded-full px-margin-mobile py-1 border border-surface-variant">
<span class="font-label-sm text-label-sm text-on-surface-variant uppercase mr-2">UAT</span>
<span class="font-label-md text-label-md font-bold text-primary">28</span>
</div>
<div class="flex items-center bg-surface-container rounded-full px-margin-mobile py-1 border border-surface-variant">
<span class="font-label-sm text-label-sm text-on-surface-variant uppercase mr-2">TST</span>
<span class="font-label-md text-label-md font-bold text-primary">34</span>
</div>
</div>
<div class="flex gap-unit">
<button class="p-unit hover:bg-surface-container rounded border border-surface-variant transition-colors flex items-center justify-center">
<span class="material-symbols-outlined text-on-surface-variant text-[20px]">filter_list</span>
</button>
<button class="p-unit hover:bg-surface-container rounded border border-surface-variant transition-colors flex items-center justify-center">
<span class="material-symbols-outlined text-on-surface-variant text-[20px]">download</span>
</button>
</div>
</div>
<!-- Main Table -->
<div class="flex-1 overflow-auto overflow-x-auto custom-scrollbar w-full relative">
<table class="w-full text-left border-collapse min-w-[2800px]" id="testTable">
<thead class="sticky top-0 z-30 shadow-[0_1px_0_0_#2d3449]">
<tr>
<th class="px-margin-mobile py-unit font-label-sm text-label-sm text-on-surface-variant uppercase whitespace-nowrap sticky left-0 z-20 bg-surface-container w-[180px] min-w-[180px]">Model Name</th>
<th class="px-margin-mobile py-unit font-label-sm text-label-sm text-on-surface-variant uppercase whitespace-nowrap sticky left-[180px] z-20 bg-surface-container w-[160px] min-w-[160px]">Table Name</th>
<th class="px-margin-mobile py-unit font-label-sm text-label-sm text-on-surface-variant uppercase whitespace-nowrap sticky left-[340px] z-20 bg-surface-container w-[100px] min-w-[100px]">Priority</th>
<th class="px-margin-mobile py-unit font-label-sm text-label-sm text-on-surface-variant uppercase whitespace-nowrap sticky left-[440px] z-20 bg-surface-container w-[100px] min-w-[100px] border-r border-surface-variant">testId</th>
<th class="px-margin-mobile py-unit font-label-sm text-label-sm text-on-surface-variant uppercase whitespace-nowrap bg-surface-container">Measure</th><th class="px-margin-mobile py-unit font-label-sm text-label-sm text-on-surface-variant uppercase whitespace-nowrap bg-surface-container">Test Type</th>
<th class="px-margin-mobile py-unit font-label-sm text-label-sm text-on-surface-variant uppercase whitespace-nowrap bg-surface-container">DELTA</th>
<th class="px-margin-mobile py-unit font-label-sm text-label-sm text-on-surface-variant uppercase whitespace-nowrap bg-surface-container">Measure Category</th>
<th class="px-margin-mobile py-unit font-label-sm text-label-sm text-on-surface-variant uppercase whitespace-nowrap bg-surface-container">Last Mod Date</th>
<th class="px-margin-mobile py-unit font-label-sm text-label-sm text-on-surface-variant uppercase whitespace-nowrap bg-surface-container">Responsible User</th>
<th class="px-margin-mobile py-unit font-label-sm text-label-sm text-on-surface-variant uppercase whitespace-nowrap text-center bg-surface-container">PRD</th><th class="px-margin-mobile py-unit font-label-sm text-label-sm text-on-surface-variant uppercase whitespace-nowrap text-center bg-surface-container">Valid From (PRD)</th>
<th class="px-margin-mobile py-unit font-label-sm text-label-sm text-on-surface-variant uppercase whitespace-nowrap text-center bg-surface-container">UAT</th>
<th class="px-margin-mobile py-unit font-label-sm text-label-sm text-on-surface-variant uppercase whitespace-nowrap text-center bg-surface-container">Valid From (UAT)</th><th class="px-margin-mobile py-unit font-label-sm text-label-sm text-on-surface-variant uppercase whitespace-nowrap text-center bg-surface-container">TST</th><th class="px-margin-mobile py-unit font-label-sm text-label-sm text-on-surface-variant uppercase whitespace-nowrap text-center bg-surface-container">Valid From (TST)</th>
<th class="px-margin-mobile py-unit font-label-sm text-label-sm text-on-surface-variant uppercase whitespace-nowrap bg-surface-container min-w-[200px]">Subsidiary</th>
<th class="px-margin-mobile py-unit font-label-sm text-label-sm text-on-surface-variant uppercase whitespace-nowrap text-center bg-surface-container">By Month</th>
<th class="px-margin-mobile py-unit font-label-sm text-label-sm text-on-surface-variant uppercase whitespace-nowrap bg-surface-container">Priority Comment</th>
<th class="px-margin-mobile py-unit font-label-sm text-label-sm text-on-surface-variant uppercase whitespace-nowrap bg-surface-container">Comment</th>
<th class="px-margin-mobile py-unit font-label-sm text-label-sm text-on-surface-variant uppercase whitespace-nowrap text-center bg-surface-container">Round</th>
<th class="px-margin-mobile py-unit font-label-sm text-label-sm text-on-surface-variant uppercase whitespace-nowrap text-center bg-surface-container">Measure Def Change</th>
<th class="px-margin-mobile py-unit font-label-sm text-label-sm text-on-surface-variant uppercase whitespace-nowrap text-center bg-surface-container min-w-[200px]">Dimension &amp; Attributes</th>
<th class="px-margin-mobile py-unit font-label-sm text-label-sm text-on-surface-variant uppercase whitespace-nowrap text-center bg-surface-container min-w-[200px]">Filters</th><th class="px-margin-mobile py-unit font-label-sm text-label-sm text-on-surface-variant uppercase whitespace-nowrap text-center bg-surface-container min-w-[200px]">Mapping</th>
</tr>
</thead>
<tbody class="divide-y divide-surface-variant">
<!-- Row 1 -->
<tr class="hover:bg-surface-container transition-colors group cursor-pointer table-row-selectable bg-surface-container-lowest" data-testid="T-101"><td class="px-margin-mobile py-unit font-body-md text-body-md text-on-surface whitespace-nowrap sticky left-0 z-10 w-[180px] min-w-[180px] bg-surface-container-lowest group-hover:bg-surface-container">Sales Forecast</td><td class="px-margin-mobile py-unit font-body-sm text-body-sm text-on-surface-variant whitespace-nowrap sticky left-[180px] z-10 w-[160px] min-w-[160px] bg-surface-container-lowest group-hover:bg-surface-container">Fact_Sales</td><td class="px-margin-mobile py-unit whitespace-nowrap sticky left-[340px] z-10 w-[100px] min-w-[100px] bg-surface-container-lowest group-hover:bg-surface-container"><span class="px-unit py-[2px] rounded font-label-sm text-[10px] uppercase tracking-wider bg-red-900/30 text-red-400 border border-red-800/50">High</span></td><td class="px-margin-mobile py-unit font-label-md text-label-md text-primary font-bold whitespace-nowrap sticky left-[440px] z-10 w-[100px] min-w-[100px] border-r border-surface-variant bg-surface-container-lowest group-hover:bg-surface-container">T-101</td><td class="px-margin-mobile py-unit font-body-md text-body-md text-on-surface min-w-[200px]">Sum of Sales</td><td class="px-margin-mobile py-unit font-body-sm text-body-sm text-on-surface-variant whitespace-nowrap">BI</td><td class="px-margin-mobile py-unit font-body-sm text-body-sm text-on-surface-variant whitespace-nowrap">0</td><td class="px-margin-mobile py-unit whitespace-nowrap"><span class="px-unit py-[2px] rounded font-label-sm text-[10px] uppercase tracking-wider bg-surface-variant text-on-surface border border-outline-variant">Base</span></td><td class="px-margin-mobile py-unit font-body-sm text-body-sm text-on-surface-variant opacity-80 whitespace-nowrap"><input class="bg-transparent border border-outline-variant/30 text-on-surface-variant font-body-sm rounded px-2 py-1 w-full focus:border-primary focus:ring-0 hover:bg-surface-container-high transition-colors [color-scheme:dark]" type="date" value="2023-10-24"></td><td class="px-margin-mobile py-unit font-body-sm text-body-sm text-on-surface whitespace-nowrap">Jan Kowalski</td><td class="px-margin-mobile py-unit text-center"><label class="toggle-switch"><input checked="" type="checkbox"><span class="slider"></span></label></td><td class="px-margin-mobile py-unit font-body-sm text-body-sm text-on-surface-variant text-center whitespace-nowrap"><input class="bg-transparent border border-outline-variant/30 text-on-surface-variant font-body-sm rounded px-2 py-1 w-full focus:border-primary focus:ring-0 hover:bg-surface-container-high transition-colors [color-scheme:dark]" type="date" value="2023-10-24"></td><td class="px-margin-mobile py-unit text-center"><label class="toggle-switch"><input checked="" type="checkbox"><span class="slider"></span></label></td><td class="px-margin-mobile py-unit font-body-sm text-body-sm text-on-surface-variant text-center whitespace-nowrap"><input class="bg-transparent border border-outline-variant/30 text-on-surface-variant font-body-sm rounded px-2 py-1 w-full focus:border-primary focus:ring-0 hover:bg-surface-container-high transition-colors [color-scheme:dark]" type="date" value="2023-11-01"></td><td class="px-margin-mobile py-unit text-center"><label class="toggle-switch"><input type="checkbox"><span class="slider"></span></label></td><td class="px-margin-mobile py-unit font-body-sm text-body-sm text-on-surface-variant text-center whitespace-nowrap"><input class="bg-transparent border border-outline-variant/30 text-on-surface-variant font-body-sm rounded px-2 py-1 w-full focus:border-primary focus:ring-0 hover:bg-surface-container-high transition-colors [color-scheme:dark]" type="date" value="2023-11-20"></td><td class="px-margin-mobile py-unit whitespace-nowrap"><div class="flex gap-1 flex-wrap w-[180px]"><span class="px-2 py-1 bg-primary/20 text-primary border border-primary/30 rounded-md text-label-sm flex items-center gap-1">SPL<button class="hover:text-white"><span class="material-symbols-outlined text-[14px]">close</span></button></span><span class="px-2 py-1 bg-surface-container text-on-surface-variant border border-surface-variant rounded-md text-label-sm cursor-pointer hover:bg-surface-container-high">+ Add</span></div></td><td class="px-margin-mobile py-unit text-center"><label class="toggle-switch"><input checked="" type="checkbox"><span class="slider"></span></label></td><td class="px-margin-mobile py-unit font-body-sm text-body-sm text-on-surface-variant truncate max-w-[150px]">Core metric</td><td class="px-margin-mobile py-unit font-body-sm text-body-sm text-on-surface-variant truncate max-w-[150px]">Requires review</td><td class="px-margin-mobile py-unit font-label-md text-label-md text-center text-on-surface">2</td><td class="px-margin-mobile py-unit text-center"><label class="toggle-switch"><input type="checkbox"><span class="slider"></span></label></td><td class="px-margin-mobile py-unit text-center whitespace-nowrap"><button class="p-unit bg-surface-container hover:bg-surface-variant border border-outline-variant rounded text-primary hover:text-primary-container transition-colors flex items-center justify-center gap-2 mx-auto shadow-sm" onclick="toggleDimAttrModal(true)" title="Manage Dimensions &amp; Attributes"><span class="material-symbols-outlined text-[18px]">edit</span><span class="font-label-sm">Edit Dims/Attrs</span></button></td><td class="px-margin-mobile py-unit text-center whitespace-nowrap"><button class="p-unit bg-surface-container hover:bg-surface-variant border border-outline-variant rounded text-primary hover:text-primary-container transition-colors flex items-center justify-center gap-2 mx-auto shadow-sm" onclick="toggleFiltersModal(true)" title="Manage Filters"><span class="material-symbols-outlined text-[18px]">edit</span><span class="font-label-sm">Edit Filters</span></button></td><td class="px-margin-mobile py-unit text-center whitespace-nowrap"><button class="p-unit bg-surface-container hover:bg-surface-variant border border-outline-variant rounded text-primary hover:text-primary-container transition-colors flex items-center justify-center gap-2 mx-auto shadow-sm" onclick="toggleMappingModal(true)" title="Manage Mapping"><span class="material-symbols-outlined text-[18px]">edit</span><span class="font-label-sm">Edit Mapping</span></button></td></tr>
<!-- Row 2 -->
<tr class="hover:bg-surface-container transition-colors group cursor-pointer table-row-selectable bg-surface-container-lowest" data-testid="T-102"><td class="px-margin-mobile py-unit font-body-md text-body-md text-on-surface whitespace-nowrap sticky left-0 z-10 w-[180px] min-w-[180px] bg-surface-container-lowest group-hover:bg-surface-container">Inventory Audit</td><td class="px-margin-mobile py-unit font-body-sm text-body-sm text-on-surface-variant whitespace-nowrap sticky left-[180px] z-10 w-[160px] min-w-[160px] bg-surface-container-lowest group-hover:bg-surface-container">Dim_Product</td><td class="px-margin-mobile py-unit whitespace-nowrap sticky left-[340px] z-10 w-[100px] min-w-[100px] bg-surface-container-lowest group-hover:bg-surface-container"><span class="px-unit py-[2px] rounded font-label-sm text-[10px] uppercase tracking-wider bg-amber-900/30 text-amber-400 border border-amber-800/50">Medium</span></td><td class="px-margin-mobile py-unit font-label-md text-label-md text-primary font-bold whitespace-nowrap sticky left-[440px] z-10 w-[100px] min-w-[100px] border-r border-surface-variant bg-surface-container-lowest group-hover:bg-surface-container">T-102</td><td class="px-margin-mobile py-unit font-body-md text-body-md text-on-surface min-w-[200px]">Stock Count</td><td class="px-margin-mobile py-unit font-body-sm text-body-sm text-on-surface-variant whitespace-nowrap">Business</td><td class="px-margin-mobile py-unit font-body-sm text-body-sm text-on-surface-variant whitespace-nowrap">0</td><td class="px-margin-mobile py-unit whitespace-nowrap"><span class="px-unit py-[2px] rounded font-label-sm text-[10px] uppercase tracking-wider bg-surface-variant text-on-surface border border-outline-variant">Relative</span></td><td class="px-margin-mobile py-unit font-body-sm text-body-sm text-on-surface-variant opacity-80 whitespace-nowrap"><input class="bg-transparent border border-outline-variant/30 text-on-surface-variant font-body-sm rounded px-2 py-1 w-full focus:border-primary focus:ring-0 hover:bg-surface-container-high transition-colors [color-scheme:dark]" type="date" value="2023-10-24"></td><td class="px-margin-mobile py-unit font-body-sm text-body-sm text-on-surface whitespace-nowrap">Anna Nowak</td><td class="px-margin-mobile py-unit text-center"><label class="toggle-switch"><input checked="" type="checkbox"><span class="slider"></span></label></td><td class="px-margin-mobile py-unit font-body-sm text-body-sm text-on-surface-variant text-center whitespace-nowrap"><input class="bg-transparent border border-outline-variant/30 text-on-surface-variant font-body-sm rounded px-2 py-1 w-full focus:border-primary focus:ring-0 hover:bg-surface-container-high transition-colors [color-scheme:dark]" type="date" value="2023-10-24"></td><td class="px-margin-mobile py-unit text-center"><label class="toggle-switch"><input type="checkbox"><span class="slider"></span></label></td><td class="px-margin-mobile py-unit font-body-sm text-body-sm text-on-surface-variant text-center whitespace-nowrap"><input class="bg-transparent border border-outline-variant/30 text-on-surface-variant font-body-sm rounded px-2 py-1 w-full focus:border-primary focus:ring-0 hover:bg-surface-container-high transition-colors [color-scheme:dark]" type="date" value="2023-11-01"></td><td class="px-margin-mobile py-unit text-center"><label class="toggle-switch"><input checked="" type="checkbox"><span class="slider"></span></label></td><td class="px-margin-mobile py-unit font-body-sm text-body-sm text-on-surface-variant text-center whitespace-nowrap"><input class="bg-transparent border border-outline-variant/30 text-on-surface-variant font-body-sm rounded px-2 py-1 w-full focus:border-primary focus:ring-0 hover:bg-surface-container-high transition-colors [color-scheme:dark]" type="date" value="2023-11-20"></td><td class="px-margin-mobile py-unit whitespace-nowrap"><div class="flex gap-1 flex-wrap w-[180px]"><span class="px-2 py-1 bg-primary/20 text-primary border border-primary/30 rounded-md text-label-sm flex items-center gap-1">SUA<button class="hover:text-white"><span class="material-symbols-outlined text-[14px]">close</span></button></span><span class="px-2 py-1 bg-primary/20 text-primary border border-primary/30 rounded-md text-label-sm flex items-center gap-1">SSE<button class="hover:text-white"><span class="material-symbols-outlined text-[14px]">close</span></button></span><span class="px-2 py-1 bg-surface-container text-on-surface-variant border border-surface-variant rounded-md text-label-sm cursor-pointer hover:bg-surface-container-high">+ Add</span></div></td><td class="px-margin-mobile py-unit text-center"><label class="toggle-switch"><input type="checkbox"><span class="slider"></span></label></td><td class="px-margin-mobile py-unit font-body-sm text-body-sm text-on-surface-variant truncate max-w-[150px]"></td><td class="px-margin-mobile py-unit font-body-sm text-body-sm text-on-surface-variant truncate max-w-[150px]">Warehouse check</td><td class="px-margin-mobile py-unit font-label-md text-label-md text-center text-on-surface">1</td><td class="px-margin-mobile py-unit text-center"><label class="toggle-switch"><input checked="" type="checkbox"><span class="slider"></span></label></td><td class="px-margin-mobile py-unit text-center whitespace-nowrap"><button class="p-unit bg-surface-container hover:bg-surface-variant border border-outline-variant rounded text-primary hover:text-primary-container transition-colors flex items-center justify-center gap-2 mx-auto shadow-sm" onclick="toggleDimAttrModal(true)" title="Manage Dimensions &amp; Attributes"><span class="material-symbols-outlined text-[18px]">edit</span><span class="font-label-sm">Edit Dims/Attrs</span></button></td><td class="px-margin-mobile py-unit text-center whitespace-nowrap"><button class="p-unit bg-surface-container hover:bg-surface-variant border border-outline-variant rounded text-primary hover:text-primary-container transition-colors flex items-center justify-center gap-2 mx-auto shadow-sm" onclick="toggleFiltersModal(true)" title="Manage Filters"><span class="material-symbols-outlined text-[18px]">edit</span><span class="font-label-sm">Edit Filters</span></button></td><td class="px-margin-mobile py-unit text-center whitespace-nowrap"><button class="p-unit bg-surface-container hover:bg-surface-variant border border-outline-variant rounded text-primary hover:text-primary-container transition-colors flex items-center justify-center gap-2 mx-auto shadow-sm" onclick="toggleMappingModal(true)" title="Manage Mapping"><span class="material-symbols-outlined text-[18px]">edit</span><span class="font-label-sm">Edit Mapping</span></button></td></tr>
<!-- Row 3 -->
<tr class="hover:bg-surface-container transition-colors group cursor-pointer table-row-selectable bg-surface-container-lowest" data-testid="T-106"><td class="px-margin-mobile py-unit font-body-md text-body-md text-on-surface whitespace-nowrap sticky left-0 z-10 w-[180px] min-w-[180px] bg-surface-container-lowest group-hover:bg-surface-container">Server Uptime</td><td class="px-margin-mobile py-unit font-body-sm text-body-sm text-on-surface-variant whitespace-nowrap sticky left-[180px] z-10 w-[160px] min-w-[160px] bg-surface-container-lowest group-hover:bg-surface-container">Fact_Logs</td><td class="px-margin-mobile py-unit whitespace-nowrap sticky left-[340px] z-10 w-[100px] min-w-[100px] bg-surface-container-lowest group-hover:bg-surface-container"><span class="px-unit py-[2px] rounded font-label-sm text-[10px] uppercase tracking-wider bg-purple-900/30 text-purple-400 border border-purple-800/50">Delta</span></td><td class="px-margin-mobile py-unit font-label-md text-label-md text-primary font-bold whitespace-nowrap sticky left-[440px] z-10 w-[100px] min-w-[100px] border-r border-surface-variant bg-surface-container-lowest group-hover:bg-surface-container">T-106</td><td class="px-margin-mobile py-unit font-body-md text-body-md text-on-surface min-w-[200px]">Uptime %</td><td class="px-margin-mobile py-unit font-body-sm text-body-sm text-on-surface-variant whitespace-nowrap">BI</td><td class="px-margin-mobile py-unit font-body-sm text-body-sm text-on-surface-variant whitespace-nowrap">0.0015</td><td class="px-margin-mobile py-unit whitespace-nowrap"><span class="px-unit py-[2px] rounded font-label-sm text-[10px] uppercase tracking-wider bg-surface-variant text-on-surface border border-outline-variant">Base</span></td><td class="px-margin-mobile py-unit font-body-sm text-body-sm text-on-surface-variant opacity-80 whitespace-nowrap"><input class="bg-transparent border border-outline-variant/30 text-on-surface-variant font-body-sm rounded px-2 py-1 w-full focus:border-primary focus:ring-0 hover:bg-surface-container-high transition-colors [color-scheme:dark]" type="date" value="2023-10-24"></td><td class="px-margin-mobile py-unit font-body-sm text-body-sm text-on-surface whitespace-nowrap">Adam Nowak</td><td class="px-margin-mobile py-unit text-center"><label class="toggle-switch"><input checked="" type="checkbox"><span class="slider"></span></label></td><td class="px-margin-mobile py-unit font-body-sm text-body-sm text-on-surface-variant text-center whitespace-nowrap"><input class="bg-transparent border border-outline-variant/30 text-on-surface-variant font-body-sm rounded px-2 py-1 w-full focus:border-primary focus:ring-0 hover:bg-surface-container-high transition-colors [color-scheme:dark]" type="date" value="2023-10-24"></td><td class="px-margin-mobile py-unit text-center"><label class="toggle-switch"><input checked="" type="checkbox"><span class="slider"></span></label></td><td class="px-margin-mobile py-unit font-body-sm text-body-sm text-on-surface-variant text-center whitespace-nowrap"><input class="bg-transparent border border-outline-variant/30 text-on-surface-variant font-body-sm rounded px-2 py-1 w-full focus:border-primary focus:ring-0 hover:bg-surface-container-high transition-colors [color-scheme:dark]" type="date" value="2023-11-01"></td><td class="px-margin-mobile py-unit text-center"><label class="toggle-switch"><input checked="" type="checkbox"><span class="slider"></span></label></td><td class="px-margin-mobile py-unit font-body-sm text-body-sm text-on-surface-variant text-center whitespace-nowrap"><input class="bg-transparent border border-outline-variant/30 text-on-surface-variant font-body-sm rounded px-2 py-1 w-full focus:border-primary focus:ring-0 hover:bg-surface-container-high transition-colors [color-scheme:dark]" type="date" value="2023-11-20"></td><td class="px-margin-mobile py-unit whitespace-nowrap"><div class="flex gap-1 flex-wrap w-[180px]"><span class="px-2 py-1 bg-surface-container text-on-surface-variant border border-surface-variant rounded-md text-label-sm cursor-pointer hover:bg-surface-container-high">+ Add</span></div></td><td class="px-margin-mobile py-unit text-center"><label class="toggle-switch"><input type="checkbox"><span class="slider"></span></label></td><td class="px-margin-mobile py-unit font-body-sm text-body-sm text-on-surface-variant truncate max-w-[150px]">SLA bound</td><td class="px-margin-mobile py-unit font-body-sm text-body-sm text-on-surface-variant truncate max-w-[150px]">Automated</td><td class="px-margin-mobile py-unit font-label-md text-label-md text-center text-on-surface">0</td><td class="px-margin-mobile py-unit text-center"><label class="toggle-switch"><input type="checkbox"><span class="slider"></span></label></td><td class="px-margin-mobile py-unit text-center whitespace-nowrap"><button class="p-unit bg-surface-container hover:bg-surface-variant border border-outline-variant rounded text-primary hover:text-primary-container transition-colors flex items-center justify-center gap-2 mx-auto shadow-sm" onclick="toggleDimAttrModal(true)" title="Manage Dimensions &amp; Attributes"><span class="material-symbols-outlined text-[18px]">edit</span><span class="font-label-sm">Edit Dims/Attrs</span></button></td><td class="px-margin-mobile py-unit text-center whitespace-nowrap"><button class="p-unit bg-surface-container hover:bg-surface-variant border border-outline-variant rounded text-primary hover:text-primary-container transition-colors flex items-center justify-center gap-2 mx-auto shadow-sm" onclick="toggleFiltersModal(true)" title="Manage Filters"><span class="material-symbols-outlined text-[18px]">edit</span><span class="font-label-sm">Edit Filters</span></button></td><td class="px-margin-mobile py-unit text-center whitespace-nowrap"><button class="p-unit bg-surface-container hover:bg-surface-variant border border-outline-variant rounded text-primary hover:text-primary-container transition-colors flex items-center justify-center gap-2 mx-auto shadow-sm" onclick="toggleMappingModal(true)" title="Manage Mapping"><span class="material-symbols-outlined text-[18px]">edit</span><span class="font-label-sm">Edit Mapping</span></button></td></tr>
</tbody>
</table>
</div>
<div class="flex-shrink-0 px-gutter py-margin-mobile border-t border-surface-variant flex justify-between items-center bg-surface-container-low">
<span class="font-body-sm text-body-sm text-on-surface-variant">Pokazano 1-10 z 48 elementów</span>
<div class="flex gap-unit">
<button class="px-unit py-unit border border-surface-variant text-on-surface-variant rounded hover:bg-surface-container transition-colors disabled:opacity-30" disabled="">
<span class="material-symbols-outlined text-[18px]">chevron_left</span>
</button>
<button class="px-unit py-unit border border-primary bg-primary-container text-on-primary-container rounded font-bold">1</button>
<button class="px-unit py-unit border border-surface-variant text-on-surface-variant rounded hover:bg-surface-container transition-colors">2</button>
<button class="px-unit py-unit border border-surface-variant text-on-surface-variant rounded hover:bg-surface-container transition-colors">3</button>
<button class="px-unit py-unit border border-surface-variant text-on-surface-variant rounded hover:bg-surface-container transition-colors">
<span class="material-symbols-outlined text-[18px]">chevron_right</span>
</button>
</div>
</div>
</div>
</main>
<!-- Add New Test Modal -->
<div class="fixed inset-0 z-[60] hidden" id="addTestModal">
<div class="modal-overlay absolute inset-0"></div>
<div class="absolute inset-0 flex items-center justify-center p-margin-mobile">
<div class="bg-surface-container-lowest w-full max-w-[720px] max-h-[90vh] overflow-y-auto rounded-xl border border-surface-variant shadow-2xl flex flex-col custom-scrollbar">
<!-- Modal Header -->
<div class="px-gutter py-gutter border-b border-surface-variant sticky top-0 bg-surface-container-lowest z-10 flex justify-between items-center">
<div>
<h3 class="font-headline-sm text-headline-sm font-bold text-on-surface">Dodaj nowy test</h3>
<p class="font-body-sm text-body-sm text-on-surface-variant mt-unit">Wprowadź parametry nowego scenariusza testowego</p>
</div>
<button class="p-unit hover:bg-surface-container rounded-full transition-colors text-on-surface-variant" onclick="toggleModal(false)">
<span class="material-symbols-outlined">close</span>
</button>
</div>
<!-- Modal Body (Form) -->
<form class="p-gutter space-y-gutter">
<!-- Identity Section -->
<div class="grid grid-cols-2 gap-gutter">
<div class="space-y-unit">
<label class="font-label-sm text-label-sm text-on-surface-variant uppercase block">testId</label>
<input class="w-full px-margin-mobile py-unit border border-outline-variant bg-surface-container-low text-on-surface rounded-lg focus:ring-2 focus:ring-primary/50 focus:border-primary transition-all font-body-md placeholder-on-surface-variant/50" placeholder="np. T-201" type="text">
</div>
<div class="space-y-unit">
<label class="font-label-sm text-label-sm text-on-surface-variant uppercase block">Model Name</label>
<input class="w-full px-margin-mobile py-unit border border-outline-variant bg-surface-container-low text-on-surface rounded-lg focus:ring-2 focus:ring-primary/50 focus:border-primary transition-all font-body-md placeholder-on-surface-variant/50" placeholder="Nazwa modelu" type="text">
</div>
</div>
<div class="grid grid-cols-2 gap-gutter">
<div class="space-y-unit">
<label class="font-label-sm text-label-sm text-on-surface-variant uppercase block">Table Name</label>
<input class="w-full px-margin-mobile py-unit border border-outline-variant bg-surface-container-low text-on-surface rounded-lg focus:ring-2 focus:ring-primary/50 focus:border-primary transition-all font-body-md placeholder-on-surface-variant/50" placeholder="np. Fact_Finance" type="text">
</div>
<div class="space-y-unit">
<label class="font-label-sm text-label-sm text-on-surface-variant uppercase block">Priority</label>
<select class="w-full px-margin-mobile py-unit border border-outline-variant bg-surface-container-low text-on-surface rounded-lg focus:ring-2 focus:ring-primary/50 focus:border-primary transition-all font-body-md">
<option>High</option>
<option>Medium</option>
<option>Low</option>
</select>
</div>
</div>
<div class="grid grid-cols-1 gap-gutter">
<div class="space-y-unit">
<label class="font-label-sm text-label-sm text-on-surface-variant uppercase block">Measure</label>
<input class="w-full px-margin-mobile py-unit border border-outline-variant bg-surface-container-low text-on-surface rounded-lg focus:ring-2 focus:ring-primary/50 focus:border-primary transition-all font-body-md placeholder-on-surface-variant/50" placeholder="Opis miary" type="text">
</div>
</div>
<div class="grid grid-cols-2 gap-gutter border-t border-outline-variant/30 pt-gutter">
<div class="space-y-unit">
<label class="font-label-sm text-label-sm text-on-surface-variant uppercase block">Test Type</label>
<input class="w-full px-margin-mobile py-unit border border-outline-variant bg-surface-container-low text-on-surface rounded-lg focus:ring-2 focus:ring-primary/50 focus:border-primary transition-all font-body-md" type="text">
</div>
<div class="space-y-unit">
<label class="font-label-sm text-label-sm text-on-surface-variant uppercase block">Measure Category</label>
<input class="w-full px-margin-mobile py-unit border border-outline-variant bg-surface-container-low text-on-surface rounded-lg focus:ring-2 focus:ring-primary/50 focus:border-primary transition-all font-body-md" type="text">
</div>
</div>
<div class="grid grid-cols-2 gap-gutter">
<div class="space-y-unit">
<label class="font-label-sm text-label-sm text-on-surface-variant uppercase block">Last Modify Date</label>
<input class="w-full px-margin-mobile py-unit border border-outline-variant bg-surface-container-low text-on-surface rounded-lg focus:ring-2 focus:ring-primary/50 focus:border-primary transition-all font-body-md [color-scheme:dark]" type="date">
</div>
<div class="space-y-unit">
<label class="font-label-sm text-label-sm text-on-surface-variant uppercase block">Responsible User</label>
<input class="w-full px-margin-mobile py-unit border border-outline-variant bg-surface-container-low text-on-surface rounded-lg focus:ring-2 focus:ring-primary/50 focus:border-primary transition-all font-body-md placeholder-on-surface-variant/50" placeholder="Imię i Nazwisko" type="text">
</div>
</div>
<!-- Toggles Grid -->
<div class="bg-surface-container p-margin-mobile rounded-xl border border-surface-variant">
<h4 class="font-label-sm text-label-sm text-on-surface-variant mb-margin-mobile uppercase">Konfiguracja środowiska</h4>
<div class="grid grid-cols-2 sm:grid-cols-3 lg:grid-cols-5 gap-margin-mobile">
<div class="flex flex-col items-center gap-unit">
<label class="font-label-sm text-label-sm text-on-surface">PRD</label>
<label class="toggle-switch">
<input type="checkbox">
<span class="slider"></span>
</label>
</div>
<div class="flex flex-col items-center gap-unit">
<label class="font-label-sm text-label-sm text-on-surface">UAT</label>
<label class="toggle-switch">
<input type="checkbox">
<span class="slider"></span>
</label>
</div>
<div class="flex flex-col items-center gap-unit">
<label class="font-label-sm text-label-sm text-on-surface">TST</label>
<label class="toggle-switch">
<input type="checkbox">
<span class="slider"></span>
</label>
</div>
<div class="flex flex-col items-center gap-unit">
<label class="font-label-sm text-label-sm text-on-surface">Half-Open</label>
<label class="toggle-switch">
<input type="checkbox">
<span class="slider"></span>
</label>
</div>
<div class="flex flex-col items-center gap-unit">
<label class="font-label-sm text-label-sm text-on-surface">By Month</label>
<label class="toggle-switch">
<input type="checkbox">
<span class="slider"></span>
</label>
</div>
</div>
</div>
<div class="grid grid-cols-1 gap-gutter">
<div class="space-y-unit">
<label class="font-label-sm text-label-sm text-on-surface-variant uppercase block">Round (Number)</label>
<input class="w-full px-margin-mobile py-unit border border-outline-variant bg-surface-container-low text-on-surface rounded-lg focus:ring-2 focus:ring-primary/50 focus:border-primary transition-all font-body-md" type="number">
</div>
<div class="space-y-unit">
<label class="font-label-sm text-label-sm text-on-surface-variant uppercase block">Comment</label>
<textarea class="w-full px-margin-mobile py-unit border border-outline-variant bg-surface-container-low text-on-surface rounded-lg focus:ring-2 focus:ring-primary/50 focus:border-primary transition-all font-body-md resize-none placeholder-on-surface-variant/50" placeholder="Dodaj opcjonalny komentarz..." rows="3"></textarea>
</div>
</div>
<!-- Modal Footer -->
<div class="flex justify-end gap-margin-mobile pt-gutter sticky bottom-0 bg-surface-container-lowest border-t border-surface-variant pb-gutter">
<button class="px-gutter py-unit border border-outline-variant text-on-surface rounded-lg font-semibold hover:bg-surface-container transition-colors" onclick="toggleModal(false)" type="button">Anuluj</button>
<button class="px-gutter py-unit bg-primary text-on-primary rounded-lg font-semibold hover:bg-primary-container transition-all shadow-md" type="submit">Zapisz test</button>
</div>
</form>
</div>
</div>
</div>
<!-- Dimension & Attributes Modal -->
<div class="fixed inset-0 z-[70] hidden" id="dimAttrModal">
<div class="modal-overlay absolute inset-0" onclick="toggleDimAttrModal(false)"></div>
<div class="absolute inset-0 flex items-center justify-center p-margin-mobile pointer-events-none">
<div class="bg-surface-container-lowest w-full max-w-[600px] max-h-[80vh] overflow-y-auto rounded-xl border border-surface-variant shadow-2xl flex flex-col custom-scrollbar pointer-events-auto">
<div class="px-gutter py-gutter border-b border-surface-variant sticky top-0 bg-surface-container-lowest z-10 flex justify-between items-center">
<div>
<h3 class="font-headline-sm text-headline-sm font-bold text-on-surface">Edytuj Wymiary i Atrybuty</h3>
</div>
<button class="p-unit hover:bg-surface-container rounded-full transition-colors text-on-surface-variant" onclick="toggleDimAttrModal(false)">
<span class="material-symbols-outlined">close</span>
</button>
</div>
<div class="p-gutter flex-1">
<table class="w-full text-left border-collapse mb-gutter" id="dimAttrTable">
<thead>
<tr>
<th class="px-margin-mobile py-unit font-label-sm text-label-sm text-on-surface-variant uppercase bg-surface-container border-b border-surface-variant">Dimension</th>
<th class="px-margin-mobile py-unit font-label-sm text-label-sm text-on-surface-variant uppercase bg-surface-container border-b border-surface-variant">Attribute</th>
<th class="px-margin-mobile py-unit font-label-sm text-label-sm text-on-surface-variant uppercase bg-surface-container border-b border-surface-variant w-16 text-center">Delete</th>
</tr>
</thead>
<tbody class="divide-y divide-surface-variant" id="dimAttrTbody"><tr><td class="px-margin-mobile py-unit"><select class="w-full px-2 py-1 border border-outline-variant bg-surface-container-low text-on-surface rounded focus:ring-1 focus:ring-primary/50 text-sm"><option>Sales Forecast</option><option>Inventory Audit</option><option>Server Uptime</option></select></td><td class="px-margin-mobile py-unit"><select class="w-full px-2 py-1 border border-outline-variant bg-surface-container-low text-on-surface rounded focus:ring-1 focus:ring-primary/50 text-sm"><option>Fact_Sales</option><option>Dim_Product</option><option>Fact_Logs</option></select></td><td class="px-margin-mobile py-unit text-center"><button class="text-error hover:text-error-container p-1 rounded hover:bg-surface-variant transition-colors" onclick="this.closest('tr').remove()"><span class="material-symbols-outlined text-[18px]">delete</span></button></td></tr></tbody>
</table>
<button class="text-primary hover:text-primary-container font-label-md text-label-md flex items-center gap-1 transition-colors" onclick="const tbody = document.getElementById('dimAttrTbody'); const row = document.createElement('tr'); row.innerHTML = `&lt;td class='px-margin-mobile py-unit'&gt;&lt;select class='w-full px-2 py-1 border border-outline-variant bg-surface-container-low text-on-surface rounded focus:ring-1 focus:ring-primary/50 text-sm'&gt;&lt;option&gt;Sales Forecast&lt;/option&gt;&lt;option&gt;Inventory Audit&lt;/option&gt;&lt;option&gt;Server Uptime&lt;/option&gt;&lt;/select&gt;&lt;/td&gt;&lt;td class='px-margin-mobile py-unit'&gt;&lt;select class='w-full px-2 py-1 border border-outline-variant bg-surface-container-low text-on-surface rounded focus:ring-1 focus:ring-primary/50 text-sm'&gt;&lt;option&gt;Fact_Sales&lt;/option&gt;&lt;option&gt;Dim_Product&lt;/option&gt;&lt;option&gt;Fact_Logs&lt;/option&gt;&lt;/select&gt;&lt;/td&gt;&lt;td class='px-margin-mobile py-unit text-center'&gt;&lt;button onclick='this.closest(&quot;tr&quot;).remove()' class='text-error hover:text-error-container p-1 rounded hover:bg-surface-variant transition-colors'&gt;&lt;span class='material-symbols-outlined text-[18px]'&gt;delete&lt;/span&gt;&lt;/button&gt;&lt;/td&gt;`; tbody.appendChild(row);">
<span class="material-symbols-outlined text-[18px]">add</span> + Dodaj wiersz
</button>
</div>
<div class="flex justify-end gap-margin-mobile px-gutter py-gutter sticky bottom-0 bg-surface-container-lowest border-t border-surface-variant">
<button class="px-gutter py-unit border border-outline-variant text-on-surface rounded-lg font-semibold hover:bg-surface-container transition-colors" onclick="toggleDimAttrModal(false)">Anuluj</button>
<button class="px-gutter py-unit bg-[#3b82f6] text-white rounded-lg font-semibold hover:bg-blue-600 transition-all shadow-md" onclick="toggleDimAttrModal(false)">Zapisz</button>
</div>
</div>
</div>
</div>
<!-- Filters Modal -->
<div class="fixed inset-0 z-[70] hidden" id="filtersModal">
<div class="modal-overlay absolute inset-0" onclick="toggleFiltersModal(false)"></div>
<div class="absolute inset-0 flex items-center justify-center p-margin-mobile pointer-events-none">
<div class="bg-surface-container-lowest w-full max-w-[800px] max-h-[80vh] overflow-y-auto rounded-xl border border-surface-variant shadow-2xl flex flex-col custom-scrollbar pointer-events-auto">
<div class="px-gutter py-gutter border-b border-surface-variant sticky top-0 bg-surface-container-lowest z-10 flex justify-between items-center">
<div>
<h3 class="font-headline-sm text-headline-sm font-bold text-on-surface">Edytuj Filtry</h3>
</div>
<button class="p-unit hover:bg-surface-container rounded-full transition-colors text-on-surface-variant" onclick="toggleFiltersModal(false)">
<span class="material-symbols-outlined">close</span>
</button>
</div>
<div class="p-gutter flex-1">
<table class="w-full text-left border-collapse mb-gutter" id="filtersTable">
<thead>
<tr>
<th class="px-margin-mobile py-unit font-label-sm text-label-sm text-on-surface-variant uppercase bg-surface-container border-b border-surface-variant">Dimension</th>
<th class="px-margin-mobile py-unit font-label-sm text-label-sm text-on-surface-variant uppercase bg-surface-container border-b border-surface-variant">Attribute</th>
<th class="px-margin-mobile py-unit font-label-sm text-label-sm text-on-surface-variant uppercase bg-surface-container border-b border-surface-variant">Operator</th>
<th class="px-margin-mobile py-unit font-label-sm text-label-sm text-on-surface-variant uppercase bg-surface-container border-b border-surface-variant">Filter Value</th>
<th class="px-margin-mobile py-unit font-label-sm text-label-sm text-on-surface-variant uppercase bg-surface-container border-b border-surface-variant w-16 text-center">Delete</th>
</tr>
</thead>
<tbody class="divide-y divide-surface-variant" id="filtersTbody"><tr><td class="px-margin-mobile py-unit"><select class="w-full px-2 py-1 border border-outline-variant bg-surface-container-low text-on-surface rounded focus:ring-1 focus:ring-primary/50 text-sm"><option>Sales Forecast</option><option>Inventory Audit</option><option>Server Uptime</option></select></td><td class="px-margin-mobile py-unit"><select class="w-full px-2 py-1 border border-outline-variant bg-surface-container-low text-on-surface rounded focus:ring-1 focus:ring-primary/50 text-sm"><option>Fact_Sales</option><option>Dim_Product</option><option>Fact_Logs</option></select></td><td class="px-margin-mobile py-unit"><select class="w-full px-2 py-1 border border-outline-variant bg-surface-container-low text-on-surface rounded focus:ring-1 focus:ring-primary/50 text-sm"><option>=</option><option>!=</option><option>&gt;</option><option>&lt;</option><option>contains</option></select></td><td class="px-margin-mobile py-unit"><input class="w-full px-2 py-1 border border-outline-variant bg-surface-container-low text-on-surface rounded focus:ring-1 focus:ring-primary/50 text-sm" placeholder="Wartość filtra" type="text"></td><td class="px-margin-mobile py-unit text-center"><button class="text-error hover:text-error-container p-1 rounded hover:bg-surface-variant transition-colors" onclick="this.closest('tr').remove()"><span class="material-symbols-outlined text-[18px]">delete</span></button></td></tr></tbody>
</table>
<button class="text-primary hover:text-primary-container font-label-md text-label-md flex items-center gap-1 transition-colors" onclick="const tbody = document.getElementById('filtersTbody'); const row = document.createElement('tr'); row.innerHTML = `&lt;td class='px-margin-mobile py-unit'&gt;&lt;select class='w-full px-2 py-1 border border-outline-variant bg-surface-container-low text-on-surface rounded focus:ring-1 focus:ring-primary/50 text-sm'&gt;&lt;option&gt;Sales Forecast&lt;/option&gt;&lt;option&gt;Inventory Audit&lt;/option&gt;&lt;option&gt;Server Uptime&lt;/option&gt;&lt;/select&gt;&lt;/td&gt;&lt;td class='px-margin-mobile py-unit'&gt;&lt;select class='w-full px-2 py-1 border border-outline-variant bg-surface-container-low text-on-surface rounded focus:ring-1 focus:ring-primary/50 text-sm'&gt;&lt;option&gt;Fact_Sales&lt;/option&gt;&lt;option&gt;Dim_Product&lt;/option&gt;&lt;option&gt;Fact_Logs&lt;/option&gt;&lt;/select&gt;&lt;/td&gt;&lt;td class='px-margin-mobile py-unit'&gt;&lt;select class='w-full px-2 py-1 border border-outline-variant bg-surface-container-low text-on-surface rounded focus:ring-1 focus:ring-primary/50 text-sm'&gt;&lt;option&gt;=&lt;/option&gt;&lt;option&gt;!=&lt;/option&gt;&lt;option&gt;&amp;gt;&lt;/option&gt;&lt;option&gt;&amp;lt;&lt;/option&gt;&lt;option&gt;contains&lt;/option&gt;&lt;/select&gt;&lt;/td&gt;&lt;td class='px-margin-mobile py-unit'&gt;&lt;input type='text' class='w-full px-2 py-1 border border-outline-variant bg-surface-container-low text-on-surface rounded focus:ring-1 focus:ring-primary/50 text-sm' placeholder='Wartość filtra'&gt;&lt;/td&gt;&lt;td class='px-margin-mobile py-unit text-center'&gt;&lt;button onclick='this.closest(&quot;tr&quot;).remove()' class='text-error hover:text-error-container p-1 rounded hover:bg-surface-variant transition-colors'&gt;&lt;span class='material-symbols-outlined text-[18px]'&gt;delete&lt;/span&gt;&lt;/button&gt;&lt;/td&gt;`; tbody.appendChild(row);">
<span class="material-symbols-outlined text-[18px]">add</span> + Dodaj wiersz
</button>
</div>
<div class="flex justify-end gap-margin-mobile px-gutter py-gutter sticky bottom-0 bg-surface-container-lowest border-t border-surface-variant">
<button class="px-gutter py-unit border border-outline-variant text-on-surface rounded-lg font-semibold hover:bg-surface-container transition-colors" onclick="toggleFiltersModal(false)">Anuluj</button>
<button class="px-gutter py-unit bg-[#3b82f6] text-white rounded-lg font-semibold hover:bg-blue-600 transition-all shadow-md" onclick="toggleFiltersModal(false)">Zapisz</button>
</div>
</div>
</div>
</div>
<!-- Mapping Modal -->
<div class="fixed inset-0 z-[70] hidden" id="mappingModal">
<div class="modal-overlay absolute inset-0" onclick="toggleMappingModal(false)"></div>
<div class="absolute inset-0 flex items-center justify-center p-margin-mobile pointer-events-none">
<div class="bg-surface-container-lowest w-full max-w-[1000px] max-h-[80vh] overflow-y-auto rounded-xl border border-surface-variant shadow-2xl flex flex-col custom-scrollbar pointer-events-auto">
<div class="px-gutter py-gutter border-b border-surface-variant sticky top-0 bg-surface-container-lowest z-10 flex justify-between items-center">
<div>
<h3 class="font-headline-sm text-headline-sm font-bold text-on-surface">Edytuj Mapowanie</h3>
</div>
<button class="p-unit hover:bg-surface-container rounded-full transition-colors text-on-surface-variant" onclick="toggleMappingModal(false)">
<span class="material-symbols-outlined">close</span>
</button>
</div>
<div class="p-gutter flex-1 overflow-x-auto custom-scrollbar">
<table class="w-full text-left border-collapse mb-gutter" id="mappingTable">
<thead>
<tr>
<th class="px-margin-mobile py-unit font-label-sm text-label-sm text-on-surface-variant uppercase bg-surface-container border-b border-surface-variant">Dimension</th>
<th class="px-margin-mobile py-unit font-label-sm text-label-sm text-on-surface-variant uppercase bg-surface-container border-b border-surface-variant">Attribute</th>
<th class="px-margin-mobile py-unit font-label-sm text-label-sm text-on-surface-variant uppercase bg-surface-container border-b border-surface-variant">Old Name</th>
<th class="px-margin-mobile py-unit font-label-sm text-label-sm text-on-surface-variant uppercase bg-surface-container border-b border-surface-variant">New Name</th>
<th class="px-margin-mobile py-unit font-label-sm text-label-sm text-on-surface-variant uppercase bg-surface-container border-b border-surface-variant w-[120px] min-w-[120px]">Env</th>
<th class="px-margin-mobile py-unit font-label-sm text-label-sm text-on-surface-variant uppercase bg-surface-container border-b border-surface-variant">Valid From</th>
<th class="px-margin-mobile py-unit font-label-sm text-label-sm text-on-surface-variant uppercase bg-surface-container border-b border-surface-variant w-16 text-center">Delete</th>
</tr>
</thead>
<tbody class="divide-y divide-surface-variant" id="mappingTbody"></tbody>
</table>
<button class="text-primary hover:text-primary-container font-label-md text-label-md flex items-center gap-1 transition-colors" onclick="addMappingRow()">
<span class="material-symbols-outlined text-[18px]">add</span> + Dodaj wiersz
</button>
</div>
<div class="flex justify-end gap-margin-mobile px-gutter py-gutter sticky bottom-0 bg-surface-container-lowest border-t border-surface-variant">
<button class="px-gutter py-unit border border-outline-variant text-on-surface rounded-lg font-semibold hover:bg-surface-container transition-colors" onclick="toggleMappingModal(false)">Anuluj</button>
<button class="px-gutter py-unit bg-[#3b82f6] text-white rounded-lg font-semibold hover:bg-blue-600 transition-all shadow-md" onclick="toggleMappingModal(false)">Zapisz</button>
</div>
</div>
</div>
</div>
<script>
        function toggleModal(show) {
            const modal = document.getElementById('addTestModal');
            if (show) {
                modal.classList.remove('hidden');
                document.body.style.overflow = 'hidden';
            } else {
                modal.classList.add('hidden');
                document.body.style.overflow = 'auto';
            }
        }

        function toggleDimAttrModal(show) {
            const modal = document.getElementById('dimAttrModal');
            if (show) {
                modal.classList.remove('hidden');
            } else {
                modal.classList.add('hidden');
            }
        }

        function toggleFiltersModal(show) {
            const modal = document.getElementById('filtersModal');
            if (show) {
                modal.classList.remove('hidden');
            } else {
                modal.classList.add('hidden');
            }
        }

        function toggleMappingModal(show) {
            const modal = document.getElementById('mappingModal');
            if (show) {
                modal.classList.remove('hidden');
            } else {
                modal.classList.add('hidden');
            }
        }

        function addDimAttrRow() {
            const tbody = document.getElementById('dimAttrTbody');
            const row = document.createElement('tr');
            row.innerHTML = `
                <td class="px-margin-mobile py-unit"><input type="text" class="w-full px-2 py-1 border border-outline-variant bg-surface-container-low text-on-surface rounded focus:ring-1 focus:ring-primary/50 text-sm" placeholder="Dim"></td>
                <td class="px-margin-mobile py-unit"><input type="text" class="w-full px-2 py-1 border border-outline-variant bg-surface-container-low text-on-surface rounded focus:ring-1 focus:ring-primary/50 text-sm" placeholder="Attr"></td>
                <td class="px-margin-mobile py-unit text-center"><button onclick="this.closest('tr').remove()" class="text-error hover:text-error-container p-1 rounded hover:bg-surface-variant transition-colors"><span class="material-symbols-outlined text-[18px]">delete</span></button></td>
            `;
            tbody.appendChild(row);
        }

        function addFilterRow() {
            const tbody = document.getElementById('filtersTbody');
            const row = document.createElement('tr');
            row.innerHTML = `
                <td class="px-margin-mobile py-unit"><input type="text" class="w-full px-2 py-1 border border-outline-variant bg-surface-container-low text-on-surface rounded focus:ring-1 focus:ring-primary/50 text-sm" placeholder="Dim"></td>
                <td class="px-margin-mobile py-unit"><input type="text" class="w-full px-2 py-1 border border-outline-variant bg-surface-container-low text-on-surface rounded focus:ring-1 focus:ring-primary/50 text-sm" placeholder="Attr"></td>
                <td class="px-margin-mobile py-unit"><select class="w-full px-2 py-1 border border-outline-variant bg-surface-container-low text-on-surface rounded focus:ring-1 focus:ring-primary/50 text-sm"><option>=</option><option>></option><option><</option><option>IN</option></select></td>
                <td class="px-margin-mobile py-unit"><input type="text" class="w-full px-2 py-1 border border-outline-variant bg-surface-container-low text-on-surface rounded focus:ring-1 focus:ring-primary/50 text-sm" placeholder="Value"></td>
                <td class="px-margin-mobile py-unit text-center"><button onclick="this.closest('tr').remove()" class="text-error hover:text-error-container p-1 rounded hover:bg-surface-variant transition-colors"><span class="material-symbols-outlined text-[18px]">delete</span></button></td>
            `;
            tbody.appendChild(row);
        }

        function addMappingRow() {
            const tbody = document.getElementById('mappingTbody');
            const row = document.createElement('tr');
            row.innerHTML = `
                <td class="px-margin-mobile py-unit"><input type="text" class="w-full px-2 py-1 border border-outline-variant bg-surface-container-low text-on-surface rounded focus:ring-1 focus:ring-primary/50 text-sm" placeholder="Dimension"></td>
                <td class="px-margin-mobile py-unit"><input type="text" class="w-full px-2 py-1 border border-outline-variant bg-surface-container-low text-on-surface rounded focus:ring-1 focus:ring-primary/50 text-sm" placeholder="Attribute"></td>
                <td class="px-margin-mobile py-unit"><input type="text" class="w-full px-2 py-1 border border-outline-variant bg-surface-container-low text-on-surface rounded focus:ring-1 focus:ring-primary/50 text-sm" placeholder="Old Name"></td>
                <td class="px-margin-mobile py-unit"><input type="text" class="w-full px-2 py-1 border border-outline-variant bg-surface-container-low text-on-surface rounded focus:ring-1 focus:ring-primary/50 text-sm" placeholder="New Name"></td>
                <td class="px-margin-mobile py-unit"><select class="w-full px-2 py-2 border border-outline-variant bg-surface-container-low text-on-surface rounded focus:ring-1 focus:ring-primary/50 text-sm"><option>TST</option><option>UAT</option><option>PROD</option></select></td>
                <td class="px-margin-mobile py-unit"><input type="date" class="w-full px-2 py-1 border border-outline-variant bg-surface-container-low text-on-surface rounded focus:ring-1 focus:ring-primary/50 text-sm [color-scheme:dark]"></td>
                <td class="px-margin-mobile py-unit text-center"><button onclick="this.closest('tr').remove()" class="text-error hover:text-error-container p-1 rounded hover:bg-surface-variant transition-colors"><span class="material-symbols-outlined text-[18px]">delete</span></button></td>
            `;
            tbody.appendChild(row);
        }

        // Close modal on escape
        document.addEventListener('keydown', (e) => {
            if (e.key === 'Escape') {
                toggleModal(false);
                toggleDimAttrModal(false);
                toggleFiltersModal(false);
                toggleMappingModal(false);
            }
        });

        // Close add test modal on background click
        document.querySelector('#addTestModal .modal-overlay').addEventListener('click', () => {
            toggleModal(false);
        });

        // Row Selection Logic
        document.addEventListener('DOMContentLoaded', () => {
            const table = document.getElementById('testTable');
            const rows = document.querySelectorAll('.table-row-selectable');

            rows.forEach(row => {
                row.addEventListener('click', (e) => {
                    // Prevent immediate deselection from table click handler
                    e.stopPropagation();

                    // If clicking inside a toggle or select, don't trigger selection
                    if (e.target.closest('.toggle-switch') || e.target.tagName.toLowerCase() === 'select' || e.target.tagName.toLowerCase() === 'button' || e.target.tagName.toLowerCase() === 'input' || e.target.closest('button')) {
                        return;
                    }

                    // Remove selected class from all rows
                    rows.forEach(r => r.classList.remove('selected-row'));
                    
                    // Add selected class to the clicked row
                    row.classList.add('selected-row');
                });
            });

            // Deselect when clicking outside the table rows (but inside document)
            document.addEventListener('click', (e) => {
                if (!table.contains(e.target)) {
                    rows.forEach(r => r.classList.remove('selected-row'));
                }
            });
        });
    </script>


</body></html>