<!DOCTYPE html>
<html lang="vi">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Soạn Thảo Đơn Từ & Văn Bản Chuẩn NĐ 30/2020/NĐ-CP</title>
    <!-- Tailwind CSS -->
    <script src="https://cdn.tailwindcss.com"></script>
    <!-- Font Awesome Icons -->
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.4.0/css/all.min.css">
    <!-- Google Fonts: Inter cho UI và Times New Roman cho văn bản -->
    <link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700&display=swap" rel="stylesheet">
    <style>
        body {
            font-family: 'Inter', sans-serif;
            background-color: #f1f5f9;
        }

        /* Thanh cuộn tinh tế */
        ::-webkit-scrollbar {
            width: 7px;
            height: 7px;
        }
        ::-webkit-scrollbar-track {
            background: #e2e8f0;
        }
        ::-webkit-scrollbar-thumb {
            background: #94a3b8;
            border-radius: 4px;
        }
        ::-webkit-scrollbar-thumb:hover {
            background: #64748b;
        }

        /* Định dạng chuẩn trang giấy A4 cho bản xem trước */
        .a4-paper {
            width: 210mm;
            min-height: 297mm;
            background: #ffffff;
            box-shadow: 0 10px 25px -5px rgba(0, 0, 0, 0.15), 0 8px 10px -6px rgba(0, 0, 0, 0.1);
            font-family: "Times New Roman", Times, serif;
            color: #000000;
            line-height: 1.35;
            box-sizing: border-box;
            position: relative;
            transition: padding 0.2s ease, transform 0.2s ease;
            transform-origin: top center;
        }

        /* Đường kẻ chỉ dẫn lề chuẩn NĐ 30/2020/NĐ-CP */
        .margin-guide-box {
            position: relative;
            width: 100%;
            min-height: 100%;
        }
        .show-margins .margin-guide-box {
            outline: 1px dashed #3b82f6;
            outline-offset: 0px;
        }
        .show-margins .a4-paper::before {
            content: "Vùng nội dung chuẩn lề NĐ 30/2020/NĐ-CP";
            position: absolute;
            top: 4mm;
            right: 15mm;
            font-family: 'Inter', sans-serif;
            font-size: 9px;
            color: #3b82f6;
            opacity: 0.7;
            pointer-events: none;
        }

        /* Vùng có thể chỉnh sửa trực tiếp trên giấy A4 */
        [contenteditable="true"]:focus {
            outline: 1.5px dashed #2563eb;
            background-color: rgba(239, 246, 255, 0.35);
            border-radius: 2px;
        }

        /* Bảng biểu chuẩn hành chính trong bản xem trước */
        .doc-table {
            width: 100%;
            border-collapse: collapse;
            margin-top: 6pt;
            margin-bottom: 8pt;
        }
        .doc-table th, .doc-table td {
            border: 1px solid #000000;
            padding: 4pt 6pt;
            vertical-align: middle;
        }
        .doc-table th {
            font-weight: bold;
            text-align: center;
        }

        /* Tối ưu hiển thị trang A4 trên màn hình điện thoại nhỏ (< 640px) */
        @media (max-width: 639px) {
            .a4-paper {
                transform: scale(0.44);
                margin-bottom: -165mm;
            }
        }
        @media (min-width: 640px) and (max-width: 767px) {
            .a4-paper {
                transform: scale(0.72);
                margin-bottom: -82mm;
            }
        }

        /* Quy tắc in ấn chuẩn khổ A4 sạch sẽ */
        @media print {
            @page {
                size: A4 portrait;
                margin: 0;
            }
            body {
                background: #ffffff !important;
                margin: 0 !important;
                padding: 0 !important;
            }
            .no-print {
                display: none !important;
            }
            #preview-wrapper {
                padding: 0 !important;
                margin: 0 !important;
                overflow: visible !important;
                background: #ffffff !important;
                display: block !important;
                width: 100% !important;
                height: auto !important;
            }
            .a4-paper {
                box-shadow: none !important;
                margin: 0 !important;
                width: 210mm !important;
                min-height: 297mm !important;
                transform: none !important;
                page-break-after: always;
            }
            .show-margins .margin-guide-box {
                outline: none !important;
            }
            .show-margins .a4-paper::before {
                display: none !important;
            }
        }
    </style>
