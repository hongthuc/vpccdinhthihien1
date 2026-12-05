<html lang="vi">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=5.0">
    <title>Văn Phòng Công Chứng Đinh Thị Hiền | vpccdinhthihien.com</title>
    <meta name="description" content="Văn Phòng Công Chứng Đinh Thị Hiền - 87 Trần Hưng Đạo, KP Mỹ Thạch Tây, Phường Bàn Thạch, TP Đà Nẵng. Dịch vụ công chứng nhà đất, ủy quyền, di chúc, thừa kế, hợp đồng uy tín, nhanh chóng, đúng pháp luật. Hotline: 0914.584.979.">

    <!-- Meta Open Graph & Thumbnail là Logo trang web khi chia sẻ link -->
    <meta property="og:type" content="website">
    <meta property="og:url" content="https://vpccdinhthihien.com/">
    <meta property="og:title" content="Văn Phòng Công Chứng Đinh Thị Hiền - Uy Tín, Nhanh Chóng, Chính Xác">
    <meta property="og:description" content="Địa chỉ: 87 Trần Hưng Đạo, KP Mỹ Thạch Tây, Phường Bàn Thạch, TP Đà Nẵng. Hotline: 0914.584.979. Dịch vụ công chứng hợp đồng, giao dịch dân sự và tư vấn pháp luật chuyên nghiệp.">
    <meta property="og:image" content="https://lh3.googleusercontent.com/d/1rK_FF7GcMCxICZa4xtyJcjVoyEMi_N-G=w1000">
    <meta property="og:image:width" content="1000">
    <meta property="og:image:height" content="1000">
    <meta name="twitter:card" content="summary_large_image">
    <meta name="twitter:title" content="Văn Phòng Công Chứng Đinh Thị Hiền | vpccdinhthihien.com">
    <meta name="twitter:description" content="87 Trần Hưng Đạo, KP Mỹ Thạch Tây, Phường Bàn Thạch, TP Đà Nẵng - Hotline: 0914.584.979">
    <meta name="twitter:image" content="https://lh3.googleusercontent.com/d/1rK_FF7GcMCxICZa4xtyJcjVoyEMi_N-G=w1000">
    <link rel="icon" type="image/png" href="https://lh3.googleusercontent.com/d/1rK_FF7GcMCxICZa4xtyJcjVoyEMi_N-G=w256">

    <!-- Google Fonts: Inter -->
    <link rel="preconnect" href="https://fonts.googleapis.com">
    <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
    <link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700;800&display=swap" rel="stylesheet">

    <!-- Font Awesome Icons -->
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.5.1/css/all.min.css">

    <!-- Tailwind CSS CDN -->
    <script src="https://cdn.tailwindcss.com"></script>
    <script>
        tailwind.config = {
            theme: {
                extend: {
                    fontFamily: {
                        sans: ['Inter', 'system-ui', '-apple-system', 'sans-serif'],
                    },
                    colors: {
                        brand: {
                            primary: '#8B1A1A',     /* Đỏ đô đặc trưng logo ngành Công chứng */
                            dark: '#661111',        /* Đỏ trầm nhấn header/hover */
                            light: '#A82424',       /* Đỏ tươi hơn khi hover */
                            gold: '#C99A2E',        /* Vàng kim sang trọng đồng bộ logo */
                            goldLight: '#F6EBD0',   /* Vàng kem nền nhẹ */
                            surface: '#F8F6F4',     /* Nền sáng ấm Flatsome */
                            ink: '#1F2937'          /* Chữ đậm dễ đọc */
                        }
                    }
                }
            }
        }
    </script>

    <!-- CSS tùy chỉnh tối ưu chống tràn viền, bố cục Flatsome 98% chiều ngang & chuyển động mượt -->
    <style>
        *, *::before, *::after {
            box-sizing: border-box;
        }
        html, body {
            margin: 0;
            padding: 0;
            width: 100%;
            max-width: 100%;
            overflow-x: hidden;
            font-family: 'Inter', system-ui, -apple-system, sans-serif;
            color: #1F2937;
            background-color: #FFFFFF;
            scroll-behavior: smooth;
            -webkit-font-smoothing: antialiased;
        }

        /* Khung chuẩn Flatsome rộng 98% màn hình máy tính, không tràn viền */
        .flatsome-container {
            width: 98%;
            max-width: 1720px;
            margin-left: auto;
            margin-right: auto;
        }
        @media (max-width: 767px) {
            .flatsome-container {
                width: 96%;
                padding-left: 4px;
                padding-right: 4px;
            }
        }

        /* Menu Dropdown Flatsome */
        .nav-item {
            position: relative;
        }
        .nav-dropdown {
            opacity: 0;
            visibility: hidden;
            transform: translateY(6px);
            transition: all 0.2s ease;
            z-index: 60;
        }
        .nav-item:hover .nav-dropdown,
        .nav-item:focus-within .nav-dropdown {
            opacity: 1;
            visibility: visible;
            transform: translateY(0);
        }

        /* Slider tự trượt mượt mà */
        .slide-track {
            display: flex;
            width: 200%;
            transition: transform 0.65s cubic-bezier(0.25, 0.8, 0.25, 1);
        }
        .slide-item {
            width: 50%;
            flex-shrink: 0;
        }

        /* Tiêu đề section chuẩn mẫu vpcc.vn & Flatsome */
        .section-heading {
            position: relative;
            display: inline-block;
            padding-bottom: 10px;
        }
        .section-heading::after {
            content: '';
            position: absolute;
            left: 50%;
            bottom: 0;
            transform: translateX(-50%);
            width: 64px;
            height: 3px;
            background: linear-gradient(90deg, #8B1A1A, #C99A2E);
            border-radius: 999px;
        }
        .section-heading-left::after {
            left: 0;
            transform: none;
        }

        /* Hiệu ứng rung nhẹ cho nút Hotline nổi */
        @keyframes pulseRing {
            0% { transform: scale(0.95); box-shadow: 0 0 0 0 rgba(139, 26, 26, 0.55); }
            70% { transform: scale(1); box-shadow: 0 0 0 12px rgba(139, 26, 26, 0); }
            100% { transform: scale(0.95); box-shadow: 0 0 0 0 rgba(139, 26, 26, 0); }
        }
        .hotline-pulse {
            animation: pulseRing 2.2s infinite;
        }
    </style>
</head>
<body class="bg-white text-brand-ink antialiased">

    <!-- =========================================================
         TOP BAR THÔNG TIN NHANH (CHUẨN FLATSOME, KHÔNG CÓ THANH EDIT UXBUILDER)
         ========================================================= -->
    <div class="bg-brand-dark text-white text-xs py-2 border-b border-brand-gold/30">
        <div class="flatsome-container flex flex-wrap items-center justify-between gap-2">
            <div class="flex items-center gap-4 min-w-0">
                <span class="flex items-center gap-1.5 truncate">
                    <i class="fa-solid fa-location-dot text-brand-gold shrink-0"></i>
                    <span class="truncate">87 Trần Hưng Đạo, KP Mỹ Thạch Tây, Phường Bàn Thạch, TP Đà Nẵng</span>
                </span>
                <span class="hidden lg:inline-flex items-center gap-1.5 whitespace-nowrap text-white/90">
                    <i class="fa-regular fa-clock text-brand-gold"></i>
                    <span>Thứ 2 - Thứ 6: 07:30 - 17:00 | Thứ 7: 07:30 - 11:30</span>
                </span>
            </div>
            <div class="hidden sm:flex items-center gap-4 whitespace-nowrap">
                <a href="https://vpccdinhthihien.com" class="hover:text-brand-gold transition-colors flex items-center gap-1.5">
                    <i class="fa-solid fa-globe text-brand-gold"></i>
                    <span>vpccdinhthihien.com</span>
                </a>
                <a href="https://www.facebook.com/profile.php?id=100063530455783" target="_blank" rel="noopener noreferrer" class="hover:text-brand-gold transition-colors flex items-center gap-1.5">
                    <i class="fa-brands fa-facebook-f text-brand-gold"></i>
                    <span>Fanpage chính thức</span>
                </a>
            </div>
        </div>
    </div>

    <!-- =========================================================
         HEADER CHÍNH (LOGO GỌN NHỎ + MENU 1 HÀNG DUY NHẤT, KHÔNG NÚT GỌI NGAY)
         ========================================================= -->
    <header id="main-header" class="sticky top-0 z-50 bg-white/98 backdrop-blur border-b border-gray-200 shadow-sm">
        <div class="flatsome-container flex items-center justify-between gap-2 py-2">
            <!-- Logo thu gọn sắc nét -->
            <a href="#trang-chu" class="flex items-center gap-2.5 shrink-0 min-w-0 group">
                <img
                    src="https://lh3.googleusercontent.com/d/1rK_FF7GcMCxICZa4xtyJcjVoyEMi_N-G=w400"
                    data-drive-id="1rK_FF7GcMCxICZa4xtyJcjVoyEMi_N-G"
                    alt="Logo Văn Phòng Công Chứng Đinh Thị Hiền"
                    class="h-10 sm:h-11 lg:h-12 w-auto object-contain rounded-md transition-transform group-hover:scale-105"
                    onerror="handleDriveImgError(this, 'VPCC')"
                >
                <div class="leading-tight">
                    <div class="text-[13px] sm:text-sm lg:text-[15px] font-extrabold text-brand-primary tracking-tight whitespace-nowrap">
                        VPCC ĐINH THỊ HIỀN
                    </div>
                    <div class="text-[10px] sm:text-[11px] font-medium text-gray-500 whitespace-nowrap">
                        Uy tín • Chính xác • Đúng pháp luật
                    </div>
                </div>
            </a>

            <!-- Menu Desktop: Chữ nhỏ gọn, viết liền trên đúng 1 hàng, tuyệt đối không xuống dòng -->
            <nav aria-label="Danh mục chính" class="hidden lg:flex items-center justify-end flex-nowrap gap-0.5 xl:gap-1.5 min-w-0">
                <a href="#trang-chu" class="px-2 xl:px-2.5 py-2 text-[12px] xl:text-[13px] font-semibold text-brand-primary hover:text-brand-light rounded-md transition-colors whitespace-nowrap">
                    Trang chủ
                </a>
                <a href="#gioi-thieu" class="px-2 xl:px-2.5 py-2 text-[12px] xl:text-[13px] font-semibold text-gray-700 hover:text-brand-primary rounded-md transition-colors whitespace-nowrap">
                    Giới thiệu
                </a>

                <!-- Dropdown Dịch vụ công chứng (giống mẫu vpcc.vn) -->
                <div class="nav-item">
                    <a href="#dich-vu" class="px-2 xl:px-2.5 py-2 text-[12px] xl:text-[13px] font-semibold text-gray-700 hover:text-brand-primary rounded-md transition-colors inline-flex items-center gap-1 whitespace-nowrap">
                        <span>Dịch vụ công chứng</span>
                        <i class="fa-solid fa-chevron-down text-[9px] text-gray-400"></i>
                    </a>
                    <div class="nav-dropdown absolute left-0 top-full pt-1 w-64">
                        <div class="bg-white rounded-lg shadow-xl border border-gray-100 py-2 text-[13px]">
                            <a href="#dich-vu" onclick="openServiceDetail(0)" class="block px-4 py-2 text-gray-700 hover:bg-brand-surface hover:text-brand-primary">Công chứng mua bán nhà đất</a>
                            <a href="#dich-vu" onclick="openServiceDetail(1)" class="block px-4 py-2 text-gray-700 hover:bg-brand-surface hover:text-brand-primary">Công chứng hợp đồng ủy quyền</a>
                            <a href="#dich-vu" onclick="openServiceDetail(2)" class="block px-4 py-2 text-gray-700 hover:bg-brand-surface hover:text-brand-primary">Công chứng tặng cho nhà đất</a>
                            <a href="#dich-vu" onclick="openServiceDetail(3)" class="block px-4 py-2 text-gray-700 hover:bg-brand-surface hover:text-brand-primary">Công chứng mua bán ô tô, xe máy</a>
                            <a href="#dich-vu" onclick="openServiceDetail(4)" class="block px-4 py-2 text-gray-700 hover:bg-brand-surface hover:text-brand-primary">Công chứng di chúc</a>
                            <a href="#dich-vu" onclick="openServiceDetail(5)" class="block px-4 py-2 text-gray-700 hover:bg-brand-surface hover:text-brand-primary">Công chứng di sản thừa kế</a>
                            <a href="#dich-vu" onclick="openServiceDetail(6)" class="block px-4 py-2 text-gray-700 hover:bg-brand-surface hover:text-brand-primary">Công chứng hợp đồng thế chấp</a>
                            <a href="#dich-vu" onclick="openServiceDetail(8)" class="block px-4 py-2 text-gray-700 hover:bg-brand-surface hover:text-brand-primary">Hướng dẫn sang tên nhà, đất</a>
                        </div>
                    </div>
                </div>

                <!-- Dropdown Thủ tục công chứng -->
                <div class="nav-item">
                    <a href="#thu-tuc" class="px-2 xl:px-2.5 py-2 text-[12px] xl:text-[13px] font-semibold text-gray-700 hover:text-brand-primary rounded-md transition-colors inline-flex items-center gap-1 whitespace-nowrap">
                        <span>Thủ tục công chứng</span>
                        <i class="fa-solid fa-chevron-down text-[9px] text-gray-400"></i>
                    </a>
                    <div class="nav-dropdown absolute left-0 top-full pt-1 w-72">
                        <div class="bg-white rounded-lg shadow-xl border border-gray-100 py-2 text-[13px]">
                            <a href="#thu-tuc" onclick="selectProcedureTab(0)" class="block px-4 py-2 text-gray-700 hover:bg-brand-surface hover:text-brand-primary">Mua bán, chuyển nhượng tài sản</a>
                            <a href="#thu-tuc" onclick="selectProcedureTab(1)" class="block px-4 py-2 text-gray-700 hover:bg-brand-surface hover:text-brand-primary">Tặng cho & Thế chấp tài sản</a>
                            <a href="#thu-tuc" onclick="selectProcedureTab(2)" class="block px-4 py-2 text-gray-700 hover:bg-brand-surface hover:text-brand-primary">Cho thuê, cho mượn tài sản</a>
                            <a href="#thu-tuc" onclick="selectProcedureTab(3)" class="block px-4 py-2 text-gray-700 hover:bg-brand-surface hover:text-brand-primary">Di chúc & Di sản thừa kế</a>
                            <a href="#thu-tuc" onclick="selectProcedureTab(4)" class="block px-4 py-2 text-gray-700 hover:bg-brand-surface hover:text-brand-primary">Tài sản vợ chồng & Hợp tác góp vốn</a>
                        </div>
                    </div>
                </div>

                <a href="#phi-cong-chung" class="px-2 xl:px-2.5 py-2 text-[12px] xl:text-[13px] font-semibold text-gray-700 hover:text-brand-primary rounded-md transition-colors whitespace-nowrap">
                    Phí công chứng
                </a>
                <a href="#van-ban-phap-luat" class="px-2 xl:px-2.5 py-2 text-[12px] xl:text-[13px] font-semibold text-gray-700 hover:text-brand-primary rounded-md transition-colors whitespace-nowrap">
                    Văn bản pháp luật
                </a>
                <a href="#doi-tac" class="px-2 xl:px-2.5 py-2 text-[12px] xl:text-[13px] font-semibold text-gray-700 hover:text-brand-primary rounded-md transition-colors whitespace-nowrap">
                    Đối tác
                </a>
                <a href="#bai-viet" class="px-2 xl:px-2.5 py-2 text-[12px] xl:text-[13px] font-semibold text-gray-700 hover:text-brand-primary rounded-md transition-colors whitespace-nowrap">
                    Tin tức
                </a>
                <a href="#bao-gia" class="px-2 xl:px-2.5 py-2 text-[12px] xl:text-[13px] font-semibold text-gray-700 hover:text-brand-primary rounded-md transition-colors whitespace-nowrap">
                    Yêu cầu báo giá
                </a>
                <a href="#lien-he" class="px-2 xl:px-2.5 py-2 text-[12px] xl:text-[13px] font-semibold text-gray-700 hover:text-brand-primary rounded-md transition-colors whitespace-nowrap">
                    Liên hệ
                </a>
            </nav>

            <!-- Nút Mở Menu Mobile (Không để nút gọi ngay tránh tràn viền) -->
            <button
                id="mobile-menu-btn"
                type="button"
                aria-label="Mở danh mục"
                onclick="toggleMobileMenu()"
                class="lg:hidden inline-flex items-center justify-center w-10 h-10 rounded-lg border border-gray-200 text-brand-primary hover:bg-brand-surface transition-colors shrink-0"
            >
                <i class="fa-solid fa-bars text-lg"></i>
            </button>
        </div>

        <!-- Thanh Menu Mobile dạng Drawer trượt xuống đẹp & gọn -->
        <div id="mobile-menu" class="hidden lg:hidden bg-white border-t border-gray-200 shadow-lg max-h-[80vh] overflow-y-auto">
            <div class="flatsome-container py-3 flex flex-col divide-y divide-gray-100 text-sm font-medium">
                <a href="#trang-chu" onclick="toggleMobileMenu()" class="py-2.5 px-2 text-brand-primary font-semibold">Trang chủ</a>
                <a href="#gioi-thieu" onclick="toggleMobileMenu()" class="py-2.5 px-2 text-gray-700 hover:text-brand-primary">Giới thiệu Văn phòng</a>
                <a href="#dich-vu" onclick="toggleMobileMenu()" class="py-2.5 px-2 text-gray-700 hover:text-brand-primary">Dịch vụ công chứng</a>
                <a href="#thu-tuc" onclick="toggleMobileMenu()" class="py-2.5 px-2 text-gray-700 hover:text-brand-primary">Thủ tục công chứng</a>
                <a href="#phi-cong-chung" onclick="toggleMobileMenu()" class="py-2.5 px-2 text-gray-700 hover:text-brand-primary">Biểu phí & Thù lao công chứng</a>
                <a href="#van-ban-phap-luat" onclick="toggleMobileMenu()" class="py-2.5 px-2 text-gray-700 hover:text-brand-primary">Văn bản pháp luật</a>
                <a href="#doi-tac" onclick="toggleMobileMenu()" class="py-2.5 px-2 text-gray-700 hover:text-brand-primary">Đối tác tiêu biểu</a>
                <a href="#bai-viet" onclick="toggleMobileMenu()" class="py-2.5 px-2 text-gray-700 hover:text-brand-primary">Tin tức & Kiến thức pháp lý</a>
                <a href="#bao-gia" onclick="toggleMobileMenu()" class="py-2.5 px-2 text-gray-700 hover:text-brand-primary">Gửi yêu cầu & Báo giá</a>
                <a href="#lien-he" onclick="toggleMobileMenu()" class="py-2.5 px-2 text-gray-700 hover:text-brand-primary">Liên hệ & Bản đồ</a>
            </div>
        </div>
    </header>

    <!-- =========================================================
         HERO BANNER TỰ TRƯỢT 2 ẢNH BẰNG NHAU
         1. PHIÊN BẢN MÁY TÍNH (TO RỘNG NHƯ WEB MẪU VPCC.VN)
         2. PHIÊN BẢN ĐIỆN THOẠI THIẾT KẾ RIÊNG (CHỮ NHỎ GỌN NẰM TRỌN TRONG ẢNH)
         ========================================================= -->
    <section id="trang-chu" class="w-full bg-brand-dark">
        <!-- === BANNER MÁY TÍNH (Desktop >= 768px) === -->
        <div class="hidden md:block relative w-full overflow-hidden">
            <div id="desktop-banner-track" class="slide-track">
                <!-- Banner Desktop 1 -->
                <div class="slide-item relative h-[460px] lg:h-[520px] xl:h-[560px] overflow-hidden">
                    <img
                        src="https://lh3.googleusercontent.com/d/1-d9XqYkgFb4m3GtGZAHj8oC6-byG83RQ=w1600"
                        data-drive-id="1-d9XqYkgFb4m3GtGZAHj8oC6-byG83RQ"
                        alt="Văn Phòng Công Chứng Đinh Thị Hiền Đà Nẵng"
                        class="w-full h-full object-cover object-center"
                        onerror="handleDriveImgError(this, 'VPCC Đinh Thị Hiền')"
                    >
                    <div class="absolute inset-0 bg-gradient-to-r from-[#3D0808]/92 via-[#5E1010]/78 to-black/35"></div>
                    <div class="absolute inset-0 flex items-center">
                        <div class="flatsome-container px-8 lg:px-14">
                            <div class="max-w-2xl text-white">
                                <div class="w-16 h-1 bg-brand-gold mb-4 rounded-full"></div>
                                <p class="text-brand-gold font-semibold uppercase tracking-widest text-xs lg:text-sm mb-2">
                                    Văn Phòng Công Chứng Uy Tín Từ Năm 2015
                                </p>
                                <h1 class="text-3xl lg:text-5xl font-extrabold leading-tight mb-4">
                                    VĂN PHÒNG CÔNG CHỨNG<br>ĐINH THỊ HIỀN
                                </h1>
                                <p class="text-sm lg:text-base text-gray-100 leading-relaxed mb-6 max-w-xl">
                                    Chuyên thực hiện công chứng hợp đồng mua bán nhà đất, ủy quyền, tặng cho, di chúc, thừa kế, thế chấp và tư vấn pháp lý chính xác, nhanh chóng, an toàn tuyệt đối.
                                </p>
                                <div class="flex flex-wrap items-center gap-3">
                                    <a href="#bao-gia" class="px-6 py-3 rounded-lg bg-brand-gold hover:bg-[#b58922] text-[#2A0808] font-bold text-sm transition-colors shadow-lg">
                                        Gửi yêu cầu công chứng
                                    </a>
                                    <a href="#dich-vu" class="px-6 py-3 rounded-lg bg-white/15 hover:bg-white/25 border border-white/40 text-white font-semibold text-sm backdrop-blur-sm transition-colors">
                                        Xem danh mục dịch vụ
                                    </a>
                                </div>
                                <div class="mt-6 pt-4 border-t border-white/20 flex flex-wrap gap-6 text-xs lg:text-sm text-white/90">
                                    <span><i class="fa-solid fa-location-dot text-brand-gold mr-1.5"></i>87 Trần Hưng Đạo, Phường Bàn Thạch, TP Đà Nẵng</span>
                                    <span><i class="fa-solid fa-phone text-brand-gold mr-1.5"></i>Hotline: 0914.584.979</span>
                                </div>
                            </div>
                        </div>
                    </div>
                </div>

                <!-- Banner Desktop 2 (Kích thước hoàn toàn bằng Banner 1) -->
                <div class="slide-item relative h-[460px] lg:h-[520px] xl:h-[560px] overflow-hidden">
                    <img
                        src="https://lh3.googleusercontent.com/d/1iR9ahSrOeV9RkzM3_Y7Irn2cOM-Mckhc=w1600"
                        data-drive-id="1iR9ahSrOeV9RkzM3_Y7Irn2cOM-Mckhc"
                        alt="Dịch vụ công chứng nhanh chóng đúng pháp luật"
                        class="w-full h-full object-cover object-center"
                        onerror="handleDriveImgError(this, 'Dịch vụ công chứng')"
                    >
                    <div class="absolute inset-0 bg-gradient-to-r from-[#2E0B0B]/92 via-[#6B1414]/78 to-black/35"></div>
                    <div class="absolute inset-0 flex items-center">
                        <div class="flatsome-container px-8 lg:px-14">
                            <div class="max-w-2xl text-white">
                                <div class="w-16 h-1 bg-brand-gold mb-4 rounded-full"></div>
                                <p class="text-brand-gold font-semibold uppercase tracking-widest text-xs lg:text-sm mb-2">
                                    An Toàn Pháp Lý • Phục Vụ Tận Tâm
                                </p>
                                <h2 class="text-3xl lg:text-5xl font-extrabold leading-tight mb-4">
                                    CÔNG CHỨNG CHUYÊN NGHIỆP<br>HỖ TRỢ NGOÀI TRỤ SỞ
                                </h2>
                                <p class="text-sm lg:text-base text-gray-100 leading-relaxed mb-6 max-w-xl">
                                    Quy trình công chứng minh bạch theo Luật Công chứng, niêm yết biểu phí rõ ràng, hỗ trợ kiểm tra hồ sơ trước qua Zalo và công chứng tận nơi theo quy định pháp luật.
                                </p>
                                <div class="flex flex-wrap items-center gap-3">
                                    <a href="#thu-tuc" class="px-6 py-3 rounded-lg bg-brand-gold hover:bg-[#b58922] text-[#2A0808] font-bold text-sm transition-colors shadow-lg">
                                        Tra cứu thủ tục hồ sơ
                                    </a>
                                    <a href="#phi-cong-chung" class="px-6 py-3 rounded-lg bg-white/15 hover:bg-white/25 border border-white/40 text-white font-semibold text-sm backdrop-blur-sm transition-colors">
                                        Xem biểu phí công chứng
                                    </a>
                                </div>
                                <div class="mt-6 pt-4 border-t border-white/20 flex flex-wrap gap-6 text-xs lg:text-sm text-white/90">
                                    <span><i class="fa-solid fa-shield-halved text-brand-gold mr-1.5"></i>Đội ngũ Công chứng viên giàu kinh nghiệm</span>
                                    <span><i class="fa-solid fa-clock text-brand-gold mr-1.5"></i>Trả kết quả nhanh gọn trong ngày</span>
                                </div>
                            </div>
                        </div>
                    </div>
                </div>
            </div>

            <!-- Nút điều hướng Desktop Banner -->
            <button type="button" aria-label="Slide trước" onclick="moveDesktopSlide(-1)" class="absolute left-3 top-1/2 -translate-y-1/2 w-10 h-10 rounded-full bg-black/40 hover:bg-brand-primary text-white flex items-center justify-center transition-colors">
                <i class="fa-solid fa-chevron-left"></i>
            </button>
            <button type="button" aria-label="Slide tiếp theo" onclick="moveDesktopSlide(1)" class="absolute right-3 top-1/2 -translate-y-1/2 w-10 h-10 rounded-full bg-black/40 hover:bg-brand-primary text-white flex items-center justify-center transition-colors">
                <i class="fa-solid fa-chevron-right"></i>
            </button>
            <div class="absolute bottom-4 left-1/2 -translate-x-1/2 flex items-center gap-2">
                <button type="button" aria-label="Ảnh 1" onclick="goDesktopSlide(0)" id="desk-dot-0" class="w-8 h-2 rounded-full bg-brand-gold transition-all"></button>
                <button type="button" aria-label="Ảnh 2" onclick="goDesktopSlide(1)" id="desk-dot-1" class="w-2.5 h-2 rounded-full bg-white/50 transition-all"></button>
            </div>
        </div>

        <!-- === BANNER ĐIỆN THOẠI THIẾT KẾ RIÊNG (Mobile < 768px) ===
             Thiết kế bố cục gọn, chữ nhỏ rõ ràng, căn giữa gọn gàng nằm trọn 100% bên trong ảnh banner -->
        <div class="block md:hidden relative w-full overflow-hidden">
            <div id="mobile-banner-track" class="slide-track">
                <!-- Banner Mobile 1 (Cố định chiều cao 235px bằng Banner Mobile 2) -->
                <div class="slide-item relative h-[235px] sm:h-[265px] overflow-hidden">
                    <img
                        src="https://lh3.googleusercontent.com/d/1axO-N-QNRze7iKRCHyH28NCiRoZmNSvb=w900"
                        data-drive-id="1axO-N-QNRze7iKRCHyH28NCiRoZmNSvb"
                        alt="Văn Phòng Công Chứng Đinh Thị Hiền Mobile"
                        class="w-full h-full object-cover object-center"
                        onerror="handleDriveImgError(this, 'VPCC Đinh Thị Hiền')"
                    >
                    <div class="absolute inset-0 bg-gradient-to-t from-[#3B0808]/95 via-[#5E1111]/80 to-[#2A0505]/70"></div>
                    <div class="absolute inset-0 flex flex-col justify-center items-center text-center px-5 py-4 text-white">
                        <p class="text-[10px] font-semibold uppercase tracking-wider text-brand-gold mb-1">
                            vpccdinhthihien.com
                        </p>
                        <h1 class="text-[16px] sm:text-[18px] font-extrabold leading-snug mb-1.5 max-w-[95%]">
                            VĂN PHÒNG CÔNG CHỨNG<br>ĐINH THỊ HIỀN
                        </h1>
                        <p class="text-[11px] sm:text-[12px] text-gray-100 leading-relaxed mb-3 max-w-[92%]">
                            Công chứng nhà đất, ủy quyền, di chúc, thừa kế, thế chấp nhanh chóng & đúng pháp luật tại Đà Nẵng.
                        </p>
                        <div class="flex items-center justify-center gap-2">
                            <a href="#bao-gia" class="px-3.5 py-1.5 rounded-md bg-brand-gold text-[#2A0808] font-bold text-[11px]">
                                Yêu cầu báo giá
                            </a>
                            <a href="#dich-vu" class="px-3.5 py-1.5 rounded-md bg-white/15 border border-white/40 text-white font-semibold text-[11px]">
                                Dịch vụ
                            </a>
                        </div>
                    </div>
                </div>

                <!-- Banner Mobile 2 (Chiều cao bằng chính xác Banner Mobile 1) -->
                <div class="slide-item relative h-[235px] sm:h-[265px] overflow-hidden">
                    <img
                        src="https://lh3.googleusercontent.com/d/1HYZqmhzsCQ82vMMxCsA3abpxruPKGTbn=w900"
                        data-drive-id="1HYZqmhzsCQ82vMMxCsA3abpxruPKGTbn"
                        alt="Công chứng nhanh chóng uy tín Đà Nẵng"
                        class="w-full h-full object-cover object-center"
                        onerror="handleDriveImgError(this, 'Công chứng uy tín')"
                    >
                    <div class="absolute inset-0 bg-gradient-to-t from-[#3B0808]/95 via-[#5E1111]/80 to-[#2A0505]/70"></div>
                    <div class="absolute inset-0 flex flex-col justify-center items-center text-center px-5 py-4 text-white">
                        <p class="text-[10px] font-semibold uppercase tracking-wider text-brand-gold mb-1">
                            An toàn pháp lý • Minh bạch biểu phí
                        </p>
                        <h2 class="text-[16px] sm:text-[18px] font-extrabold leading-snug mb-1.5 max-w-[95%]">
                            HỖ TRỢ KIỂM TRA HỒ SƠ<br>CÔNG CHỨNG TẬN NƠI
                        </h2>
                        <p class="text-[11px] sm:text-[12px] text-gray-100 leading-relaxed mb-3 max-w-[92%]">
                            87 Trần Hưng Đạo, KP Mỹ Thạch Tây, P. Bàn Thạch, TP Đà Nẵng • ĐT: 0914.584.979
                        </p>
                        <div class="flex items-center justify-center gap-2">
                            <a href="#thu-tuc" class="px-3.5 py-1.5 rounded-md bg-brand-gold text-[#2A0808] font-bold text-[11px]">
                                Xem thủ tục
                            </a>
                            <a href="#lien-he" class="px-3.5 py-1.5 rounded-md bg-white/15 border border-white/40 text-white font-semibold text-[11px]">
                                Chỉ đường
                            </a>
                        </div>
                    </div>
                </div>
            </div>

            <!-- Chấm chỉ báo Mobile Banner -->
            <div class="absolute bottom-2.5 left-1/2 -translate-x-1/2 flex items-center gap-1.5">
                <button type="button" aria-label="Banner mobile 1" onclick="goMobileSlide(0)" id="mob-dot-0" class="w-5 h-1.5 rounded-full bg-brand-gold transition-all"></button>
                <button type="button" aria-label="Banner mobile 2" onclick="goMobileSlide(1)" id="mob-dot-1" class="w-2 h-1.5 rounded-full bg-white/50 transition-all"></button>
            </div>
        </div>
    </section>

    <!-- =========================================================
         THANH CAM KẾT NHANH (4 Ô GỌN ĐẸP FLATSOME)
         ========================================================= -->
    <section class="bg-brand-surface border-b border-gray-200 py-5">
        <div class="flatsome-container grid grid-cols-2 lg:grid-cols-4 gap-3 sm:gap-4">
            <div class="bg-white rounded-xl p-3.5 sm:p-4 border border-gray-100 shadow-sm flex items-center gap-3">
                <div class="w-10 h-10 rounded-lg bg-brand-primary/10 text-brand-primary flex items-center justify-center shrink-0">
                    <i class="fa-solid fa-scale-balanced text-lg"></i>
                </div>
                <div class="min-w-0">
                    <div class="text-xs sm:text-sm font-bold text-gray-900 leading-tight">Chuẩn mực pháp lý</div>
                    <div class="text-[11px] sm:text-xs text-gray-500 mt-0.5">Đúng quy định Luật Công chứng</div>
                </div>
            </div>
            <div class="bg-white rounded-xl p-3.5 sm:p-4 border border-gray-100 shadow-sm flex items-center gap-3">
                <div class="w-10 h-10 rounded-lg bg-brand-primary/10 text-brand-primary flex items-center justify-center shrink-0">
                    <i class="fa-solid fa-bolt text-lg"></i>
                </div>
                <div class="min-w-0">
                    <div class="text-xs sm:text-sm font-bold text-gray-900 leading-tight">Thủ tục nhanh gọn</div>
                    <div class="text-[11px] sm:text-xs text-gray-500 mt-0.5">Soạn thảo & trả hồ sơ trong ngày</div>
                </div>
            </div>
            <div class="bg-white rounded-xl p-3.5 sm:p-4 border border-gray-100 shadow-sm flex items-center gap-3">
                <div class="w-10 h-10 rounded-lg bg-brand-primary/10 text-brand-primary flex items-center justify-center shrink-0">
                    <i class="fa-solid fa-file-invoice-dollar text-lg"></i>
                </div>
                <div class="min-w-0">
                    <div class="text-xs sm:text-sm font-bold text-gray-900 leading-tight">Biểu phí niêm yết</div>
                    <div class="text-[11px] sm:text-xs text-gray-500 mt-0.5">Công khai, minh bạch theo nhà nước</div>
                </div>
            </div>
            <div class="bg-white rounded-xl p-3.5 sm:p-4 border border-gray-100 shadow-sm flex items-center gap-3">
                <div class="w-10 h-10 rounded-lg bg-brand-primary/10 text-brand-primary flex items-center justify-center shrink-0">
                    <i class="fa-solid fa-house-user text-lg"></i>
                </div>
                <div class="min-w-0">
                    <div class="text-xs sm:text-sm font-bold text-gray-900 leading-tight">Công chứng ngoài trụ sở</div>
                    <div class="text-[11px] sm:text-xs text-gray-500 mt-0.5">Hỗ trợ người cao tuổi, bận rộn</div>
                </div>
            </div>
        </div>
    </section>

    <!-- =========================================================
         PHẦN 1: DANH MỤC DỊCH VỤ CÔNG CHỨNG (GIỐNG MẪU VPCC.VN)
         - SỬ DỤNG ĐỦ 9 ẢNH DỊCH VỤ TỪ GOOGLE DRIVE
         - CHIA 2 CỘT TRÊN ĐIỆN THOẠI, TÊN HIỂN THỊ ĐẦY ĐỦ KHÔNG CẮT CHỮ, KHÔNG NHÃN DÁN
         ========================================================= -->
    <section id="dich-vu" class="py-10 sm:py-14 bg-white">
        <div class="flatsome-container">
            <div class="text-center mb-8">
                <h2 class="section-heading text-xl sm:text-2xl lg:text-3xl font-extrabold text-brand-primary uppercase tracking-tight">
                    Dịch Vụ Công Chứng
                </h2>
                <p class="text-xs sm:text-sm text-gray-600 mt-3 max-w-2xl mx-auto">
                    Văn Phòng Công Chứng Đinh Thị Hiền cung cấp đầy đủ các dịch vụ công chứng hợp đồng, giao dịch bất động sản, dân sự và doanh nghiệp theo quy định pháp luật hiện hành.
                </p>
            </div>

            <!-- Lưới dịch vụ: 2 cột trên điện thoại, 3 cột tablet, 3 cột desktop cân đối 9 dịch vụ -->
            <div id="services-grid" class="grid grid-cols-2 md:grid-cols-3 gap-3 sm:gap-5 lg:gap-6">
                <!-- Nội dung render từ JS để đồng bộ dữ liệu & modal chi tiết -->
            </div>
        </div>
    </section>

    <!-- =========================================================
         PHẦN 2: GIỚI THIỆU VĂN PHÒNG & 4 HÌNH ẢNH THỰC TẾ VĂN PHÒNG
         ========================================================= -->
    <section id="gioi-thieu" class="py-10 sm:py-14 bg-brand-surface border-y border-gray-200">
        <div class="flatsome-container">
            <div class="grid grid-cols-1 lg:grid-cols-12 gap-6 lg:gap-10 items-center">
                <!-- Cột nội dung giới thiệu -->
                <div class="lg:col-span-6">
                    <h2 class="section-heading section-heading-left text-xl sm:text-2xl lg:text-3xl font-extrabold text-brand-primary uppercase mb-4">
                        Giới Thiệu Văn Phòng Công Chứng Đinh Thị Hiền
                    </h2>
                    <p class="text-sm text-gray-700 leading-relaxed mb-3">
                        <strong>Văn Phòng Công Chứng Đinh Thị Hiền</strong> (Mã số thuế: 4001022003, thành lập từ năm 2015) do <strong>Công chứng viên Đinh Thị Hiền</strong> làm Trưởng văn phòng, tọa lạc tại số <strong>87 Trần Hưng Đạo, KP Mỹ Thạch Tây, Phường Bàn Thạch, TP Đà Nẵng</strong>.
                    </p>
                    <p class="text-sm text-gray-700 leading-relaxed mb-4">
                        Với nhiều năm kinh nghiệm trong lĩnh vực công chứng và tư vấn pháp luật, đội ngũ công chứng viên, thư ký nghiệp vụ của văn phòng luôn đặt phương châm <strong>“Chính xác – Nhanh chóng – An toàn pháp lý – Tận tâm phục vụ”</strong> lên hàng đầu, đồng hành cùng cá nhân, hộ gia đình, ngân hàng và doanh nghiệp trong mọi giao dịch quan trọng.
                    </p>

                    <!-- Quy trình công chứng 5 bước giống mẫu vpcc.vn -->
                    <div class="bg-white rounded-xl p-4 sm:p-5 border border-gray-200 shadow-sm">
                        <h3 class="text-sm sm:text-base font-bold text-brand-primary mb-3 flex items-center gap-2">
                            <i class="fa-solid fa-list-check text-brand-gold"></i>
                            <span>Quy trình công chứng chuẩn 5 bước</span>
                        </h3>
                        <ol class="space-y-2 text-xs sm:text-sm text-gray-700">
                            <li class="flex gap-2.5"><span class="w-5 h-5 rounded-full bg-brand-primary text-white text-[11px] font-bold flex items-center justify-center shrink-0 mt-0.5">1</span><span><strong>Tiếp nhận hồ sơ:</strong> Quý khách nộp hồ sơ trực tiếp hoặc gửi trước qua Zalo 0914.584.979 để kiểm tra.</span></li>
                            <li class="flex gap-2.5"><span class="w-5 h-5 rounded-full bg-brand-primary text-white text-[11px] font-bold flex items-center justify-center shrink-0 mt-0.5">2</span><span><strong>Kiểm tra & thụ lý:</strong> Công chứng viên kiểm tra tính hợp pháp của giấy tờ và tình trạng tài sản.</span></li>
                            <li class="flex gap-2.5"><span class="w-5 h-5 rounded-full bg-brand-primary text-white text-[11px] font-bold flex items-center justify-center shrink-0 mt-0.5">3</span><span><strong>Soạn thảo & đọc lại:</strong> Soạn dự thảo hợp đồng, giao dịch để các bên kiểm tra, đọc lại toàn bộ nội dung.</span></li>
                            <li class="flex gap-2.5"><span class="w-5 h-5 rounded-full bg-brand-primary text-white text-[11px] font-bold flex items-center justify-center shrink-0 mt-0.5">4</span><span><strong>Ký chứng nhận:</strong> Đối chiếu bản chính giấy tờ, các bên ký/điểm chỉ trước mặt Công chứng viên.</span></li>
                            <li class="flex gap-2.5"><span class="w-5 h-5 rounded-full bg-brand-primary text-white text-[11px] font-bold flex items-center justify-center shrink-0 mt-0.5">5</span><span><strong>Thu phí & trả kết quả:</strong> Đóng dấu, thu phí theo niêm yết và bàn giao hồ sơ công chứng hoàn chỉnh.</span></li>
                        </ol>
                    </div>
                </div>

                <!-- Cột 4 hình ảnh thực tế Văn phòng từ Google Drive -->
                <div class="lg:col-span-6">
                    <div class="grid grid-cols-2 gap-3 sm:gap-4">
                        <div class="bg-white rounded-xl overflow-hidden border border-gray-200 shadow-sm group cursor-pointer" onclick="openLightbox('https://lh3.googleusercontent.com/d/1-d9XqYkgFb4m3GtGZAHj8oC6-byG83RQ=w1400', 'Trụ sở Văn Phòng Công Chứng Đinh Thị Hiền')">
                            <div class="aspect-[4/3] overflow-hidden bg-gray-100">
                                <img
                                    src="https://lh3.googleusercontent.com/d/1-d9XqYkgFb4m3GtGZAHj8oC6-byG83RQ=w800"
                                    data-drive-id="1-d9XqYkgFb4m3GtGZAHj8oC6-byG83RQ"
                                    alt="Không gian Văn Phòng Công Chứng Đinh Thị Hiền 1"
                                    class="w-full h-full object-cover group-hover:scale-105 transition-transform duration-300"
                                    onerror="handleDriveImgError(this, 'Văn phòng 1')"
                                >
                            </div>
                        </div>
                        <div class="bg-white rounded-xl overflow-hidden border border-gray-200 shadow-sm group cursor-pointer" onclick="openLightbox('https://lh3.googleusercontent.com/d/1iR9ahSrOeV9RkzM3_Y7Irn2cOM-Mckhc=w1400', 'Khu vực tiếp đón và xử lý hồ sơ')">
                            <div class="aspect-[4/3] overflow-hidden bg-gray-100">
                                <img
                                    src="https://lh3.googleusercontent.com/d/1iR9ahSrOeV9RkzM3_Y7Irn2cOM-Mckhc=w800"
                                    data-drive-id="1iR9ahSrOeV9RkzM3_Y7Irn2cOM-Mckhc"
                                    alt="Không gian Văn Phòng Công Chứng Đinh Thị Hiền 2"
                                    class="w-full h-full object-cover group-hover:scale-105 transition-transform duration-300"
                                    onerror="handleDriveImgError(this, 'Văn phòng 2')"
                                >
                            </div>
                        </div>
                        <div class="bg-white rounded-xl overflow-hidden border border-gray-200 shadow-sm group cursor-pointer" onclick="openLightbox('https://lh3.googleusercontent.com/d/1axO-N-QNRze7iKRCHyH28NCiRoZmNSvb=w1400', 'Hoạt động công chứng tại văn phòng')">
                            <div class="aspect-[4/3] overflow-hidden bg-gray-100">
                                <img
                                    src="https://lh3.googleusercontent.com/d/1axO-N-QNRze7iKRCHyH28NCiRoZmNSvb=w800"
                                    data-drive-id="1axO-N-QNRze7iKRCHyH28NCiRoZmNSvb"
                                    alt="Không gian Văn Phòng Công Chứng Đinh Thị Hiền 3"
                                    class="w-full h-full object-cover group-hover:scale-105 transition-transform duration-300"
                                    onerror="handleDriveImgError(this, 'Văn phòng 3')"
                                >
                            </div>
                        </div>
                        <div class="bg-white rounded-xl overflow-hidden border border-gray-200 shadow-sm group cursor-pointer" onclick="openLightbox('https://lh3.googleusercontent.com/d/1HYZqmhzsCQ82vMMxCsA3abpxruPKGTbn=w1400', 'Đội ngũ nhân sự tận tâm chuyên nghiệp')">
                            <div class="aspect-[4/3] overflow-hidden bg-gray-100">
                                <img
                                    src="https://lh3.googleusercontent.com/d/1HYZqmhzsCQ82vMMxCsA3abpxruPKGTbn=w800"
                                    data-drive-id="1HYZqmhzsCQ82vMMxCsA3abpxruPKGTbn"
                                    alt="Không gian Văn Phòng Công Chứng Đinh Thị Hiền 4"
                                    class="w-full h-full object-cover group-hover:scale-105 transition-transform duration-300"
                                    onerror="handleDriveImgError(this, 'Văn phòng 4')"
                                >
                            </div>
                        </div>
                    </div>
                    <p class="text-xs text-gray-500 text-center mt-2.5">
                        Hình ảnh thực tế trụ sở và hoạt động tại Văn Phòng Công Chứng Đinh Thị Hiền (nhấn vào ảnh để xem rõ hơn)
                    </p>
                </div>
            </div>
        </div>
    </section>

    <!-- =========================================================
         PHẦN 3: THỦ TỤC CÔNG CHỨNG & BIỂU PHÍ (THEO CẤU TRÚC MẪU VPCC.VN)
         ========================================================= -->
    <section id="thu-tuc" class="py-10 sm:py-14 bg-white">
        <div class="flatsome-container">
            <div class="text-center mb-8">
                <h2 class="section-heading text-xl sm:text-2xl lg:text-3xl font-extrabold text-brand-primary uppercase">
                    Hướng Dẫn Thủ Tục Công Chứng
                </h2>
                <p class="text-xs sm:text-sm text-gray-600 mt-3 max-w-2xl mx-auto">
                    Quý khách vui lòng chuẩn bị 01 bộ hồ sơ (bản chính + bản sao) theo từng nhóm giao dịch dưới đây để việc công chứng diễn ra nhanh chóng nhất.
                </p>
            </div>

            <!-- Các Tab danh mục thủ tục gọn gàng -->
            <div id="procedure-tabs" class="flex flex-wrap justify-center gap-2 mb-6">
                <!-- Render bằng JS -->
            </div>

            <!-- Khung chi tiết thủ tục -->
            <div id="procedure-content" class="bg-brand-surface rounded-2xl border border-gray-200 p-5 sm:p-7">
                <!-- Render bằng JS -->
            </div>
        </div>
    </section>

    <!-- =========================================================
         PHẦN 4: PHÍ CÔNG CHỨNG & VĂN BẢN PHÁP LUẬT (2 CỘT FLATSOME)
         ========================================================= -->
    <section id="phi-cong-chung" class="py-10 sm:py-14 bg-brand-surface border-y border-gray-200">
        <div class="flatsome-container grid grid-cols-1 lg:grid-cols-12 gap-6 lg:gap-8">
            <!-- Bảng Biểu Phí Công Chứng -->
            <div class="lg:col-span-7 bg-white rounded-2xl border border-gray-200 p-5 sm:p-6 shadow-sm">
                <h2 class="section-heading section-heading-left text-lg sm:text-xl font-extrabold text-brand-primary uppercase mb-4">
                    Biểu Phí Công Chứng Tham Khảo
                </h2>
                <p class="text-xs sm:text-sm text-gray-600 mb-4">
                    Mức thu phí công chứng hợp đồng, giao dịch được áp dụng thống nhất theo quy định của Bộ Tài chính (Thông tư 257/2016/TT-BTC và các văn bản sửa đổi bổ sung).
                </p>
                <div class="overflow-x-auto rounded-lg border border-gray-200">
                    <table class="w-full text-left border-collapse text-xs sm:text-sm">
                        <thead>
                            <tr class="bg-brand-primary text-white">
                                <th class="py-2.5 px-3 font-semibold">Giá trị tài sản / Hợp đồng</th>
                                <th class="py-2.5 px-3 font-semibold">Mức thu phí quy định</th>
                            </tr>
                        </thead>
                        <tbody class="divide-y divide-gray-200 text-gray-700">
                            <tr class="hover:bg-gray-50">
                                <td class="py-2.5 px-3">Dưới 50 triệu đồng</td>
                                <td class="py-2.5 px-3 font-semibold text-brand-primary">50.000 đồng</td>
                            </tr>
                            <tr class="hover:bg-gray-50">
                                <td class="py-2.5 px-3">Từ 50 triệu đến 100 triệu đồng</td>
                                <td class="py-2.5 px-3 font-semibold text-brand-primary">100.000 đồng</td>
                            </tr>
                            <tr class="hover:bg-gray-50">
                                <td class="py-2.5 px-3">Từ trên 100 triệu đến 1 tỷ đồng</td>
                                <td class="py-2.5 px-3 font-semibold text-brand-primary">0,1% giá trị tài sản/hợp đồng</td>
                            </tr>
                            <tr class="hover:bg-gray-50">
                                <td class="py-2.5 px-3">Từ trên 1 tỷ đến 3 tỷ đồng</td>
                                <td class="py-2.5 px-3 font-semibold text-brand-primary">1 triệu đồng + 0,06% phần vượt 1 tỷ</td>
                            </tr>
                            <tr class="hover:bg-gray-50">
                                <td class="py-2.5 px-3">Từ trên 3 tỷ đến 5 tỷ đồng</td>
                                <td class="py-2.5 px-3 font-semibold text-brand-primary">2,2 triệu đồng + 0,05% phần vượt 3 tỷ</td>
                            </tr>
                            <tr class="hover:bg-gray-50">
                                <td class="py-2.5 px-3">Công chứng di chúc, ủy quyền, sao y</td>
                                <td class="py-2.5 px-3 font-semibold text-brand-primary">Theo mức phí không tính theo giá trị</td>
                            </tr>
                        </tbody>
                    </table>
                </div>
                <p class="text-[11px] sm:text-xs text-gray-500 mt-3">
                    * Thù lao soạn thảo hợp đồng, đánh máy, sao chụp và công chứng ngoài trụ sở được niêm yết công khai tại trụ sở văn phòng.
                </p>
            </div>

            <!-- Danh mục Văn bản pháp luật (giống mẫu vpcc.vn) -->
            <div id="van-ban-phap-luat" class="lg:col-span-5 bg-white rounded-2xl border border-gray-200 p-5 sm:p-6 shadow-sm flex flex-col justify-between">
                <div>
                    <h2 class="section-heading section-heading-left text-lg sm:text-xl font-extrabold text-brand-primary uppercase mb-4">
                        Văn Bản Pháp Luật
                    </h2>
                    <ul class="divide-y divide-gray-100 text-xs sm:text-sm">
                        <li class="py-2.5 flex items-start gap-2.5">
                            <i class="fa-solid fa-book-bookmark text-brand-gold mt-1 shrink-0"></i>
                            <button type="button" onclick="openLawModal('Luật Công chứng', 'Quy định về công chứng viên, tổ chức hành nghề công chứng, hành nghề công chứng, thủ tục công chứng hợp đồng, giao dịch và quản lý nhà nước về công chứng.')" class="text-left font-medium text-gray-800 hover:text-brand-primary transition-colors">
                                Luật Công chứng (Văn bản hợp nhất & Luật Công chứng sửa đổi)
                            </button>
                        </li>
                        <li class="py-2.5 flex items-start gap-2.5">
                            <i class="fa-solid fa-book-bookmark text-brand-gold mt-1 shrink-0"></i>
                            <button type="button" onclick="openLawModal('Luật Đất đai', 'Quy định về chế độ sở hữu đất đai, quyền và nghĩa vụ của người sử dụng đất, điều kiện chuyển nhượng, tặng cho, thế chấp, góp vốn bằng quyền sử dụng đất.')" class="text-left font-medium text-gray-800 hover:text-brand-primary transition-colors">
                                Luật Đất đai & Nghị định hướng dẫn thi hành
                            </button>
                        </li>
                        <li class="py-2.5 flex items-start gap-2.5">
                            <i class="fa-solid fa-book-bookmark text-brand-gold mt-1 shrink-0"></i>
                            <button type="button" onclick="openLawModal('Luật Nhà ở', 'Quy định về sở hữu, phát triển, quản lý vận hành, sử dụng nhà ở, giao dịch về mua bán, cho thuê, tặng cho, đổi, thế chấp nhà ở.')" class="text-left font-medium text-gray-800 hover:text-brand-primary transition-colors">
                                Luật Nhà ở và quy định giao dịch bất động sản
                            </button>
                        </li>
                        <li class="py-2.5 flex items-start gap-2.5">
                            <i class="fa-solid fa-book-bookmark text-brand-gold mt-1 shrink-0"></i>
                            <button type="button" onclick="openLawModal('Bộ luật Dân sự', 'Quy định địa vị pháp lý, chuẩn mực ứng xử, quyền và nghĩa vụ nhân thân, tài sản, hợp đồng, ủy quyền, di chúc và thừa kế.')" class="text-left font-medium text-gray-800 hover:text-brand-primary transition-colors">
                                Bộ luật Dân sự về hợp đồng, di chúc và thừa kế
                            </button>
                        </li>
                        <li class="py-2.5 flex items-start gap-2.5">
                            <i class="fa-solid fa-book-bookmark text-brand-gold mt-1 shrink-0"></i>
                            <button type="button" onclick="openLawModal('Luật Hôn nhân và Gia đình', 'Quy định về chế độ tài sản chung, tài sản riêng của vợ chồng, thỏa thuận phân chia hoặc nhập tài sản chung.')" class="text-left font-medium text-gray-800 hover:text-brand-primary transition-colors">
                                Luật Hôn nhân và Gia đình về tài sản vợ chồng
                            </button>
                        </li>
                        <li class="py-2.5 flex items-start gap-2.5">
                            <i class="fa-solid fa-book-bookmark text-brand-gold mt-1 shrink-0"></i>
                            <button type="button" onclick="openLawModal('Nghị định 21/2021/NĐ-CP về Giao dịch bảo đảm', 'Quy định thi hành Bộ luật Dân sự về bảo đảm thực hiện nghĩa vụ: thế chấp, cầm cố, bảo lãnh tài sản tại ngân hàng và tổ chức tín dụng.')" class="text-left font-medium text-gray-800 hover:text-brand-primary transition-colors">
                                Nghị định 21/2021/NĐ-CP về Giao dịch bảo đảm
                            </button>
                        </li>
                    </ul>
                </div>
                <div class="mt-4 pt-3 border-t border-gray-100">
                    <a href="#bao-gia" class="inline-flex items-center gap-2 text-xs sm:text-sm font-semibold text-brand-primary hover:underline">
                        <span>Cần giải đáp quy định pháp luật? Gửi câu hỏi ngay</span>
                        <i class="fa-solid fa-arrow-right text-xs"></i>
                    </a>
                </div>
            </div>
        </div>
    </section>

    <!-- =========================================================
         PHẦN 5: DANH MỤC CÁC ĐỐI TÁC (NGÂN HÀNG & TỔ CHỨC TÀI CHÍNH)
         ========================================================= -->
    <section id="doi-tac" class="py-10 sm:py-12 bg-white">
        <div class="flatsome-container">
            <div class="text-center mb-7">
                <h2 class="section-heading text-xl sm:text-2xl lg:text-3xl font-extrabold text-brand-primary uppercase">
                    Đối Tác Tin Cậy
                </h2>
                <p class="text-xs sm:text-sm text-gray-600 mt-3 max-w-2xl mx-auto">
                    Văn Phòng Công Chứng Đinh Thị Hiền thường xuyên phối hợp xử lý hồ sơ thế chấp, vay vốn và giao dịch bất động sản cùng các ngân hàng, doanh nghiệp uy tín trên địa bàn.
                </p>
            </div>

            <div class="grid grid-cols-2 sm:grid-cols-4 lg:grid-cols-8 gap-3">
                <div class="bg-brand-surface hover:bg-white rounded-xl border border-gray-200 hover:border-brand-primary/40 p-3.5 flex flex-col items-center justify-center text-center transition-all shadow-sm">
                    <div class="w-9 h-9 rounded-full bg-[#006A4E]/10 text-[#006A4E] flex items-center justify-center mb-1.5 font-extrabold text-xs">VCB</div>
                    <span class="text-xs font-bold text-gray-800">Vietcombank</span>
                </div>
                <div class="bg-brand-surface hover:bg-white rounded-xl border border-gray-200 hover:border-brand-primary/40 p-3.5 flex flex-col items-center justify-center text-center transition-all shadow-sm">
                    <div class="w-9 h-9 rounded-full bg-[#00529B]/10 text-[#00529B] flex items-center justify-center mb-1.5 font-extrabold text-xs">BIDV</div>
                    <span class="text-xs font-bold text-gray-800">Ngân hàng BIDV</span>
                </div>
                <div class="bg-brand-surface hover:bg-white rounded-xl border border-gray-200 hover:border-brand-primary/40 p-3.5 flex flex-col items-center justify-center text-center transition-all shadow-sm">
                    <div class="w-9 h-9 rounded-full bg-[#005BAC]/10 text-[#005BAC] flex items-center justify-center mb-1.5 font-extrabold text-xs">CTG</div>
                    <span class="text-xs font-bold text-gray-800">VietinBank</span>
                </div>
                <div class="bg-brand-surface hover:bg-white rounded-xl border border-gray-200 hover:border-brand-primary/40 p-3.5 flex flex-col items-center justify-center text-center transition-all shadow-sm">
                    <div class="w-9 h-9 rounded-full bg-[#AE1C3F]/10 text-[#AE1C3F] flex items-center justify-center mb-1.5 font-extrabold text-xs">AGR</div>
                    <span class="text-xs font-bold text-gray-800">Agribank</span>
                </div>
                <div class="bg-brand-surface hover:bg-white rounded-xl border border-gray-200 hover:border-brand-primary/40 p-3.5 flex flex-col items-center justify-center text-center transition-all shadow-sm">
                    <div class="w-9 h-9 rounded-full bg-[#141ED2]/10 text-[#141ED2] flex items-center justify-center mb-1.5 font-extrabold text-xs">MB</div>
                    <span class="text-xs font-bold text-gray-800">MB Bank</span>
                </div>
                <div class="bg-brand-surface hover:bg-white rounded-xl border border-gray-200 hover:border-brand-primary/40 p-3.5 flex flex-col items-center justify-center text-center transition-all shadow-sm">
                    <div class="w-9 h-9 rounded-full bg-[#E11D48]/10 text-[#E11D48] flex items-center justify-center mb-1.5 font-extrabold text-xs">TCB</div>
                    <span class="text-xs font-bold text-gray-800">Techcombank</span>
                </div>
                <div class="bg-brand-surface hover:bg-white rounded-xl border border-gray-200 hover:border-brand-primary/40 p-3.5 flex flex-col items-center justify-center text-center transition-all shadow-sm">
                    <div class="w-9 h-9 rounded-full bg-[#0066B3]/10 text-[#0066B3] flex items-center justify-center mb-1.5 font-extrabold text-xs">STB</div>
                    <span class="text-xs font-bold text-gray-800">Sacombank</span>
                </div>
                <div class="bg-brand-surface hover:bg-white rounded-xl border border-gray-200 hover:border-brand-primary/40 p-3.5 flex flex-col items-center justify-center text-center transition-all shadow-sm">
                    <div class="w-9 h-9 rounded-full bg-[#008446]/10 text-[#008446] flex items-center justify-center mb-1.5 font-extrabold text-xs">VPB</div>
                    <span class="text-xs font-bold text-gray-800">VPBank</span>
                </div>
            </div>
        </div>
    </section>

    <!-- =========================================================
         PHẦN 6: DANH MỤC BÀI VIẾT & TIN TỨC PHÁP LÝ TRANG CHỦ
         ========================================================= -->
    <section id="bai-viet" class="py-10 sm:py-14 bg-brand-surface border-t border-gray-200">
        <div class="flatsome-container">
            <div class="text-center mb-8">
                <h2 class="section-heading text-xl sm:text-2xl lg:text-3xl font-extrabold text-brand-primary uppercase">
                    Bài Viết & Kiến Thức Công Chứng
                </h2>
                <p class="text-xs sm:text-sm text-gray-600 mt-3 max-w-2xl mx-auto">
                    Cập nhật hướng dẫn thực tế, lưu ý quan trọng khi công chứng chuyển nhượng nhà đất, thừa kế, ủy quyền và bảo vệ quyền lợi hợp pháp của quý khách.
                </p>
            </div>

            <div id="articles-grid" class="grid grid-cols-2 lg:grid-cols-4 gap-3 sm:gap-5">
                <!-- Render bằng JS -->
            </div>
        </div>
    </section>

    <!-- =========================================================
         PHẦN 7: FORM YÊU CẦU CÔNG CHỨNG & BÁO GIÁ TRANG CHỦ
         ========================================================= -->
    <section id="bao-gia" class="py-10 sm:py-14 bg-white border-t border-gray-200">
        <div class="flatsome-container">
            <div class="bg-gradient-to-br from-brand-dark via-brand-primary to-[#5E1111] rounded-2xl p-5 sm:p-8 lg:p-10 text-white shadow-xl">
                <div class="grid grid-cols-1 lg:grid-cols-12 gap-6 lg:gap-10 items-center">
                    <div class="lg:col-span-5">
                        <p class="text-brand-gold font-bold uppercase tracking-wider text-xs mb-2">
                            Tư vấn miễn phí • Báo phí minh bạch
                        </p>
                        <h2 class="text-2xl sm:text-3xl font-extrabold leading-tight mb-3">
                            GỬI YÊU CẦU CÔNG CHỨNG & NHẬN BÁO GIÁ
                        </h2>
                        <p class="text-xs sm:text-sm text-white/90 leading-relaxed mb-5">
                            Quý khách cần kiểm tra trước thành phần hồ sơ, dự toán phí công chứng hoặc đặt lịch công chứng nhanh, công chứng ngoài trụ sở? Hãy để lại thông tin, Công chứng viên Văn Phòng Công Chứng Đinh Thị Hiền sẽ liên hệ tư vấn ngay.
                        </p>
                        <div class="space-y-3 text-xs sm:text-sm">
                            <div class="flex items-center gap-3">
                                <span class="w-9 h-9 rounded-lg bg-white/15 flex items-center justify-center text-brand-gold shrink-0">
                                    <i class="fa-solid fa-phone-volume"></i>
                                </span>
                                <div>
                                    <div class="text-white/75 text-xs">Hotline / Zalo hỗ trợ nhanh</div>
                                    <a href="tel:0914584979" class="font-bold text-base hover:text-brand-gold">0914.584.979</a>
                                </div>
                            </div>
                            <div class="flex items-center gap-3">
                                <span class="w-9 h-9 rounded-lg bg-white/15 flex items-center justify-center text-brand-gold shrink-0">
                                    <i class="fa-solid fa-location-dot"></i>
                                </span>
                                <div>
                                    <div class="text-white/75 text-xs">Trụ sở tiếp nhận hồ sơ</div>
                                    <div class="font-medium">87 Trần Hưng Đạo, KP Mỹ Thạch Tây, P. Bàn Thạch, TP Đà Nẵng</div>
                                </div>
                            </div>
                        </div>
                    </div>

                    <div class="lg:col-span-7 bg-white rounded-xl p-5 sm:p-6 text-gray-800 shadow-lg">
                        <form id="quote-form" onsubmit="submitQuoteForm(event)" class="space-y-4">
                            <div class="grid grid-cols-1 sm:grid-cols-2 gap-4">
                                <div>
                                    <label for="customer-name" class="block text-xs font-semibold text-gray-700 mb-1">Họ và tên <span class="text-red-600">*</span></label>
                                    <input id="customer-name" type="text" required placeholder="Nhập họ tên của quý khách" class="w-full px-3.5 py-2.5 text-sm rounded-lg border border-gray-300 focus:border-brand-primary focus:ring-2 focus:ring-brand-primary/20 outline-none">
                                </div>
                                <div>
                                    <label for="customer-phone" class="block text-xs font-semibold text-gray-700 mb-1">Số điện thoại / Zalo <span class="text-red-600">*</span></label>
                                    <input id="customer-phone" type="tel" required placeholder="Ví dụ: 0914 584 979" class="w-full px-3.5 py-2.5 text-sm rounded-lg border border-gray-300 focus:border-brand-primary focus:ring-2 focus:ring-brand-primary/20 outline-none">
                                </div>
                            </div>
                            <div class="grid grid-cols-1 sm:grid-cols-2 gap-4">
                                <div>
                                    <label for="service-type" class="block text-xs font-semibold text-gray-700 mb-1">Loại dịch vụ công chứng</label>
                                    <select id="service-type" class="w-full px-3.5 py-2.5 text-sm rounded-lg border border-gray-300 bg-white focus:border-brand-primary focus:ring-2 focus:ring-brand-primary/20 outline-none">
                                        <option value="Công chứng mua bán, chuyển nhượng nhà đất">Công chứng mua bán, chuyển nhượng nhà đất</option>
                                        <option value="Công chứng hợp đồng ủy quyền">Công chứng hợp đồng ủy quyền</option>
                                        <option value="Công chứng tặng cho nhà đất">Công chứng tặng cho nhà đất</option>
                                        <option value="Công chứng mua bán ô tô, xe máy">Công chứng mua bán ô tô, xe máy</option>
                                        <option value="Công chứng di chúc">Công chứng di chúc</option>
                                        <option value="Công chứng di sản thừa kế">Công chứng di sản thừa kế</option>
                                        <option value="Công chứng hợp đồng thế chấp">Công chứng hợp đồng thế chấp</option>
                                        <option value="Công chứng hợp đồng cho thuê, cho mượn">Công chứng hợp đồng cho thuê, cho mượn</option>
                                        <option value="Hướng dẫn sang tên & Công chứng ngoài trụ sở">Hướng dẫn sang tên & Công chứng ngoài trụ sở</option>
                                    </select>
                                </div>
                                <div>
                                    <label for="appointment-date" class="block text-xs font-semibold text-gray-700 mb-1">Thời gian dự kiến</label>
                                    <input id="appointment-date" type="date" class="w-full px-3.5 py-2.5 text-sm rounded-lg border border-gray-300 focus:border-brand-primary focus:ring-2 focus:ring-brand-primary/20 outline-none">
                                </div>
                            </div>
                            <div>
                                <label for="customer-note" class="block text-xs font-semibold text-gray-700 mb-1">Nội dung yêu cầu / Giá trị giao dịch dự kiến</label>
                                <textarea id="customer-note" rows="3" placeholder="Mô tả sơ bộ nhu cầu công chứng để văn phòng hướng dẫn giấy tờ cần mang theo và dự toán biểu phí chính xác..." class="w-full px-3.5 py-2.5 text-sm rounded-lg border border-gray-300 focus:border-brand-primary focus:ring-2 focus:ring-brand-primary/20 outline-none"></textarea>
                            </div>
                            <button type="submit" class="w-full py-3 px-6 rounded-lg bg-brand-primary hover:bg-brand-dark text-white font-bold text-sm transition-colors shadow-md flex items-center justify-center gap-2">
                                <i class="fa-solid fa-paper-plane"></i>
                                <span>Gửi yêu cầu tư vấn & báo giá ngay</span>
                            </button>
                        </form>
                    </div>
                </div>
            </div>
        </div>
    </section>

    <!-- =========================================================
         PHẦN 8: KẾT NỐI FANPAGE FACEBOOK & BẢN ĐỒ GOOGLE MAPS NGOÀI TRANG CHỦ
         ========================================================= -->
    <section id="lien-he" class="py-10 sm:py-14 bg-brand-surface border-t border-gray-200">
        <div class="flatsome-container">
            <div class="text-center mb-8">
                <h2 class="section-heading text-xl sm:text-2xl lg:text-3xl font-extrabold text-brand-primary uppercase">
                    Kết Nối Fanpage & Bản Đồ Đường Đi
                </h2>
                <p class="text-xs sm:text-sm text-gray-600 mt-3 max-w-2xl mx-auto">
                    Theo dõi Fanpage chính thức để cập nhật thông báo mới nhất và xem vị trí Google Maps đến trực tiếp trụ sở Văn Phòng Công Chứng Đinh Thị Hiền.
                </p>
            </div>

            <div class="grid grid-cols-1 lg:grid-cols-12 gap-6 items-stretch">
                <!-- Cột Trái: Fanpage Facebook ngoài trang chủ -->
                <div class="lg:col-span-5 bg-white rounded-2xl border border-gray-200 shadow-sm p-4 sm:p-5 flex flex-col justify-between">
                    <div>
                        <div class="flex items-center justify-between gap-2 pb-3 mb-4 border-b border-gray-100">
                            <div class="flex items-center gap-2.5">
                                <span class="w-9 h-9 rounded-full bg-[#1877F2] text-white flex items-center justify-center shrink-0">
                                    <i class="fa-brands fa-facebook-f text-base"></i>
                                </span>
                                <div>
                                    <h3 class="text-sm sm:text-base font-bold text-gray-900">Fanpage Facebook Chính Thức</h3>
                                    <p class="text-xs text-gray-500">Văn Phòng Công Chứng Đinh Thị Hiền</p>
                                </div>
                            </div>
                        </div>

                        <!-- Khung nhúng Facebook Page Plugin + giao diện thẻ hiển thị trực quan -->
                        <div class="rounded-xl overflow-hidden border border-gray-200 bg-gray-50 mb-4">
                            <iframe
                                title="Fanpage Văn Phòng Công Chứng Đinh Thị Hiền"
                                src="https://www.facebook.com/plugins/page.php?href=https%3A%2F%2Fwww.facebook.com%2Fprofile.php%3Fid%3D100063530455783&tabs=timeline&width=500&height=300&small_header=false&adapt_container_width=true&hide_cover=false&show_facepile=true"
                                class="w-full h-[300px] border-0"
                                scrolling="no"
                                frameborder="0"
                                allowfullscreen="true"
                                allow="autoplay; clipboard-write; encrypted-media; picture-in-picture; web-share"
                                loading="lazy"
                            ></iframe>
                        </div>
                    </div>

                    <div class="bg-brand-surface rounded-xl p-3.5 border border-gray-200 flex flex-wrap items-center justify-between gap-3">
                        <div class="flex items-center gap-2.5 min-w-0">
                            <img
                                src="https://lh3.googleusercontent.com/d/1rK_FF7GcMCxICZa4xtyJcjVoyEMi_N-G=w200"
                                data-drive-id="1rK_FF7GcMCxICZa4xtyJcjVoyEMi_N-G"
                                alt="Avatar Fanpage VPCC Đinh Thị Hiền"
                                class="w-10 h-10 rounded-full object-contain bg-white border border-gray-200 p-0.5 shrink-0"
                                onerror="handleDriveImgError(this, 'VPCC')"
                            >
                            <div class="min-w-0">
                                <div class="text-xs sm:text-sm font-bold text-gray-900 truncate">Văn Phòng Công Chứng Đinh Thị Hiền</div>
                                <div class="text-[11px] text-gray-500">Nhắn tin tư vấn hồ sơ nhanh qua Messenger</div>
                            </div>
                        </div>
                        <a
                            href="https://www.facebook.com/profile.php?id=100063530455783"
                            target="_blank"
                            rel="noopener noreferrer"
                            class="px-4 py-2 rounded-lg bg-[#1877F2] hover:bg-[#1465CC] text-white text-xs font-bold transition-colors whitespace-nowrap"
                        >
                            Truy cập Fanpage
                        </a>
                    </div>
                </div>

                <!-- Cột Phải: Bản đồ Google Maps trực quan ngoài trang chủ -->
                <div class="lg:col-span-7 bg-white rounded-2xl border border-gray-200 shadow-sm p-4 sm:p-5 flex flex-col justify-between">
                    <div>
                        <div class="flex flex-wrap items-center justify-between gap-2 pb-3 mb-4 border-b border-gray-100">
                            <div class="flex items-center gap-2.5">
                                <span class="w-9 h-9 rounded-full bg-brand-primary text-white flex items-center justify-center shrink-0">
                                    <i class="fa-solid fa-map-location-dot text-base"></i>
                                </span>
                                <div>
                                    <h3 class="text-sm sm:text-base font-bold text-gray-900">Bản Đồ Google Maps Trụ Sở</h3>
                                    <p class="text-xs text-gray-500">87 Trần Hưng Đạo, KP Mỹ Thạch Tây, Phường Bàn Thạch, TP Đà Nẵng</p>
                                </div>
                            </div>
                            <a
                                href="https://share.google/9v41h7PskesZQICfk"
                                target="_blank"
                                rel="noopener noreferrer"
                                class="px-3.5 py-2 rounded-lg bg-brand-primary hover:bg-brand-dark text-white text-xs font-semibold transition-colors inline-flex items-center gap-1.5"
                            >
                                <i class="fa-solid fa-diamond-turn-right"></i>
                                <span>Chỉ đường Google Maps</span>
                            </a>
                        </div>

                        <!-- Khung Google Maps trực tiếp ngoài trang chủ -->
                        <div class="rounded-xl overflow-hidden border border-gray-200 h-[300px] sm:h-[340px] w-full">
                            <iframe
                                title="Bản đồ Văn Phòng Công Chứng Đinh Thị Hiền"
                                src="https://maps.google.com/maps?q=V%C4%83n%20Ph%C3%B2ng%20C%C3%B4ng%20Ch%E1%BB%A9ng%20%C4%90inh%20Th%E1%BB%8B%20Hi%E1%BB%81n%2087%20Tr%E1%BA%A7n%20H%C6%B0ng%20%C4%90%E1%BA%A1o&t=&z=16&ie=UTF8&iwloc=&output=embed"
                                class="w-full h-full border-0"
                                allowfullscreen=""
                                loading="lazy"
                                referrerpolicy="no-referrer-when-downgrade"
                            ></iframe>
                        </div>
                    </div>

                    <div class="mt-4 grid grid-cols-1 sm:grid-cols-2 gap-3 text-xs text-gray-700">
                        <div class="bg-brand-surface rounded-lg p-3 border border-gray-200 flex items-center gap-2.5">
                            <i class="fa-solid fa-phone text-brand-primary"></i>
                            <span><strong>Hotline:</strong> <a href="tel:0914584979" class="text-brand-primary font-bold">0914.584.979</a></span>
                        </div>
                        <div class="bg-brand-surface rounded-lg p-3 border border-gray-200 flex items-center gap-2.5">
                            <i class="fa-solid fa-globe text-brand-primary"></i>
                            <span><strong>Website:</strong> vpccdinhthihien.com</span>
                        </div>
                    </div>
                </div>
            </div>
        </div>
    </section>

    <!-- =========================================================
         FOOTER CHUẨN FLATSOME (4 CỘT GỌN ĐẸP, ĐỒNG BỘ MÀU LOGO)
         ========================================================= -->
    <footer class="bg-[#240909] text-gray-200 pt-10 pb-6 border-t-4 border-brand-gold">
        <div class="flatsome-container">
            <div class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-12 gap-7 pb-8 border-b border-white/15">
                <!-- Cột 1: Thông tin trụ sở -->
                <div class="lg:col-span-4">
                    <div class="flex items-center gap-3 mb-4">
                        <img
                            src="https://lh3.googleusercontent.com/d/1rK_FF7GcMCxICZa4xtyJcjVoyEMi_N-G=w300"
                            data-drive-id="1rK_FF7GcMCxICZa4xtyJcjVoyEMi_N-G"
                            alt="Logo Văn Phòng Công Chứng Đinh Thị Hiền"
                            class="h-11 w-auto object-contain bg-white rounded-md p-1"
                            onerror="handleDriveImgError(this, 'VPCC')"
                        >
                        <div>
                            <div class="text-sm font-extrabold text-white">VĂN PHÒNG CÔNG CHỨNG</div>
                            <div class="text-base font-extrabold text-brand-gold">ĐINH THỊ HIỀN</div>
                        </div>
                    </div>
                    <ul class="space-y-2 text-xs sm:text-sm text-gray-300">
                        <li class="flex items-start gap-2">
                            <i class="fa-solid fa-location-dot text-brand-gold mt-1 shrink-0"></i>
                            <span>87 Trần Hưng Đạo, KP Mỹ Thạch Tây, Phường Bàn Thạch, TP Đà Nẵng</span>
                        </li>
                        <li class="flex items-center gap-2">
                            <i class="fa-solid fa-phone text-brand-gold shrink-0"></i>
                            <a href="tel:0914584979" class="hover:text-brand-gold font-semibold">0914.584.979</a>
                        </li>
                        <li class="flex items-center gap-2">
                            <i class="fa-solid fa-id-card text-brand-gold shrink-0"></i>
                            <span>Mã số thuế: 4001022003</span>
                        </li>
                        <li class="flex items-center gap-2">
                            <i class="fa-solid fa-globe text-brand-gold shrink-0"></i>
                            <span>Website: vpccdinhthihien.com</span>
                        </li>
                    </ul>
                </div>

                <!-- Cột 2: Dịch vụ chính -->
                <div class="lg:col-span-3">
                    <h4 class="text-sm font-bold text-white uppercase tracking-wide mb-3 pb-2 border-b border-brand-gold/40">
                        Dịch vụ công chứng
                    </h4>
                    <ul class="space-y-2 text-xs sm:text-sm text-gray-300">
                        <li><a href="#dich-vu" onclick="openServiceDetail(0)" class="hover:text-brand-gold transition-colors">Công chứng mua bán nhà đất</a></li>
                        <li><a href="#dich-vu" onclick="openServiceDetail(1)" class="hover:text-brand-gold transition-colors">Công chứng hợp đồng ủy quyền</a></li>
                        <li><a href="#dich-vu" onclick="openServiceDetail(2)" class="hover:text-brand-gold transition-colors">Công chứng tặng cho nhà đất</a></li>
                        <li><a href="#dich-vu" onclick="openServiceDetail(4)" class="hover:text-brand-gold transition-colors">Công chứng di chúc & thừa kế</a></li>
                        <li><a href="#dich-vu" onclick="openServiceDetail(6)" class="hover:text-brand-gold transition-colors">Công chứng hợp đồng thế chấp</a></li>
                    </ul>
                </div>

                <!-- Cột 3: Danh mục thông tin -->
                <div class="lg:col-span-2">
                    <h4 class="text-sm font-bold text-white uppercase tracking-wide mb-3 pb-2 border-b border-brand-gold/40">
                        Danh mục
                    </h4>
                    <ul class="space-y-2 text-xs sm:text-sm text-gray-300">
                        <li><a href="#gioi-thieu" class="hover:text-brand-gold transition-colors">Giới thiệu</a></li>
                        <li><a href="#thu-tuc" class="hover:text-brand-gold transition-colors">Thủ tục công chứng</a></li>
                        <li><a href="#phi-cong-chung" class="hover:text-brand-gold transition-colors">Phí công chứng</a></li>
                        <li><a href="#van-ban-phap-luat" class="hover:text-brand-gold transition-colors">Văn bản pháp luật</a></li>
                        <li><a href="#doi-tac" class="hover:text-brand-gold transition-colors">Đối tác</a></li>
                        <li><a href="#bai-viet" class="hover:text-brand-gold transition-colors">Tin tức & Bài viết</a></li>
                    </ul>
                </div>

                <!-- Cột 4: Giờ làm việc -->
                <div class="lg:col-span-3">
                    <h4 class="text-sm font-bold text-white uppercase tracking-wide mb-3 pb-2 border-b border-brand-gold/40">
                        Thời gian làm việc
                    </h4>
                    <div class="space-y-2 text-xs sm:text-sm text-gray-300">
                        <p><strong class="text-white">Thứ 2 – Thứ 6:</strong><br>Sáng: 07:30 – 11:30 | Chiều: 13:30 – 17:00</p>
                        <p><strong class="text-white">Thứ 7:</strong><br>Sáng: 07:30 – 11:30</p>
                        <p class="text-brand-gold text-xs pt-1">
                            Hỗ trợ công chứng ngoài giờ hành chính & ngoài trụ sở theo lịch hẹn trước.
                        </p>
                    </div>
                </div>
            </div>

            <div class="pt-5 flex flex-col sm:flex-row items-center justify-between gap-2 text-xs text-gray-400">
                <div>© 2026 Văn Phòng Công Chứng Đinh Thị Hiền (vpccdinhthihien.com). Bảo lưu mọi quyền.</div>
                <div>Trưởng Văn phòng: Công chứng viên Đinh Thị Hiền</div>
            </div>
        </div>
    </footer>

    <!-- =========================================================
         CÁC NÚT LIÊN HỆ NỔI BẬT: ZALO, FACEBOOK, HOTLINE
         TƯƠNG THÍCH MƯỢT MÀ TRÊN CẢ MÁY TÍNH VÀ ĐIỆN THOẠI
         ========================================================= -->
    <div class="fixed right-3 sm:right-5 bottom-4 sm:bottom-6 z-50 flex flex-col items-end gap-2.5">
        <!-- Nút Zalo nổi bật -->
        <a
            href="https://zalo.me/0914584979"
            target="_blank"
            rel="noopener noreferrer"
            aria-label="Chat Zalo 0914.584.979"
            class="group flex items-center gap-2 bg-[#0068FF] hover:bg-[#0055D4] text-white rounded-full shadow-lg px-3 py-2.5 sm:px-3.5 transition-all"
        >
            <span class="w-6 h-6 rounded-full bg-white text-[#0068FF] font-extrabold text-[10px] flex items-center justify-center shrink-0">Zalo</span>
            <span class="hidden sm:inline text-xs font-bold pr-1">Chat Zalo</span>
        </a>

        <!-- Nút Facebook nổi bật -->
        <a
            href="https://www.facebook.com/profile.php?id=100063530455783"
            target="_blank"
            rel="noopener noreferrer"
            aria-label="Fanpage Facebook"
            class="group flex items-center gap-2 bg-[#1877F2] hover:bg-[#1362C7] text-white rounded-full shadow-lg px-3 py-2.5 sm:px-3.5 transition-all"
        >
            <i class="fa-brands fa-facebook-f w-6 h-6 rounded-full bg-white/20 flex items-center justify-center text-xs shrink-0"></i>
            <span class="hidden sm:inline text-xs font-bold pr-1">Facebook</span>
        </a>

        <!-- Nút Hotline nổi bật có hiệu ứng nhận diện -->
        <a
            href="tel:0914584979"
            aria-label="Gọi Hotline 0914.584.979"
            class="hotline-pulse flex items-center gap-2 bg-brand-primary hover:bg-brand-dark text-white rounded-full shadow-xl px-3.5 py-2.5 sm:px-4 border border-brand-gold/60 transition-all"
        >
            <i class="fa-solid fa-phone-volume text-brand-gold text-sm shrink-0"></i>
            <span class="text-xs sm:text-sm font-extrabold tracking-tight">0914.584.979</span>
        </a>
    </div>

    <!-- =========================================================
         MODAL CHI TIẾT DỊCH VỤ / BÀI VIẾT / PHÁP LUẬT (KHÔNG DÙNG ALERT)
         ========================================================= -->
    <div id="detail-modal" class="hidden fixed inset-0 z-[80] bg-black/65 backdrop-blur-xs flex items-center justify-center p-3 sm:p-5" onclick="closeDetailModal(event)">
        <div class="bg-white rounded-2xl max-w-2xl w-full max-h-[88vh] overflow-y-auto shadow-2xl border border-gray-200" onclick="event.stopPropagation()">
            <div class="sticky top-0 bg-brand-primary text-white px-5 py-3.5 flex items-center justify-between gap-3">
                <h3 id="modal-title" class="text-sm sm:text-base font-bold leading-snug">Chi tiết thông tin</h3>
                <button type="button" onclick="hideDetailModal()" class="w-8 h-8 rounded-full bg-white/15 hover:bg-white/25 flex items-center justify-center shrink-0">
                    <i class="fa-solid fa-xmark"></i>
                </button>
            </div>
            <div id="modal-body" class="p-5 sm:p-6 text-sm text-gray-700 leading-relaxed space-y-3"></div>
            <div class="px-5 py-3.5 bg-brand-surface border-t border-gray-200 flex flex-wrap items-center justify-between gap-3">
                <span class="text-xs text-gray-600">Cần tư vấn chi tiết hồ sơ? Gọi <strong>0914.584.979</strong></span>
                <div class="flex items-center gap-2">
                    <a href="#bao-gia" onclick="hideDetailModal()" class="px-4 py-2 rounded-lg bg-brand-primary text-white text-xs font-bold hover:bg-brand-dark">Đặt lịch công chứng</a>
                    <button type="button" onclick="hideDetailModal()" class="px-4 py-2 rounded-lg border border-gray-300 bg-white text-gray-700 text-xs font-semibold hover:bg-gray-50">Đóng</button>
                </div>
            </div>
        </div>
    </div>

    <!-- Lightbox phóng to ảnh văn phòng -->
    <div id="lightbox-modal" class="hidden fixed inset-0 z-[85] bg-black/85 flex items-center justify-center p-4" onclick="closeLightbox()">
        <div class="max-w-4xl w-full text-center" onclick="event.stopPropagation()">
            <img id="lightbox-img" src="" alt="Ảnh văn phòng" class="max-h-[80vh] w-auto mx-auto rounded-xl shadow-2xl object-contain">
            <p id="lightbox-caption" class="text-white text-sm mt-3 font-medium"></p>
            <button type="button" onclick="closeLightbox()" class="mt-3 px-5 py-2 rounded-lg bg-white/15 hover:bg-white/25 text-white text-xs font-semibold">Đóng ảnh</button>
        </div>
    </div>

    <!-- Thông báo Toast xác nhận gửi form (Thay thế hoàn toàn alert()) -->
    <div id="toast-box" class="hidden fixed top-20 right-4 z-[90] max-w-sm bg-white border-l-4 border-brand-primary rounded-xl shadow-2xl p-4 border border-gray-200">
        <div class="flex items-start gap-3">
            <span class="w-8 h-8 rounded-full bg-green-100 text-green-700 flex items-center justify-center shrink-0">
                <i class="fa-solid fa-check"></i>
            </span>
            <div class="text-xs sm:text-sm">
                <div class="font-bold text-gray-900">Đã tiếp nhận yêu cầu thành công!</div>
                <p id="toast-message" class="text-gray-600 mt-0.5">Văn Phòng Công Chứng Đinh Thị Hiền sẽ liên hệ tư vấn và báo phí cho quý khách trong thời gian sớm nhất.</p>
            </div>
            <button type="button" onclick="hideToast()" class="text-gray-400 hover:text-gray-600">
                <i class="fa-solid fa-xmark"></i>
            </button>
        </div>
    </div>

    <!-- =========================================================
         JAVASCRIPT ĐIỀU KHIỂN SLIDER, DỮ LIỆU MẪU VPCC.VN, MODAL & FORM
         ========================================================= -->
    <script>
        /**
         * Cơ chế fallback tự động cho ảnh Google Drive
         * Lần 1 thử thumbnail API của Google Drive, lần 2 chuyển sang ảnh placeholder chuẩn
         */
        function handleDriveImgError(imgEl, label) {
            try {
                const driveId = imgEl.getAttribute('data-drive-id');
                const retryCount = parseInt(imgEl.getAttribute('data-retry') || '0', 10);
                if (driveId && retryCount === 0) {
                    imgEl.setAttribute('data-retry', '1');
                    imgEl.src = 'https://drive.google.com/thumbnail?id=' + driveId + '&sz=w1000';
                    return;
                }
                if (retryCount === 1) {
                    imgEl.setAttribute('data-retry', '2');
                    imgEl.src = 'https://placehold.co/800x600/8B1A1A/F6EBD0?text=' + encodeURIComponent(label || 'VPCC Đinh Thị Hiền');
                }
            } catch (err) {
                console.error('Lỗi tải ảnh dự phòng:', err);
            }
        }

        /**
         * Danh sách 9 Dịch vụ công chứng chuẩn mẫu vpcc.vn gắn với 9 ảnh Google Drive thực tế
         */
        const servicesData = [
            {
                id: 0,
                title: 'Công chứng mua bán, chuyển nhượng nhà đất',
                driveId: '1SNXjUJGft8_4nfoX49iWGY-qnResyvu4',
                shortDesc: 'Chứng nhận hợp đồng chuyển nhượng quyền sử dụng đất, mua bán nhà ở, căn hộ đảm bảo an toàn pháp lý tuyệt đối.',
                docs: [
                    'Giấy chứng nhận quyền sử dụng đất, quyền sở hữu nhà ở (Sổ đỏ/Sổ hồng bản chính).',
                    'CCCD/Hộ chiếu còn hiệu lực của bên bán và bên mua.',
                    'Giấy đăng ký kết hôn hoặc Giấy xác nhận tình trạng hôn nhân của các bên.',
                    'Phiếu yêu cầu công chứng và thông tin cư trú theo quy định.'
                ]
            },
            {
                id: 1,
                title: 'Dịch vụ công chứng hợp đồng ủy quyền',
                driveId: '1ao14TYobqWS9yZUDAc1ooN2MMUg4jP8X',
                shortDesc: 'Công chứng hợp đồng ủy quyền quản lý, sử dụng, định đoạt tài sản, thay mặt thực hiện thủ tục hành chính, ngân hàng.',
                docs: [
                    'CCCD/Hộ chiếu của bên ủy quyền và bên nhận ủy quyền.',
                    'Giấy tờ chứng minh quyền sở hữu tài sản liên quan đến nội dung ủy quyền.',
                    'Giấy đăng ký kết hôn/Giấy xác nhận tình trạng hôn nhân (nếu ủy quyền định đoạt tài sản chung).'
                ]
            },
            {
                id: 2,
                title: 'Dịch vụ công chứng tặng cho nhà đất, tài sản',
                driveId: '1ZKV24gxMBm_yCNFomC104aIfyHVOSNj8',
                shortDesc: 'Công chứng hợp đồng tặng cho quyền sử dụng đất, nhà ở giữa cha mẹ, con cái, vợ chồng và người thân nhanh gọn.',
                docs: [
                    'Giấy chứng nhận quyền sử dụng đất, quyền sở hữu tài sản gắn liền với đất.',
                    'CCCD/Hộ chiếu của bên tặng cho và bên nhận tặng cho.',
                    'Giấy tờ chứng minh quan hệ nhân thân (Giấy khai sinh, đăng ký kết hôn) để hưởng miễn thuế TNCN.'
                ]
            },
            {
                id: 3,
                title: 'Dịch vụ công chứng mua bán ô tô, xe máy',
                driveId: '1HyYtp-A-WCpacCmfyvZFQCUvuKniZW2f',
                shortDesc: 'Chứng nhận hợp đồng mua bán, chuyển nhượng, ủy quyền xe ô tô, xe mô tô phục vụ sang tên đổi chủ nhanh chóng.',
                docs: [
                    'Giấy đăng ký xe (Cà vẹt xe) bản chính và Sổ đăng kiểm (đối với ô tô).',
                    'CCCD/Hộ chiếu của bên bán và bên mua.',
                    'Giấy đăng ký kết hôn hoặc Giấy xác nhận tình trạng hôn nhân của chủ xe.'
                ]
            },
            {
                id: 4,
                title: 'Dịch vụ công chứng di chúc hợp pháp',
                driveId: '1psjRoKFnOPalQkm9oSjshs2YEk-4H8zg',
                shortDesc: 'Tư vấn và công chứng di chúc minh bạch, chặt chẽ, phòng ngừa tranh chấp và bảo vệ trọn vẹn ý chí của người lập di chúc.',
                docs: [
                    'CCCD/Hộ chiếu của người lập di chúc.',
                    'Giấy tờ chứng minh quyền sở hữu tài sản dự định để lại thừa kế.',
                    'Giấy khám sức khỏe tâm thần (khuyến nghị đối với người cao tuổi nhằm đảm bảo tính pháp lý vững chắc).'
                ]
            },
            {
                id: 5,
                title: 'Dịch vụ công chứng khai nhận, phân chia di sản thừa kế',
                driveId: '1BOriCwQnWc7enyq4Uwt6tx_blvumO6rD',
                shortDesc: 'Thực hiện thủ tục niêm yết, công chứng văn bản thỏa thuận phân chia, khai nhận hoặc từ chối nhận di sản thừa kế.',
                docs: [
                    'Giấy chứng tử của người để lại di sản và Di chúc (nếu có).',
                    'Giấy tờ chứng minh quyền sở hữu tài sản của người để lại di sản.',
                    'Giấy tờ tùy thân và giấy tờ chứng minh quan hệ thừa kế của các đồng thừa kế.'
                ]
            },
            {
                id: 6,
                title: 'Dịch vụ công chứng hợp đồng thế chấp, bảo lãnh',
                driveId: '1JWtdSwmEQpyvSH8yIpBiOoYIUvh1dVmY',
                shortDesc: 'Công chứng hợp đồng thế chấp bất động sản, tài sản hình thành trong tương lai, cầm cố, bảo lãnh vay vốn ngân hàng.',
                docs: [
                    'Hợp đồng thế chấp theo mẫu thỏa thuận giữa khách hàng và ngân hàng.',
                    'Giấy chứng nhận quyền sử dụng đất, quyền sở hữu tài sản thế chấp.',
                    'CCCD, giấy đăng ký kết hôn của bên thế chấp và giấy ủy quyền đại diện của ngân hàng.'
                ]
            },
            {
                id: 7,
                title: 'Công chứng hợp đồng cho thuê, cho mượn, góp vốn',
                driveId: '1Q6PKfBkr2TPeKn19eNIvKaA6OadhW9IQ',
                shortDesc: 'Chứng nhận hợp đồng cho thuê nhà, thuê mặt bằng kinh doanh, hợp đồng hợp tác kinh doanh và góp vốn doanh nghiệp.',
                docs: [
                    'CCCD/Hộ chiếu hoặc Giấy chứng nhận đăng ký doanh nghiệp của các bên.',
                    'Giấy tờ chứng minh quyền sở hữu nhà, đất hoặc tài sản cho thuê/góp vốn.',
                    'Biên bản họp Hội đồng thành viên/HĐQT (nếu bên tham gia là tổ chức doanh nghiệp).'
                ]
            },
            {
                id: 8,
                title: 'Hướng dẫn sang tên nhà đất & Công chứng ngoài trụ sở',
                driveId: '1CG6HHM0xVVJSgyBfHJAjZZPHFKIMbSKU',
                shortDesc: 'Hướng dẫn kê khai thuế, thủ tục đăng bộ sang tên nhà đất và hỗ trợ công chứng tận nơi cho người già yếu, đi lại khó khăn.',
                docs: [
                    'Hồ sơ gốc giao dịch chuyển nhượng, tặng cho hoặc thừa kế đã công chứng.',
                    'Tờ khai thuế thu nhập cá nhân, lệ phí trước bạ và đơn đăng ký biến động đất đai.',
                    'Đơn đề nghị công chứng ngoài trụ sở nêu rõ lý do và địa điểm thực hiện.'
                ]
            }
        ];

        /**
         * Dữ liệu hướng dẫn thủ tục công chứng (theo cấu trúc vpcc.vn)
         */
        const proceduresData = [
            {
                tab: 'Mua bán, chuyển nhượng',
                title: 'Thủ tục công chứng Hợp đồng mua bán, chuyển nhượng tài sản',
                items: [
                    'Phiếu yêu cầu công chứng (theo mẫu tại Văn Phòng Công Chứng Đinh Thị Hiền).',
                    'Giấy tờ tùy thân: CCCD / CMND / Hộ chiếu còn hạn của bên chuyển nhượng và bên nhận chuyển nhượng.',
                    'Giấy chứng nhận quyền sử dụng đất, quyền sở hữu nhà ở hoặc giấy tờ đăng ký tài sản hợp pháp.',
                    'Giấy chứng nhận đăng ký kết hôn (nếu đã kết hôn) hoặc Giấy xác nhận tình trạng hôn nhân (nếu độc thân/đã ly hôn).',
                    'Thông báo xác nhận thông tin cư trú hoặc tài khoản định danh điện tử VNeID mức độ 2.'
                ]
            },
            {
                tab: 'Tặng cho & Thế chấp',
                title: 'Thủ tục công chứng Hợp đồng tặng cho và Hợp đồng thế chấp tài sản',
                items: [
                    'Giấy chứng nhận quyền sử dụng đất, quyền sở hữu tài sản gắn liền với đất bản chính.',
                    'Giấy tờ tùy thân của bên tặng cho/bên thế chấp và bên nhận tặng cho/đại diện ngân hàng.',
                    'Giấy tờ chứng minh quan hệ huyết thống/hôn nhân (khi tặng cho để làm căn cứ miễn thuế theo quy định).',
                    'Giấy tờ chứng minh tình trạng hôn nhân của chủ sở hữu tài sản.',
                    'Văn bản phê duyệt cấp tín dụng hoặc giấy ủy quyền của tổ chức tín dụng (đối với hợp đồng thế chấp).'
                ]
            },
            {
                tab: 'Cho thuê & Góp vốn',
                title: 'Thủ tục công chứng Hợp đồng cho thuê nhà, cho mượn, hợp tác kinh doanh & góp vốn',
                items: [
                    'CCCD/Hộ chiếu của cá nhân hoặc Giấy chứng nhận đăng ký doanh nghiệp của tổ chức tham gia.',
                    'Giấy chứng nhận quyền sở hữu nhà ở, quyền sử dụng đất hoặc giấy tờ tài sản hợp pháp.',
                    'Dự thảo thỏa thuận về thời hạn thuê, giá thuê, phương thức thanh toán hoặc tỷ lệ góp vốn.',
                    'Quyết định/Biên bản họp của công ty (trường hợp bên tham gia giao dịch là doanh nghiệp).'
                ]
            },
            {
                tab: 'Di chúc & Thừa kế',
                title: 'Thủ tục công chứng Di chúc, Khai nhận và Phân chia di sản thừa kế',
                items: [
                    'Giấy chứng tử của người để lại di sản (đối với hồ sơ thừa kế).',
                    'Giấy chứng nhận quyền sở hữu tài sản của người lập di chúc / người để lại di sản.',
                    'CCCD và giấy tờ chứng minh quan hệ nhân thân (Giấy khai sinh, đăng ký kết hôn...) của những người hưởng thừa kế.',
                    'Thực hiện niêm yết thông báo thụ lý công chứng văn bản thừa kế trong 15 ngày tại UBND cấp xã theo luật định.'
                ]
            },
            {
                tab: 'Tài sản vợ chồng',
                title: 'Thủ tục công chứng Thỏa thuận tài sản vợ chồng, sửa đổi & hủy bỏ hợp đồng',
                items: [
                    'CCCD/Hộ chiếu và Giấy chứng nhận đăng ký kết hôn của hai vợ chồng (hoặc Bản án ly hôn nếu chia tài sản sau ly hôn).',
                    'Giấy tờ chứng minh nguồn gốc hình thành tài sản chung hoặc tài sản riêng của vợ/chồng.',
                    'Bản chính hợp đồng, giao dịch đã công chứng trước đó (trong trường hợp sửa đổi, bổ sung hoặc hủy bỏ hợp đồng).'
                ]
            }
        ];

        /**
         * Dữ liệu 4 bài viết pháp lý trang chủ
         */
        const articlesData = [
            {
                title: 'Những giấy tờ bắt buộc cần mang khi đi công chứng mua bán nhà đất',
                date: '02/12/2026',
                driveId: '1SNXjUJGft8_4nfoX49iWGY-qnResyvu4',
                excerpt: 'Tổng hợp danh mục hồ sơ bản chính đầy đủ cho bên bán và bên mua giúp giao dịch hoàn tất trong một lần.',
                content: 'Khi thực hiện công chứng hợp đồng chuyển nhượng nhà đất tại Văn Phòng Công Chứng Đinh Thị Hiền, bên bán cần chuẩn bị Sổ đỏ/Sổ hồng bản chính, CCCD, giấy đăng ký kết hôn (hoặc giấy xác nhận tình trạng hôn nhân). Bên mua cần mang CCCD và giấy tờ tình trạng hôn nhân nếu muốn đứng tên chung. Quý khách có thể chụp ảnh gửi trước qua Zalo 0914.584.979 để chuyên viên soạn sẵn hợp đồng, tiết kiệm tối đa thời gian chờ đợi.'
            },
            {
                title: 'Phân biệt Hợp đồng ủy quyền và Giấy ủy quyền trong giao dịch dân sự',
                date: '25/11/2026',
                driveId: '1ao14TYobqWS9yZUDAc1ooN2MMUg4jP8X',
                excerpt: 'Hiểu đúng bản chất pháp lý để lựa chọn hình thức công chứng phù hợp, tránh phát sinh rủi ro về sau.',
                content: 'Hợp đồng ủy quyền đòi hỏi sự có mặt và ký kết của cả bên ủy quyền lẫn bên được ủy quyền, phát sinh quyền và nghĩa vụ song phương chặt chẽ, thường dùng trong giao dịch bất động sản, vay vốn ngân hàng. Trong khi đó, Giấy ủy quyền mang tính chất đơn phương và chỉ áp dụng cho một số công việc hành chính đơn giản. Công chứng viên của chúng tôi sẽ tư vấn chính xác loại văn bản phù hợp với mục đích của quý khách.'
            },
            {
                title: 'Quy trình niêm yết 15 ngày khi làm thủ tục khai nhận di sản thừa kế',
                date: '18/11/2026',
                driveId: '1BOriCwQnWc7enyq4Uwt6tx_blvumO6rD',
                excerpt: 'Các bước kê khai di sản, xác minh hàng thừa kế và niêm yết công khai đúng quy định Luật Công chứng.',
                content: 'Trước khi ký văn bản thỏa thuận phân chia hoặc khai nhận di sản thừa kế, tổ chức hành nghề công chứng phải gửi thông báo niêm yết công khai trong thời hạn 15 ngày tại UBND cấp xã nơi thường trú cuối cùng của người để lại di sản (hoặc nơi có bất động sản). Sau khi hết thời hạn niêm yết và không có khiếu nại, tranh chấp, Công chứng viên sẽ tiến hành chứng nhận văn bản thừa kế để gia đình làm thủ tục sang tên.'
            },
            {
                title: 'Dịch vụ công chứng ngoài trụ sở cho người cao tuổi và bệnh nhân',
                date: '10/11/2026',
                driveId: '1CG6HHM0xVVJSgyBfHJAjZZPHFKIMbSKU',
                excerpt: 'Các trường hợp pháp luật cho phép công chứng tại nhà riêng, bệnh viện và cách thức đặt lịch nhanh chóng.',
                content: 'Theo quy định của Luật Công chứng, việc công chứng có thể được thực hiện ngoài trụ sở trong trường hợp người yêu cầu công chứng là người già yếu, không thể đi lại được, người đang điều trị nội trú tại cơ sở y tế hoặc có lý do chính đáng khác. Văn Phòng Công Chứng Đinh Thị Hiền hỗ trợ cử Công chứng viên trực tiếp đến tận nơi tại khu vực Đà Nẵng để giải quyết hồ sơ nhanh chóng, thuận tiện.'
            }
        ];

        /**
         * Render danh sách 9 dịch vụ công chứng (2 cột mobile, tên đầy đủ không cắt chữ, không nhãn dán)
         */
        function renderServices() {
            const container = document.getElementById('services-grid');
            if (!container) return;
            container.innerHTML = servicesData.map(item => `
                <article
                    onclick="openServiceDetail(${item.id})"
                    class="bg-white rounded-xl border border-gray-200 hover:border-brand-primary/50 overflow-hidden shadow-sm hover:shadow-md transition-all cursor-pointer flex flex-col group"
                >
                    <div class="aspect-[16/11] w-full overflow-hidden bg-gray-100">
                        <img
                            src="https://lh3.googleusercontent.com/d/${item.driveId}=w700"
                            data-drive-id="${item.driveId}"
                            alt="${item.title}"
                            loading="lazy"
                            class="w-full h-full object-cover group-hover:scale-105 transition-transform duration-300"
                            onerror="handleDriveImgError(this, '${item.title}')"
                        >
                    </div>
                    <div class="p-3 sm:p-4 flex flex-col flex-1 justify-between">
                        <div>
                            <h3 class="text-[13px] sm:text-sm lg:text-[15px] font-bold text-gray-900 group-hover:text-brand-primary leading-snug break-words mb-1.5">
                                ${item.title}
                            </h3>
                            <p class="hidden sm:block text-xs text-gray-600 leading-relaxed mb-3">
                                ${item.shortDesc}
                            </p>
                        </div>
                        <div class="pt-2 border-t border-gray-100 flex items-center justify-between text-[11px] sm:text-xs font-semibold text-brand-primary">
                            <span>Xem hồ sơ cần chuẩn bị</span>
                            <i class="fa-solid fa-arrow-right text-[10px]"></i>
                        </div>
                    </div>
                </article>
            `).join('');
        }

        /**
         * Render Tabs & Nội dung Thủ tục công chứng
         */
        let activeProcedureIndex = 0;
        function renderProcedures() {
            const tabsEl = document.getElementById('procedure-tabs');
            const contentEl = document.getElementById('procedure-content');
            if (!tabsEl || !contentEl) return;

            tabsEl.innerHTML = proceduresData.map((p, idx) => `
                <button
                    type="button"
                    onclick="selectProcedureTab(${idx})"
                    class="px-3.5 py-2 rounded-lg text-xs sm:text-sm font-semibold transition-all border ${
                        idx === activeProcedureIndex
                            ? 'bg-brand-primary text-white border-brand-primary shadow-sm'
                            : 'bg-white text-gray-700 border-gray-200 hover:border-brand-primary hover:text-brand-primary'
                    }"
                >
                    ${p.tab}
                </button>
            `).join('');

            const current = proceduresData[activeProcedureIndex];
            contentEl.innerHTML = `
                <h3 class="text-base sm:text-lg font-extrabold text-brand-primary mb-3">
                    ${current.title}
                </h3>
                <ul class="space-y-2.5 text-xs sm:text-sm text-gray-700">
                    ${current.items.map(text => `
                        <li class="flex items-start gap-2.5">
                            <i class="fa-solid fa-circle-check text-brand-gold mt-1 shrink-0"></i>
                            <span>${text}</span>
                        </li>
                    `).join('')}
                </ul>
                <div class="mt-5 pt-4 border-t border-gray-200 flex flex-wrap items-center justify-between gap-3">
                    <span class="text-xs text-gray-600">Quý khách có thể gửi ảnh giấy tờ qua Zalo <strong>0914.584.979</strong> để được kiểm tra miễn phí trước khi đến văn phòng.</span>
                    <a href="#bao-gia" class="px-4 py-2 rounded-lg bg-brand-primary hover:bg-brand-dark text-white text-xs font-bold transition-colors">
                        Đặt lịch tư vấn hồ sơ
                    </a>
                </div>
            `;
        }

        function selectProcedureTab(index) {
            activeProcedureIndex = index;
            renderProcedures();
        }

        /**
         * Render danh mục bài viết trang chủ (2 cột mobile, 4 cột desktop)
         */
        function renderArticles() {
            const container = document.getElementById('articles-grid');
            if (!container) return;
            container.innerHTML = articlesData.map((art, idx) => `
                <article
                    onclick="openArticleDetail(${idx})"
                    class="bg-white rounded-xl border border-gray-200 hover:border-brand-primary/50 overflow-hidden shadow-sm hover:shadow-md transition-all cursor-pointer flex flex-col group"
                >
                    <div class="aspect-[16/10] w-full overflow-hidden bg-gray-100">
                        <img
                            src="https://lh3.googleusercontent.com/d/${art.driveId}=w600"
                            data-drive-id="${art.driveId}"
                            alt="${art.title}"
                            loading="lazy"
                            class="w-full h-full object-cover group-hover:scale-105 transition-transform duration-300"
                            onerror="handleDriveImgError(this, 'Tin tức pháp lý')"
                        >
                    </div>
                    <div class="p-3 sm:p-4 flex flex-col flex-1 justify-between">
                        <div>
                            <div class="text-[11px] text-gray-400 mb-1">
                                <i class="fa-regular fa-calendar mr-1"></i>${art.date}
                            </div>
                            <h3 class="text-[13px] sm:text-sm font-bold text-gray-900 group-hover:text-brand-primary leading-snug break-words mb-1.5">
                                ${art.title}
                            </h3>
                            <p class="hidden sm:block text-xs text-gray-600 leading-relaxed mb-3">
                                ${art.excerpt}
                            </p>
                        </div>
                        <span class="text-[11px] sm:text-xs font-semibold text-brand-primary inline-flex items-center gap-1">
                            Đọc chi tiết <i class="fa-solid fa-angle-right"></i>
                        </span>
                    </div>
                </article>
            `).join('');
        }

        /**
         * Điều khiển 2 Slider tự trượt độc lập cho Desktop và Mobile
         */
        let desktopSlide = 0;
        let mobileSlide = 0;

        function updateDesktopSlider() {
            const track = document.getElementById('desktop-banner-track');
            if (!track) return;
            track.style.transform = `translateX(-${desktopSlide * 50}%)`;
            document.getElementById('desk-dot-0').className = desktopSlide === 0 ? 'w-8 h-2 rounded-full bg-brand-gold transition-all' : 'w-2.5 h-2 rounded-full bg-white/50 transition-all';
            document.getElementById('desk-dot-1').className = desktopSlide === 1 ? 'w-8 h-2 rounded-full bg-brand-gold transition-all' : 'w-2.5 h-2 rounded-full bg-white/50 transition-all';
        }
        function moveDesktopSlide(step) {
            desktopSlide = (desktopSlide + step + 2) % 2;
            updateDesktopSlider();
        }
        function goDesktopSlide(index) {
            desktopSlide = index;
            updateDesktopSlider();
        }

        function updateMobileSlider() {
            const track = document.getElementById('mobile-banner-track');
            if (!track) return;
            track.style.transform = `translateX(-${mobileSlide * 50}%)`;
            document.getElementById('mob-dot-0').className = mobileSlide === 0 ? 'w-5 h-1.5 rounded-full bg-brand-gold transition-all' : 'w-2 h-1.5 rounded-full bg-white/50 transition-all';
            document.getElementById('mob-dot-1').className = mobileSlide === 1 ? 'w-5 h-1.5 rounded-full bg-brand-gold transition-all' : 'w-2 h-1.5 rounded-full bg-white/50 transition-all';
        }
        function goMobileSlide(index) {
            mobileSlide = index;
            updateMobileSlider();
        }

        // Hỗ trợ vuốt cảm ứng (Swipe) cho Banner Mobile
        let touchStartX = 0;
        function initMobileSwipe() {
            const track = document.getElementById('mobile-banner-track');
            if (!track) return;
            track.addEventListener('touchstart', function (e) {
                touchStartX = e.changedTouches[0].screenX;
            }, { passive: true });
            track.addEventListener('touchend', function (e) {
                const diff = e.changedTouches[0].screenX - touchStartX;
                if (Math.abs(diff) > 40) {
                    mobileSlide = (mobileSlide + 1) % 2;
                    updateMobileSlider();
                }
            }, { passive: true });
        }

        /**
         * Điều khiển Menu Mobile
         */
        function toggleMobileMenu() {
            const menu = document.getElementById('mobile-menu');
            if (menu) menu.classList.toggle('hidden');
        }

        /**
         * Modal hiển thị chi tiết Dịch vụ, Bài viết & Văn bản pháp luật
         */
        function openServiceDetail(id) {
            const item = servicesData.find(s => s.id === id);
            if (!item) return;
            document.getElementById('modal-title').textContent = item.title;
            document.getElementById('modal-body').innerHTML = `
                <div class="rounded-xl overflow-hidden border border-gray-200 mb-4 max-h-60">
                    <img src="https://lh3.googleusercontent.com/d/${item.driveId}=w900" data-drive-id="${item.driveId}" alt="${item.title}" class="w-full h-56 object-cover" onerror="handleDriveImgError(this, '${item.title}')">
                </div>
                <p class="text-gray-700">${item.shortDesc}</p>
                <div class="bg-brand-surface rounded-xl p-4 border border-gray-200">
                    <h4 class="font-bold text-brand-primary mb-2 text-sm">Hồ sơ quý khách cần chuẩn bị (Bản chính):</h4>
                    <ul class="space-y-1.5 text-xs sm:text-sm">
                        ${item.docs.map(d => `<li class="flex items-start gap-2"><i class="fa-solid fa-check text-brand-gold mt-1 shrink-0"></i><span>${d}</span></li>`).join('')}
                    </ul>
                </div>
            `;
            document.getElementById('detail-modal').classList.remove('hidden');
        }

        function openArticleDetail(index) {
            const art = articlesData[index];
            if (!art) return;
            document.getElementById('modal-title').textContent = art.title;
            document.getElementById('modal-body').innerHTML = `
                <div class="text-xs text-gray-500 mb-2"><i class="fa-regular fa-calendar mr-1"></i>Ngày đăng: ${art.date} • Văn Phòng Công Chứng Đinh Thị Hiền</div>
                <div class="rounded-xl overflow-hidden border border-gray-200 mb-4">
                    <img src="https://lh3.googleusercontent.com/d/${art.driveId}=w900" data-drive-id="${art.driveId}" alt="${art.title}" class="w-full h-56 object-cover" onerror="handleDriveImgError(this, 'Bài viết pháp lý')">
                </div>
                <p class="text-gray-800 leading-relaxed">${art.content}</p>
            `;
            document.getElementById('detail-modal').classList.remove('hidden');
        }

        function openLawModal(title, desc) {
            document.getElementById('modal-title').textContent = title;
            document.getElementById('modal-body').innerHTML = `
                <p class="text-gray-800 leading-relaxed">${desc}</p>
                <p class="text-xs text-gray-600 bg-brand-surface p-3.5 rounded-lg border border-gray-200">
                    Mọi hợp đồng, giao dịch thực hiện tại Văn Phòng Công Chứng Đinh Thị Hiền đều được Công chứng viên rà soát tuân thủ nghiêm ngặt văn bản pháp luật hiện hành để bảo vệ quyền lợi hợp pháp cho các bên.
                </p>
            `;
            document.getElementById('detail-modal').classList.remove('hidden');
        }

        function hideDetailModal() {
            document.getElementById('detail-modal').classList.add('hidden');
        }
        function closeDetailModal(e) {
            if (e.target.id === 'detail-modal') hideDetailModal();
        }

        /**
         * Lightbox xem ảnh Văn phòng
         */
        function openLightbox(src, caption) {
            document.getElementById('lightbox-img').src = src;
            document.getElementById('lightbox-caption').textContent = caption;
            document.getElementById('lightbox-modal').classList.remove('hidden');
        }
        function closeLightbox() {
            document.getElementById('lightbox-modal').classList.add('hidden');
        }

        /**
         * Xử lý Form yêu cầu báo giá & hiển thị Toast thân thiện (không dùng alert())
         */
        let toastTimer = null;
        function submitQuoteForm(event) {
            event.preventDefault();
            try {
                const name = document.getElementById('customer-name').value.trim();
                const phone = document.getElementById('customer-phone').value.trim();
                const service = document.getElementById('service-type').value;

                if (!name || !phone) return;

                const msg = `Cảm ơn ${name} (${phone}). Yêu cầu "${service}" đã được ghi nhận. Văn Phòng Công Chứng Đinh Thị Hiền sẽ liên hệ sớm nhất!`;
                document.getElementById('toast-message').textContent = msg;
                document.getElementById('toast-box').classList.remove('hidden');
                document.getElementById('quote-form').reset();

                clearTimeout(toastTimer);
                toastTimer = setTimeout(hideToast, 6000);
            } catch (err) {
                console.error('Lỗi xử lý form báo giá:', err);
            }
        }
        function hideToast() {
            document.getElementById('toast-box').classList.add('hidden');
        }

        /**
         * Khởi tạo toàn bộ giao diện & tự động trượt banner khi tải trang
         */
        window.addEventListener('DOMContentLoaded', function () {
            renderServices();
            renderProcedures();
            renderArticles();
            initMobileSwipe();

            // Tự động trượt cả Banner máy tính và Banner điện thoại mỗi 5 giây
            setInterval(function () {
                desktopSlide = (desktopSlide + 1) % 2;
                updateDesktopSlider();
                mobileSlide = (mobileSlide + 1) % 2;
                updateMobileSlider();
            }, 5000);
        });
    </script>
</body>
</html>