</head>
<body class="min-h-screen lg:h-screen flex flex-col lg:overflow-hidden text-slate-800 pb-16 lg:pb-0">

    <!-- Thanh công cụ trên cùng (Header) -->
    <header class="no-print bg-slate-900 text-white px-3 sm:px-4 py-2.5 flex flex-wrap items-center justify-between gap-2 shadow-md z-20 shrink-0">
        <div class="flex items-center gap-2.5 min-w-0">
            <div class="bg-blue-600 p-2 rounded-lg shadow-inner shrink-0">
                <i class="fa-solid fa-scale-balanced text-base sm:text-lg text-white"></i>
            </div>
            <div class="min-w-0">
                <h1 class="font-bold text-xs sm:text-base tracking-tight flex items-center gap-2 truncate">
                    <span class="truncate">SOẠN ĐƠN TỪ & VĂN BẢN CHUẨN NĐ 30</span>
                    <span class="hidden xl:inline-block text-xs bg-blue-800/80 text-blue-200 px-2 py-0.5 rounded border border-blue-600/50 font-medium">Nghị định 30/2020/NĐ-CP</span>
                </h1>
                <p class="text-[11px] text-slate-400 hidden sm:block">Đơn UBND · Văn bản Công ty & Nhân sự · Hành chính NĐ 30</p>
            </div>
        </div>

        <!-- Nhóm nút thao tác nhanh -->
        <div class="flex items-center gap-1.5 sm:gap-2 shrink-0">
            <!-- Hồ sơ cá nhân / công ty dùng chung -->
            <button onclick="openProfileModal()" title="Lưu thông tin cá nhân & công ty dùng chung 1 lần"
                class="px-2.5 sm:px-3 py-2 rounded-lg text-xs font-medium bg-indigo-600 hover:bg-indigo-500 text-white transition flex items-center gap-1.5">
                <i class="fa-solid fa-id-card"></i>
                <span class="hidden sm:inline">Hồ sơ chung</span>
            </button>

            <!-- Nút bật/tắt đường kẻ lề (ẩn bớt chữ trên điện thoại nhỏ) -->
            <button id="btn-toggle-margins" onclick="toggleMarginGuides()" title="Bật/tắt khung hiển thị lề chuẩn"
                class="hidden md:flex px-3 py-2 rounded-lg text-xs font-medium bg-slate-800 hover:bg-slate-700 text-slate-200 border border-slate-700 transition items-center gap-1.5">
                <i class="fa-solid fa-border-all text-blue-400"></i>
                <span class="hidden xl:inline">Khung lề A4</span>
            </button>

            <!-- Quản lý mẫu -->
            <button onclick="openTemplateModal()" title="Lưu mẫu này hoặc tải mẫu đã lưu"
                class="px-2.5 sm:px-3 py-2 rounded-lg text-xs font-medium bg-slate-800 hover:bg-slate-700 text-amber-300 border border-slate-700 transition flex items-center gap-1.5">
                <i class="fa-solid fa-folder-open"></i>
                <span class="hidden sm:inline">Kho Mẫu</span>
            </button>

            <!-- Xuất file Word (.doc) -->
            <button onclick="exportToWord()"
                class="px-2.5 sm:px-3.5 py-2 rounded-lg text-xs font-semibold bg-blue-600 hover:bg-blue-500 text-white shadow transition flex items-center gap-1.5">
                <i class="fa-solid fa-file-word"></i>
                <span>Word (.doc)</span>
            </button>

            <!-- In / Xuất PDF -->
            <button onclick="printDocument()"
                class="px-2.5 sm:px-3.5 py-2 rounded-lg text-xs font-semibold bg-emerald-600 hover:bg-emerald-500 text-white shadow transition flex items-center gap-1.5">
                <i class="fa-solid fa-print"></i>
                <span class="hidden sm:inline">In / PDF</span>
            </button>
        </div>
    </header>

    <!-- Thanh chuyển đổi nhanh 2 chế độ trên điện thoại & tablet (< 1024px) -->
    <div class="no-print lg:hidden bg-white border-b border-slate-200 px-3 py-2 flex items-center gap-2 sticky top-0 z-10 shrink-0">
        <button id="tab-edit-mobile" onclick="setMobileView('edit')"
            class="flex-1 py-2.5 px-3 rounded-xl text-xs font-bold flex items-center justify-center gap-2 bg-blue-600 text-white shadow-xs transition">
            <i class="fa-solid fa-pen-to-square"></i>
            <span>Soạn / Điền nhanh</span>
        </button>
        <button id="tab-preview-mobile" onclick="setMobileView('preview')"
            class="flex-1 py-2.5 px-3 rounded-xl text-xs font-bold flex items-center justify-center gap-2 bg-slate-100 text-slate-700 hover:bg-slate-200 transition">
            <i class="fa-regular fa-file-lines"></i>
            <span>Xem trước A4</span>
        </button>
    </div>

    <!-- Thông báo Toast (Thay thế alert()) -->
    <div id="toast-container" class="no-print fixed bottom-16 lg:bottom-5 right-4 z-50 flex flex-col gap-2 pointer-events-none max-w-[90vw]"></div>

    <!-- Khu vực làm việc chính chia 2 cột trên desktop (>= 1024px) -->
    <main class="flex-1 flex flex-col lg:flex-row lg:overflow-hidden">

        <!-- CỘT TRÁI: BẢNG ĐIỀU KHIỂN & NHẬP LIỆU -->
        <section id="editor-panel" class="no-print w-full lg:w-[46%] xl:w-[44%] bg-white lg:border-r border-slate-200 flex flex-col lg:h-full lg:overflow-hidden">
            
            <!-- Thanh chọn nhanh nhóm & mẫu văn bản -->
            <div class="bg-slate-50 p-3 border-b border-slate-200 shrink-0 space-y-2.5">
                <div class="flex items-center justify-between">
                    <label class="text-xs font-bold uppercase tracking-wider text-slate-700 flex items-center gap-1.5">
                        <i class="fa-solid fa-layer-group text-blue-600"></i> Chọn mẫu đơn / văn bản:
                    </label>
                    <div class="flex items-center gap-2">
                        <button onclick="applySharedProfileToCurrent()" title="Tự điền Hồ sơ cá nhân / công ty đã lưu vào mẫu hiện tại"
                            class="text-[11px] bg-indigo-50 hover:bg-indigo-100 text-indigo-700 border border-indigo-200 px-2 py-1 rounded-md font-semibold transition flex items-center gap-1">
                            <i class="fa-solid fa-wand-magic-sparkles"></i> Tự điền hồ sơ
                        </button>
                        <button onclick="resetToDefaultTemplate()" class="text-[11px] text-blue-600 hover:underline font-medium py-1">
                            <i class="fa-solid fa-rotate-left"></i> Mẫu gốc
                        </button>
                    </div>
                </div>

                <!-- 3 Nhóm mẫu phân loại rõ ràng -->
                <div class="space-y-2" id="preset-buttons">
                    <!-- Nhóm 1: Đơn từ người dân làm việc với UBND -->
                    <div>
                        <div class="text-[10px] font-bold uppercase tracking-wider text-emerald-700 mb-1 flex items-center gap-1">
                            <i class="fa-solid fa-landmark-flag"></i> 1. Đơn từ người dân làm việc với UBND
                        </div>
                        <div class="grid grid-cols-1 sm:grid-cols-3 gap-1.5">
                            <button onclick="loadPreset('ubnd_xac_nhan')" data-preset="ubnd_xac_nhan" class="preset-btn px-2.5 py-2 text-xs font-medium rounded-lg border text-left leading-snug transition">
                                📝 Xác nhận hôn nhân / cư trú / lý lịch
                            </button>
                            <button onclick="loadPreset('ubnd_kien_nghi')" data-preset="ubnd_kien_nghi" class="preset-btn px-2.5 py-2 text-xs font-medium rounded-lg border text-left leading-snug transition">
                                ⚖️ Kiến nghị / phản ánh / giải quyết
                            </button>
                            <button onclick="loadPreset('ubnd_chung_thuc')" data-preset="ubnd_chung_thuc" class="preset-btn px-2.5 py-2 text-xs font-medium rounded-lg border text-left leading-snug transition">
                                🗂️ Cấp bản sao / chứng thực hồ sơ
                            </button>
                        </div>
                    </div>

                    <!-- Nhóm 2: Văn bản Công ty & Nhân viên -->
                    <div>
                        <div class="text-[10px] font-bold uppercase tracking-wider text-indigo-700 mb-1 flex items-center gap-1">
                            <i class="fa-solid fa-building-user"></i> 2. Văn bản Công ty & Nhân viên (HR / Hành chính)
                        </div>
                        <div class="grid grid-cols-1 sm:grid-cols-3 gap-1.5">
                            <button onclick="loadPreset('hr_nghi_phep')" data-preset="hr_nghi_phep" class="preset-btn px-2.5 py-2 text-xs font-medium rounded-lg border text-left leading-snug transition">
                                🏖️ Đơn xin nghỉ phép / việc riêng
                            </button>
                            <button onclick="loadPreset('hr_cong_tac_phi')" data-preset="hr_cong_tac_phi" class="preset-btn px-2.5 py-2 text-xs font-medium rounded-lg border text-left leading-snug transition">
                                🧾 Đề nghị thanh toán / tạm ứng
                            </button>
                            <button onclick="loadPreset('hr_thoi_viec')" data-preset="hr_thoi_viec" class="preset-btn px-2.5 py-2 text-xs font-medium rounded-lg border text-left leading-snug transition">
                                👋 Đơn xin thôi việc / chấm dứt HĐLĐ
                            </button>
                        </div>
                    </div>

                    <!-- Nhóm 3: Văn bản hành chính Nghị định 30/2020/NĐ-CP -->
                    <div>
                        <div class="text-[10px] font-bold uppercase tracking-wider text-blue-700 mb-1 flex items-center gap-1">
                            <i class="fa-solid fa-file-contract"></i> 3. Văn bản hành chính chuẩn Nghị định 30
                        </div>
                        <div class="grid grid-cols-2 sm:grid-cols-4 gap-1.5">
                            <button onclick="loadPreset('cong_van')" data-preset="cong_van" class="preset-btn px-2 py-1.5 text-xs font-medium rounded-lg border text-left truncate transition">📄 Công văn</button>
                            <button onclick="loadPreset('quyet_dinh')" data-preset="quyet_dinh" class="preset-btn px-2 py-1.5 text-xs font-medium rounded-lg border text-left truncate transition">⚖️ Quyết định</button>
                            <button onclick="loadPreset('to_trinh')" data-preset="to_trinh" class="preset-btn px-2 py-1.5 text-xs font-medium rounded-lg border text-left truncate transition">📑 Tờ trình</button>
                            <button onclick="loadPreset('bao_cao')" data-preset="bao_cao" class="preset-btn px-2 py-1.5 text-xs font-medium rounded-lg border text-left truncate transition">📊 Báo cáo</button>
                        </div>
                    </div>
                </div>
            </div>

            <!-- Nội dung cuộn của Form nhập liệu -->
            <div class="flex-1 lg:overflow-y-auto p-3.5 sm:p-4 space-y-3.5">

                <!-- 1. THÔNG SỐ KỸ THUẬT TRÌNH BÀY (NĐ 30/2020/NĐ-CP) -->
                <details class="group border border-slate-200 rounded-xl bg-slate-50/60 overflow-hidden">
                    <summary class="cursor-pointer px-3.5 py-3 bg-slate-100/80 hover:bg-slate-100 font-semibold text-xs text-slate-800 flex items-center justify-between select-none">
                        <span class="flex items-center gap-2">
                            <i class="fa-solid fa-sliders text-blue-600"></i>
                            1. Thông số Lề trang & Phông chữ (Chuẩn NĐ 30)
                        </span>
                        <i class="fa-solid fa-chevron-down text-slate-400 group-open:rotate-180 transition-transform"></i>
                    </summary>
                    <div class="p-3.5 space-y-3 bg-white">
                        <!-- Lề trang -->
                        <div>
                            <div class="flex flex-wrap items-center justify-between gap-1 mb-1.5">
                                <span class="text-xs font-medium text-slate-600">Định lề trang A4 (đơn vị: mm):</span>
                                <button onclick="applyStandardMargins()" class="text-[11px] bg-blue-50 text-blue-700 px-2.5 py-1 rounded-md hover:bg-blue-100 font-medium">
                                    Chuẩn NĐ 30 (20-20-30-15)
                                </button>
                            </div>
                            <div class="grid grid-cols-2 sm:grid-cols-4 gap-2">
                                <div>
                                    <label class="block text-xs text-slate-600">Trên (mm)</label>
                                    <input type="number" id="margin-top" value="20" min="5" max="50" oninput="updateState()"
                                        class="w-full mt-1 px-2.5 py-2 text-sm border border-slate-300 rounded-lg focus:ring-2 focus:ring-blue-500 outline-none">
                                </div>
                                <div>
                                    <label class="block text-xs text-slate-600">Dưới (mm)</label>
                                    <input type="number" id="margin-bottom" value="20" min="5" max="50" oninput="updateState()"
                                        class="w-full mt-1 px-2.5 py-2 text-sm border border-slate-300 rounded-lg focus:ring-2 focus:ring-blue-500 outline-none">
                                </div>
                                <div>
                                    <label class="block text-xs text-slate-600">Trái (mm)</label>
                                    <input type="number" id="margin-left" value="30" min="5" max="50" oninput="updateState()"
                                        class="w-full mt-1 px-2.5 py-2 text-sm border border-slate-300 rounded-lg focus:ring-2 focus:ring-blue-500 outline-none">
                                </div>
                                <div>
                                    <label class="block text-xs text-slate-600">Phải (mm)</label>
                                    <input type="number" id="margin-right" value="15" min="5" max="50" oninput="updateState()"
                                        class="w-full mt-1 px-2.5 py-2 text-sm border border-slate-300 rounded-lg focus:ring-2 focus:ring-blue-500 outline-none">
                                </div>
                            </div>
                        </div>

                        <!-- Cỡ chữ & Giãn dòng -->
                        <div class="grid grid-cols-2 sm:grid-cols-3 gap-2.5 pt-2 border-t border-slate-100">
                            <div>
                                <label class="block text-xs text-slate-600">Cỡ chữ nội dung</label>
                                <select id="font-size" onchange="updateState()" class="w-full mt-1 px-2.5 py-2 text-sm border border-slate-300 rounded-lg bg-white">
                                    <option value="13">13pt (Chuẩn NĐ 30)</option>
                                    <option value="14" selected>14pt (Chuẩn NĐ 30)</option>
                                    <option value="12">12pt (Thu gọn)</option>
                                </select>
                            </div>
                            <div>
                                <label class="block text-xs text-slate-600">Giãn dòng</label>
                                <select id="line-height" onchange="updateState()" class="w-full mt-1 px-2.5 py-2 text-sm border border-slate-300 rounded-lg bg-white">
                                    <option value="1.25">1.25 lines</option>
                                    <option value="1.35" selected>1.35 lines (Chuẩn)</option>
                                    <option value="1.5">1.5 lines</option>
                                </select>
                            </div>
                            <div class="col-span-2 sm:col-span-1 flex items-end pb-1.5">
                                <label class="inline-flex items-center gap-2 cursor-pointer text-xs text-slate-700 font-medium py-1">
                                    <input type="checkbox" id="show-national-emblem" checked onchange="updateState()" class="rounded text-blue-600 w-4 h-4">
                                    <span>Hiện Quốc hiệu</span>
                                </label>
                            </div>
                        </div>
                    </div>
                </details>

                <!-- 2. PHẦN MỞ ĐẦU (CƠ QUAN, SỐ HIỆU, QUỐC HIỆU, TÊN ĐƠN, KÍNH GỬI) -->
                <details class="group border border-slate-200 rounded-xl bg-slate-50/60 overflow-hidden" open>
                    <summary class="cursor-pointer px-3.5 py-3 bg-slate-100/80 hover:bg-slate-100 font-semibold text-xs text-slate-800 flex items-center justify-between select-none">
                        <span class="flex items-center gap-2">
                            <i class="fa-solid fa-landmark text-blue-600"></i>
                            2. Phần Đầu Trang, Tên Đơn & Kính Gửi
                        </span>
                        <i class="fa-solid fa-chevron-down text-slate-400 group-open:rotate-180 transition-transform"></i>
                    </summary>
                    <div class="p-3.5 space-y-3 bg-white">
                        <div class="grid grid-cols-1 sm:grid-cols-2 gap-3">
                            <div>
                                <label class="block text-xs font-medium text-slate-700">Cơ quan / Tổ chức chủ quản (nếu có)</label>
                                <input type="text" id="parent-org" placeholder="VD: UBND TỈNH LÂM ĐỒNG" oninput="updateState()"
                                    class="w-full mt-1 px-3 py-2 text-sm border border-slate-300 rounded-lg focus:ring-2 focus:ring-blue-500 outline-none uppercase">
                            </div>
                            <div>
                                <label class="block text-xs font-medium text-slate-700">Cơ quan / Đơn vị ban hành</label>
                                <input type="text" id="issuing-org" placeholder="VD: CÔNG TY TNHH ABC" oninput="updateState()"
                                    class="w-full mt-1 px-3 py-2 text-sm border border-slate-300 rounded-lg focus:ring-2 focus:ring-blue-500 outline-none uppercase font-semibold">
                            </div>
                        </div>

                        <div class="grid grid-cols-1 sm:grid-cols-2 gap-3">
                            <div>
                                <label class="block text-xs font-medium text-slate-700">Số và ký hiệu văn bản (để trống nếu là đơn)</label>
                                <input type="text" id="doc-number" placeholder="VD: Số: 125/CV-SNV" oninput="updateState()"
                                    class="w-full mt-1 px-3 py-2 text-sm border border-slate-300 rounded-lg focus:ring-2 focus:ring-blue-500 outline-none">
                            </div>
                            <div>
                                <label class="block text-xs font-medium text-slate-700">Địa danh và ngày tháng năm</label>
                                <input type="text" id="doc-date" placeholder="VD: Lâm Đồng, ngày 10 tháng 12 năm 2026" oninput="updateState()"
                                    class="w-full mt-1 px-3 py-2 text-sm border border-slate-300 rounded-lg focus:ring-2 focus:ring-blue-500 outline-none italic">
                            </div>
                        </div>

                        <!-- Kiểu trình bày Tên loại văn bản -->
                        <div class="pt-2.5 border-t border-slate-100 space-y-3">
                            <div>
                                <label class="block text-xs font-medium text-slate-700">Kiểu bố cục tiêu đề:</label>
                                <select id="title-style" onchange="updateState()" class="w-full mt-1 px-3 py-2 text-sm border border-slate-300 rounded-lg bg-slate-50 font-medium text-slate-800">
                                    <option value="centered">Tên đơn / văn bản căn giữa IN HOA đậm (Đơn, QĐ, Tờ trình, Báo cáo...)</option>
                                    <option value="official_letter">Công văn hành chính (Trích yếu V/v đặt dưới số ký hiệu)</option>
                                    <option value="none">Ẩn phần tiêu đề (Tự do hoàn toàn)</option>
                                </select>
                            </div>

                            <div id="doc-type-wrapper">
                                <label class="block text-xs font-medium text-slate-700">Tên đơn / loại văn bản (IN HOA đậm)</label>
                                <input type="text" id="doc-type" placeholder="VD: ĐƠN ĐỀ NGHỊ XÁC NHẬN..." oninput="updateState()"
                                    class="w-full mt-1 px-3 py-2 text-sm border border-slate-300 rounded-lg focus:ring-2 focus:ring-blue-500 outline-none uppercase font-bold">
                            </div>

                            <div>
                                <label class="block text-xs font-medium text-slate-700">Trích yếu / Tóm tắt nội dung (nếu có)</label>
                                <textarea id="doc-subject" rows="2" placeholder="VD: Về việc xin nghỉ phép năm 2026..." oninput="updateState()"
                                    class="w-full mt-1 px-3 py-2 text-sm border border-slate-300 rounded-lg focus:ring-2 focus:ring-blue-500 outline-none"></textarea>
                            </div>

                            <div>
                                <label class="block text-xs font-medium text-slate-700">Kính gửi (Cơ quan UBND / Ban Giám đốc / Phòng Nhân sự)</label>
                                <textarea id="doc-recipient-to" rows="2" placeholder="VD: Ủy ban nhân dân xã Bảo Lâm 3, tỉnh Lâm Đồng" oninput="updateState()"
                                    class="w-full mt-1 px-3 py-2 text-sm border border-slate-300 rounded-lg focus:ring-2 focus:ring-blue-500 outline-none"></textarea>
                            </div>
                        </div>
                    </div>
                </details>

                <!-- 3. NỘI DUNG CHÍNH & CÁC MỤC TÙY CHỈNH LINH HOẠT -->
                <details class="group border border-slate-200 rounded-xl bg-slate-50/60 overflow-hidden" open>
                    <summary class="cursor-pointer px-3.5 py-3 bg-slate-100/80 hover:bg-slate-100 font-semibold text-xs text-slate-800 flex items-center justify-between select-none">
                        <span class="flex items-center gap-2">
                            <i class="fa-solid fa-list-check text-blue-600"></i>
                            3. Nội Dung Đơn / Văn Bản (Thêm / Sửa / Bảng kê)
                        </span>
                        <i class="fa-solid fa-chevron-down text-slate-400 group-open:rotate-180 transition-transform"></i>
                    </summary>
                    <div class="p-3.5 space-y-3 bg-white">
                        <p class="text-xs text-slate-600 bg-blue-50/80 p-2.5 rounded-lg border border-blue-100 leading-relaxed">
                            <i class="fa-solid fa-circle-info text-blue-600 mr-1"></i>
                            Tùy chỉnh từng mục, thêm/xóa đoạn văn, điều khoản hoặc bảng kê chi phí/số liệu tùy ý. Nhấn <strong>Xem trước A4</strong> để kiểm tra trang giấy.
                        </p>

                        <!-- Danh sách các khối nội dung (Blocks) -->
                        <div id="blocks-container" class="space-y-3">
                            <!-- Các block sẽ được render bằng JS tại đây -->
                        </div>

                        <!-- Thanh nút thêm khối nội dung mới -->
                        <div class="pt-2.5 border-t border-slate-200">
                            <span class="block text-xs font-semibold text-slate-700 mb-2">+ Thêm mục mới vào đơn / văn bản:</span>
                            <div class="grid grid-cols-2 sm:grid-cols-4 gap-2">
                                <button onclick="addBlock('cancu')" class="px-2.5 py-2 text-xs bg-slate-100 hover:bg-blue-50 hover:text-blue-700 hover:border-blue-300 border border-slate-200 rounded-lg font-medium transition">
                                    <i class="fa-solid fa-gavel mr-1 text-slate-500"></i> Căn cứ
                                </button>
                                <button onclick="addBlock('heading')" class="px-2.5 py-2 text-xs bg-slate-100 hover:bg-blue-50 hover:text-blue-700 hover:border-blue-300 border border-slate-200 rounded-lg font-medium transition">
                                    <i class="fa-solid fa-heading mr-1 text-slate-500"></i> Mục / Điều
                                </button>
                                <button onclick="addBlock('paragraph')" class="px-2.5 py-2 text-xs bg-slate-100 hover:bg-blue-50 hover:text-blue-700 hover:border-blue-300 border border-slate-200 rounded-lg font-medium transition">
                                    <i class="fa-solid fa-align-left mr-1 text-slate-500"></i> Đoạn văn
                                </button>
                                <button onclick="addBlock('table')" class="px-2.5 py-2 text-xs bg-blue-50 hover:bg-blue-100 text-blue-700 border border-blue-200 rounded-lg font-semibold transition">
                                    <i class="fa-solid fa-table mr-1"></i> Bảng kê / số liệu
                                </button>
                            </div>
                        </div>
                    </div>
                </details>

                <!-- 4. PHẦN KẾT THÚC: NƠI NHẬN / XÁC NHẬN & CHỮ KÝ -->
                <details class="group border border-slate-200 rounded-xl bg-slate-50/60 overflow-hidden" open>
                    <summary class="cursor-pointer px-3.5 py-3 bg-slate-100/80 hover:bg-slate-100 font-semibold text-xs text-slate-800 flex items-center justify-between select-none">
                        <span class="flex items-center gap-2">
                            <i class="fa-solid fa-signature text-blue-600"></i>
                            4. Phần Ký Tên / Xác Nhận UBND & Lãnh Đạo
                        </span>
                        <i class="fa-solid fa-chevron-down text-slate-400 group-open:rotate-180 transition-transform"></i>
                    </summary>
                    <div class="p-3.5 space-y-3 bg-white">
                        <div>
                            <label class="block text-xs font-medium text-slate-700">Cột trái (Nơi nhận / Xác nhận của UBND / Ý kiến phê duyệt)</label>
                            <textarea id="doc-recipients" rows="3" placeholder="VD: XÁC NHẬN CỦA UBND XÃ&#10;Đã xác nhận nội dung tại đơn..." oninput="updateState()"
                                class="w-full mt-1 px-3 py-2 text-sm border border-slate-300 rounded-lg focus:ring-2 focus:ring-blue-500 outline-none"></textarea>
                            <p class="text-[11px] text-slate-400 mt-1">Nếu bắt đầu bằng từ khóa như "Xác nhận", "Ý kiến", "Phê duyệt", hệ thống tự trình bày khung xác nhận chuẩn.</p>
                        </div>

                        <div class="grid grid-cols-1 sm:grid-cols-2 gap-3">
                            <div>
                                <label class="block text-xs font-medium text-slate-700">Chức danh / Người làm đơn (IN HOA đậm)</label>
                                <textarea id="signer-title" rows="2" placeholder="VD: NGƯỜI LÀM ĐƠN&#10;(Ký và ghi rõ họ tên)" oninput="updateState()"
                                    class="w-full mt-1 px-3 py-2 text-sm border border-slate-300 rounded-lg focus:ring-2 focus:ring-blue-500 outline-none uppercase font-bold"></textarea>
                            </div>
                            <div>
                                <label class="block text-xs font-medium text-slate-700">Họ và tên người ký / làm đơn</label>
                                <input type="text" id="signer-name" placeholder="VD: Nguyễn Văn A" oninput="updateState()"
                                    class="w-full mt-1 px-3 py-2 text-sm border border-slate-300 rounded-lg focus:ring-2 focus:ring-blue-500 outline-none font-bold">
                                <p class="text-[11px] text-slate-400 mt-1">Tự động chừa khoảng trống ký & đóng dấu.</p>
                            </div>
                        </div>
                    </div>
                </details>

            </div>
        </section>

        <!-- CỘT PHẢI: BẢN XEM TRƯỚC TRỰC TIẾP KHỔ GIẤY A4 (LIVE PREVIEW) -->
        <section id="preview-wrapper" class="hidden lg:flex flex-1 bg-slate-300/80 overflow-x-hidden overflow-y-auto p-3 sm:p-8 flex-col items-center lg:h-full relative show-margins">
            
            <!-- Thanh thông tin nhỏ phía trên tờ giấy A4 -->
            <div class="no-print w-full max-w-[210mm] mb-2.5 flex flex-wrap items-center justify-between gap-2 text-xs text-slate-600 px-1">
                <div class="flex items-center gap-2 flex-wrap">
                    <span class="font-semibold text-slate-700"><i class="fa-regular fa-file-lines mr-1"></i> Trang A4 (210 × 297 mm)</span>
                    <span id="margin-badge" class="bg-white/90 px-2 py-0.5 rounded text-[11px] border border-slate-300 text-slate-600">
                        Lề: Trên 20 | Dưới 20 | Trái 30 | Phải 15 (mm)
                    </span>
                </div>
                <span class="text-[11px] text-slate-500 hidden sm:inline">
                    <i class="fa-solid fa-pen-to-square"></i> Chạm trực tiếp vào trang giấy để sửa nhanh
                </span>
            </div>

            <!-- TỜ GIẤY A4 CHUẨN NGHỊ ĐỊNH 30/2020/NĐ-CP -->
            <div id="a4-document" class="a4-paper" style="padding: 20mm 15mm 20mm 30mm; font-size: 14pt; line-height: 1.35;">
                <div class="margin-guide-box" id="a4-content-root">
                    <!-- Nội dung văn bản chuẩn Nghị định 30 được render tự động tại đây -->
                </div>
            </div>

        </section>

    </main>

    <!-- Thanh điều hướng cố định dưới cùng trên điện thoại (< 1024px) giúp thao tác ngón tay dễ dàng -->
    <nav class="no-print lg:hidden fixed bottom-0 inset-x-0 bg-slate-900 text-white border-t border-slate-800 px-3 py-2 flex items-center justify-around gap-2 z-30 shadow-lg">
        <button onclick="setMobileView('edit')" class="flex-1 py-2 rounded-lg text-xs font-semibold flex flex-col items-center gap-0.5 hover:bg-slate-800 active:bg-slate-700">
            <i class="fa-solid fa-pen text-blue-400"></i>
            <span>Soạn đơn</span>
        </button>
        <button onclick="setMobileView('preview')" class="flex-1 py-2 rounded-lg text-xs font-semibold flex flex-col items-center gap-0.5 hover:bg-slate-800 active:bg-slate-700">
            <i class="fa-regular fa-eye text-emerald-400"></i>
            <span>Xem A4</span>
        </button>
        <button onclick="exportToWord()" class="flex-1 py-2 rounded-lg text-xs font-semibold flex flex-col items-center gap-0.5 bg-blue-600 hover:bg-blue-500">
            <i class="fa-solid fa-file-word"></i>
            <span>Tải Word</span>
        </button>
        <button onclick="printDocument()" class="flex-1 py-2 rounded-lg text-xs font-semibold flex flex-col items-center gap-0.5 bg-emerald-600 hover:bg-emerald-500">
            <i class="fa-solid fa-print"></i>
            <span>In / PDF</span>
        </button>
    </nav>

    <!-- MODAL HỒ SƠ CÁ NHÂN & CÔNG TY DÙNG CHUNG (LƯU LOCALSTORAGE) -->
    <div id="profile-modal" class="no-print fixed inset-0 bg-slate-900/60 backdrop-blur-xs hidden items-center justify-center z-50 p-3 sm:p-4">
        <div class="bg-white rounded-2xl shadow-2xl max-w-lg w-full overflow-hidden border border-slate-200 max-h-[90vh] flex flex-col">
            <div class="bg-indigo-900 text-white px-5 py-3.5 flex items-center justify-between shrink-0">
                <h3 class="font-bold text-sm flex items-center gap-2">
                    <i class="fa-solid fa-id-card text-indigo-300"></i>
                    Hồ Sơ Dùng Chung (Cá Nhân & Công Ty)
                </h3>
                <button onclick="closeProfileModal()" class="text-indigo-200 hover:text-white transition p-1">
                    <i class="fa-solid fa-xmark text-lg"></i>
                </button>
            </div>

            <div class="p-4 sm:p-5 space-y-4 overflow-y-auto">
                <p class="text-xs text-slate-600 bg-indigo-50 p-2.5 rounded-lg border border-indigo-100">
                    Lưu thông tin của bạn một lần. Khi chuyển sang mẫu đơn mới hoặc bấm <strong>Tự điền hồ sơ</strong>, hệ thống tự động điền sẵn cho bạn.
                </p>

                <div class="space-y-2.5">
                    <div class="text-xs font-bold uppercase text-emerald-700">Thông tin cá nhân (Làm đơn UBND)</div>
                    <div class="grid grid-cols-1 sm:grid-cols-2 gap-2.5">
                        <div>
                            <label class="block text-xs text-slate-600">Họ và tên</label>
                            <input type="text" id="prof-fullname" placeholder="VD: Nguyễn Văn Minh" class="w-full mt-1 px-3 py-2 text-sm border border-slate-300 rounded-lg">
                        </div>
                        <div>
                            <label class="block text-xs text-slate-600">Năm sinh / Ngày sinh</label>
                            <input type="text" id="prof-dob" placeholder="VD: 15/08/1992" class="w-full mt-1 px-3 py-2 text-sm border border-slate-300 rounded-lg">
                        </div>
                    </div>
                    <div class="grid grid-cols-1 sm:grid-cols-2 gap-2.5">
                        <div>
                            <label class="block text-xs text-slate-600">Số CCCD / ĐDCN</label>
                            <input type="text" id="prof-cccd" placeholder="VD: 068092001234" class="w-full mt-1 px-3 py-2 text-sm border border-slate-300 rounded-lg">
                        </div>
                        <div>
                            <label class="block text-xs text-slate-600">Số điện thoại</label>
                            <input type="text" id="prof-phone" placeholder="VD: 0912 345 678" class="w-full mt-1 px-3 py-2 text-sm border border-slate-300 rounded-lg">
                        </div>
                    </div>
                    <div>
                        <label class="block text-xs text-slate-600">Nơi thường trú / Chỗ ở hiện tại</label>
                        <input type="text" id="prof-address" placeholder="VD: Thôn 3, xã Bảo Lâm 3, tỉnh Lâm Đồng" class="w-full mt-1 px-3 py-2 text-sm border border-slate-300 rounded-lg">
                    </div>
                </div>

                <div class="space-y-2.5 pt-2 border-t border-slate-200">
                    <div class="text-xs font-bold uppercase text-indigo-700">Thông tin công ty & chức vụ (Văn bản HR / Nội bộ)</div>
                    <div class="grid grid-cols-1 sm:grid-cols-2 gap-2.5">
                        <div>
                            <label class="block text-xs text-slate-600">Tên công ty / đơn vị</label>
                            <input type="text" id="prof-company" placeholder="VD: CÔNG TY TNHH THƯƠNG MẠI NAM VIỆT" class="w-full mt-1 px-3 py-2 text-sm border border-slate-300 rounded-lg">
                        </div>
                        <div>
                            <label class="block text-xs text-slate-600">Phòng ban / Chức vụ</label>
                            <input type="text" id="prof-position" placeholder="VD: Chuyên viên Kinh doanh - Phòng KD" class="w-full mt-1 px-3 py-2 text-sm border border-slate-300 rounded-lg">
                        </div>
                    </div>
                    <div>
                        <label class="block text-xs text-slate-600">Địa danh mặc định (ghi trên ngày tháng)</label>
                        <input type="text" id="prof-location" placeholder="VD: Lâm Đồng" class="w-full mt-1 px-3 py-2 text-sm border border-slate-300 rounded-lg">
                    </div>
                </div>

                <div class="flex flex-wrap items-center justify-end gap-2 pt-2 border-t border-slate-200">
                    <button onclick="closeProfileModal()" class="px-4 py-2 text-xs font-medium text-slate-600 bg-slate-100 hover:bg-slate-200 rounded-lg">
                        Hủy
                    </button>
                    <button onclick="saveSharedProfile(true)" class="px-4 py-2 text-xs font-semibold text-white bg-indigo-600 hover:bg-indigo-700 rounded-lg shadow">
                        <i class="fa-solid fa-check mr-1"></i> Lưu & Áp dụng ngay
                    </button>
                </div>
            </div>
        </div>
    </div>

    <!-- MODAL QUẢN LÝ KHO MẪU (LƯU TRỮ LOCALSTORAGE & XUẤT/NHẬP JSON) -->
    <div id="template-modal" class="no-print fixed inset-0 bg-slate-900/60 backdrop-blur-xs hidden items-center justify-center z-50 p-3 sm:p-4">
        <div class="bg-white rounded-2xl shadow-2xl max-w-lg w-full overflow-hidden border border-slate-200">
            <div class="bg-slate-900 text-white px-5 py-3.5 flex items-center justify-between">
                <h3 class="font-bold text-sm flex items-center gap-2">
                    <i class="fa-solid fa-folder-open text-amber-400"></i>
                    Quản Lý Mẫu Đơn & Văn Bản Của Bạn
                </h3>
                <button onclick="closeTemplateModal()" class="text-slate-400 hover:text-white transition p-1">
                    <i class="fa-solid fa-xmark text-lg"></i>
                </button>
            </div>
            
            <div class="p-4 sm:p-5 space-y-4">
                <!-- Lưu mẫu hiện tại -->
                <div class="bg-blue-50/70 p-3.5 rounded-xl border border-blue-100">
                    <label class="block text-xs font-bold text-slate-700 mb-1.5">Lưu cấu trúc mẫu hiện tại vào trình duyệt:</label>
                    <div class="flex flex-col sm:flex-row gap-2">
                        <input type="text" id="new-template-name" placeholder="Nhập tên mẫu (VD: Đơn xin nghỉ phép nhân viên)..."
                            class="flex-1 px-3 py-2 text-sm border border-slate-300 rounded-lg focus:ring-2 focus:ring-blue-500 outline-none bg-white">
                        <button onclick="saveCustomTemplate()" class="px-4 py-2 bg-blue-600 hover:bg-blue-700 text-white text-xs font-semibold rounded-lg transition shrink-0">
                            <i class="fa-solid fa-floppy-disk mr-1"></i> Lưu mẫu
                        </button>
                    </div>
                </div>

                <!-- Danh sách mẫu đã lưu -->
                <div>
                    <h4 class="text-xs font-bold text-slate-600 uppercase tracking-wider mb-2">Danh sách mẫu đã lưu:</h4>
                    <div id="saved-templates-list" class="max-h-48 overflow-y-auto space-y-1.5 border border-slate-200 rounded-xl p-2 bg-slate-50">
                        <!-- Render danh sách tại đây -->
                    </div>
                </div>

                <!-- Xuất / Nhập file cấu hình JSON -->
                <div class="pt-3 border-t border-slate-200 flex flex-wrap items-center justify-between gap-2">
                    <span class="text-xs text-slate-500">Sao lưu hoặc chia sẻ mẫu:</span>
                    <div class="flex gap-2">
                        <button onclick="exportTemplateJSON()" class="px-3 py-2 bg-slate-100 hover:bg-slate-200 text-slate-700 text-xs font-medium rounded-lg border border-slate-300 transition">
                            <i class="fa-solid fa-download mr-1"></i> Tải .JSON
                        </button>
                        <label class="px-3 py-2 bg-slate-100 hover:bg-slate-200 text-slate-700 text-xs font-medium rounded-lg border border-slate-300 transition cursor-pointer">
                            <i class="fa-solid fa-upload mr-1"></i> Nạp .JSON
                            <input type="file" accept=".json" onchange="importTemplateJSON(event)" class="hidden">
                        </label>
                    </div>
                </div>
            </div>
        </div>
    </div>

    <script>
        // =========================================================================
        // 1. DỮ LIỆU MẪU CHUẨN NGHỊ ĐỊNH 30/2020/NĐ-CP (ĐƠN UBND, HR/CÔNG TY, NĐ 30)
        // =========================================================================
        const PRESETS = {
            // --- NHÓM 1: ĐƠN TỪ NGƯỜI DÂN LÀM VIỆC VỚI UBND ---
            ubnd_xac_nhan: {
                presetKey: 'ubnd_xac_nhan',
                category: 'ubnd',
                marginTop: 20, marginBottom: 20, marginLeft: 30, marginRight: 15,
                fontSize: 14, lineHeight: 1.35, showNationalEmblem: true,
                parentOrg: '',
                issuingOrg: '',
                docNumber: '',
                docDate: 'Lâm Đồng, ngày 10 tháng 12 năm 2026',
                titleStyle: 'centered',
                docType: 'ĐƠN ĐỀ NGHỊ XÁC NHẬN',
                docSubject: 'Về việc xác nhận tình trạng cư trú / tình trạng hôn nhân / lý lịch',
                docRecipientTo: 'Ủy ban nhân dân xã Bảo Lâm 3, tỉnh Lâm Đồng.',
                blocks: [
                    {
                        id: 'u1_1', type: 'paragraph',
                        text: 'Tôi tên là: Nguyễn Văn Minh          Sinh ngày: 15/08/1992\nSố CCCD/ĐDCN: 068092001234          Ngày cấp: .../../....          Nơi cấp: Cục CSQLHC về TTXH\nNơi thường trú: Thôn 3, xã Bảo Lâm 3, tỉnh Lâm Đồng\nNơi ở hiện tại: Thôn 3, xã Bảo Lâm 3, tỉnh Lâm Đồng\nSố điện thoại liên hệ: 0912 345 678'
                    },
                    {
                        id: 'u1_2', type: 'heading',
                        text: 'NỘI DUNG ĐỀ NGHỊ XÁC NHẬN'
                    },
                    {
                        id: 'u1_3', type: 'paragraph',
                        text: 'Kính đề nghị Ủy ban nhân dân xã Bảo Lâm 3 xác nhận cho tôi nội dung sau: [Chọn hoặc ghi rõ: đang cư trú hợp pháp tại địa phương / tình trạng hôn nhân hiện tại là độc thân / chấp hành tốt chủ trương, chính sách của Đảng và pháp luật của Nhà nước tại nơi cư trú].'
                    },
                    {
                        id: 'u1_4', type: 'heading',
                        text: 'MỤC ĐÍCH SỬ DỤNG'
                    },
                    {
                        id: 'u1_5', type: 'paragraph',
                        text: 'Dùng để bổ sung hồ sơ [nhân sự công ty / vay vốn ngân hàng / thủ tục hành chính / đăng ký giao dịch...]. Tôi xin cam đoan những thông tin khai trên là hoàn toàn đúng sự thật và chịu trách nhiệm trước pháp luật./.'
                    }
                ],
                docRecipients: 'XÁC NHẬN CỦA UBND XÃ\nNội dung xác nhận:\n.......................................................\n.......................................................',
                signerTitle: 'NGƯỜI LÀM ĐƠN\n(Ký và ghi rõ họ tên)',
                signerName: 'Nguyễn Văn Minh'
            },

            ubnd_kien_nghi: {
                presetKey: 'ubnd_kien_nghi',
                category: 'ubnd',
                marginTop: 20, marginBottom: 20, marginLeft: 30, marginRight: 15,
                fontSize: 14, lineHeight: 1.35, showNationalEmblem: true,
                parentOrg: '',
                issuingOrg: '',
                docNumber: '',
                docDate: 'Lâm Đồng, ngày 10 tháng 12 năm 2026',
                titleStyle: 'centered',
                docType: 'ĐƠN KIẾN NGHỊ, PHẢN ÁNH',
                docSubject: 'Về việc giải quyết thủ tục hành chính / hạ tầng dân sinh tại địa phương',
                docRecipientTo: 'Ủy ban nhân dân xã Bảo Lâm 3, tỉnh Lâm Đồng.',
                blocks: [
                    {
                        id: 'u2_1', type: 'paragraph',
                        text: 'Tôi tên là: Nguyễn Văn Minh          Sinh ngày: 15/08/1992\nSố CCCD/ĐDCN: 068092001234          Điện thoại: 0912 345 678\nĐịa chỉ liên hệ: Thôn 3, xã Bảo Lâm 3, tỉnh Lâm Đồng'
                    },
                    {
                        id: 'u2_2', type: 'heading',
                        text: 'I. SỰ VIỆC KIẾN NGHỊ / PHẢN ÁNH'
                    },
                    {
                        id: 'u2_3', type: 'paragraph',
                        text: 'Trình bày rõ ràng, khách quan sự việc, thời gian, địa điểm và hồ sơ/giấy tờ liên quan (nếu có).'
                    },
                    {
                        id: 'u2_4', type: 'heading',
                        text: 'II. ĐỀ XUẤT, KIẾN NGHỊ GIẢI QUYẾT'
                    },
                    {
                        id: 'u2_5', type: 'paragraph',
                        text: 'Kính đề nghị Ủy ban nhân dân xem xét, kiểm tra và giải quyết theo thẩm quyền, đồng thời phản hồi kết quả cho công dân theo quy định của pháp luật./.'
                    }
                ],
                docRecipients: 'Tài liệu gửi kèm (nếu có):\n- Bản photo CCCD;\n- Giấy tờ/hình ảnh liên quan.',
                signerTitle: 'NGƯỜI LÀM ĐƠN\n(Ký và ghi rõ họ tên)',
                signerName: 'Nguyễn Văn Minh'
            },

            ubnd_chung_thuc: {
                presetKey: 'ubnd_chung_thuc',
                category: 'ubnd',
                marginTop: 20, marginBottom: 20, marginLeft: 30, marginRight: 15,
                fontSize: 14, lineHeight: 1.35, showNationalEmblem: true,
                parentOrg: '',
                issuingOrg: '',
                docNumber: '',
                docDate: 'Lâm Đồng, ngày 10 tháng 12 năm 2026',
                titleStyle: 'centered',
                docType: 'ĐƠN ĐỀ NGHỊ CẤP BẢN SAO / CHỨNG THỰC',
                docSubject: 'Về việc đề nghị cấp bản sao trích lục / chứng thực giấy tờ, hồ sơ',
                docRecipientTo: 'Ủy ban nhân dân xã Bảo Lâm 3, tỉnh Lâm Đồng.',
                blocks: [
                    {
                        id: 'u3_1', type: 'paragraph',
                        text: 'Tôi tên là: Nguyễn Văn Minh          Sinh ngày: 15/08/1992\nSố CCCD/ĐDCN: 068092001234          Điện thoại: 0912 345 678\nĐịa chỉ: Thôn 3, xã Bảo Lâm 3, tỉnh Lâm Đồng'
                    },
                    {
                        id: 'u3_2', type: 'heading',
                        text: 'DANH MỤC HỒ SƠ / GIẤY TỜ ĐỀ NGHỊ'
                    },
                    {
                        id: 'u3_3', type: 'table',
                        caption: 'Bảng kê giấy tờ / bản sao đề nghị cấp hoặc chứng thực',
                        headers: ['STT', 'Tên giấy tờ / hồ sơ', 'Hình thức (Bản sao / Chứng thực)', 'Số lượng'],
                        rows: [
                            ['1', 'Trích lục giấy khai sinh / Giấy tờ hộ tịch', 'Bản sao trích lục', '02 bản'],
                            ['2', 'Sơ yếu lý lịch / Giấy tờ đính kèm', 'Chứng thực chữ ký / bản sao', '02 bản']
                        ]
                    },
                    {
                        id: 'u3_4', type: 'paragraph',
                        text: 'Tôi xin nộp lệ phí theo quy định và cam kết sử dụng đúng mục đích./.'
                    }
                ],
                docRecipients: 'Tiếp nhận tại:\nBộ phận Một cửa UBND xã.',
                signerTitle: 'NGƯỜI ĐỀ NGHỊ\n(Ký và ghi rõ họ tên)',
                signerName: 'Nguyễn Văn Minh'
            },

            // --- NHÓM 2: VĂN BẢN CÔNG TY & NHÂN VIÊN (HR / HÀNH CHÍNH NỘI BỘ) ---
            hr_nghi_phep: {
                presetKey: 'hr_nghi_phep',
                category: 'hr',
                marginTop: 20, marginBottom: 20, marginLeft: 30, marginRight: 15,
                fontSize: 14, lineHeight: 1.35, showNationalEmblem: true,
                parentOrg: '',
                issuingOrg: 'CÔNG TY TNHH THƯƠNG MẠI NAM VIỆT',
                docNumber: '',
                docDate: 'Lâm Đồng, ngày 10 tháng 12 năm 2026',
                titleStyle: 'centered',
                docType: 'ĐƠN XIN NGHỈ PHÉP / NGHỈ VIỆC RIÊNG',
                docSubject: '',
                docRecipientTo: 'Ban Giám đốc và Phòng Hành chính - Nhân sự.',
                blocks: [
                    {
                        id: 'h1_1', type: 'paragraph',
                        text: 'Tôi tên là: Nguyễn Văn Minh          Mã nhân viên: NV045\nChức vụ: Chuyên viên Kinh doanh          Bộ phận/Phòng: Phòng Kinh doanh'
                    },
                    {
                        id: 'h1_2', type: 'heading',
                        text: 'THÔNG TIN THỜI GIAN VÀ LÝ DO NGHỈ'
                    },
                    {
                        id: 'h1_3', type: 'paragraph',
                        text: 'Loại nghỉ: [Nghỉ phép năm / Nghỉ việc riêng hưởng nguyên lương / Nghỉ không hưởng lương]\nThời gian nghỉ: Từ ngày 15/12/2026 đến hết ngày 17/12/2026 (Tổng cộng: 03 ngày làm việc)\nNgày quay lại làm việc: Ngày 18/12/2026\nLý do nghỉ: Giải quyết việc gia đình.'
                    },
                    {
                        id: 'h1_4', type: 'heading',
                        text: 'BÀN GIAO CÔNG VIỆC TRONG THỜI GIAN NGHỈ'
                    },
                    {
                        id: 'h1_5', type: 'paragraph',
                        text: 'Trong thời gian nghỉ, các công việc đang xử lý được bàn giao cho đồng nghiệp: Trần Thị Lan - Chức vụ: Chuyên viên Kinh doanh (SĐT: 0987 654 321). Tôi vẫn giữ liên lạc qua điện thoại cho các trường hợp khẩn cấp./.'
                    }
                ],
                docRecipients: 'Ý KIẾN QUẢN LÝ TRỰC TIẾP & PHÊ DUYỆT\n- Trưởng bộ phận: ....................\n- Phê duyệt của Lãnh đạo: ...........',
                signerTitle: 'NGƯỜI LÀM ĐƠN\n(Ký và ghi rõ họ tên)',
                signerName: 'Nguyễn Văn Minh'
            },

            hr_cong_tac_phi: {
                presetKey: 'hr_cong_tac_phi',
                category: 'hr',
                marginTop: 20, marginBottom: 20, marginLeft: 30, marginRight: 15,
                fontSize: 14, lineHeight: 1.35, showNationalEmblem: true,
                parentOrg: '',
                issuingOrg: 'CÔNG TY TNHH THƯƠNG MẠI NAM VIỆT',
                docNumber: '',
                docDate: 'Lâm Đồng, ngày 10 tháng 12 năm 2026',
                titleStyle: 'centered',
                docType: 'GIẤY ĐỀ NGHỊ THANH TOÁN / TẠM ỨNG',
                docSubject: 'Về việc thanh toán / tạm ứng chi phí công tác và công việc phát sinh',
                docRecipientTo: 'Ban Giám đốc và Phòng Kế toán - Tài chính.',
                blocks: [
                    {
                        id: 'h2_1', type: 'paragraph',
                        text: 'Họ và tên người đề nghị: Nguyễn Văn Minh\nBộ phận / Chức vụ: Phòng Kinh doanh - Chuyên viên Kinh doanh\nNội dung đề nghị: Thanh toán chi phí đi công tác kiểm tra thị trường khu vực Tây Nguyên từ ngày 05/12/2026 đến ngày 08/12/2026.'
                    },
                    {
                        id: 'h2_2', type: 'table',
                        caption: 'Bảng kê chi tiết các khoản mục đề nghị thanh toán / tạm ứng',
                        headers: ['STT', 'Diễn giải khoản mục', 'Chứng từ kèm theo', 'Số tiền (đồng)'],
                        rows: [
                            ['1', 'Chi phí di chuyển / xăng xe công tác', 'Hóa đơn / Phiếu chi', '1.200.000'],
                            ['2', 'Chi phí lưu trú khách sạn (03 đêm)', 'Hóa đơn lưu trú', '1.500.000'],
                            ['3', 'Phụ cấp công tác phí theo quy chế (04 ngày)', 'Quyết định / Lịch công tác', '800.000'],
                            ['', 'Tổng cộng số tiền đề nghị', '', '3.500.000']
                        ]
                    },
                    {
                        id: 'h2_3', type: 'paragraph',
                        text: 'Số tiền bằng chữ: Ba triệu năm trăm nghìn đồng chẵn./.'
                    }
                ],
                docRecipients: 'PHÊ DUYỆT & KẾ TOÁN\n- Trưởng bộ phận: ....................\n- Kế toán trưởng: ..................\n- Giám đốc phê duyệt: .............',
                signerTitle: 'NGƯỜI ĐỀ NGHỊ\n(Ký và ghi rõ họ tên)',
                signerName: 'Nguyễn Văn Minh'
            },

            hr_thoi_viec: {
                presetKey: 'hr_thoi_viec',
                category: 'hr',
                marginTop: 20, marginBottom: 20, marginLeft: 30, marginRight: 15,
                fontSize: 14, lineHeight: 1.35, showNationalEmblem: true,
                parentOrg: '',
                issuingOrg: 'CÔNG TY TNHH THƯƠNG MẠI NAM VIỆT',
                docNumber: '',
                docDate: 'Lâm Đồng, ngày 10 tháng 12 năm 2026',
                titleStyle: 'centered',
                docType: 'ĐƠN XIN THÔI VIỆC',
                docSubject: 'Về việc xin chấm dứt Hợp đồng lao động theo nguyện vọng cá nhân',
                docRecipientTo: 'Ban Giám đốc và Phòng Nhân sự.',
                blocks: [
                    {
                        id: 'h3_1', type: 'paragraph',
                        text: 'Tôi tên là: Nguyễn Văn Minh          Sinh ngày: 15/08/1992\nChức vụ: Chuyên viên Kinh doanh          Bộ phận: Phòng Kinh doanh\nSố Hợp đồng lao động: .../HĐLĐ          Ký ngày: .../.../202...'
                    },
                    {
                        id: 'h3_2', type: 'paragraph',
                        text: 'Nay tôi làm đơn này đề nghị Ban Giám đốc cho tôi được nghỉ việc và chấm dứt Hợp đồng lao động kể từ ngày làm việc cuối cùng là ngày 31/12/2026 (đảm bảo thời hạn báo trước theo quy định của Bộ luật Lao động và Hợp đồng lao động).\nLý do thôi việc: Chuyển hướng công việc / thay đổi nơi ở.'
                    },
                    {
                        id: 'h3_3', type: 'paragraph',
                        text: 'Tôi cam kết hoàn thành đầy đủ việc bàn giao hồ sơ, tài sản, công cụ dụng cụ của Công ty và các nghĩa vụ liên quan trước ngày nghỉ việc cuối cùng. Xin trân trọng cảm ơn sự hỗ trợ của Ban Giám đốc và tập thể đồng nghiệp trong thời gian qua./.'
                    }
                ],
                docRecipients: 'Ý KIẾN CỦA CÔNG TY\n- Đã bàn giao tài sản/công việc: .....\n- Phê duyệt của Giám đốc: ...........',
                signerTitle: 'NGƯỜI LÀM ĐƠN\n(Ký và ghi rõ họ tên)',
                signerName: 'Nguyễn Văn Minh'
            },

            // --- NHÓM 3: VĂN BẢN HÀNH CHÍNH NGHỊ ĐỊNH 30/2020/NĐ-CP ---
            cong_van: {
                presetKey: 'cong_van',
                category: 'nd30',
                marginTop: 20, marginBottom: 20, marginLeft: 30, marginRight: 15,
                fontSize: 14, lineHeight: 1.35, showNationalEmblem: true,
                parentOrg: 'UBND TỈNH LÂM ĐỒNG',
                issuingOrg: 'SỞ NỘI VỤ',
                docNumber: 'Số: 128/SNV-VP',
                docDate: 'Lâm Đồng, ngày 10 tháng 12 năm 2026',
                titleStyle: 'official_letter',
                docType: 'CÔNG VĂN',
                docSubject: 'V/v rà soát, tổng hợp số liệu báo cáo kết quả thực hiện nhiệm vụ năm 2026',
                docRecipientTo: 'Các phòng, ban chuyên môn và đơn vị trực thuộc.',
                blocks: [
                    {
                        id: 'b1', type: 'paragraph',
                        text: 'Thực hiện Chương trình công tác năm 2026 và yêu cầu tổng hợp số liệu phục vụ báo cáo định kỳ, Giám đốc Sở đề nghị các phòng, ban chuyên môn và đơn vị trực thuộc khẩn trương rà soát, báo cáo các nội dung sau:'
                    },
                    {
                        id: 'b2', type: 'heading',
                        text: '1. Nội dung và số liệu báo cáo'
                    },
                    {
                        id: 'b3', type: 'table',
                        caption: 'Biểu tổng hợp số liệu thực hiện chỉ tiêu năm 2026',
                        headers: ['TT', 'Chỉ tiêu thống kê', 'Đơn vị tính', 'Kế hoạch', 'Thực hiện'],
                        rows: [
                            ['1', 'Tổng số hồ sơ tiếp nhận và giải quyết', 'Hồ sơ', '1.200', '1.245'],
                            ['2', 'Văn bản điện tử ký số ban hành', 'Văn bản', '850', '910']
                        ]
                    },
                    {
                        id: 'b4', type: 'paragraph',
                        text: 'Báo cáo của các đơn vị gửi về Văn phòng Sở trước ngày 20/12/2026 để tổng hợp, trình Lãnh đạo Sở xem xét./.'
                    }
                ],
                docRecipients: '- Như trên;\n- Giám đốc, các PGĐ Sở;\n- Lưu: VT, VP.',
                signerTitle: 'KT. GIÁM ĐỐC\nPHÓ GIÁM ĐỐC',
                signerName: 'Nguyễn Văn An'
            },

            quyet_dinh: {
                presetKey: 'quyet_dinh',
                category: 'nd30',
                marginTop: 20, marginBottom: 20, marginLeft: 30, marginRight: 15,
                fontSize: 14, lineHeight: 1.35, showNationalEmblem: true,
                parentOrg: 'ỦY BAN NHÂN DÂN TỈNH LÂM ĐỒNG',
                issuingOrg: 'SỞ KẾ HOẠCH VÀ ĐẦU TƯ',
                docNumber: 'Số: 45/QĐ-SKHĐT',
                docDate: 'Lâm Đồng, ngày 10 tháng 12 năm 2026',
                titleStyle: 'centered',
                docType: 'QUYẾT ĐỊNH',
                docSubject: 'Về việc ban hành Quy chế quản lý, sử dụng và cập nhật dữ liệu điện tử của cơ quan',
                docRecipientTo: '',
                blocks: [
                    { id: 'qd0', type: 'heading', text: 'GIÁM ĐỐC SỞ KẾ HOẠCH VÀ ĐẦU TƯ' },
                    {
                        id: 'qd1', type: 'cancu',
                        text: 'Căn cứ Nghị định số 30/2020/NĐ-CP ngày 05 tháng 3 năm 2020 của Chính phủ về công tác văn thư;\nTheo đề nghị của Chánh Văn phòng Sở.'
                    },
                    { id: 'qd2', type: 'heading', text: 'QUYẾT ĐỊNH:' },
                    { id: 'qd3', type: 'paragraph', text: 'Điều 1. Ban hành kèm theo Quyết định này Quy chế quản lý, sử dụng và cập nhật dữ liệu điện tử áp dụng thống nhất tại cơ quan.' },
                    { id: 'qd4', type: 'paragraph', text: 'Điều 2. Quyết định này có hiệu lực thi hành kể từ ngày ký. Chánh Văn phòng Sở và các đơn vị liên quan chịu trách nhiệm thi hành Quyết định này./.' }
                ],
                docRecipients: '- Như Điều 2;\n- Lưu: VT, VP.',
                signerTitle: 'GIÁM ĐỐC',
                signerName: 'Trần Minh Tuấn'
            },

            to_trinh: {
                presetKey: 'to_trinh',
                category: 'nd30',
                marginTop: 20, marginBottom: 20, marginLeft: 30, marginRight: 15,
                fontSize: 14, lineHeight: 1.35, showNationalEmblem: true,
                parentOrg: 'SỞ TÀI CHÍNH',
                issuingOrg: 'PHÒNG QUẢN LÝ NGÂN SÁCH',
                docNumber: 'Số: 18/TTr-QLNS',
                docDate: 'Lâm Đồng, ngày 10 tháng 12 năm 2026',
                titleStyle: 'centered',
                docType: 'TỜ TRÌNH',
                docSubject: 'Về việc phê duyệt dự toán kinh phí mua sắm trang thiết bị năm 2027',
                docRecipientTo: 'Giám đốc Sở Tài chính.',
                blocks: [
                    { id: 'tt1', type: 'cancu', text: 'Căn cứ Luật Ngân sách nhà nước và nhu cầu thực tế của đơn vị.' },
                    { id: 'tt2', type: 'paragraph', text: 'Phòng Quản lý Ngân sách kính trình Giám đốc Sở xem xét, phê duyệt dự toán kinh phí với các nội dung sau:' },
                    {
                        id: 'tt3', type: 'table',
                        caption: 'Bảng tổng hợp dự toán kinh phí',
                        headers: ['STT', 'Nội dung chi', 'Số lượng', 'Thành tiền (đồng)'],
                        rows: [
                            ['1', 'Thiết bị tin học văn phòng', '05 bộ', '92.500.000'],
                            ['', 'Tổng cộng', '', '92.500.000']
                        ]
                    },
                    { id: 'tt4', type: 'paragraph', text: 'Kính trình Giám đốc Sở xem xét, quyết định./.' }
                ],
                docRecipients: '- Như trên;\n- Lưu: VT, QLNS.',
                signerTitle: 'TRƯỞNG PHÒNG',
                signerName: 'Lê Thị Hương'
            },

            bao_cao: {
                presetKey: 'bao_cao',
                category: 'nd30',
                marginTop: 20, marginBottom: 20, marginLeft: 30, marginRight: 15,
                fontSize: 14, lineHeight: 1.35, showNationalEmblem: true,
                parentOrg: 'UBND HUYỆN BẢO LÂM',
                issuingOrg: 'PHÒNG KINH TẾ VÀ HẠ TẦNG',
                docNumber: 'Số: 89/BC-KTHT',
                docDate: 'Lâm Đồng, ngày 10 tháng 12 năm 2026',
                titleStyle: 'centered',
                docType: 'BÁO CÁO',
                docSubject: 'Kết quả thực hiện nhiệm vụ năm 2026 và phương hướng năm 2027',
                docRecipientTo: 'Ủy ban nhân dân huyện.',
                blocks: [
                    { id: 'bc1', type: 'heading', text: 'I. KẾT QUẢ THỰC HIỆN' },
                    { id: 'bc2', type: 'paragraph', text: 'Trong năm 2026, đơn vị đã triển khai nghiêm túc các chỉ tiêu được giao và đạt nhiều kết quả tích cực.' },
                    { id: 'bc3', type: 'heading', text: 'II. PHƯƠNG HƯỚNG NĂM 2027' },
                    { id: 'bc4', type: 'paragraph', text: 'Tiếp tục nâng cao hiệu quả tham mưu, đẩy nhanh tiến độ giải quyết hồ sơ đúng hạn./.' }
                ],
                docRecipients: '- Như trên;\n- Lưu: VT, KTHT.',
                signerTitle: 'TRƯỞNG PHÒNG',
                signerName: 'Phạm Quốc Bảo'
            }
        };

        // Trạng thái hiện hành của ứng dụng
        let currentState = JSON.parse(JSON.stringify(PRESETS.ubnd_xac_nhan));
        let showMargins = true;
        let currentMobileTab = 'edit';
        const PROFILE_STORAGE_KEY = 'nd30_shared_profile_v1';

        // =========================================================================
        // 2. KHỞI TẠO, CHẾ ĐỘ DI ĐỘNG & HỒ SƠ DÙNG CHUNG
        // =========================================================================
        window.onload = function() {
            const savedProfile = getSharedProfile();
            loadPreset('ubnd_xac_nhan', false);
            if (savedProfile && (savedProfile.fullname || savedProfile.company)) {
                applySharedProfileToCurrent(false);
            }
        };

        function setMobileView(mode) {
            currentMobileTab = mode;
            const editorPanel = document.getElementById('editor-panel');
            const previewWrapper = document.getElementById('preview-wrapper');
            const tabEdit = document.getElementById('tab-edit-mobile');
            const tabPreview = document.getElementById('tab-preview-mobile');

            if (mode === 'edit') {
                editorPanel.classList.remove('hidden');
                previewWrapper.classList.add('hidden');
                previewWrapper.classList.remove('flex');
                tabEdit.className = 'flex-1 py-2.5 px-3 rounded-xl text-xs font-bold flex items-center justify-center gap-2 bg-blue-600 text-white shadow-xs transition';
                tabPreview.className = 'flex-1 py-2.5 px-3 rounded-xl text-xs font-bold flex items-center justify-center gap-2 bg-slate-100 text-slate-700 hover:bg-slate-200 transition';
            } else {
                editorPanel.classList.add('hidden');
                previewWrapper.classList.remove('hidden');
                previewWrapper.classList.add('flex');
                tabPreview.className = 'flex-1 py-2.5 px-3 rounded-xl text-xs font-bold flex items-center justify-center gap-2 bg-emerald-600 text-white shadow-xs transition';
                tabEdit.className = 'flex-1 py-2.5 px-3 rounded-xl text-xs font-bold flex items-center justify-center gap-2 bg-slate-100 text-slate-700 hover:bg-slate-200 transition';
                renderPreview();
                window.scrollTo({ top: 0, behavior: 'smooth' });
            }
        }

        function getSharedProfile() {
            try {
                return JSON.parse(localStorage.getItem(PROFILE_STORAGE_KEY)) || {};
            } catch (e) {
                return {};
            }
        }

        function openProfileModal() {
            const p = getSharedProfile();
            document.getElementById('prof-fullname').value = p.fullname || '';
            document.getElementById('prof-dob').value = p.dob || '';
            document.getElementById('prof-cccd').value = p.cccd || '';
            document.getElementById('prof-phone').value = p.phone || '';
            document.getElementById('prof-address').value = p.address || '';
            document.getElementById('prof-company').value = p.company || '';
            document.getElementById('prof-position').value = p.position || '';
            document.getElementById('prof-location').value = p.location || '';

            const modal = document.getElementById('profile-modal');
            modal.classList.remove('hidden');
            modal.classList.add('flex');
        }

        function closeProfileModal() {
            const modal = document.getElementById('profile-modal');
            modal.classList.add('hidden');
            modal.classList.remove('flex');
        }

        function saveSharedProfile(applyNow = true) {
            const profile = {
                fullname: document.getElementById('prof-fullname').value.trim(),
                dob: document.getElementById('prof-dob').value.trim(),
                cccd: document.getElementById('prof-cccd').value.trim(),
                phone: document.getElementById('prof-phone').value.trim(),
                address: document.getElementById('prof-address').value.trim(),
                company: document.getElementById('prof-company').value.trim(),
                position: document.getElementById('prof-position').value.trim(),
                location: document.getElementById('prof-location').value.trim()
            };
            localStorage.setItem(PROFILE_STORAGE_KEY, JSON.stringify(profile));
            closeProfileModal();
            if (applyNow) {
                applySharedProfileToCurrent(true);
            } else {
                showToast('Đã lưu hồ sơ dùng chung!', 'success');
            }
        }

        function applySharedProfileToCurrent(notify = true) {
            const p = getSharedProfile();
            if (!p || (!p.fullname && !p.company && !p.location)) {
                if (notify) showToast('Bạn chưa nhập thông tin trong Hồ sơ chung!', 'warning');
                return;
            }

            if (p.location) {
                const dateParts = currentState.docDate.split(',');
                const tail = dateParts.length > 1 ? dateParts.slice(1).join(',') : ', ngày 10 tháng 12 năm 2026';
                currentState.docDate = `${p.location}${tail}`;
            }

            if (currentState.category === 'ubnd') {
                if (p.fullname) currentState.signerName = p.fullname;
                currentState.blocks.forEach(blk => {
                    if (blk.type === 'paragraph' && blk.text.includes('Tôi tên là:')) {
                        blk.text = `Tôi tên là: ${p.fullname || '....................'}          Sinh ngày: ${p.dob || '../../....'}\nSố CCCD/ĐDCN: ${p.cccd || '............'}          Điện thoại: ${p.phone || '..........'}\nĐịa chỉ thường trú / cư trú: ${p.address || '........................................'}`;
                    }
                });
            } else if (currentState.category === 'hr') {
                if (p.company) currentState.issuingOrg = p.company.toUpperCase();
                if (p.fullname) currentState.signerName = p.fullname;
                currentState.blocks.forEach(blk => {
                    if (blk.type === 'paragraph' && (blk.text.includes('Tôi tên là:') || blk.text.includes('Họ và tên người đề nghị:'))) {
                        if (blk.text.includes('Họ và tên người đề nghị:')) {
                            blk.text = `Họ và tên người đề nghị: ${p.fullname || '....................'}\nChức vụ / Bộ phận: ${p.position || '....................'}\nNội dung đề nghị: Thanh toán / tạm ứng chi phí công tác.`;
                        } else {
                            blk.text = `Tôi tên là: ${p.fullname || '....................'}\nChức vụ / Bộ phận: ${p.position || '....................'}`;
                        }
                    }
                });
            }

            syncStateToInputs();
            renderBlocksEditor();
            renderPreview();
            if (notify) {
                showToast('Đã tự động điền thông tin từ Hồ sơ dùng chung!', 'success');
            }
        }

        function loadPreset(key, notify = true) {
            if (!PRESETS[key]) return;
            currentState = JSON.parse(JSON.stringify(PRESETS[key]));
            const p = getSharedProfile();
            if (p && (p.fullname || p.company || p.location)) {
                applySharedProfileToCurrent(false);
            } else {
                syncStateToInputs();
                renderBlocksEditor();
                renderPreview();
            }
            highlightActivePreset(key);
            if (notify) {
                showToast(`Đã chọn mẫu "${currentState.docType || getPresetLabel(key)}"`, 'info');
            }
        }

        function resetToDefaultTemplate() {
            const key = currentState.presetKey || 'ubnd_xac_nhan';
            if (!PRESETS[key]) return;
            currentState = JSON.parse(JSON.stringify(PRESETS[key]));
            syncStateToInputs();
            renderBlocksEditor();
            renderPreview();
            highlightActivePreset(key);
            showToast('Đã khôi phục nội dung mẫu gốc', 'info');
        }

        function getPresetLabel(key) {
            const labels = {
                ubnd_xac_nhan: 'Đơn đề nghị xác nhận UBND',
                ubnd_kien_nghi: 'Đơn kiến nghị, phản ánh UBND',
                ubnd_chung_thuc: 'Đơn đề nghị bản sao / chứng thực',
                hr_nghi_phep: 'Đơn xin nghỉ phép / việc riêng',
                hr_cong_tac_phi: 'Giấy đề nghị thanh toán / tạm ứng',
                hr_thoi_viec: 'Đơn xin thôi việc',
                cong_van: 'Công văn',
                quyet_dinh: 'Quyết định',
                to_trinh: 'Tờ trình',
                bao_cao: 'Báo cáo'
            };
            return labels[key] || 'Văn bản';
        }

        function highlightActivePreset(key) {
            document.querySelectorAll('.preset-btn').forEach(btn => {
                if (btn.dataset.preset === key) {
                    btn.className = 'preset-btn px-2.5 py-2 text-xs font-semibold rounded-lg border border-blue-600 bg-blue-600 text-white shadow-xs text-left leading-snug transition';
                } else {
                    btn.className = 'preset-btn px-2.5 py-2 text-xs font-medium rounded-lg border border-slate-300 bg-white hover:bg-slate-100 text-slate-700 text-left leading-snug transition';
                }
            });
        }

        function syncStateToInputs() {
            document.getElementById('margin-top').value = currentState.marginTop;
            document.getElementById('margin-bottom').value = currentState.marginBottom;
            document.getElementById('margin-left').value = currentState.marginLeft;
            document.getElementById('margin-right').value = currentState.marginRight;
            document.getElementById('font-size').value = currentState.fontSize;
            document.getElementById('line-height').value = currentState.lineHeight;
            document.getElementById('show-national-emblem').checked = currentState.showNationalEmblem;

            document.getElementById('parent-org').value = currentState.parentOrg;
            document.getElementById('issuing-org').value = currentState.issuingOrg;
            document.getElementById('doc-number').value = currentState.docNumber;
            document.getElementById('doc-date').value = currentState.docDate;
            document.getElementById('title-style').value = currentState.titleStyle;
            document.getElementById('doc-type').value = currentState.docType;
            document.getElementById('doc-subject').value = currentState.docSubject;
            document.getElementById('doc-recipient-to').value = currentState.docRecipientTo;

            document.getElementById('doc-recipients').value = currentState.docRecipients;
            document.getElementById('signer-title').value = currentState.signerTitle;
            document.getElementById('signer-name').value = currentState.signerName;

            toggleDocTypeVisibility();
        }

        function updateState() {
            currentState.marginTop = parseFloat(document.getElementById('margin-top').value) || 20;
            currentState.marginBottom = parseFloat(document.getElementById('margin-bottom').value) || 20;
            currentState.marginLeft = parseFloat(document.getElementById('margin-left').value) || 30;
            currentState.marginRight = parseFloat(document.getElementById('margin-right').value) || 15;
            currentState.fontSize = parseInt(document.getElementById('font-size').value) || 14;
            currentState.lineHeight = parseFloat(document.getElementById('line-height').value) || 1.35;
            currentState.showNationalEmblem = document.getElementById('show-national-emblem').checked;

            currentState.parentOrg = document.getElementById('parent-org').value;
            currentState.issuingOrg = document.getElementById('issuing-org').value;
            currentState.docNumber = document.getElementById('doc-number').value;
            currentState.docDate = document.getElementById('doc-date').value;
            currentState.titleStyle = document.getElementById('title-style').value;
            currentState.docType = document.getElementById('doc-type').value;
            currentState.docSubject = document.getElementById('doc-subject').value;
            currentState.docRecipientTo = document.getElementById('doc-recipient-to').value;

            currentState.docRecipients = document.getElementById('doc-recipients').value;
            currentState.signerTitle = document.getElementById('signer-title').value;
            currentState.signerName = document.getElementById('signer-name').value;

            toggleDocTypeVisibility();
            renderPreview();
        }

        function toggleDocTypeVisibility() {
            const wrapper = document.getElementById('doc-type-wrapper');
            if (currentState.titleStyle === 'centered') {
                wrapper.style.display = 'block';
            } else {
                wrapper.style.display = 'none';
            }
        }

        function applyStandardMargins() {
            document.getElementById('margin-top').value = 20;
            document.getElementById('margin-bottom').value = 20;
            document.getElementById('margin-left').value = 30;
            document.getElementById('margin-right').value = 15;
            updateState();
            showToast('Đã đặt lại lề chuẩn Nghị định 30/2020/NĐ-CP (20-20-30-15 mm)', 'success');
        }

        function toggleMarginGuides() {
            showMargins = !showMargins;
            const wrapper = document.getElementById('preview-wrapper');
            const btn = document.getElementById('btn-toggle-margins');
            if (showMargins) {
                wrapper.classList.add('show-margins');
                btn.classList.add('bg-slate-800', 'text-slate-200');
            } else {
                wrapper.classList.remove('show-margins');
                btn.classList.remove('bg-slate-800');
            }
        }

        // =========================================================================
        // 3. QUẢN LÝ CÁC MỤC NỘI DUNG & BẢNG BIỂU ĐỘNG (DYNAMIC BLOCKS)
        // =========================================================================
        function addBlock(type) {
            const id = 'blk_' + Date.now() + '_' + Math.floor(Math.random() * 1000);
            if (type === 'cancu') {
                currentState.blocks.push({ id, type: 'cancu', text: 'Căn cứ ...;\nCăn cứ ...' });
            } else if (type === 'heading') {
                currentState.blocks.push({ id, type: 'heading', text: 'Mục mới / Điều mới' });
            } else if (type === 'paragraph') {
                currentState.blocks.push({ id, type: 'paragraph', text: 'Nhập nội dung đoạn văn bản tại đây...' });
            } else if (type === 'table') {
                currentState.blocks.push({
                    id,
                    type: 'table',
                    caption: 'Bảng kê chi tiết',
                    headers: ['STT', 'Nội dung / Khoản mục', 'Đơn vị tính', 'Số lượng / Số tiền'],
                    rows: [
                        ['1', 'Khoản mục thứ nhất', 'Đơn vị', '0'],
                        ['2', 'Khoản mục thứ hai', 'Đơn vị', '0']
                    ]
                });
            }
            renderBlocksEditor();
            renderPreview();
        }

        function removeBlock(index) {
            currentState.blocks.splice(index, 1);
            renderBlocksEditor();
            renderPreview();
        }

        function moveBlock(index, direction) {
            const newIndex = index + direction;
            if (newIndex < 0 || newIndex >= currentState.blocks.length) return;
            const temp = currentState.blocks[index];
            currentState.blocks[index] = currentState.blocks[newIndex];
            currentState.blocks[newIndex] = temp;
            renderBlocksEditor();
            renderPreview();
        }

        function updateBlockText(index, value) {
            currentState.blocks[index].text = value;
            renderPreview();
        }

        function updateTableCaption(blockIndex, value) {
            currentState.blocks[blockIndex].caption = value;
            renderPreview();
        }

        function updateTableHeader(blockIndex, colIndex, value) {
            currentState.blocks[blockIndex].headers[colIndex] = value;
            renderPreview();
        }

        function updateTableCell(blockIndex, rowIndex, colIndex, value) {
            currentState.blocks[blockIndex].rows[rowIndex][colIndex] = value;
            renderPreview();
        }

        function addTableRow(blockIndex) {
            const colsCount = currentState.blocks[blockIndex].headers.length;
            const nextStt = String(currentState.blocks[blockIndex].rows.length + 1);
            const newRow = Array(colsCount).fill('');
            newRow[0] = nextStt;
            currentState.blocks[blockIndex].rows.push(newRow);
            renderBlocksEditor();
            renderPreview();
        }

        function removeTableRow(blockIndex, rowIndex) {
            if (currentState.blocks[blockIndex].rows.length <= 1) {
                showToast('Bảng cần giữ lại ít nhất 1 hàng dữ liệu', 'warning');
                return;
            }
            currentState.blocks[blockIndex].rows.splice(rowIndex, 1);
            renderBlocksEditor();
            renderPreview();
        }

        function addTableCol(blockIndex) {
            currentState.blocks[blockIndex].headers.push('Cột mới');
            currentState.blocks[blockIndex].rows.forEach(r => r.push(''));
            renderBlocksEditor();
            renderPreview();
        }

        function removeTableCol(blockIndex, colIndex) {
            if (currentState.blocks[blockIndex].headers.length <= 2) {
                showToast('Bảng cần có tối thiểu 2 cột', 'warning');
                return;
            }
            currentState.blocks[blockIndex].headers.splice(colIndex, 1);
            currentState.blocks[blockIndex].rows.forEach(r => r.splice(colIndex, 1));
            renderBlocksEditor();
            renderPreview();
        }

        function renderBlocksEditor() {
            const container = document.getElementById('blocks-container');
            container.innerHTML = '';

            const typeBadgeMap = {
                cancu: { label: 'Căn cứ pháp lý (In nghiêng)', color: 'bg-amber-100 text-amber-800' },
                heading: { label: 'Tiêu đề Mục / Điều (In đậm)', color: 'bg-blue-100 text-blue-800' },
                paragraph: { label: 'Đoạn văn bản', color: 'bg-slate-200 text-slate-700' },
                table: { label: 'Bảng kê / số liệu động', color: 'bg-emerald-100 text-emerald-800' }
            };

            currentState.blocks.forEach((blk, idx) => {
                const badge = typeBadgeMap[blk.type] || typeBadgeMap.paragraph;
                const card = document.createElement('div');
                card.className = 'border border-slate-200 rounded-xl p-3 bg-slate-50/70 shadow-2xs';

                let innerHtml = `
                    <div class="flex items-center justify-between mb-2">
                        <span class="text-[11px] font-bold uppercase px-2 py-0.5 rounded ${badge.color}">${badge.label}</span>
                        <div class="flex items-center gap-1">
                            <button onclick="moveBlock(${idx}, -1)" title="Di chuyển lên" class="p-1.5 text-slate-600 hover:text-blue-600 rounded-md hover:bg-white ${idx === 0 ? 'opacity-30 pointer-events-none' : ''}">
                                <i class="fa-solid fa-arrow-up text-xs"></i>
                            </button>
                            <button onclick="moveBlock(${idx}, 1)" title="Di chuyển xuống" class="p-1.5 text-slate-600 hover:text-blue-600 rounded-md hover:bg-white ${idx === currentState.blocks.length - 1 ? 'opacity-30 pointer-events-none' : ''}">
                                <i class="fa-solid fa-arrow-down text-xs"></i>
                            </button>
                            <button onclick="removeBlock(${idx})" title="Xóa mục này" class="p-1.5 text-slate-400 hover:text-red-600 rounded-md hover:bg-white ml-1">
                                <i class="fa-solid fa-trash-can text-xs"></i>
                            </button>
                        </div>
                    </div>
                `;

                if (blk.type === 'table') {
                    innerHtml += `
                        <div class="space-y-2.5">
                            <input type="text" value="${escapeHtml(blk.caption || '')}" placeholder="Tiêu đề bảng (tùy chọn)..."
                                oninput="updateTableCaption(${idx}, this.value)"
                                class="w-full px-2.5 py-1.5 text-xs border border-slate-300 rounded-lg bg-white font-medium">
                            
                            <div class="overflow-x-auto border border-slate-300 rounded-lg bg-white">
                                <table class="w-full text-xs border-collapse">
                                    <thead>
                                        <tr class="bg-slate-100">
                                            ${blk.headers.map((h, cIdx) => `
                                                <th class="border border-slate-300 p-1.5 min-w-[85px]">
                                                    <div class="flex items-center gap-1">
                                                        <input type="text" value="${escapeHtml(h)}" oninput="updateTableHeader(${idx}, ${cIdx}, this.value)"
                                                            class="w-full bg-transparent font-bold text-center outline-none text-xs">
                                                        <button onclick="removeTableCol(${idx}, ${cIdx})" title="Xóa cột" class="text-slate-400 hover:text-red-500 text-xs px-1">×</button>
                                                    </div>
                                                </th>
                                            `).join('')}
                                            <th class="border border-slate-300 w-7"></th>
                                        </tr>
                                    </thead>
                                    <tbody>
                                        ${blk.rows.map((row, rIdx) => `
                                            <tr>
                                                ${row.map((cell, cIdx) => `
                                                    <td class="border border-slate-300 p-1">
                                                        <input type="text" value="${escapeHtml(cell)}" oninput="updateTableCell(${idx}, ${rIdx}, ${cIdx}, this.value)"
                                                            class="w-full px-1 py-1 outline-none text-xs ${cIdx === 0 ? 'text-center' : ''}">
                                                    </td>
                                                `).join('')}
                                                <td class="border border-slate-300 text-center">
                                                    <button onclick="removeTableRow(${idx}, ${rIdx})" title="Xóa hàng" class="text-slate-400 hover:text-red-600 text-sm px-1">×</button>
                                                </td>
                                            </tr>
                                        `).join('')}
                                    </tbody>
                                </table>
                            </div>

                            <div class="flex flex-wrap gap-2">
                                <button onclick="addTableRow(${idx})" class="px-3 py-1.5 bg-white hover:bg-emerald-50 text-emerald-700 border border-emerald-300 rounded-lg text-xs font-medium">
                                    + Thêm dòng
                                </button>
                                <button onclick="addTableCol(${idx})" class="px-3 py-1.5 bg-white hover:bg-blue-50 text-blue-700 border border-blue-300 rounded-lg text-xs font-medium">
                                    + Thêm cột
                                </button>
                            </div>
                        </div>
                    `;
                } else {
                    const rowsCount = blk.type === 'heading' ? 1 : 4;
                    innerHtml += `
                        <textarea rows="${rowsCount}" oninput="updateBlockText(${idx}, this.value)"
                            class="w-full px-3 py-2 text-sm border border-slate-300 rounded-lg bg-white focus:ring-2 focus:ring-blue-500 outline-none ${blk.type === 'heading' ? 'font-bold' : ''} ${blk.type === 'cancu' ? 'italic' : ''}">${escapeHtml(blk.text)}</textarea>
                    `;
                }

                card.innerHTML = innerHtml;
                container.appendChild(card);
            });
        }

        // =========================================================================
        // 4. RENDER BẢN XEM TRƯỚC CHUẨN KHỔ GIẤY A4 (NGHỊ ĐỊNH 30/2020/NĐ-CP)
        // =========================================================================
        function renderPreview() {
            const paper = document.getElementById('a4-document');
            const root = document.getElementById('a4-content-root');
            const badge = document.getElementById('margin-badge');

            paper.style.paddingTop = currentState.marginTop + 'mm';
            paper.style.paddingBottom = currentState.marginBottom + 'mm';
            paper.style.paddingLeft = currentState.marginLeft + 'mm';
            paper.style.paddingRight = currentState.marginRight + 'mm';
            paper.style.fontSize = currentState.fontSize + 'pt';
            paper.style.lineHeight = currentState.lineHeight;

            badge.textContent = `Lề: Trên ${currentState.marginTop} | Dưới ${currentState.marginBottom} | Trái ${currentState.marginLeft} | Phải ${currentState.marginRight} (mm)`;

            // Cỡ chữ chuẩn Nghị định 30/2020/NĐ-CP:
            // Quốc hiệu: 12-13pt in hoa đậm; Tiêu ngữ: 13-14pt đậm có gạch chân liền nét dưới tiêu ngữ
            const headerFontSize = currentState.fontSize === 14 ? '13pt' : '12pt';
            const mottoFontSize = currentState.fontSize === 14 ? '14pt' : '13pt';
            const hasLeftHeader = Boolean(currentState.parentOrg.trim() || currentState.issuingOrg.trim() || currentState.docNumber.trim() || (currentState.titleStyle === 'official_letter' && currentState.docSubject.trim()));

            let html = '';

            // --- PHẦN 1: ĐẦU TRANG (CƠ QUAN BAN HÀNH & QUỐC HIỆU TIÊU NGỮ) ---
            html += `<table style="width: 100%; border-collapse: collapse; margin-bottom: 10pt;" contenteditable="true"><tr>`;

            if (hasLeftHeader) {
                html += `
                    <td style="width: 44%; vertical-align: top; text-align: center; padding: 0 4pt 0 0;">
                        ${currentState.parentOrg.trim() ? `
                            <div style="font-size: ${headerFontSize}; text-transform: uppercase; line-height: 1.2;">
                                ${escapeHtml(currentState.parentOrg)}
                            </div>
                        ` : ''}
                        ${currentState.issuingOrg.trim() ? `
                            <div style="font-size: ${headerFontSize}; font-weight: bold; text-transform: uppercase; line-height: 1.25;">
                                ${escapeHtml(currentState.issuingOrg)}
                            </div>
                            <div style="width: 42%; height: 1px; background-color: #000; margin: 3pt auto 6pt auto;"></div>
                        ` : ''}
                        ${currentState.docNumber.trim() ? `
                            <div style="font-size: 13pt; line-height: 1.25;">
                                ${escapeHtml(currentState.docNumber)}
                            </div>
                        ` : ''}
                        ${currentState.titleStyle === 'official_letter' && currentState.docSubject.trim() ? `
                            <div style="font-size: 12.5pt; margin-top: 4pt; line-height: 1.25; text-align: center;">
                                ${nl2br(escapeHtml(currentState.docSubject))}
                            </div>
                        ` : ''}
                    </td>
                `;
            }

            html += `
                <td style="width: ${hasLeftHeader ? '56%' : '100%'}; vertical-align: top; text-align: center; padding: 0 0 0 ${hasLeftHeader ? '4pt' : '0'};">
                    ${currentState.showNationalEmblem ? `
                        <div style="font-size: ${headerFontSize}; font-weight: bold; text-transform: uppercase; line-height: 1.2;">
                            CỘNG HÒA XÃ HỘI CHỦ NGHĨA VIỆT NAM
                        </div>
                        <div style="font-size: ${mottoFontSize}; font-weight: bold; line-height: 1.25; margin-top: 1pt;">
                            Độc lập - Tự do - Hạnh phúc
                        </div>
                        <div style="width: ${hasLeftHeader ? '54%' : '32%'}; height: 1px; background-color: #000; margin: 3pt auto 6pt auto;"></div>
                    ` : ''}
                    <div style="font-size: ${mottoFontSize}; font-style: italic; line-height: 1.25; margin-top: ${currentState.showNationalEmblem ? '2pt' : '0'};">
                        ${escapeHtml(currentState.docDate)}
                    </div>
                </td>
            </tr></table>`;

            // --- PHẦN 2: TÊN ĐƠN / VĂN BẢN CĂN GIỮA IN HOA ĐẬM & TRÍCH YẾU ---
            if (currentState.titleStyle === 'centered') {
                html += `
                    <div style="text-align: center; margin-top: 8pt; margin-bottom: 10pt;" contenteditable="true">
                        ${currentState.docType.trim() ? `
                            <div style="font-weight: bold; text-transform: uppercase; font-size: ${currentState.fontSize}pt; letter-spacing: 0.3pt;">
                                ${escapeHtml(currentState.docType)}
                            </div>
                        ` : ''}
                        ${currentState.docSubject.trim() ? `
                            <div style="font-weight: bold; font-size: ${currentState.fontSize - 0.5}pt; margin-top: 3pt;">
                                ${nl2br(escapeHtml(currentState.docSubject))}
                            </div>
                            <div style="width: 26%; height: 1px; background-color: #000; margin: 5pt auto 0 auto;"></div>
                        ` : ''}
                    </div>
                `;
            }

            // --- PHẦN 3: KÍNH GỬI ---
            if (currentState.docRecipientTo.trim()) {
                const lines = currentState.docRecipientTo.split('\n').map(l => l.trim()).filter(Boolean);
                if (lines.length === 1) {
                    html += `
                        <div style="text-align: center; margin-top: 4pt; margin-bottom: 10pt;" contenteditable="true">
                            <strong>Kính gửi:</strong> ${escapeHtml(lines[0])}
                        </div>
                    `;
                } else {
                    html += `
                        <table style="width: 100%; border-collapse: collapse; margin-top: 4pt; margin-bottom: 10pt;" contenteditable="true">
                            <tr>
                                <td style="width: 24%; vertical-align: top; text-align: right; padding-right: 6pt; padding-left: 1cm;">
                                    <strong>Kính gửi:</strong>
                                </td>
                                <td style="width: 76%; vertical-align: top; text-align: left;">
                                    ${lines.map(l => `<div>- ${escapeHtml(l.replace(/^-\s*/, ''))}</div>`).join('')}
                                </td>
                            </tr>
                        </table>
                    `;
                }
            }

            // --- PHẦN 4: NỘI DUNG CHÍNH ---
            html += `<div style="margin-top: 4pt; margin-bottom: 12pt;" contenteditable="true">`;

            currentState.blocks.forEach(blk => {
                if (blk.type === 'cancu') {
                    const paragraphs = blk.text.split('\n').filter(p => p.trim() !== '');
                    paragraphs.forEach(p => {
                        html += `
                            <p style="text-indent: 1cm; text-align: justify; font-style: italic; margin: 0 0 4pt 0;">
                                ${escapeHtml(p)}
                            </p>
                        `;
                    });
                } else if (blk.type === 'heading') {
                    const isCenteredRole = blk.text === blk.text.toUpperCase() && !blk.text.match(/^[0-9I|V|X]+\./) && currentState.titleStyle === 'centered' && blk.text.length < 60 && !blk.text.includes(':');
                    if (isCenteredRole || blk.text.trim() === 'QUYẾT ĐỊNH:') {
                        html += `
                            <div style="text-align: center; font-weight: bold; margin: 7pt 0 6pt 0;">
                                ${escapeHtml(blk.text)}
                            </div>
                        `;
                    } else {
                        html += `
                            <p style="text-indent: 1cm; text-align: justify; font-weight: bold; margin: 6pt 0 4pt 0;">
                                ${escapeHtml(blk.text)}
                            </p>
                        `;
                    }
                } else if (blk.type === 'paragraph') {
                    const paragraphs = blk.text.split('\n').filter(p => p.trim() !== '');
                    paragraphs.forEach(p => {
                        const formatted = escapeHtml(p).replace(/^(Điều\s+\d+\.)/, '<strong>$1</strong>');
                        html += `
                            <p style="text-indent: 1cm; text-align: justify; margin: 0 0 5pt 0;">
                                ${nl2br(formatted)}
                            </p>
                        `;
                    });
                } else if (blk.type === 'table') {
                    html += `
                        <div style="margin: 8pt 0;">
                            ${blk.caption && blk.caption.trim() ? `
                                <div style="text-align: center; font-weight: bold; font-style: italic; margin-bottom: 4pt; font-size: ${currentState.fontSize - 0.5}pt;">
                                    ${escapeHtml(blk.caption)}
                                </div>
                            ` : ''}
                            <table class="doc-table" style="font-size: ${currentState.fontSize - 1}pt;">
                                <thead>
                                    <tr>
                                        ${blk.headers.map(h => `<th>${escapeHtml(h)}</th>`).join('')}
                                    </tr>
                                </thead>
                                <tbody>
                                    ${blk.rows.map(row => `
                                        <tr>
                                            ${row.map((cell, cIdx) => `
                                                <td style="text-align: ${cIdx === 0 ? 'center' : (isNumericString(cell) ? 'right' : 'left')};">
                                                    ${escapeHtml(cell)}
                                                </td>
                                            `).join('')}
                                        </tr>
                                    `).join('')}
                                </tbody>
                            </table>
                        </div>
                    `;
                }
            });

            html += `</div>`;

            // --- PHẦN 5: NƠI NHẬN / XÁC NHẬN & CHỮ KÝ NGƯỜI LÀM ĐƠN / BAN HÀNH ---
            const leftLines = currentState.docRecipients.split('\n').filter(l => l.trim() !== '');
            const firstLeftLine = leftLines[0] || '';
            const isConfirmationBox = /xác nhận|ý kiến|phê duyệt/i.test(firstLeftLine);

            html += `
                <table style="width: 100%; border-collapse: collapse; margin-top: 10pt; page-break-inside: avoid;" contenteditable="true">
                    <tr>
                        <!-- Cột trái: Nơi nhận hoặc khung Xác nhận UBND / Lãnh đạo -->
                        <td style="width: 52%; vertical-align: top; text-align: left; padding-right: 10pt;">
                            ${currentState.docRecipients.trim() ? (
                                isConfirmationBox ? `
                                    <div style="font-size: 12pt; font-weight: bold; text-align: center; text-transform: uppercase; margin-bottom: 3pt;">
                                        ${escapeHtml(firstLeftLine)}
                                    </div>
                                    <div style="font-size: 11.5pt; line-height: 1.3;">
                                        ${nl2br(escapeHtml(leftLines.slice(1).join('\n')))}
                                    </div>
                                ` : `
                                    <div style="font-size: 12pt; font-weight: bold; font-style: italic; margin-bottom: 2pt;">
                                        Nơi nhận:
                                    </div>
                                    <div style="font-size: 11pt; line-height: 1.25;">
                                        ${nl2br(escapeHtml(currentState.docRecipients))}
                                    </div>
                                `
                            ) : ''}
                        </td>

                        <!-- Cột phải: Chức danh / Người làm đơn & Họ tên -->
                        <td style="width: 48%; vertical-align: top; text-align: center;">
                            <div style="font-size: ${currentState.fontSize}pt; font-weight: bold; text-transform: uppercase; line-height: 1.25;">
                                ${nl2br(escapeHtml(currentState.signerTitle))}
                            </div>
                            <div style="height: 56pt;"></div>
                            <div style="font-size: ${currentState.fontSize}pt; font-weight: bold;">
                                ${escapeHtml(currentState.signerName)}
                            </div>
                        </td>
                    </tr>
                </table>
            `;

            root.innerHTML = html;
        }

        // =========================================================================
        // 5. XUẤT FILE WORD (.DOC) CHUẨN MỞ TRỰC TIẾP & IN PDF
        // =========================================================================
        function exportToWord() {
            const contentElement = document.getElementById('a4-content-root');
            const docHtml = contentElement.innerHTML;

            const wordDocument = `
                <html xmlns:o='urn:schemas-microsoft-com:office:office'
                      xmlns:w='urn:schemas-microsoft-com:office:word'
                      xmlns='http://www.w3.org/TR/REC-html40'>
                <head>
                    <meta charset='utf-8'>
                    <title>Don tu va Van ban chuan Nghi dinh 30</title>
                    <style>
                        @page WordSection1 {
                            size: 210mm 297mm;
                            margin: ${currentState.marginTop}mm ${currentState.marginRight}mm ${currentState.marginBottom}mm ${currentState.marginLeft}mm;
                            mso-header-margin: 10mm;
                            mso-footer-margin: 10mm;
                            mso-paper-source: 0;
                        }
                        div.WordSection1 {
                            page: WordSection1;
                        }
                        body {
                            font-family: "Times New Roman", Times, serif;
                            font-size: ${currentState.fontSize}pt;
                            line-height: ${currentState.lineHeight};
                            color: #000000;
                        }
                        table {
                            border-collapse: collapse;
                        }
                        .doc-table {
                            width: 100%;
                            border-collapse: collapse;
                        }
                        .doc-table th, .doc-table td {
                            border: 1px solid #000000;
                            padding: 4pt 6pt;
                        }
                        .doc-table th {
                            font-weight: bold;
                            text-align: center;
                        }
                    </style>
                </head>
                <body>
                    <div class="WordSection1">
                        ${docHtml}
                    </div>
                </body>
                </html>
            `;

            const blob = new Blob(['\ufeff', wordDocument], {
                type: 'application/msword'
            });

            const slug = (currentState.docType || 'Don_Van_Ban_ND30')
                .normalize('NFD').replace(/[\u0300-\u036f]/g, '')
                .replace(/[^a-zA-Z0-9]/g, '_')
                .replace(/_+/g, '_')
                .replace(/^_|_$/g, '');
            const filename = `${slug || 'Don_Van_Ban_ND30'}_${new Date().toISOString().slice(0,10)}.doc`;

            const url = URL.createObjectURL(blob);
            const link = document.createElement('a');
            link.href = url;
            link.download = filename;
            document.body.appendChild(link);
            link.click();
            document.body.removeChild(link);
            URL.revokeObjectURL(url);

            showToast(`Đã tải file Word "${filename}" chuẩn A4!`, 'success');
        }

        function printDocument() {
            window.print();
        }

        // =========================================================================
        // 6. QUẢN LÝ KHO MẪU CÁ NHÂN (LOCALSTORAGE & JSON)
        // =========================================================================
        const STORAGE_KEY = 'nd30_custom_templates_v1';

        function openTemplateModal() {
            const modal = document.getElementById('template-modal');
            modal.classList.remove('hidden');
            modal.classList.add('flex');
            renderSavedTemplatesList();
        }

        function closeTemplateModal() {
            const modal = document.getElementById('template-modal');
            modal.classList.add('hidden');
            modal.classList.remove('flex');
        }

        function getSavedTemplates() {
            try {
                return JSON.parse(localStorage.getItem(STORAGE_KEY)) || [];
            } catch (e) {
                return [];
            }
        }

        function saveCustomTemplate() {
            const nameInput = document.getElementById('new-template-name');
            const name = nameInput.value.trim();
            if (!name) {
                showToast('Vui lòng nhập tên gợi nhớ cho mẫu trước khi lưu!', 'warning');
                nameInput.focus();
                return;
            }

            const list = getSavedTemplates();
            list.unshift({
                id: 'tpl_' + Date.now(),
                name: name,
                createdAt: new Date().toLocaleString('vi-VN'),
                data: JSON.parse(JSON.stringify(currentState))
            });

            localStorage.setItem(STORAGE_KEY, JSON.stringify(list));
            nameInput.value = '';
            renderSavedTemplatesList();
            showToast(`Đã lưu mẫu "${name}" vào kho lưu trữ!`, 'success');
        }

        function loadSavedTemplate(id) {
            const list = getSavedTemplates();
            const found = list.find(item => item.id === id);
            if (!found) return;

            currentState = JSON.parse(JSON.stringify(found.data));
            syncStateToInputs();
            renderBlocksEditor();
            renderPreview();
            highlightActivePreset(currentState.presetKey || 'tuy_chinh');
            closeTemplateModal();
            showToast(`Đã mở mẫu "${found.name}"`, 'success');
        }

        function deleteSavedTemplate(id) {
            let list = getSavedTemplates();
            list = list.filter(item => item.id !== id);
            localStorage.setItem(STORAGE_KEY, JSON.stringify(list));
            renderSavedTemplatesList();
            showToast('Đã xóa mẫu khỏi danh sách lưu trữ', 'info');
        }

        function renderSavedTemplatesList() {
            const container = document.getElementById('saved-templates-list');
            const list = getSavedTemplates();

            if (list.length === 0) {
                container.innerHTML = `<p class="text-xs text-slate-400 text-center py-6">Chưa có mẫu tự tạo nào được lưu trong trình duyệt.</p>`;
                return;
            }

            container.innerHTML = list.map(item => `
                <div class="flex items-center justify-between bg-white p-2.5 rounded-lg border border-slate-200 hover:border-blue-300 transition">
                    <div class="min-w-0 pr-2">
                        <div class="text-xs font-bold text-slate-800 truncate">${escapeHtml(item.name)}</div>
                        <div class="text-[10px] text-slate-400">Lưu lúc: ${escapeHtml(item.createdAt)}</div>
                    </div>
                    <div class="flex items-center gap-1.5 shrink-0">
                        <button onclick="loadSavedTemplate('${item.id}')" class="px-2.5 py-1.5 bg-blue-50 hover:bg-blue-600 text-blue-700 hover:text-white text-xs font-semibold rounded-md transition">
                            Dùng
                        </button>
                        <button onclick="deleteSavedTemplate('${item.id}')" title="Xóa mẫu" class="p-1.5 text-slate-400 hover:text-red-600 rounded-md transition">
                            <i class="fa-solid fa-trash-can text-xs"></i>
                        </button>
                    </div>
                </div>
            `).join('');
        }

        function exportTemplateJSON() {
            const dataStr = JSON.stringify(currentState, null, 2);
            const blob = new Blob([dataStr], { type: 'application/json' });
            const url = URL.createObjectURL(blob);
            const link = document.createElement('a');
            link.href = url;
            link.download = `Mau_Don_Van_Ban_ND30_${new Date().toISOString().slice(0,10)}.json`;
            document.body.appendChild(link);
            link.click();
            document.body.removeChild(link);
            URL.revokeObjectURL(url);
            showToast('Đã xuất file cấu hình mẫu .JSON!', 'success');
        }

        function importTemplateJSON(event) {
            const file = event.target.files[0];
            if (!file) return;
            const reader = new FileReader();
            reader.onload = function(e) {
                try {
                    const parsed = JSON.parse(e.target.result);
                    if (!parsed.blocks || !parsed.marginTop) {
                        throw new Error('Cấu trúc file không hợp lệ');
                    }
                    currentState = parsed;
                    syncStateToInputs();
                    renderBlocksEditor();
                    renderPreview();
                    closeTemplateModal();
                    showToast('Đã nạp thành công mẫu từ file JSON!', 'success');
                } catch (err) {
                    showToast('Lỗi: File JSON không đúng định dạng mẫu văn bản!', 'warning');
                }
            };
            reader.readAsText(file);
            event.target.value = '';
        }

        // =========================================================================
        // 7. CÁC HÀM TIỆN ÍCH HỖ TRỢ (HELPERS)
        // =========================================================================
        function escapeHtml(str) {
            if (str === null || str === undefined) return '';
            return String(str)
                .replace(/&/g, '&amp;')
                .replace(/</g, '&lt;')
                .replace(/>/g, '&gt;')
                .replace(/"/g, '&quot;')
                .replace(/'/g, '&#039;');
        }

        function nl2br(str) {
            return str.replace(/\n/g, '<br>');
        }

        function isNumericString(str) {
            if (!str) return false;
            const cleaned = str.trim().replace(/[.,%\s+-]/g, '');
            return cleaned.length > 0 && !isNaN(cleaned);
        }

        function showToast(message, type = 'info') {
            const container = document.getElementById('toast-container');
            const toast = document.createElement('div');
            const colors = {
                success: 'bg-emerald-700 text-white border-emerald-600',
                warning: 'bg-amber-600 text-white border-amber-500',
                info: 'bg-slate-800 text-white border-slate-700'
            };
            const icons = {
                success: 'fa-circle-check',
                warning: 'fa-triangle-exclamation',
                info: 'fa-circle-info'
            };

            toast.className = `${colors[type] || colors.info} px-4 py-2.5 rounded-xl shadow-lg border text-xs font-medium flex items-center gap-2 transition-all duration-300 pointer-events-auto`;
            toast.innerHTML = `<i class="fa-solid ${icons[type] || icons.info}"></i><span>${escapeHtml(message)}</span>`;

            container.appendChild(toast);
            setTimeout(() => {
                toast.style.opacity = '0';
                toast.style.transform = 'translateY(8px)';
                setTimeout(() => toast.remove(), 300);
            }, 3200);
        }
    </script>
</body>
</html>
