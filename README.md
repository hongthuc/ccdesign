<html lang="vi">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=5.0">
    <title>CÔNG TY TNHH MTV QUẢNG CÁO MỸ THUẬT CCDESIGN | ccdesign.com</title>
    <meta name="description" content="CÔNG TY TNHH MTV QUẢNG CÁO MỸ THUẬT CCDESIGN - Chuyên thiết kế, thi công bảng hiệu chữ nổi Mica, Inox, Alu, Hộp đèn, Đèn LED, Mặt dựng Alu tại Đà Nẵng. Hotline: 0981.747.491">

    <!-- Ảnh Thumbnail đại diện là Logo trang web khi chia sẻ liên kết (Zalo, Facebook, Messenger...) -->
    <meta property="og:type" content="website">
    <meta property="og:site_name" content="ccdesign.com">
    <meta property="og:title" content="CÔNG TY TNHH MTV QUẢNG CÁO MỸ THUẬT CCDESIGN">
    <meta property="og:description" content="Chuyên thiết kế & thi công bảng hiệu quảng cáo, chữ nổi, hộp đèn, đèn LED, mặt dựng Alu chuyên nghiệp tại Đà Nẵng. Địa chỉ: 70 Vũ Thạnh, P. Hòa Xuân, TP Đà Nẵng.">
    <meta property="og:url" content="https://ccdesign.com">
    <meta property="og:image" content="https://lh3.googleusercontent.com/d/1xj8qtVUk0wBcugiduHzQdyItO9ad5lhX">
    <meta property="og:image:secure_url" content="https://lh3.googleusercontent.com/d/1xj8qtVUk0wBcugiduHzQdyItO9ad5lhX">
    <meta property="og:image:alt" content="Logo CÔNG TY TNHH MTV QUẢNG CÁO MỸ THUẬT CCDESIGN">
    <meta name="twitter:card" content="summary_large_image">
    <meta name="twitter:title" content="CÔNG TY TNHH MTV QUẢNG CÁO MỸ THUẬT CCDESIGN">
    <meta name="twitter:image" content="https://lh3.googleusercontent.com/d/1xj8qtVUk0wBcugiduHzQdyItO9ad5lhX">
    <link rel="icon" type="image/png" href="https://lh3.googleusercontent.com/d/1xj8qtVUk0wBcugiduHzQdyItO9ad5lhX">

    <!-- Tailwind CSS CDN -->
    <script src="https://cdn.tailwindcss.com"></script>

    <!-- Font Inter & Font Awesome Icons -->
    <link rel="preconnect" href="https://fonts.googleapis.com">
    <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
    <link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700;800&display=swap" rel="stylesheet">
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.5.2/css/all.min.css">

    <!-- Cấu hình Tailwind & Màu sắc thương hiệu CCDESIGN -->
    <script>
        tailwind.config = {
            theme: {
                extend: {
                    fontFamily: {
                        sans: ['Inter', 'sans-serif'],
                    },
                    colors: {
                        brand: {
                            primary: '#B91C1C',   /* Đỏ đô nhận diện quảng cáo nổi bật */
                            dark: '#1B2538',      /* Xanh than đậm sang trọng */
                            gold: '#D97706',      /* Vàng đồng điểm nhấn mỹ thuật */
                            light: '#F8FAFC',     /* Nền sáng tối giản chuẩn Flatsome */
                        }
                    }
                }
            }
        }
    </script>

    <style>
        /* Đảm bảo giao diện không bao giờ tràn viền hoặc lệch sang phải trên mọi thiết bị */
        *, *::before, *::after {
            box-sizing: border-box;
        }
        html, body {
            margin: 0;
            padding: 0;
            width: 100%;
            max-width: 100%;
            overflow-x: hidden;
            font-family: 'Inter', sans-serif;
            scroll-behavior: smooth;
            background-color: #ffffff;
            color: #1f2937;
        }

        /* Khung chứa chuẩn 98% chiều ngang màn hình trên máy tính, linh hoạt trên điện thoại */
        .flatsome-container {
            width: 100%;
            margin-left: auto;
            margin-right: auto;
            padding-left: 10px;
            padding-right: 10px;
        }
        @media (min-width: 1024px) {
            .flatsome-container {
                width: 98%;
                max-width: 98%;
                padding-left: 12px;
                padding-right: 12px;
            }
        }

        /* Banner chuẩn kích thước: Điện thoại 300x250 px, Máy tính tỷ lệ 1920x1000 px */
        .banner-viewport {
            position: relative;
            width: 300px;
            max-width: 100%;
            height: 250px;
            margin-left: auto;
            margin-right: auto;
            overflow: hidden;
            border-radius: 10px;
            background-color: #111827;
        }
        @media (min-width: 768px) {
            .banner-viewport {
                width: 100%;
                max-width: 100%;
                height: auto;
                aspect-ratio: 1920 / 1000;
                border-radius: 12px;
            }
        }

        /* Thanh tiêu đề Section tối giản kiểu UX Builder Flatsome */
        .flatsome-section-title {
            display: flex;
            align-items: center;
            gap: 12px;
            margin-bottom: 18px;
        }
        .flatsome-section-title h2 {
            font-weight: 700;
            text-transform: uppercase;
            letter-spacing: 0.02em;
            color: #1B2538;
            white-space: nowrap;
        }
        .flatsome-section-title::after {
            content: '';
            flex: 1;
            height: 2px;
            background: linear-gradient(90deg, #B91C1C 0%, #e5e7eb 35%, #e5e7eb 100%);
        }

        /* Dropdown menu trên máy tính mượt mà */
        .nav-dropdown-parent:hover .nav-dropdown-menu {
            opacity: 1;
            visibility: visible;
            transform: translateY(0);
        }
        .nav-dropdown-menu {
            opacity: 0;
            visibility: hidden;
            transform: translateY(6px);
            transition: all 0.2s ease;
        }

        /* Huy hiệu % giảm giá chuẩn Flatsome góc trái trên cùng */
        .flatsome-sale-badge {
            position: absolute;
            top: 8px;
            left: 8px;
            z-index: 10;
            background-color: #B91C1C;
            color: #ffffff;
            font-weight: 700;
            font-size: 11px;
            line-height: 1;
            padding: 5px 7px;
            border-radius: 6px;
            box-shadow: 0 2px 6px rgba(185, 28, 28, 0.3);
        }

        /* Hiệu ứng nhịp nhẹ cho nút liên hệ nổi */
        @keyframes softPulse {
            0%, 100% { transform: scale(1); }
            50% { transform: scale(1.06); }
        }
        .contact-pulse {
            animation: softPulse 2.4s infinite ease-in-out;
        }

        /* Ẩn thanh cuộn phụ cho dải danh mục nhanh trên điện thoại */
        .no-scrollbar::-webkit-scrollbar {
            display: none;
        }
        .no-scrollbar {
            -ms-overflow-style: none;
            scrollbar-width: none;
        }
    </style>
</head>
<body class="bg-white text-slate-800 antialiased">

    <!-- ==================== HEADER CHUẨN FLATSOME (2 HÀNG, KHÔNG CÓ NÚT GỌI NGAY) ==================== -->
    <header id="site-header" class="sticky top-0 z-40 bg-white border-b border-slate-200 shadow-sm w-full">

        <!-- HÀNG TRÊN: Logo gọn nhỏ + Thanh tìm kiếm + Giỏ hàng -->
        <div class="flatsome-container py-2.5">
            <div class="flex items-center justify-between gap-2 md:gap-6">

                <!-- Nút Menu Mobile + Logo -->
                <div class="flex items-center gap-2 shrink-0">
                    <button id="mobile-menu-btn" type="button" aria-label="Mở danh mục"
                        class="lg:hidden inline-flex items-center justify-center w-9 h-9 rounded-lg border border-slate-200 text-slate-700 hover:bg-slate-100 active:scale-95 transition">
                        <i class="fa-solid fa-bars text-base"></i>
                    </button>

                    <a href="#trang-chu" class="flex items-center gap-2 shrink-0">
                        <img src="https://lh3.googleusercontent.com/d/1xj8qtVUk0wBcugiduHzQdyItO9ad5lhX"
                             alt="Logo CCDESIGN"
                             onerror="handleDriveImgError(this, '1xj8qtVUk0wBcugiduHzQdyItO9ad5lhX', 'CCDESIGN')"
                             class="h-8 sm:h-9 md:h-11 w-auto max-w-[115px] md:max-w-[140px] object-contain rounded">
                        <div class="hidden sm:flex flex-col leading-tight">
                            <span class="text-[13px] md:text-[15px] font-extrabold tracking-tight text-brand-dark">CCDESIGN</span>
                            <span class="text-[10px] font-medium text-brand-primary tracking-wide">QUẢNG CÁO MỸ THUẬT</span>
                        </div>
                    </a>
                </div>

                <!-- Ô Tìm kiếm ở giữa (Hàng trên) -->
                <div class="flex-1 max-w-xl">
                    <form id="header-search-form" class="relative flex items-center w-full" onsubmit="handleSearchSubmit(event)">
                        <input id="header-search-input" type="text"
                               placeholder="Tìm bảng hiệu, chữ nổi, hộp đèn..."
                               class="w-full h-9 md:h-10 pl-3.5 pr-10 text-xs md:text-sm bg-slate-50 border border-slate-300 rounded-full focus:outline-none focus:border-brand-primary focus:bg-white transition">
                        <button type="submit" aria-label="Tìm kiếm"
                                class="absolute right-1 w-8 h-8 rounded-full bg-brand-primary text-white flex items-center justify-center hover:bg-red-800 transition">
                            <i class="fa-solid fa-magnifying-glass text-xs"></i>
                        </button>
                    </form>
                </div>

                <!-- Nút Giỏ hàng / Danh sách báo giá (Hàng trên - không để nút gọi ngay tránh tràn viền) -->
                <div class="flex items-center shrink-0">
                    <button id="cart-open-btn" type="button" onclick="toggleCartDrawer(true)"
                            class="relative inline-flex items-center gap-2 px-3 py-2 rounded-full border border-slate-200 bg-slate-50 hover:border-brand-primary hover:bg-red-50 text-slate-800 transition">
                        <i class="fa-solid fa-bag-shopping text-brand-primary text-base"></i>
                        <span class="hidden md:inline text-xs font-semibold text-slate-700 whitespace-nowrap">Giỏ hàng</span>
                        <span id="cart-count-badge"
                              class="inline-flex items-center justify-center min-w-[20px] h-5 px-1.5 text-[11px] font-bold text-white bg-brand-primary rounded-full">0</span>
                    </button>
                </div>
            </div>
        </div>

        <!-- HÀNG DƯỚI: Thanh Danh mục chính (1 hàng liền trên máy tính, chữ nhỏ gọn không xuống dòng) -->
        <nav aria-label="Danh mục chính" class="hidden lg:block bg-brand-dark text-white border-t border-slate-700/60">
            <div class="flatsome-container">
                <ul class="flex items-center justify-center flex-nowrap gap-1 xl:gap-3 py-0">
                    <li class="shrink-0">
                        <a href="#trang-chu" class="block px-2.5 xl:px-3.5 py-2.5 text-[12px] xl:text-[12.5px] font-semibold uppercase whitespace-nowrap hover:text-amber-300 transition">
                            TRANG CHỦ
                        </a>
                    </li>
                    <li class="shrink-0">
                        <a href="#gioi-thieu" class="block px-2.5 xl:px-3.5 py-2.5 text-[12px] xl:text-[12.5px] font-semibold uppercase whitespace-nowrap hover:text-amber-300 transition">
                            GIỚI THIỆU
                        </a>
                    </li>

                    <!-- Mega Dropdown: DỊCH VỤ / LOẠI BẢNG HIỆU -->
                    <li class="relative shrink-0 nav-dropdown-parent">
                        <a href="#dich-vu" class="flex items-center gap-1.5 px-2.5 xl:px-3.5 py-2.5 text-[12px] xl:text-[12.5px] font-semibold uppercase whitespace-nowrap hover:text-amber-300 transition">
                            <span>DỊCH VỤ / LOẠI BẢNG HIỆU</span>
                            <i class="fa-solid fa-chevron-down text-[10px]"></i>
                        </a>
                        <div class="nav-dropdown-menu absolute left-1/2 -translate-x-1/2 top-full w-[860px] max-w-[94vw] bg-white text-slate-800 rounded-b-xl shadow-2xl border border-slate-200 p-5 z-50">
                            <div class="grid grid-cols-5 gap-4 text-left">
                                <div>
                                    <a href="#cat-chu-noi" class="block text-[12px] font-bold text-brand-primary uppercase pb-1.5 mb-2 border-b border-slate-200 hover:underline">Bảng hiệu chữ nổi</a>
                                    <ul class="space-y-1.5 text-[12px] text-slate-600">
                                        <li><a href="#cat-chu-noi" onclick="filterByCategory('chu-noi')" class="hover:text-brand-primary transition">Chữ nổi Mica (có đèn / không đèn)</a></li>
                                        <li><a href="#cat-chu-noi" onclick="filterByCategory('chu-noi')" class="hover:text-brand-primary transition">Chữ nổi Inox (vàng gương, đồng...)</a></li>
                                        <li><a href="#cat-chu-noi" onclick="filterByCategory('chu-noi')" class="hover:text-brand-primary transition">Chữ nổi Tôn sơn tĩnh điện</a></li>
                                        <li><a href="#cat-chu-noi" onclick="filterByCategory('chu-noi')" class="hover:text-brand-primary transition">Chữ nổi Alu</a></li>
                                    </ul>
                                </div>
                                <div>
                                    <a href="#cat-hop-den" class="block text-[12px] font-bold text-brand-primary uppercase pb-1.5 mb-2 border-b border-slate-200 hover:underline">Bảng hiệu hộp đèn</a>
                                    <ul class="space-y-1.5 text-[12px] text-slate-600">
                                        <li><a href="#cat-hop-den" onclick="filterByCategory('hop-den')" class="hover:text-brand-primary transition">Hộp đèn bạt Hiflex / 3M</a></li>
                                        <li><a href="#cat-hop-den" onclick="filterByCategory('hop-den')" class="hover:text-brand-primary transition">Hộp đèn Mica hút nổi</a></li>
                                        <li><a href="#cat-hop-den" onclick="filterByCategory('hop-den')" class="hover:text-brand-primary transition">Hộp đèn siêu mỏng (tranh điện)</a></li>
                                        <li><a href="#cat-hop-den" onclick="filterByCategory('hop-den')" class="hover:text-brand-primary transition">Hộp đèn LED vẫy</a></li>
                                    </ul>
                                </div>
                                <div>
                                    <a href="#cat-led-dien-tu" class="block text-[12px] font-bold text-brand-primary uppercase pb-1.5 mb-2 border-b border-slate-200 hover:underline">Đèn LED & Điện tử</a>
                                    <ul class="space-y-1.5 text-[12px] text-slate-600">
                                        <li><a href="#cat-led-dien-tu" onclick="filterByCategory('led-dien-tu')" class="hover:text-brand-primary transition">Bảng hiệu LED ma trận</a></li>
                                        <li><a href="#cat-led-dien-tu" onclick="filterByCategory('led-dien-tu')" class="hover:text-brand-primary transition">Đèn LED Neon Sign</a></li>
                                        <li><a href="#cat-led-dien-tu" onclick="filterByCategory('led-dien-tu')" class="hover:text-brand-primary transition">Màn hình LED quảng cáo</a></li>
                                    </ul>
                                </div>
                                <div>
                                    <a href="#cat-mat-dung" class="block text-[12px] font-bold text-brand-primary uppercase pb-1.5 mb-2 border-b border-slate-200 hover:underline">Mặt dựng & Nội thất</a>
                                    <ul class="space-y-1.5 text-[12px] text-slate-600">
                                        <li><a href="#cat-mat-dung" onclick="filterByCategory('mat-dung')" class="hover:text-brand-primary transition">Ốp mặt dựng Alu</a></li>
                                        <li><a href="#cat-mat-dung" onclick="filterByCategory('mat-dung')" class="hover:text-brand-primary transition">Vách ngăn CNC / Laser</a></li>
                                        <li><a href="#cat-mat-dung" onclick="filterByCategory('mat-dung')" class="hover:text-brand-primary transition">Tranh dán tường, decal kính</a></li>
                                    </ul>
                                </div>
                                <div>
                                    <a href="#cat-nganh-nghe" class="block text-[12px] font-bold text-brand-primary uppercase pb-1.5 mb-2 border-b border-slate-200 hover:underline">Theo ngành nghề</a>
                                    <ul class="space-y-1.5 text-[12px] text-slate-600">
                                        <li><a href="#cat-nganh-nghe" onclick="filterByCategory('nganh-nghe')" class="hover:text-brand-primary transition">Spa / Thẩm mỹ viện</a></li>
                                        <li><a href="#cat-nganh-nghe" onclick="filterByCategory('nganh-nghe')" class="hover:text-brand-primary transition">Quán Cafe / Trà sữa / Nhà hàng</a></li>
                                        <li><a href="#cat-nganh-nghe" onclick="filterByCategory('nganh-nghe')" class="hover:text-brand-primary transition">Shop thời trang / Showroom</a></li>
                                        <li><a href="#cat-nganh-nghe" onclick="filterByCategory('nganh-nghe')" class="hover:text-brand-primary transition">Công ty / Văn phòng / Xưởng</a></li>
                                    </ul>
                                </div>
                            </div>
                        </div>
                    </li>

                    <!-- Dropdown: DỰ ÁN ĐÃ LÀM -->
                    <li class="relative shrink-0 nav-dropdown-parent">
                        <a href="#du-an" class="flex items-center gap-1.5 px-2.5 xl:px-3.5 py-2.5 text-[12px] xl:text-[12.5px] font-semibold uppercase whitespace-nowrap hover:text-amber-300 transition">
                            <span>DỰ ÁN ĐÃ LÀM</span>
                            <i class="fa-solid fa-chevron-down text-[10px]"></i>
                        </a>
                        <div class="nav-dropdown-menu absolute left-0 top-full w-64 bg-white text-slate-800 rounded-b-xl shadow-xl border border-slate-200 py-2 z-50">
                            <a href="#du-an" class="block px-4 py-2 text-[12.5px] hover:bg-slate-50 hover:text-brand-primary transition">Bảng hiệu mặt tiền / Mặt dựng Alu</a>
                            <a href="#du-an" class="block px-4 py-2 text-[12.5px] hover:bg-slate-50 hover:text-brand-primary transition">Hộp đèn / LED vẫy</a>
                            <a href="#du-an" class="block px-4 py-2 text-[12.5px] hover:bg-slate-50 hover:text-brand-primary transition">Backdrop lễ tân / Văn phòng</a>
                            <a href="#du-an" class="block px-4 py-2 text-[12.5px] hover:bg-slate-50 hover:text-brand-primary transition">Chữ nổi nghệ thuật / Neon Sign</a>
                        </div>
                    </li>

                    <li class="shrink-0">
                        <a href="#bang-gia" class="block px-2.5 xl:px-3.5 py-2.5 text-[12px] xl:text-[12.5px] font-semibold uppercase whitespace-nowrap hover:text-amber-300 transition">
                            BẢNG GIÁ
                        </a>
                    </li>
                    <li class="shrink-0">
                        <a href="#tin-tuc" class="block px-2.5 xl:px-3.5 py-2.5 text-[12px] xl:text-[12.5px] font-semibold uppercase whitespace-nowrap hover:text-amber-300 transition">
                            TIN TỨC
                        </a>
                    </li>
                    <li class="shrink-0">
                        <a href="#lien-he" class="block px-2.5 xl:px-3.5 py-2.5 text-[12px] xl:text-[12.5px] font-semibold uppercase whitespace-nowrap hover:text-amber-300 transition">
                            LIÊN HỆ
                        </a>
                    </li>
                </ul>
            </div>
        </nav>

        <!-- Thanh danh mục nhỏ gọn cuộn ngang trên Điện thoại -->
        <div class="lg:hidden bg-brand-dark text-white border-t border-slate-700/60">
            <div class="flex items-center gap-1 overflow-x-auto no-scrollbar px-2 py-1.5">
                <a href="#trang-chu" class="shrink-0 px-2.5 py-1 text-[11px] font-semibold uppercase whitespace-nowrap rounded hover:bg-white/10">Trang chủ</a>
                <a href="#gioi-thieu" class="shrink-0 px-2.5 py-1 text-[11px] font-semibold uppercase whitespace-nowrap rounded hover:bg-white/10">Giới thiệu</a>
                <a href="#dich-vu" class="shrink-0 px-2.5 py-1 text-[11px] font-semibold uppercase whitespace-nowrap rounded hover:bg-white/10">Dịch vụ</a>
                <a href="#du-an" class="shrink-0 px-2.5 py-1 text-[11px] font-semibold uppercase whitespace-nowrap rounded hover:bg-white/10">Dự án</a>
                <a href="#bang-gia" class="shrink-0 px-2.5 py-1 text-[11px] font-semibold uppercase whitespace-nowrap rounded hover:bg-white/10">Bảng giá</a>
                <a href="#tin-tuc" class="shrink-0 px-2.5 py-1 text-[11px] font-semibold uppercase whitespace-nowrap rounded hover:bg-white/10">Tin tức</a>
                <a href="#lien-he" class="shrink-0 px-2.5 py-1 text-[11px] font-semibold uppercase whitespace-nowrap rounded hover:bg-white/10">Liên hệ</a>
            </div>
        </div>
    </header>

    <!-- ==================== MENU NGĂN KÉO TRÊN ĐIỆN THOẠI (MOBILE DRAWER) ==================== -->
    <div id="mobile-drawer-overlay" onclick="toggleMobileMenu(false)"
         class="fixed inset-0 bg-black/50 z-50 hidden opacity-0 transition-opacity duration-200"></div>
    <aside id="mobile-drawer"
           class="fixed top-0 left-0 bottom-0 w-[290px] max-w-[85vw] bg-white z-50 transform -translate-x-full transition-transform duration-300 shadow-2xl flex flex-col">
        <div class="flex items-center justify-between px-4 py-3 border-b border-slate-200 bg-brand-dark text-white">
            <span class="text-sm font-bold tracking-wide">DANH MỤC CCDESIGN</span>
            <button type="button" onclick="toggleMobileMenu(false)" aria-label="Đóng menu"
                    class="w-8 h-8 rounded-lg bg-white/10 flex items-center justify-center hover:bg-white/20">
                <i class="fa-solid fa-xmark"></i>
            </button>
        </div>
        <div class="flex-1 overflow-y-auto p-3 space-y-1 text-sm">
            <a href="#trang-chu" onclick="toggleMobileMenu(false)" class="block px-3 py-2.5 rounded-lg font-semibold text-slate-800 hover:bg-slate-100">TRANG CHỦ</a>
            <a href="#gioi-thieu" onclick="toggleMobileMenu(false)" class="block px-3 py-2.5 rounded-lg font-semibold text-slate-800 hover:bg-slate-100">GIỚI THIỆU</a>

            <!-- Accordion Dịch vụ -->
            <div class="rounded-lg border border-slate-100 overflow-hidden">
                <button type="button" onclick="toggleMobileSubmenu('mob-sub-dich-vu', 'mob-icon-dv')"
                        class="w-full flex items-center justify-between px-3 py-2.5 font-semibold text-brand-primary bg-slate-50">
                    <span>DỊCH VỤ / LOẠI BẢNG HIỆU</span>
                    <i id="mob-icon-dv" class="fa-solid fa-chevron-down text-xs transition-transform"></i>
                </button>
                <div id="mob-sub-dich-vu" class="px-3 py-2 space-y-2 text-xs text-slate-600 bg-white">
                    <a href="#cat-chu-noi" onclick="toggleMobileMenu(false)" class="block py-1 font-medium hover:text-brand-primary">• Bảng hiệu chữ nổi (Mica, Inox, Tôn, Alu)</a>
                    <a href="#cat-hop-den" onclick="toggleMobileMenu(false)" class="block py-1 font-medium hover:text-brand-primary">• Bảng hiệu hộp đèn (Hiflex, Hút nổi, LED vẫy)</a>
                    <a href="#cat-led-dien-tu" onclick="toggleMobileMenu(false)" class="block py-1 font-medium hover:text-brand-primary">• Bảng hiệu đèn LED & Điện tử</a>
                    <a href="#cat-mat-dung" onclick="toggleMobileMenu(false)" class="block py-1 font-medium hover:text-brand-primary">• Mặt dựng Alu & Trang trí nội ngoại thất</a>
                    <a href="#cat-nganh-nghe" onclick="toggleMobileMenu(false)" class="block py-1 font-medium hover:text-brand-primary">• Dịch vụ theo ngành nghề</a>
                </div>
            </div>

            <a href="#du-an" onclick="toggleMobileMenu(false)" class="block px-3 py-2.5 rounded-lg font-semibold text-slate-800 hover:bg-slate-100">DỰ ÁN ĐÃ LÀM</a>
            <a href="#bang-gia" onclick="toggleMobileMenu(false)" class="block px-3 py-2.5 rounded-lg font-semibold text-slate-800 hover:bg-slate-100">BẢNG GIÁ</a>
            <a href="#tin-tuc" onclick="toggleMobileMenu(false)" class="block px-3 py-2.5 rounded-lg font-semibold text-slate-800 hover:bg-slate-100">TIN TỨC</a>
            <a href="#lien-he" onclick="toggleMobileMenu(false)" class="block px-3 py-2.5 rounded-lg font-semibold text-slate-800 hover:bg-slate-100">LIÊN HỆ</a>
        </div>
        <div class="p-3 border-t border-slate-200 bg-slate-50 text-xs text-slate-600 space-y-1">
            <p class="font-semibold text-brand-dark">CCDESIGN - ccdesign.com</p>
            <p><i class="fa-solid fa-location-dot text-brand-primary mr-1"></i>70 Vũ Thạnh, P. Hòa Xuân, TP Đà Nẵng</p>
            <p><i class="fa-solid fa-phone text-brand-primary mr-1"></i>0981.747.491</p>
        </div>
    </aside>

    <!-- ==================== NỘI DUNG CHÍNH ==================== -->
    <main id="trang-chu" class="w-full">

        <!-- ==================== 1. BANNER TỰ TRƯỢT 3 GIÂY (1920x1000 PC / 300x250 MOBILE) ==================== -->
        <section aria-label="Banner quảng cáo" class="py-3 md:py-4 bg-slate-50">
            <div class="flatsome-container">
                <div class="banner-viewport shadow-md" id="hero-banner-slider">
                    <!-- Thanh trượt chứa 2 Banner bằng nhau tuyệt đối -->
                    <div id="banner-track" class="flex w-full h-full transition-transform duration-700 ease-in-out">

                        <!-- SLIDE 1 -->
                        <div class="relative w-full h-full shrink-0 overflow-hidden bg-brand-dark">
                            <img src="https://lh3.googleusercontent.com/d/1eltuZPPzWU59Xlu4KUlzd0CXNowtyyut"
                                 alt="Thi công bảng hiệu chữ nổi chuyên nghiệp CCDESIGN"
                                 onerror="handleDriveImgError(this, '1eltuZPPzWU59Xlu4KUlzd0CXNowtyyut', 'CCDESIGN BANNER 1')"
                                 class="absolute inset-0 w-full h-full object-cover object-center opacity-45">
                            <div class="absolute inset-0 bg-gradient-to-r from-[#0f172a]/90 via-[#1b2538]/75 to-[#0f172a]/55"></div>

                            <!-- Khung chữ nằm hoàn toàn bên trong, cách xa 4 viền trên cả điện thoại 300x250 và máy tính 1920x1000 -->
                            <div class="relative z-10 w-full h-full flex flex-col justify-center items-start px-7 py-6 md:px-20 md:py-16 lg:px-28 lg:py-20">
                                <p class="text-[10px] md:text-base lg:text-lg font-bold uppercase tracking-widest text-amber-400 mb-1.5 md:mb-4">
                                    QUẢNG CÁO MỸ THUẬT CCDESIGN
                                </p>
                                <h1 class="text-[15px] leading-[1.3] md:text-4xl lg:text-5xl xl:text-6xl font-extrabold text-white md:leading-tight max-w-[240px] md:max-w-3xl mb-2 md:mb-5 drop-shadow">
                                    THI CÔNG BẢNG HIỆU CHỮ NỔI MICA, INOX &amp; ĐÈN LED
                                </h1>
                                <p class="text-[10.5px] leading-[1.35] md:text-lg lg:text-xl text-slate-200 max-w-[235px] md:max-w-2xl mb-3 md:mb-8">
                                    Sản xuất trực tiếp tại xưởng Đà Nẵng — Sắc nét, bền đẹp, bảo hành chu đáo.
                                </p>
                                <div class="flex flex-wrap items-center gap-2 md:gap-4">
                                    <a href="#form-bao-gia"
                                       class="inline-flex items-center gap-1.5 px-3 py-1.5 md:px-7 md:py-3.5 text-[10.5px] md:text-base font-bold text-white bg-brand-primary hover:bg-red-700 rounded-lg shadow transition">
                                        <span>NHẬN BÁO GIÁ</span>
                                        <i class="fa-solid fa-arrow-right text-[9px] md:text-sm"></i>
                                    </a>
                                    <a href="#dich-vu"
                                       class="inline-flex items-center px-3 py-1.5 md:px-6 md:py-3.5 text-[10.5px] md:text-base font-semibold text-white border border-white/60 hover:bg-white/15 rounded-lg transition">
                                        XEM MẪU
                                    </a>
                                </div>
                            </div>
                        </div>

                        <!-- SLIDE 2 -->
                        <div class="relative w-full h-full shrink-0 overflow-hidden bg-brand-dark">
                            <img src="https://lh3.googleusercontent.com/d/1fP9zmgUXoK61CXrJ59WUcIhjqfBf77YN"
                                 alt="Ốp mặt dựng Alu và hộp đèn quảng cáo CCDESIGN"
                                 onerror="handleDriveImgError(this, '1fP9zmgUXoK61CXrJ59WUcIhjqfBf77YN', 'CCDESIGN BANNER 2')"
                                 class="absolute inset-0 w-full h-full object-cover object-center opacity-45">
                            <div class="absolute inset-0 bg-gradient-to-r from-[#1c1917]/90 via-[#291515]/75 to-[#0f172a]/55"></div>

                            <!-- Khung chữ nằm hoàn toàn bên trong, cách xa 4 viền -->
                            <div class="relative z-10 w-full h-full flex flex-col justify-center items-start px-7 py-6 md:px-20 md:py-16 lg:px-28 lg:py-20">
                                <p class="text-[10px] md:text-base lg:text-lg font-bold uppercase tracking-widest text-amber-400 mb-1.5 md:mb-4">
                                    THIẾT KẾ &amp; THI CÔNG TRỌN GÓI
                                </p>
                                <h2 class="text-[15px] leading-[1.3] md:text-4xl lg:text-5xl xl:text-6xl font-extrabold text-white md:leading-tight max-w-[240px] md:max-w-3xl mb-2 md:mb-5 drop-shadow">
                                    MẶT DỰNG ALU, HỘP ĐÈN HÚT NỔI &amp; NEON SIGN
                                </h2>
                                <p class="text-[10.5px] leading-[1.35] md:text-lg lg:text-xl text-slate-200 max-w-[235px] md:max-w-2xl mb-3 md:mb-8">
                                    Khảo sát tận nơi miễn phí — Tiến độ nhanh chóng cho Spa, Cafe, Shop &amp; Công ty.
                                </p>
                                <div class="flex flex-wrap items-center gap-2 md:gap-4">
                                    <a href="#du-an"
                                       class="inline-flex items-center gap-1.5 px-3 py-1.5 md:px-7 md:py-3.5 text-[10.5px] md:text-base font-bold text-slate-900 bg-amber-400 hover:bg-amber-300 rounded-lg shadow transition">
                                        <span>DỰ ÁN ĐÃ LÀM</span>
                                        <i class="fa-solid fa-arrow-right text-[9px] md:text-sm"></i>
                                    </a>
                                    <a href="#bang-gia"
                                       class="inline-flex items-center px-3 py-1.5 md:px-6 md:py-3.5 text-[10.5px] md:text-base font-semibold text-white border border-white/60 hover:bg-white/15 rounded-lg transition">
                                        BẢNG GIÁ
                                    </a>
                                </div>
                            </div>
                        </div>

                    </div>

                    <!-- Nút chuyển slide trái/phải gọn gàng sát viền -->
                    <button type="button" onclick="prevBanner()" aria-label="Banner trước"
                            class="hidden md:flex absolute left-3 top-1/2 -translate-y-1/2 z-20 w-10 h-10 rounded-full bg-black/35 hover:bg-brand-primary text-white items-center justify-center transition">
                        <i class="fa-solid fa-chevron-left text-sm"></i>
                    </button>
                    <button type="button" onclick="nextBanner()" aria-label="Banner tiếp theo"
                            class="hidden md:flex absolute right-3 top-1/2 -translate-y-1/2 z-20 w-10 h-10 rounded-full bg-black/35 hover:bg-brand-primary text-white items-center justify-center transition">
                        <i class="fa-solid fa-chevron-right text-sm"></i>
                    </button>

                    <!-- Chấm chỉ báo Slide đặt sát đáy, không đè lên chữ -->
                    <div class="absolute bottom-2 md:bottom-4 left-1/2 -translate-x-1/2 z-20 flex items-center gap-2">
                        <button type="button" onclick="goToBanner(0)" id="banner-dot-0" aria-label="Slide 1"
                                class="w-5 md:w-7 h-1.5 md:h-2 rounded-full bg-amber-400 transition-all"></button>
                        <button type="button" onclick="goToBanner(1)" id="banner-dot-1" aria-label="Slide 2"
                                class="w-2 md:w-2.5 h-1.5 md:h-2 rounded-full bg-white/50 transition-all"></button>
                    </div>
                </div>
            </div>
        </section>

        <!-- ==================== 2. GIỚI THIỆU CÔNG TY ==================== -->
        <section id="gioi-thieu" class="py-7 md:py-10 bg-white">
            <div class="flatsome-container">
                <div class="flatsome-section-title">
                    <h2 class="text-sm md:text-lg">GIỚI THIỆU CCDESIGN</h2>
                </div>
                <div class="grid grid-cols-1 lg:grid-cols-12 gap-5 md:gap-8 items-center bg-slate-50 border border-slate-200 rounded-xl p-4 md:p-6">
                    <div class="lg:col-span-7 space-y-3">
                        <h3 class="text-base md:text-xl font-bold text-brand-dark">
                            CÔNG TY TNHH MTV QUẢNG CÁO MỸ THUẬT CCDESIGN
                        </h3>
                        <p class="text-xs md:text-sm text-slate-600 leading-relaxed">
                            Với nhiều năm kinh nghiệm trong lĩnh vực thiết kế, gia công và lắp đặt bảng hiệu quảng cáo tại Đà Nẵng và khu vực miền Trung, <strong>CCDESIGN (ccdesign.com)</strong> trực tiếp sở hữu xưởng cắt CNC, Laser Fiber hiện đại cùng đội ngũ kỹ thuật lành nghề. Chúng tôi cam kết mang đến giải pháp nhận diện mặt tiền thẩm mỹ cao, bền bỉ với thời tiết và tối ưu chi phí cho mọi doanh nghiệp, cửa hàng.
                        </p>
                        <div class="grid grid-cols-2 sm:grid-cols-4 gap-2.5 pt-1">
                            <div class="bg-white border border-slate-200 rounded-lg p-3 text-center">
                                <p class="text-base md:text-lg font-extrabold text-brand-primary">100%</p>
                                <p class="text-[11px] text-slate-600 mt-0.5">Gia công tại xưởng</p>
                            </div>
                            <div class="bg-white border border-slate-200 rounded-lg p-3 text-center">
                                <p class="text-base md:text-lg font-extrabold text-brand-primary">24/7</p>
                                <p class="text-[11px] text-slate-600 mt-0.5">Khảo sát &amp; tư vấn</p>
                            </div>
                            <div class="bg-white border border-slate-200 rounded-lg p-3 text-center">
                                <p class="text-base md:text-lg font-extrabold text-brand-primary">12-24T</p>
                                <p class="text-[11px] text-slate-600 mt-0.5">Bảo hành dài hạn</p>
                            </div>
                            <div class="bg-white border border-slate-200 rounded-lg p-3 text-center">
                                <p class="text-base md:text-lg font-extrabold text-brand-primary">Đà Nẵng</p>
                                <p class="text-[11px] text-slate-600 mt-0.5">Thi công nhanh gọn</p>
                            </div>
                        </div>
                    </div>
                    <div class="lg:col-span-5 grid grid-cols-2 gap-3">
                        <div class="rounded-lg overflow-hidden border border-slate-200 bg-white aspect-[4/3]">
                            <img src="https://lh3.googleusercontent.com/d/1Q6V9g-FSJEQVV14hkUCmHU_WAIRrFzmy"
                                 alt="Chữ nổi inox CCDESIGN"
                                 onerror="handleDriveImgError(this, '1Q6V9g-FSJEQVV14hkUCmHU_WAIRrFzmy', 'Inox 304')"
                                 class="w-full h-full object-cover">
                        </div>
                        <div class="rounded-lg overflow-hidden border border-slate-200 bg-white aspect-[4/3]">
                            <img src="https://lh3.googleusercontent.com/d/1WlWNV-dv9hnRqgMqlIOzysywYbw08w_6"
                                 alt="Backdrop lễ tân CCDESIGN"
                                 onerror="handleDriveImgError(this, '1WlWNV-dv9hnRqgMqlIOzysywYbw08w_6', 'Backdrop')"
                                 class="w-full h-full object-cover">
                        </div>
                    </div>
                </div>
            </div>
        </section>

        <!-- ==================== 3. DỊCH VỤ / LOẠI BẢNG HIỆU (CHUẨN FLATSOME, 2 CỘT TRÊN MOBILE) ==================== -->
        <section id="dich-vu" class="py-6 md:py-10 bg-slate-50 border-y border-slate-200">
            <div class="flatsome-container">

                <!-- Thanh bộ lọc danh mục gọn đẹp, 1 hàng trên máy tính -->
                <div class="flex flex-col md:flex-row md:items-center md:justify-between gap-3 mb-6">
                    <div class="flatsome-section-title !mb-0 flex-1">
                        <h2 class="text-sm md:text-lg">DỊCH VỤ &amp; LOẠI BẢNG HIỆU</h2>
                    </div>
                    <div id="category-filter-tabs" class="flex items-center gap-1.5 overflow-x-auto no-scrollbar pb-1 md:pb-0">
                        <button type="button" data-cat="all" onclick="filterByCategory('all')"
                                class="cat-tab shrink-0 px-3 py-1.5 text-[11.5px] font-semibold rounded-full bg-brand-primary text-white whitespace-nowrap transition">
                            Tất cả (18)
                        </button>
                        <button type="button" data-cat="chu-noi" onclick="filterByCategory('chu-noi')"
                                class="cat-tab shrink-0 px-3 py-1.5 text-[11.5px] font-semibold rounded-full bg-white text-slate-700 border border-slate-200 hover:border-brand-primary whitespace-nowrap transition">
                            Chữ nổi
                        </button>
                        <button type="button" data-cat="hop-den" onclick="filterByCategory('hop-den')"
                                class="cat-tab shrink-0 px-3 py-1.5 text-[11.5px] font-semibold rounded-full bg-white text-slate-700 border border-slate-200 hover:border-brand-primary whitespace-nowrap transition">
                            Hộp đèn
                        </button>
                        <button type="button" data-cat="led-dien-tu" onclick="filterByCategory('led-dien-tu')"
                                class="cat-tab shrink-0 px-3 py-1.5 text-[11.5px] font-semibold rounded-full bg-white text-slate-700 border border-slate-200 hover:border-brand-primary whitespace-nowrap transition">
                            LED &amp; Điện tử
                        </button>
                        <button type="button" data-cat="mat-dung" onclick="filterByCategory('mat-dung')"
                                class="cat-tab shrink-0 px-3 py-1.5 text-[11.5px] font-semibold rounded-full bg-white text-slate-700 border border-slate-200 hover:border-brand-primary whitespace-nowrap transition">
                            Mặt dựng &amp; Nội thất
                        </button>
                        <button type="button" data-cat="nganh-nghe" onclick="filterByCategory('nganh-nghe')"
                                class="cat-tab shrink-0 px-3 py-1.5 text-[11.5px] font-semibold rounded-full bg-white text-slate-700 border border-slate-200 hover:border-brand-primary whitespace-nowrap transition">
                            Theo ngành nghề
                        </button>
                    </div>
                </div>

                <!-- Khu vực hiển thị trạng thái tìm kiếm (chỉ hiện khi có từ khóa) -->
                <div id="search-status-bar" class="hidden mb-4 flex items-center justify-between bg-amber-50 border border-amber-200 rounded-lg px-3.5 py-2 text-xs md:text-sm">
                    <span id="search-status-text" class="text-slate-700 font-medium"></span>
                    <button type="button" onclick="clearSearch()" class="text-brand-primary font-semibold hover:underline ml-3 whitespace-nowrap">
                        Xem tất cả
                    </button>
                </div>

                <!-- Container render các nhóm sản phẩm Flatsome -->
                <div id="services-catalog-container" class="space-y-8"></div>

            </div>
        </section>

        <!-- ==================== 4. DỰ ÁN ĐÃ LÀM ==================== -->
        <section id="du-an" class="py-8 md:py-12 bg-white">
            <div class="flatsome-container">
                <div class="flatsome-section-title">
                    <h2 class="text-sm md:text-lg">DỰ ÁN ĐÃ LÀM</h2>
                </div>
                <div id="projects-grid" class="grid grid-cols-2 lg:grid-cols-4 gap-2.5 md:gap-4"></div>
            </div>
        </section>

        <!-- ==================== 5. BẢNG GIÁ THAM KHẢO ==================== -->
        <section id="bang-gia" class="py-8 md:py-12 bg-slate-50 border-y border-slate-200">
            <div class="flatsome-container">
                <div class="flatsome-section-title">
                    <h2 class="text-sm md:text-lg">BẢNG GIÁ THI CÔNG THAM KHẢO</h2>
                </div>
                <div class="bg-white rounded-xl border border-slate-200 shadow-sm overflow-hidden">
                    <div class="overflow-x-auto w-full">
                        <table class="w-full text-left border-collapse min-w-[560px]">
                            <thead>
                                <tr class="bg-brand-dark text-white text-xs md:text-[13px] uppercase">
                                    <th class="py-3 px-4 font-semibold">Hạng mục thi công</th>
                                    <th class="py-3 px-4 font-semibold">Quy cách vật tư chuẩn</th>
                                    <th class="py-3 px-4 font-semibold text-right">Đơn giá tham khảo</th>
                                    <th class="py-3 px-4 font-semibold text-center">Thao tác</th>
                                </tr>
                            </thead>
                            <tbody class="divide-y divide-slate-200 text-xs md:text-[13.5px]">
                                <tr class="hover:bg-slate-50 transition">
                                    <td class="py-3 px-4 font-semibold text-slate-800">Chữ nổi Mica có đèn / viền Inox</td>
                                    <td class="py-3 px-4 text-slate-600">Mica Đài Loan 2-3mm, hông Inox/Fomex, LED Hàn Quốc</td>
                                    <td class="py-3 px-4 text-right font-bold text-brand-primary whitespace-nowrap">1.100.000đ - 1.850.000đ/m²</td>
                                    <td class="py-3 px-4 text-center"><a href="#form-bao-gia" onclick="prefillQuote('Chữ nổi Mica / Inox')" class="inline-block px-3 py-1 text-xs font-semibold text-brand-primary border border-brand-primary rounded-md hover:bg-brand-primary hover:text-white transition">Báo giá</a></td>
                                </tr>
                                <tr class="hover:bg-slate-50 transition">
                                    <td class="py-3 px-4 font-semibold text-slate-800">Chữ nổi Inox 304 vàng gương / trắng xước</td>
                                    <td class="py-3 px-4 text-slate-600">Inox 304 không gỉ cắt laser, uốn chân nổi, hắt sáng chân</td>
                                    <td class="py-3 px-4 text-right font-bold text-brand-primary whitespace-nowrap">2.600.000đ - 3.900.000đ/m²</td>
                                    <td class="py-3 px-4 text-center"><a href="#form-bao-gia" onclick="prefillQuote('Chữ nổi Inox 304')" class="inline-block px-3 py-1 text-xs font-semibold text-brand-primary border border-brand-primary rounded-md hover:bg-brand-primary hover:text-white transition">Báo giá</a></td>
                                </tr>
                                <tr class="hover:bg-slate-50 transition">
                                    <td class="py-3 px-4 font-semibold text-slate-800">Ốp mặt dựng Alu (Aluminium)</td>
                                    <td class="py-3 px-4 text-slate-600">Khung sắt hộp mạ kẽm, tấm Alu Alcorest ngoài trời 3mm</td>
                                    <td class="py-3 px-4 text-right font-bold text-brand-primary whitespace-nowrap">580.000đ - 850.000đ/m²</td>
                                    <td class="py-3 px-4 text-center"><a href="#form-bao-gia" onclick="prefillQuote('Ốp mặt dựng Alu')" class="inline-block px-3 py-1 text-xs font-semibold text-brand-primary border border-brand-primary rounded-md hover:bg-brand-primary hover:text-white transition">Báo giá</a></td>
                                </tr>
                                <tr class="hover:bg-slate-50 transition">
                                    <td class="py-3 px-4 font-semibold text-slate-800">Hộp đèn bạt Hiflex / bạt 3M xuyên sáng</td>
                                    <td class="py-3 px-4 text-slate-600">Khung sắt mạ kẽm, viền nhôm V, đèn tuýp LED siêu sáng</td>
                                    <td class="py-3 px-4 text-right font-bold text-brand-primary whitespace-nowrap">480.000đ - 1.250.000đ/m²</td>
                                    <td class="py-3 px-4 text-center"><a href="#form-bao-gia" onclick="prefillQuote('Hộp đèn bạt Hiflex / 3M')" class="inline-block px-3 py-1 text-xs font-semibold text-brand-primary border border-brand-primary rounded-md hover:bg-brand-primary hover:text-white transition">Báo giá</a></td>
                                </tr>
                                <tr class="hover:bg-slate-50 transition">
                                    <td class="py-3 px-4 font-semibold text-slate-800">Hộp đèn Mica hút nổi &amp; Hộp đèn LED vẫy</td>
                                    <td class="py-3 px-4 text-slate-600">Mica hút nổi 2 mặt, khung nhôm sơn tĩnh điện, in UV sắc nét</td>
                                    <td class="py-3 px-4 text-right font-bold text-brand-primary whitespace-nowrap">850.000đ - 1.950.000đ/bộ</td>
                                    <td class="py-3 px-4 text-center"><a href="#form-bao-gia" onclick="prefillQuote('Hộp đèn hút nổi / LED vẫy')" class="inline-block px-3 py-1 text-xs font-semibold text-brand-primary border border-brand-primary rounded-md hover:bg-brand-primary hover:text-white transition">Báo giá</a></td>
                                </tr>
                                <tr class="hover:bg-slate-50 transition">
                                    <td class="py-3 px-4 font-semibold text-slate-800">Đèn LED Neon Sign &amp; Biển LED ma trận</td>
                                    <td class="py-3 px-4 text-slate-600">LED Silicon 12V uốn theo mẫu hoặc module P10 ngoài trời</td>
                                    <td class="py-3 px-4 text-right font-bold text-brand-primary whitespace-nowrap">Theo kích thước thực tế</td>
                                    <td class="py-3 px-4 text-center"><a href="#form-bao-gia" onclick="prefillQuote('Đèn LED Neon Sign / Ma trận')" class="inline-block px-3 py-1 text-xs font-semibold text-brand-primary border border-brand-primary rounded-md hover:bg-brand-primary hover:text-white transition">Báo giá</a></td>
                                </tr>
                            </tbody>
                        </table>
                    </div>
                    <div class="px-4 py-2.5 bg-slate-50 border-t border-slate-200 text-[11.5px] text-slate-500">
                        * Lưu ý: Đơn giá trên mang tính chất tham khảo và có thể thay đổi tùy theo khối lượng, vị trí lắp đặt và quy cách vật liệu. Liên hệ <strong>0981.747.491</strong> để được khảo sát và báo giá chi tiết miễn phí.
                    </div>
                </div>
            </div>
        </section>

        <!-- ==================== 6. DANH MỤC CÁC BÀI VIẾT TIN TỨC TRANG CHỦ ==================== -->
        <section id="tin-tuc" class="py-8 md:py-12 bg-white">
            <div class="flatsome-container">
                <div class="flatsome-section-title">
                    <h2 class="text-sm md:text-lg">TIN TỨC &amp; KINH NGHIỆM LÀM BẢNG HIỆU</h2>
                </div>
                <div id="news-grid" class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-4 gap-4"></div>
            </div>
        </section>

        <!-- ==================== 7. FORM YÊU CẦU TƯ VẤN & BÁO GIÁ TRANG CHỦ ==================== -->
        <section id="form-bao-gia" class="py-8 md:py-12 bg-slate-50 border-y border-slate-200">
            <div class="flatsome-container">
                <div class="flatsome-section-title">
                    <h2 class="text-sm md:text-lg">YÊU CẦU TƯ VẤN &amp; NHẬN BÁO GIÁ</h2>
                </div>
                <div class="grid grid-cols-1 lg:grid-cols-12 gap-6 bg-white rounded-xl border border-slate-200 shadow-sm p-4 md:p-7">
                    <!-- Cột thông tin hỗ trợ -->
                    <div class="lg:col-span-5 flex flex-col justify-between space-y-4">
                        <div class="space-y-2.5">
                            <h3 class="text-base md:text-xl font-bold text-brand-dark">Nhận báo giá nhanh trong 15 phút</h3>
                            <p class="text-xs md:text-sm text-slate-600 leading-relaxed">
                                Để lại thông tin loại bảng hiệu, kích thước dự kiến hoặc địa điểm cần khảo sát. Đội ngũ kỹ thuật CCDESIGN sẽ liên hệ tư vấn chất liệu tối ưu và gửi báo giá chi tiết tận xưởng.
                            </p>
                        </div>
                        <div class="space-y-2.5 text-xs md:text-sm bg-slate-50 p-4 rounded-xl border border-slate-200">
                            <div class="flex items-start gap-2.5">
                                <i class="fa-solid fa-building text-brand-primary mt-0.5"></i>
                                <span class="font-semibold text-slate-800">CÔNG TY TNHH MTV QUẢNG CÁO MỸ THUẬT CCDESIGN</span>
                            </div>
                            <div class="flex items-start gap-2.5">
                                <i class="fa-solid fa-location-dot text-brand-primary mt-0.5"></i>
                                <span class="text-slate-600">70 Vũ Thạnh, Phường Hòa Xuân, TP Đà Nẵng</span>
                            </div>
                            <div class="flex items-center gap-2.5">
                                <i class="fa-solid fa-phone-volume text-brand-primary"></i>
                                <a href="tel:0981747491" class="font-bold text-brand-primary hover:underline">0981.747.491</a>
                            </div>
                            <div class="flex items-center gap-2.5">
                                <i class="fa-solid fa-globe text-brand-primary"></i>
                                <span class="text-slate-600">Website: ccdesign.com</span>
                            </div>
                        </div>
                    </div>

                    <!-- Cột Form nhập liệu -->
                    <form id="quote-request-form" onsubmit="handleQuoteSubmit(event)" class="lg:col-span-7 space-y-3.5">
                        <div class="grid grid-cols-1 sm:grid-cols-2 gap-3.5">
                            <div>
                                <label for="q-name" class="block text-xs font-semibold text-slate-700 mb-1">Họ và tên <span class="text-brand-primary">*</span></label>
                                <input id="q-name" type="text" required placeholder="Nhập họ tên của bạn"
                                       class="w-full px-3.5 py-2.5 text-sm border border-slate-300 rounded-lg focus:outline-none focus:border-brand-primary">
                            </div>
                            <div>
                                <label for="q-phone" class="block text-xs font-semibold text-slate-700 mb-1">Số điện thoại / Zalo <span class="text-brand-primary">*</span></label>
                                <input id="q-phone" type="tel" required placeholder="VD: 0981.747.491"
                                       class="w-full px-3.5 py-2.5 text-sm border border-slate-300 rounded-lg focus:outline-none focus:border-brand-primary">
                            </div>
                        </div>

                        <div class="grid grid-cols-1 sm:grid-cols-2 gap-3.5">
                            <div>
                                <label for="q-service" class="block text-xs font-semibold text-slate-700 mb-1">Loại bảng hiệu quan tâm</label>
                                <select id="q-service"
                                        class="w-full px-3.5 py-2.5 text-sm border border-slate-300 rounded-lg bg-white focus:outline-none focus:border-brand-primary">
                                    <option value="Bảng hiệu chữ nổi (Mica / Inox / Alu / Tôn)">Bảng hiệu chữ nổi (Mica / Inox / Alu / Tôn)</option>
                                    <option value="Bảng hiệu hộp đèn (Hiflex / Hút nổi / Siêu mỏng / LED vẫy)">Bảng hiệu hộp đèn (Hiflex / Hút nổi / Siêu mỏng / LED vẫy)</option>
                                    <option value="Bảng hiệu đèn LED & Điện tử (Ma trận / Neon Sign / Màn hình LED)">Bảng hiệu đèn LED &amp; Điện tử</option>
                                    <option value="Mặt dựng Alu & Trang trí nội ngoại thất (CNC / Tranh 3D)">Mặt dựng Alu &amp; Trang trí nội ngoại thất</option>
                                    <option value="Trọn gói Spa / Cafe / Shop / Công ty">Trọn gói Spa / Cafe / Shop / Công ty</option>
                                </select>
                            </div>
                            <div>
                                <label for="q-size" class="block text-xs font-semibold text-slate-700 mb-1">Kích thước dự kiến (nếu có)</label>
                                <input id="q-size" type="text" placeholder="VD: Ngang 4m x Cao 1.2m"
                                       class="w-full px-3.5 py-2.5 text-sm border border-slate-300 rounded-lg focus:outline-none focus:border-brand-primary">
                            </div>
                        </div>

                        <div>
                            <label for="q-note" class="block text-xs font-semibold text-slate-700 mb-1">Nội dung yêu cầu chi tiết</label>
                            <textarea id="q-note" rows="3" placeholder="Mô tả nhu cầu thiết kế, màu sắc, địa chỉ thi công tại Đà Nẵng..."
                                      class="w-full px-3.5 py-2.5 text-sm border border-slate-300 rounded-lg focus:outline-none focus:border-brand-primary"></textarea>
                        </div>

                        <div id="quote-feedback-box" class="hidden rounded-lg p-3 text-xs md:text-sm font-medium"></div>

                        <button type="submit"
                                class="w-full sm:w-auto px-7 py-3 bg-brand-primary hover:bg-red-800 text-white text-sm font-bold rounded-lg shadow transition">
                            <i class="fa-solid fa-paper-plane mr-2"></i>GỬI YÊU CẦU BÁO GIÁ NGAY
                        </button>
                    </form>
                </div>
            </div>
        </section>

        <!-- ==================== 8. GOOGLE MAP & FANPAGE FACEBOOK RA NGOÀI TRANG CHỦ ==================== -->
        <section id="lien-he" class="py-8 md:py-12 bg-white">
            <div class="flatsome-container">
                <div class="flatsome-section-title">
                    <h2 class="text-sm md:text-lg">BẢN ĐỒ CHỈ ĐƯỜNG &amp; FANPAGE CCDESIGN</h2>
                </div>
                <div class="grid grid-cols-1 lg:grid-cols-12 gap-5 items-stretch">

                    <!-- Cột trái: Google Map 70 Vũ Thạnh, Phường Hòa Xuân, TP Đà Nẵng -->
                    <div class="lg:col-span-7 flex flex-col bg-white rounded-xl border border-slate-200 shadow-sm overflow-hidden">
                        <div class="px-4 py-3 bg-slate-50 border-b border-slate-200 flex items-center justify-between gap-2">
                            <div class="flex items-center gap-2 min-w-0">
                                <i class="fa-solid fa-map-location-dot text-brand-primary shrink-0"></i>
                                <span class="text-xs md:text-sm font-bold text-slate-800 truncate">70 Vũ Thạnh, Phường Hòa Xuân, TP Đà Nẵng</span>
                            </div>
                            <a href="https://www.google.com/maps/search/?api=1&query=70+V%C5%A9+Th%E1%BA%A1nh,+H%C3%B2a+Xu%C3%A2n,+%C4%90%C3%A0+N%E1%BA%B5ng"
                               target="_blank" rel="noopener noreferrer"
                               class="shrink-0 text-[11px] md:text-xs font-semibold text-brand-primary hover:underline">
                                Mở Google Maps <i class="fa-solid fa-up-right-from-square ml-0.5"></i>
                            </a>
                        </div>
                        <div class="w-full h-[300px] md:h-[360px] bg-slate-100">
                            <iframe
                                title="Bản đồ CÔNG TY TNHH MTV QUẢNG CÁO MỸ THUẬT CCDESIGN - 70 Vũ Thạnh, Hòa Xuân, Đà Nẵng"
                                src="https://maps.google.com/maps?q=70%20V%C5%A9%20Th%E1%BA%A1nh,%20Ph%C6%B0%E1%BB%9Dng%20H%C3%B2a%20Xu%C3%A2n,%20%C4%90%C3%A0%20N%E1%BA%B5ng&t=&z=16&ie=UTF8&iwloc=&output=embed"
                                class="w-full h-full border-0"
                                loading="lazy"
                                referrerpolicy="no-referrer-when-downgrade">
                            </iframe>
                        </div>
                    </div>

                    <!-- Cột phải: Fanpage Facebook ra ngoài trang chủ -->
                    <div class="lg:col-span-5 flex flex-col bg-white rounded-xl border border-slate-200 shadow-sm overflow-hidden">
                        <div class="px-4 py-3 bg-[#1877F2] text-white flex items-center justify-between">
                            <div class="flex items-center gap-2">
                                <i class="fa-brands fa-facebook text-lg"></i>
                                <span class="text-xs md:text-sm font-bold">FANPAGE CHÍNH THỨC</span>
                            </div>
                            <span class="text-[11px] bg-white/20 px-2 py-0.5 rounded-full font-medium">Facebook</span>
                        </div>

                        <!-- Khung giao diện Fanpage trực quan + liên kết thật -->
                        <div class="flex-1 flex flex-col justify-between p-4 bg-slate-50">
                            <div>
                                <!-- Ảnh bìa Fanpage -->
                                <div class="relative h-32 rounded-lg overflow-hidden border border-slate-200 bg-brand-dark">
                                    <img src="https://lh3.googleusercontent.com/d/1lrCUSWJyr4im-4BWgLAL5K9RCJRVKIFc"
                                         alt="Ảnh bìa Fanpage CCDESIGN"
                                         onerror="handleDriveImgError(this, '1lrCUSWJyr4im-4BWgLAL5K9RCJRVKIFc', 'FANPAGE CCDESIGN')"
                                         class="w-full h-full object-cover opacity-75">
                                    <div class="absolute inset-0 bg-gradient-to-t from-black/75 via-black/25 to-transparent"></div>
                                    <div class="absolute bottom-2.5 left-3 right-3 flex items-center gap-3">
                                        <div class="w-12 h-12 rounded-lg bg-white p-1 border-2 border-white shadow shrink-0 flex items-center justify-center">
                                            <img src="https://lh3.googleusercontent.com/d/1xj8qtVUk0wBcugiduHzQdyItO9ad5lhX"
                                                 alt="Avatar Fanpage CCDESIGN"
                                                 onerror="handleDriveImgError(this, '1xj8qtVUk0wBcugiduHzQdyItO9ad5lhX', 'CC')"
                                                 class="w-full h-full object-contain">
                                        </div>
                                        <div class="min-w-0 text-white">
                                            <h3 class="text-sm font-bold leading-tight truncate">Quảng Cáo Mỹ Thuật CCDESIGN</h3>
                                            <p class="text-[11px] text-slate-200 truncate">Thi công bảng hiệu chuyên nghiệp Đà Nẵng</p>
                                        </div>
                                    </div>
                                </div>

                                <!-- Thông tin bài đăng mới trên Fanpage -->
                                <div class="mt-3 bg-white rounded-lg border border-slate-200 p-3 space-y-2 text-xs text-slate-600">
                                    <div class="flex items-center justify-between text-[11px] text-slate-500">
                                        <span class="font-semibold text-slate-800"><i class="fa-solid fa-circle-check text-[#1877F2] mr-1"></i>CCDESIGN Đà Nẵng</span>
                                        <span>Cập nhật mỗi ngày</span>
                                    </div>
                                    <p class="leading-relaxed">
                                        Cập nhật liên tục hình ảnh thi công thực tế chữ nổi Mica, Inox vàng gương, hộp đèn hút nổi, đèn LED Neon Sign và mặt dựng Alu tại Đà Nẵng.
                                    </p>
                                    <div class="grid grid-cols-3 gap-1.5 pt-1">
                                        <img src="https://lh3.googleusercontent.com/d/1yrluJrYy9eBha9EyjVqXCHSfitifufGi" alt="Mẫu Spa" onerror="handleDriveImgError(this, '1yrluJrYy9eBha9EyjVqXCHSfitifufGi', 'Spa')" class="w-full h-14 object-cover rounded">
                                        <img src="https://lh3.googleusercontent.com/d/1uFmzVZ9x3yK2OGv_9tN_Z2J33XV3Z8eC" alt="Mẫu Cafe" onerror="handleDriveImgError(this, '1uFmzVZ9x3yK2OGv_9tN_Z2J33XV3Z8eC', 'Cafe')" class="w-full h-14 object-cover rounded">
                                        <img src="https://lh3.googleusercontent.com/d/1msNWGPQztOxk2t4fQT1_q1bUvFcmWx_z" alt="Mẫu Neon" onerror="handleDriveImgError(this, '1msNWGPQztOxk2t4fQT1_q1bUvFcmWx_z', 'Neon')" class="w-full h-14 object-cover rounded">
                                    </div>
                                </div>
                            </div>

                            <!-- Nút tương tác Fanpage -->
                            <div class="grid grid-cols-2 gap-2.5 mt-3">
                                <a href="https://www.facebook.com/search/top?q=Qu%E1%BA%A3ng%20c%C3%A1o%20m%E1%BB%B9%20thu%E1%BA%ADt%20CCDESIGN"
                                   target="_blank" rel="noopener noreferrer"
                                   class="inline-flex items-center justify-center gap-1.5 py-2.5 px-3 bg-[#1877F2] hover:bg-blue-700 text-white text-xs font-bold rounded-lg transition">
                                    <i class="fa-solid fa-thumbs-up"></i>
                                    <span>Thích Fanpage</span>
                                </a>
                                <a href="https://zalo.me/0981747491"
                                   target="_blank" rel="noopener noreferrer"
                                   class="inline-flex items-center justify-center gap-1.5 py-2.5 px-3 bg-white hover:bg-slate-100 text-slate-800 border border-slate-300 text-xs font-bold rounded-lg transition">
                                    <i class="fa-solid fa-comments text-[#0068FF]"></i>
                                    <span>Nhắn tư vấn</span>
                                </a>
                            </div>
                        </div>
                    </div>

                </div>
            </div>
        </section>

    </main>

    <!-- ==================== FOOTER CHUẨN FLATSOME ==================== -->
    <footer class="bg-brand-dark text-slate-300 pt-10 pb-20 md:pb-10">
        <div class="flatsome-container">
            <div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-4 gap-7 pb-8 border-b border-slate-700/70">
                <!-- Cột 1: Thông tin công ty -->
                <div class="space-y-3">
                    <div class="inline-flex items-center gap-2 bg-white px-2.5 py-1.5 rounded-lg">
                        <img src="https://lh3.googleusercontent.com/d/1xj8qtVUk0wBcugiduHzQdyItO9ad5lhX"
                             alt="Logo CCDESIGN"
                             onerror="handleDriveImgError(this, '1xj8qtVUk0wBcugiduHzQdyItO9ad5lhX', 'CCDESIGN')"
                             class="h-8 w-auto object-contain">
                        <span class="text-xs font-extrabold text-brand-dark">CCDESIGN</span>
                    </div>
                    <h4 class="text-sm font-bold text-white uppercase leading-snug">
                        CÔNG TY TNHH MTV QUẢNG CÁO MỸ THUẬT CCDESIGN
                    </h4>
                    <ul class="space-y-1.5 text-xs text-slate-300">
                        <li><i class="fa-solid fa-location-dot text-amber-400 mr-2"></i>70 Vũ Thạnh, Phường Hòa Xuân, TP Đà Nẵng</li>
                        <li><i class="fa-solid fa-phone text-amber-400 mr-2"></i>Hotline / Zalo: <a href="tel:0981747491" class="font-bold text-white hover:text-amber-300">0981.747.491</a></li>
                        <li><i class="fa-solid fa-globe text-amber-400 mr-2"></i>Website: ccdesign.com</li>
                    </ul>
                </div>

                <!-- Cột 2: Dịch vụ chính -->
                <div>
                    <h4 class="text-xs font-bold text-white uppercase tracking-wider mb-3 pb-2 border-b border-slate-700">DỊCH VỤ BẢNG HIỆU</h4>
                    <ul class="space-y-2 text-xs">
                        <li><a href="#cat-chu-noi" onclick="filterByCategory('chu-noi')" class="hover:text-amber-300 transition">Bảng hiệu chữ nổi Mica, Inox, Alu, Tôn</a></li>
                        <li><a href="#cat-hop-den" onclick="filterByCategory('hop-den')" class="hover:text-amber-300 transition">Bảng hiệu hộp đèn Hiflex, Hút nổi, LED vẫy</a></li>
                        <li><a href="#cat-led-dien-tu" onclick="filterByCategory('led-dien-tu')" class="hover:text-amber-300 transition">Bảng hiệu LED ma trận, Neon Sign, Màn hình LED</a></li>
                        <li><a href="#cat-mat-dung" onclick="filterByCategory('mat-dung')" class="hover:text-amber-300 transition">Ốp mặt dựng Alu, Vách ngăn CNC, Tranh 3D</a></li>
                    </ul>
                </div>

                <!-- Cột 3: Dịch vụ theo ngành -->
                <div>
                    <h4 class="text-xs font-bold text-white uppercase tracking-wider mb-3 pb-2 border-b border-slate-700">THEO NGÀNH NGHỀ</h4>
                    <ul class="space-y-2 text-xs">
                        <li><a href="#cat-nganh-nghe" onclick="filterByCategory('nganh-nghe')" class="hover:text-amber-300 transition">Bảng hiệu Spa / Thẩm mỹ viện</a></li>
                        <li><a href="#cat-nganh-nghe" onclick="filterByCategory('nganh-nghe')" class="hover:text-amber-300 transition">Bảng hiệu Quán Cafe / Trà sữa / Nhà hàng</a></li>
                        <li><a href="#cat-nganh-nghe" onclick="filterByCategory('nganh-nghe')" class="hover:text-amber-300 transition">Bảng hiệu Shop thời trang / Showroom</a></li>
                        <li><a href="#cat-nganh-nghe" onclick="filterByCategory('nganh-nghe')" class="hover:text-amber-300 transition">Bảng hiệu Công ty / Văn phòng / Nhà xưởng</a></li>
                    </ul>
                </div>

                <!-- Cột 4: Liên kết nhanh -->
                <div>
                    <h4 class="text-xs font-bold text-white uppercase tracking-wider mb-3 pb-2 border-b border-slate-700">HỖ TRỢ KHÁCH HÀNG</h4>
                    <ul class="space-y-2 text-xs">
                        <li><a href="#du-an" class="hover:text-amber-300 transition">Dự án đã thi công</a></li>
                        <li><a href="#bang-gia" class="hover:text-amber-300 transition">Bảng giá thi công tham khảo</a></li>
                        <li><a href="#tin-tuc" class="hover:text-amber-300 transition">Tin tức &amp; Tư vấn thiết kế</a></li>
                        <li><a href="#form-bao-gia" class="hover:text-amber-300 transition">Gửi yêu cầu khảo sát miễn phí</a></li>
                    </ul>
                </div>
            </div>
            <div class="pt-5 flex flex-col sm:flex-row items-center justify-between gap-2 text-xs text-slate-400">
                <p>&copy; 2026 CÔNG TY TNHH MTV QUẢNG CÁO MỸ THUẬT CCDESIGN (ccdesign.com). Bảo lưu mọi quyền.</p>
                <p>Thiết kế chuẩn giao diện Flatsome</p>
            </div>
        </div>
    </footer>

    <!-- ==================== CÁC NÚT LIÊN HỆ NỔI BẬT: ZALO, FACEBOOK, HOTLINE ==================== -->
    <!-- Tương thích hoàn hảo trên Máy tính (góc phải dưới) và Điện thoại (gọn đẹp không tràn viền) -->
    <div class="fixed right-3 bottom-4 z-40 flex flex-col items-end gap-2.5">
        <!-- Nút Zalo -->
        <a href="https://zalo.me/0981747491" target="_blank" rel="noopener noreferrer" aria-label="Chat Zalo CCDESIGN"
           class="group flex items-center gap-2 bg-[#0068FF] hover:bg-blue-700 text-white px-3 py-2.5 md:px-3.5 md:py-2.5 rounded-full shadow-lg transition">
            <span class="inline-flex items-center justify-center w-6 h-6 rounded-full bg-white text-[#0068FF] font-extrabold text-[11px] leading-none">Zalo</span>
            <span class="hidden md:inline text-xs font-bold pr-1 whitespace-nowrap">Chat Zalo</span>
        </a>

        <!-- Nút Facebook -->
        <a href="https://www.facebook.com/search/top?q=Qu%E1%BA%A3ng%20c%C3%A1o%20m%E1%BB%B9%20thu%E1%BA%ADt%20CCDESIGN"
           target="_blank" rel="noopener noreferrer" aria-label="Fanpage Facebook CCDESIGN"
           class="group flex items-center gap-2 bg-[#1877F2] hover:bg-blue-800 text-white px-3 py-2.5 md:px-3.5 md:py-2.5 rounded-full shadow-lg transition">
            <span class="inline-flex items-center justify-center w-6 h-6 rounded-full bg-white text-[#1877F2] text-sm">
                <i class="fa-brands fa-facebook-f"></i>
            </span>
            <span class="hidden md:inline text-xs font-bold pr-1 whitespace-nowrap">Facebook</span>
        </a>

        <!-- Nút Hotline -->
        <a href="tel:0981747491" aria-label="Gọi Hotline 0981.747.491"
           class="contact-pulse flex items-center gap-2 bg-brand-primary hover:bg-red-800 text-white px-3 py-2.5 md:px-4 md:py-2.5 rounded-full shadow-xl transition">
            <span class="inline-flex items-center justify-center w-6 h-6 rounded-full bg-white text-brand-primary text-xs">
                <i class="fa-solid fa-phone-volume"></i>
            </span>
            <span class="text-xs font-extrabold pr-1 whitespace-nowrap">0981.747.491</span>
        </a>
    </div>

    <!-- ==================== NGĂN KÉO GIỎ HÀNG (CART DRAWER) ==================== -->
    <div id="cart-overlay" onclick="toggleCartDrawer(false)" class="fixed inset-0 bg-black/50 z-50 hidden"></div>
    <aside id="cart-drawer"
           class="fixed top-0 right-0 bottom-0 w-[340px] max-w-[92vw] bg-white z-50 transform translate-x-full transition-transform duration-300 shadow-2xl flex flex-col">
        <div class="flex items-center justify-between px-4 py-3.5 bg-brand-dark text-white">
            <h3 class="text-sm font-bold uppercase tracking-wide"><i class="fa-solid fa-bag-shopping mr-2 text-amber-400"></i>Giỏ hàng báo giá</h3>
            <button type="button" onclick="toggleCartDrawer(false)" aria-label="Đóng giỏ hàng"
                    class="w-8 h-8 rounded-lg bg-white/10 flex items-center justify-center hover:bg-white/20">
                <i class="fa-solid fa-xmark"></i>
            </button>
        </div>
        <div id="cart-items-list" class="flex-1 overflow-y-auto p-4 space-y-3"></div>
        <div class="p-4 border-t border-slate-200 bg-slate-50 space-y-3">
            <div class="flex items-center justify-between text-sm">
                <span class="font-semibold text-slate-600">Tạm tính:</span>
                <span id="cart-total-price" class="text-base font-extrabold text-brand-primary">0₫</span>
            </div>
            <button type="button" onclick="proceedCartToQuote()"
                    class="w-full py-2.5 bg-brand-primary hover:bg-red-800 text-white text-xs font-bold uppercase rounded-lg shadow transition">
                Gửi danh sách nhận báo giá
            </button>
        </div>
    </aside>

    <!-- ==================== MODAL XEM NHANH SẢN PHẨM / DỰ ÁN / BÀI VIẾT ==================== -->
    <div id="detail-modal" class="fixed inset-0 z-50 hidden items-center justify-center bg-black/60 p-3">
        <div class="bg-white rounded-xl max-w-2xl w-full max-h-[90vh] overflow-y-auto shadow-2xl border border-slate-200 relative">
            <button type="button" onclick="closeDetailModal()" aria-label="Đóng cửa sổ"
                    class="absolute top-3 right-3 z-10 w-8 h-8 rounded-full bg-slate-100 hover:bg-brand-primary hover:text-white text-slate-700 flex items-center justify-center transition">
                <i class="fa-solid fa-xmark"></i>
            </button>
            <div id="detail-modal-body" class="p-4 md:p-6"></div>
        </div>
    </div>

    <!-- ==================== THÔNG BÁO NHẸ (TOAST - THAY THẾ ALERT) ==================== -->
    <div id="toast-box"
         class="fixed bottom-4 left-1/2 -translate-x-1/2 z-50 hidden bg-brand-dark text-white text-xs md:text-sm font-medium px-4 py-2.5 rounded-full shadow-xl border border-slate-600 max-w-[90vw] text-center">
    </div>

    <!-- ==================== JAVASCRIPT XỬ LÝ DỮ LIỆU & TƯƠNG TÁC ==================== -->
    <script>
        /* =========================================================================
           1. HỖ TRỢ HIỂN THỊ ẢNH GOOGLE DRIVE ỔN ĐỊNH VỚI DỰ PHÒNG ĐA TẦNG
           ========================================================================= */
        function getDriveImageUrl(fileId) {
            return `https://lh3.googleusercontent.com/d/${fileId}=w800`;
        }

        function handleDriveImgError(imgEl, fileId, fallbackText) {
            try {
                const attempt = parseInt(imgEl.dataset.retry || '0', 10);
                if (attempt === 0) {
                    imgEl.dataset.retry = '1';
                    imgEl.src = `https://drive.google.com/thumbnail?id=${fileId}&sz=w800`;
                } else if (attempt === 1) {
                    imgEl.dataset.retry = '2';
                    imgEl.src = `https://lh3.googleusercontent.com/d/${fileId}`;
                } else {
                    imgEl.onerror = null;
                    const safeLabel = encodeURIComponent(fallbackText || 'CCDESIGN');
                    imgEl.src = `https://placehold.co/600x450/1b2538/ffffff?text=${safeLabel}`;
                }
            } catch (e) {
                imgEl.onerror = null;
            }
        }

        function formatVND(amount) {
            return Number(amount).toLocaleString('vi-VN') + '₫';
        }

        /* =========================================================================
           2. DỮ LIỆU DANH MỤC & SẢN PHẨM CHUẨN THEO YÊU CẦU
           ========================================================================= */
        const SERVICE_CATEGORIES = [
            { id: 'chu-noi', anchor: 'cat-chu-noi', title: 'Bảng hiệu chữ nổi' },
            { id: 'hop-den', anchor: 'cat-hop-den', title: 'Bảng hiệu hộp đèn' },
            { id: 'led-dien-tu', anchor: 'cat-led-dien-tu', title: 'Bảng hiệu đèn LED & Điện tử' },
            { id: 'mat-dung', anchor: 'cat-mat-dung', title: 'Mặt dựng & Trang trí nội ngoại thất' },
            { id: 'nganh-nghe', anchor: 'cat-nganh-nghe', title: 'Dịch vụ theo ngành nghề' }
        ];

        const PRODUCTS_DATA = [
            /* --- Bảng hiệu chữ nổi --- */
            {
                id: 'sp-1',
                category: 'chu-noi',
                subType: 'Chữ nổi Mica (có đèn / không đèn)',
                name: 'Chữ nổi mica vàng, viền inox vàng gương',
                driveId: '1eltuZPPzWU59Xlu4KUlzd0CXNowtyyut',
                oldPrice: 1850000,
                price: 1550000,
                unit: '/m²',
                discount: 16,
                desc: 'Mặt chữ sử dụng Mica Đài Loan màu vàng xuyên sáng cao cấp, kết hợp viền Inox 304 vàng gương sang trọng, gắn LED module siêu sáng chống nước IP68.'
            },
            {
                id: 'sp-2',
                category: 'chu-noi',
                subType: 'Chữ nổi Inox (vàng gương, trắng xước, đồng...)',
                name: 'Chữ nổi inox vàng đồng 304',
                driveId: '1Q6V9g-FSJEQVV14hkUCmHU_WAIRrFzmy',
                oldPrice: 3600000,
                price: 2950000,
                unit: '/m²',
                discount: 18,
                desc: 'Gia công từ thép không gỉ Inox 304 mạ PVD vàng đồng bền màu ngoài trời, uốn nổi sắc nét bằng công nghệ cắt Laser Fiber hiện đại.'
            },
            {
                id: 'sp-3',
                category: 'chu-noi',
                subType: 'Chữ nổi Tôn sơn tĩnh điện',
                name: 'Chữ Tôn Sơn Tĩnh Điện',
                driveId: '1TshEeIrMXrAU_l5PWq8F-oRKmQSUlcOV',
                oldPrice: 1600000,
                price: 1350000,
                unit: '/m²',
                discount: 16,
                desc: 'Chữ nổi tôn mạ kẽm độ dày 1.0–1.5mm phủ sơn tĩnh điện bền màu, chịu gió bão cực tốt, chuyên dùng cho bộ chữ kích thước lớn trên nóc tòa nhà, nhà xưởng.'
            },
            {
                id: 'sp-4',
                category: 'chu-noi',
                subType: 'Chữ nổi Alu',
                name: 'Chữ nổi Alu',
                driveId: '11x4Xh18vRUX0F8TfJ6fsrQTIcqeaw48K',
                oldPrice: 1200000,
                price: 980000,
                unit: '/m²',
                discount: 18,
                desc: 'Chữ nổi Aluminium nhẹ, cứng cáp, đa dạng màu sắc (gương vàng, đen bóng, đỏ, bạc), chi phí hợp lý và chống ăn mòn hiệu quả.'
            },

            /* --- Bảng hiệu hộp đèn --- */
            {
                id: 'sp-5',
                category: 'hop-den',
                subType: 'Hộp đèn bạt Hiflex / bạt 3M',
                name: 'Hộp đèn in bạt Hiflex',
                driveId: '1ZEvhtp7yak4WrE_QgIMjtqWc6b2pjO0i',
                oldPrice: 680000,
                price: 550000,
                unit: '/m²',
                discount: 19,
                desc: 'Khung sắt hộp mạ kẽm chắc chắn, căng bạt Hiflex xuyên sáng in kỹ thuật số độ phân giải cao, bo viền nhôm V thẩm mỹ, chiếu sáng LED tiết kiệm điện.'
            },
            {
                id: 'sp-6',
                category: 'hop-den',
                subType: 'Hộp đèn Mica hút nổi (tròn, vuông, elip)',
                name: 'Hộp đèn hút nổi mica chữ nhật 40cmx60cm',
                driveId: '1jjVZEZ9Ajv31dksuOGiv7a-4WKYAmNwk',
                oldPrice: 1150000,
                price: 950000,
                unit: '/bộ',
                discount: 17,
                desc: 'Hộp đèn Mica hút nổi 2 mặt kích thước 40x60cm, khung nhôm định hình sơn tĩnh điện, in UV trực tiếp hoặc dán decal sắc nét, ánh sáng đều đẹp.'
            },
            {
                id: 'sp-7',
                category: 'hop-den',
                subType: 'Hộp đèn siêu mỏng (tranh điện)',
                name: 'Hộp đèn siêu mỏng',
                driveId: '1yuCXyWds67pZro1BWb9Nutx4vB1TJnV_',
                oldPrice: 1450000,
                price: 1190000,
                unit: '/bộ',
                discount: 18,
                desc: 'Thiết kế nắp hít/nắp bật siêu mỏng chỉ 1.5–2.5cm, tấm dẫn sáng công nghệ laser giúp hình ảnh backlit nổi bật, dễ dàng thay đổi nội dung menu, poster.'
            },
            {
                id: 'sp-8',
                category: 'hop-den',
                subType: 'Hộp đèn LED vẫy',
                name: 'Hộp Đèn LED Vẫy',
                driveId: '1ytxsaMb693Imk16HhcQ5TDHgAbn2kpY8',
                oldPrice: 1800000,
                price: 1490000,
                unit: '/bộ',
                discount: 17,
                desc: 'Hộp đèn LED vẫy 2 mặt thu hút khách hàng từ xa hai chiều đường, dùng bóng LED ruồi siêu sáng tuổi thọ cao, có mạch nháy lập trình bắt mắt.'
            },

            /* --- Bảng hiệu đèn LED & Điện tử --- */
            {
                id: 'sp-9',
                category: 'led-dien-tu',
                subType: 'Bảng hiệu LED ma trận (chạy chữ)',
                name: 'Biển LED ma trận',
                driveId: '1-IwyYV303hzGkMaMufQrhDC9A6xWaV0E',
                oldPrice: 4200000,
                price: 3500000,
                unit: '/m²',
                discount: 17,
                desc: 'Biển LED ma trận P10 ngoài trời siêu sáng (1 màu, 3 màu hoặc Full Color), thay đổi nội dung chạy chữ nhanh chóng qua điện thoại Wifi.'
            },
            {
                id: 'sp-10',
                category: 'led-dien-tu',
                subType: 'Đèn LED Neon Sign (uốn chữ nghệ thuật)',
                name: 'Thi công đèn Neon Sign LED',
                driveId: '1msNWGPQztOxk2t4fQT1_q1bUvFcmWx_z',
                oldPrice: 1650000,
                price: 1350000,
                unit: '/bộ',
                discount: 18,
                desc: 'Dây LED Neon Silicon mềm dẻo uốn chữ và logo nghệ thuật gắn trên nền Mica trong suốt, an toàn nguồn 12V, không tỏa nhiệt, cực thu hút giới trẻ.'
            },
            {
                id: 'sp-11',
                category: 'led-dien-tu',
                subType: 'Màn hình LED quảng cáo',
                name: 'Màn hình LED quảng cáo',
                driveId: '1USMMiH87hI6eHzomjhOg3mscwjYdpV3t',
                oldPrice: 14500000,
                price: 12500000,
                unit: '/m²',
                discount: 14,
                desc: 'Màn hình LED P3, P4, P5 trình chiếu video, hình ảnh Full HD sắc nét trong nhà và ngoài trời cho showroom, trung tâm thương mại, sự kiện.'
            },

            /* --- Mặt dựng & Trang trí nội ngoại thất --- */
            {
                id: 'sp-12',
                category: 'mat-dung',
                subType: 'Ốp mặt dựng Alu (Aluminium)',
                name: 'Thi công tấm Alu',
                driveId: '1fP9zmgUXoK61CXrJ59WUcIhjqfBf77YN',
                oldPrice: 780000,
                price: 650000,
                unit: '/m²',
                discount: 17,
                desc: 'Thi công ốp mặt dựng tấm hợp kim nhôm nhựa Alu Alcorest/Triều Chen trên hệ khung sắt hộp mạ kẽm chuẩn kỹ thuật, phay rãnh gấp mép kín khít.'
            },
            {
                id: 'sp-13',
                category: 'mat-dung',
                subType: 'Vách ngăn CNC / Cắt khắc Laser',
                name: 'Vách ngăn CNC',
                driveId: '1PJ9_XZlkv3TxRKt6_VQ69kOn0x-ayG3u',
                oldPrice: 1350000,
                price: 1120000,
                unit: '/m²',
                discount: 17,
                desc: 'Cắt CNC hoa văn tinh xảo trên chất liệu gỗ MDF chống ẩm, nhựa PVC Pima hoặc tấm Alu trang trí phòng khách, spa, nhà hàng và văn phòng.'
            },
            {
                id: 'sp-14',
                category: 'mat-dung',
                subType: 'Tranh dán tường, decal kính văn phòng',
                name: 'Tranh Dán Tường 3D',
                driveId: '1gEF5dyPZVWtx-t0U232AD8dkFRMuYv0Z',
                oldPrice: 320000,
                price: 250000,
                unit: '/m²',
                discount: 22,
                desc: 'In UV tranh dán tường 3D vải lụa cao cấp và dán decal mờ cắt logo cho cửa kính văn phòng, showroom sắc nét, dễ lau chùi và bền màu.'
            },

            /* --- Dịch vụ theo ngành nghề --- */
            {
                id: 'sp-15',
                category: 'nganh-nghe',
                subType: 'Bảng hiệu Spa / Thẩm mỹ viện',
                name: 'Bảng Quảng Cáo Spa',
                driveId: '1yrluJrYy9eBha9EyjVqXCHSfitifufGi',
                oldPrice: 9500000,
                price: 7900000,
                unit: '/gói',
                discount: 17,
                desc: 'Thiết kế thi công trọn gói bảng hiệu Spa, Thẩm mỹ viện sang trọng với nền Alu/lam sóng kết hợp chữ nổi Inox vàng gương hắt sáng chân.'
            },
            {
                id: 'sp-16',
                category: 'nganh-nghe',
                subType: 'Bảng hiệu Quán Cafe / Trà sữa / Nhà hàng',
                name: 'Bảng hiệu Quán Cafe',
                driveId: '1uFmzVZ9x3yK2OGv_9tN_Z2J33XV3Z8eC',
                oldPrice: 7200000,
                price: 5900000,
                unit: '/gói',
                discount: 18,
                desc: 'Bảng hiệu phong cách hiện đại, vintage hoặc tối giản cho Quán Cafe, Trà sữa, Nhà hàng kết hợp hộp đèn hút nổi và đèn LED Neon trang trí.'
            },
            {
                id: 'sp-17',
                category: 'nganh-nghe',
                subType: 'Bảng hiệu Shop thời trang / Showroom',
                name: 'Bảng hiệu Shop thời trang',
                driveId: '1TCAAv9Svq_kbrKWU32xEGsK7FveSN614',
                oldPrice: 8800000,
                price: 7400000,
                unit: '/gói',
                discount: 16,
                desc: 'Nâng tầm nhận diện thương hiệu cho Shop thời trang, Showroom trưng bày với hệ chữ nổi sáng mặt tinh tế và đèn rọi mặt tiền ấn tượng.'
            },
            {
                id: 'sp-18',
                category: 'nganh-nghe',
                subType: 'Bảng hiệu Công ty / Văn phòng / Nhà xưởng',
                name: 'Bảng hiệu Công ty',
                driveId: '1C0Z2-gJ7DzmXoYHUz5zqADlBntYW5nOY',
                oldPrice: 6500000,
                price: 5400000,
                unit: '/gói',
                discount: 17,
                desc: 'Thi công bảng hiệu trụ sở công ty, biển tên công ty Inox ăn mòn/Mica dán decal, backdrop quầy lễ tân và hệ thống biển chỉ dẫn nhà xưởng.'
            }
        ];

        const PROJECTS_DATA = [
            {
                id: 'da-1',
                categoryLabel: 'Bảng hiệu mặt tiền / Mặt dựng Alu',
                name: 'Quán sữa chua cô Tây',
                driveId: '1lrCUSWJyr4im-4BWgLAL5K9RCJRVKIFc',
                location: 'TP. Đà Nẵng',
                desc: 'Thi công hoàn thiện mặt tiền ốp tấm Alu màu sắc nổi bật kết hợp bộ chữ nổi Mica phát sáng và hệ thống đèn chiếu sáng ban đêm.'
            },
            {
                id: 'da-2',
                categoryLabel: 'Hộp đèn / LED vẫy',
                name: 'Văn phòng bảo hiểm nhân thọ Hàn Quốc',
                driveId: '1mR0MMFVFvYr_hPUG0iqEz0XckK0kWJBb',
                location: 'TP. Đà Nẵng',
                desc: 'Gia công lắp đặt hệ thống bảng hộp đèn xuyên sáng chuẩn bộ nhận diện thương hiệu quốc tế, đảm bảo độ phẳng và ánh sáng đồng đều.'
            },
            {
                id: 'da-3',
                categoryLabel: 'Backdrop lễ tân / Văn phòng',
                name: 'Backdrop Quầy Lễ Tân',
                driveId: '1WlWNV-dv9hnRqgMqlIOzysywYbw08w_6',
                location: 'TP. Đà Nẵng',
                desc: 'Thiết kế thi công vách nền quầy lễ tân sang trọng kết hợp logo và tên công ty chữ nổi Mica/Inox hắt sáng chân đầy chuyên nghiệp.'
            },
            {
                id: 'da-4',
                categoryLabel: 'Chữ nổi nghệ thuật / Neon Sign',
                name: 'Chữ nổi nghệ thuật',
                driveId: '1_Ybj3TjwIs4Pt_HQz9I20V0a46Vo7R6e',
                location: 'TP. Đà Nẵng',
                desc: 'Uốn chữ nổi nghệ thuật và đèn LED Neon Sign theo thiết kế riêng, tạo điểm nhấn check-in ấn tượng cho không gian kinh doanh.'
            }
        ];

        const NEWS_DATA = [
            {
                id: 'news-1',
                date: '20/12/2026',
                title: 'Nên chọn chữ nổi Mica hay chữ nổi Inox 304 cho mặt tiền?',
                driveId: '1eltuZPPzWU59Xlu4KUlzd0CXNowtyyut',
                excerpt: 'So sánh ưu nhược điểm về độ bền, tính thẩm mỹ và ngân sách giữa chữ nổi Mica phát sáng và chữ nổi Inox vàng gương.',
                content: 'Chữ nổi Mica có ưu điểm đa dạng màu sắc, xuyên sáng mặt chữ rực rỡ vào ban đêm và giá thành hợp lý. Trong khi đó, chữ nổi Inox 304 vàng gương hoặc trắng xước lại mang đến vẻ sang trọng đẳng cấp và chống oxy hóa tuyệt vời trước khí hậu biển Đà Nẵng. Giải pháp kết hợp mặt Mica viền Inox hiện đang được nhiều Spa, Showroom lựa chọn nhất.'
            },
            {
                id: 'news-2',
                date: '14/12/2026',
                title: 'Kinh nghiệm làm mặt dựng Alu bền đẹp chống chịu mưa bão miền Trung',
                driveId: '1fP9zmgUXoK61CXrJ59WUcIhjqfBf77YN',
                excerpt: 'Những tiêu chuẩn quan trọng về khung sắt mạ kẽm, độ dày tấm Alu ngoài trời và kỹ thuật bơm keo Silicon chống thấm.',
                content: 'Để mặt dựng Alu chịu được nắng gió miền Trung trong 5-10 năm, CCDESIGN luôn sử dụng sắt hộp mạ kẽm 25x25mm hoặc 30x30mm độ dày tiêu chuẩn, tấm Alu ngoài trời PVDF dày 3mm (nhôm 0.21mm trở lên) và đi keo chống thấm kỹ lưỡng tại các đường ron.'
            },
            {
                id: 'news-3',
                date: '05/12/2026',
                title: 'Xu hướng hộp đèn Mica hút nổi & LED vẫy thu hút khách cho quán Cafe',
                driveId: '1jjVZEZ9Ajv31dksuOGiv7a-4WKYAmNwk',
                excerpt: 'Làm thế nào để khách đi đường dễ dàng nhìn thấy quán của bạn từ xa cả ban ngày lẫn buổi tối với chi phí tối ưu.',
                content: 'Hộp đèn Mica hút nổi kích thước 40x60cm hoặc tròn 60cm đặt vuông góc mặt tiền giúp tăng gấp đôi khả năng nhận diện từ hai chiều đường. Kết hợp cùng hộp đèn siêu mỏng làm bảng menu quầy pha chế sẽ mang lại diện mạo chuyên nghiệp cho quán.'
            },
            {
                id: 'news-4',
                date: '28/11/2026',
                title: 'Quy trình thiết kế & thi công bảng hiệu trọn gói tại CCDESIGN Đà Nẵng',
                driveId: '1WlWNV-dv9hnRqgMqlIOzysywYbw08w_6',
                excerpt: 'Từ bước khảo sát đo đạc thực tế, dựng phối cảnh 3D cho đến sản xuất tại xưởng và lắp đặt bàn giao bảo hành.',
                content: 'Tại CCDESIGN (70 Vũ Thạnh, P. Hòa Xuân, TP Đà Nẵng), mọi công trình đều tuân thủ 5 bước minh bạch: (1) Khảo sát tận nơi miễn phí, (2) Tư vấn vật liệu & gửi báo giá chi tiết, (3) Thiết kế bản vẽ 2D/3D trực quan, (4) Gia công CNC/Laser tại xưởng, (5) Lắp đặt an toàn và bảo hành chu đáo 12-24 tháng.'
            }
        ];

        /* =========================================================================
           3. STATE & RENDER SẢN PHẨM CHUẨN FLATSOME (2 CỘT TRÊN MOBILE)
           ========================================================================= */
        let currentCategory = 'all';
        let currentSearchQuery = '';
        let cart = [];

        function renderServicesCatalog() {
            const container = document.getElementById('services-catalog-container');
            const searchBar = document.getElementById('search-status-bar');
            const searchStatusText = document.getElementById('search-status-text');

            const query = currentSearchQuery.trim().toLowerCase();

            // Lọc danh sách sản phẩm theo tìm kiếm và danh mục
            const filtered = PRODUCTS_DATA.filter(item => {
                const matchCat = currentCategory === 'all' || item.category === currentCategory;
                const matchQuery = !query ||
                    item.name.toLowerCase().includes(query) ||
                    item.subType.toLowerCase().includes(query) ||
                    item.desc.toLowerCase().includes(query);
                return matchCat && matchQuery;
            });

            if (query) {
                searchBar.classList.remove('hidden');
                searchStatusText.textContent = `Tìm thấy ${filtered.length} sản phẩm cho từ khóa "${currentSearchQuery}"`;
            } else {
                searchBar.classList.add('hidden');
            }

            if (filtered.length === 0) {
                container.innerHTML = `
                    <div class="bg-white rounded-xl border border-slate-200 p-8 text-center space-y-2">
                        <i class="fa-solid fa-magnifying-glass text-2xl text-slate-300"></i>
                        <p class="text-sm font-semibold text-slate-700">Không tìm thấy sản phẩm phù hợp.</p>
                        <button type="button" onclick="clearSearch()" class="px-4 py-2 text-xs font-bold bg-brand-primary text-white rounded-lg">Xem tất cả dịch vụ</button>
                    </div>
                `;
                return;
            }

            // Nhóm theo từng danh mục để dễ quản lý chuẩn UX Builder Flatsome
            const categoriesToShow = SERVICE_CATEGORIES.filter(cat =>
                filtered.some(p => p.category === cat.id)
            );

            container.innerHTML = categoriesToShow.map(cat => {
                const catProducts = filtered.filter(p => p.category === cat.id);
                return `
                    <div id="${cat.anchor}" class="scroll-mt-32">
                        <div class="flex items-center justify-between mb-3 pb-1.5 border-b border-slate-200">
                            <h3 class="text-[13px] md:text-[15px] font-bold uppercase text-brand-dark flex items-center gap-2">
                                <span class="w-1.5 h-4 bg-brand-primary rounded-full inline-block"></span>
                                <span>${cat.title}</span>
                            </h3>
                            <span class="text-[11px] font-medium text-slate-500">${catProducts.length} mẫu</span>
                        </div>

                        <!-- Lưới sản phẩm chuẩn Flatsome: 2 cột trên điện thoại, 3 cột tablet, 4 cột máy tính -->
                        <div class="grid grid-cols-2 md:grid-cols-3 lg:grid-cols-4 gap-2.5 md:gap-4">
                            ${catProducts.map(item => `
                                <article class="group bg-white rounded-lg border border-slate-200 hover:border-brand-primary/50 hover:shadow-md transition flex flex-col overflow-hidden">
                                    <!-- Khung ảnh sản phẩm + % giảm giá ở góc trái trên cùng -->
                                    <div class="relative w-full aspect-[4/3] bg-slate-100 overflow-hidden cursor-pointer" onclick="openProductModal('${item.id}')">
                                        <span class="flatsome-sale-badge">-${item.discount}%</span>
                                        <img src="${getDriveImageUrl(item.driveId)}"
                                             alt="${item.name}"
                                             loading="lazy"
                                             onerror="handleDriveImgError(this, '${item.driveId}', '${item.name}')"
                                             class="w-full h-full object-cover group-hover:scale-105 transition duration-300">
                                    </div>

                                    <!-- Thông tin sản phẩm: tên chữ nhỏ chuẩn Flatsome, hiển thị trọn vẹn không bị cắt chữ -->
                                    <div class="p-2.5 md:p-3 flex-1 flex flex-col justify-between">
                                        <div>
                                            <p class="text-[10.5px] md:text-[11px] text-slate-400 leading-tight mb-1 break-words">${item.subType}</p>
                                            <h4 onclick="openProductModal('${item.id}')"
                                                class="text-[12.5px] md:text-[13.5px] font-medium text-slate-800 hover:text-brand-primary leading-snug cursor-pointer break-words whitespace-normal">
                                                ${item.name}
                                            </h4>
                                        </div>

                                        <div class="mt-2.5 pt-2 border-t border-slate-100">
                                            <!-- Giá gốc gạch ngang & Giá giảm nổi bật chuẩn Flatsome -->
                                            <div class="flex flex-wrap items-baseline gap-x-1.5 gap-y-0.5 mb-2">
                                                <span class="text-[11px] text-slate-400 line-through">${formatVND(item.oldPrice)}</span>
                                                <span class="text-[12.5px] md:text-[13.5px] font-bold text-brand-primary">${formatVND(item.price)}<span class="text-[10.5px] font-normal text-slate-500">${item.unit}</span></span>
                                            </div>
                                            <button type="button" onclick="addToCart('${item.id}')"
                                                    class="w-full py-1.5 px-2 text-[11px] md:text-xs font-semibold text-brand-dark bg-slate-100 hover:bg-brand-primary hover:text-white rounded-md transition flex items-center justify-center gap-1">
                                                <i class="fa-solid fa-cart-plus text-[10px]"></i>
                                                <span>Thêm giỏ hàng</span>
                                            </button>
                                        </div>
                                    </div>
                                </article>
                            `).join('')}
                        </div>
                    </div>
                `;
            }).join('');
        }

        function filterByCategory(catId) {
            currentCategory = catId;
            document.querySelectorAll('.cat-tab').forEach(btn => {
                const isActive = btn.dataset.cat === catId;
                btn.className = isActive
                    ? 'cat-tab shrink-0 px-3 py-1.5 text-[11.5px] font-semibold rounded-full bg-brand-primary text-white whitespace-nowrap transition'
                    : 'cat-tab shrink-0 px-3 py-1.5 text-[11.5px] font-semibold rounded-full bg-white text-slate-700 border border-slate-200 hover:border-brand-primary whitespace-nowrap transition';
            });
            renderServicesCatalog();
        }

        function handleSearchSubmit(e) {
            e.preventDefault();
            const input = document.getElementById('header-search-input');
            currentSearchQuery = input.value;
            currentCategory = 'all';
            filterByCategory('all');
            document.getElementById('dich-vu').scrollIntoView({ behavior: 'smooth' });
        }

        function clearSearch() {
            currentSearchQuery = '';
            document.getElementById('header-search-input').value = '';
            filterByCategory('all');
        }

        /* =========================================================================
           4. RENDER DỰ ÁN ĐÃ LÀM & BÀI VIẾT TIN TỨC
           ========================================================================= */
        function renderProjects() {
            const grid = document.getElementById('projects-grid');
            grid.innerHTML = PROJECTS_DATA.map(proj => `
                <article onclick="openProjectModal('${proj.id}')"
                         class="group bg-white rounded-lg border border-slate-200 hover:border-brand-primary/50 hover:shadow-md overflow-hidden cursor-pointer transition flex flex-col">
                    <div class="w-full aspect-[4/3] bg-slate-100 overflow-hidden">
                        <img src="${getDriveImageUrl(proj.driveId)}"
                             alt="${proj.name}"
                             loading="lazy"
                             onerror="handleDriveImgError(this, '${proj.driveId}', '${proj.name}')"
                             class="w-full h-full object-cover group-hover:scale-105 transition duration-300">
                    </div>
                    <div class="p-2.5 md:p-3.5 flex-1 flex flex-col justify-between">
                        <div>
                            <p class="text-[10.5px] md:text-[11px] font-medium text-brand-primary mb-1 break-words">${proj.categoryLabel}</p>
                            <h3 class="text-[12.5px] md:text-[14px] font-semibold text-slate-800 group-hover:text-brand-primary leading-snug break-words whitespace-normal">
                                ${proj.name}
                            </h3>
                        </div>
                        <p class="text-[11px] text-slate-500 mt-2 flex items-center gap-1">
                            <i class="fa-solid fa-location-dot text-slate-400"></i>
                            <span>${proj.location}</span>
                        </p>
                    </div>
                </article>
            `).join('');
        }

        function renderNews() {
            const grid = document.getElementById('news-grid');
            grid.innerHTML = NEWS_DATA.map(post => `
                <article onclick="openNewsModal('${post.id}')"
                         class="group bg-white rounded-lg border border-slate-200 hover:border-brand-primary/50 hover:shadow-md overflow-hidden cursor-pointer transition flex flex-col">
                    <div class="w-full aspect-[16/10] bg-slate-100 overflow-hidden">
                        <img src="${getDriveImageUrl(post.driveId)}"
                             alt="${post.title}"
                             loading="lazy"
                             onerror="handleDriveImgError(this, '${post.driveId}', 'Tin tức CCDESIGN')"
                             class="w-full h-full object-cover group-hover:scale-105 transition duration-300">
                    </div>
                    <div class="p-3.5 flex-1 flex flex-col justify-between">
                        <div>
                            <p class="text-[11px] text-slate-400 mb-1"><i class="fa-regular fa-calendar mr-1"></i>${post.date}</p>
                            <h3 class="text-[13px] md:text-[14px] font-bold text-slate-800 group-hover:text-brand-primary leading-snug mb-1.5">
                                ${post.title}
                            </h3>
                            <p class="text-xs text-slate-600 leading-relaxed">${post.excerpt}</p>
                        </div>
                        <span class="inline-flex items-center gap-1 text-xs font-semibold text-brand-primary mt-3">
                            Đọc tiếp <i class="fa-solid fa-angle-right text-[11px]"></i>
                        </span>
                    </div>
                </article>
            `).join('');
        }

        /* =========================================================================
           5. SLIDER 2 BANNER TỰ TRƯỢT MỖI 3 GIÂY
           ========================================================================= */
        let bannerIndex = 0;
        const totalBanners = 2;
        let bannerTimer = null;

        function updateBannerPosition() {
            const track = document.getElementById('banner-track');
            if (!track) return;
            track.style.transform = `translateX(-${bannerIndex * 100}%)`;

            for (let i = 0; i < totalBanners; i++) {
                const dot = document.getElementById(`banner-dot-${i}`);
                if (!dot) continue;
                if (i === bannerIndex) {
                    dot.className = 'w-5 md:w-7 h-1.5 md:h-2 rounded-full bg-amber-400 transition-all';
                } else {
                    dot.className = 'w-2 md:w-2.5 h-1.5 md:h-2 rounded-full bg-white/50 transition-all';
                }
            }
        }

        function nextBanner() {
            bannerIndex = (bannerIndex + 1) % totalBanners;
            updateBannerPosition();
            resetBannerAutoSlide();
        }

        function prevBanner() {
            bannerIndex = (bannerIndex - 1 + totalBanners) % totalBanners;
            updateBannerPosition();
            resetBannerAutoSlide();
        }

        function goToBanner(idx) {
            bannerIndex = idx;
            updateBannerPosition();
            resetBannerAutoSlide();
        }

        function resetBannerAutoSlide() {
            if (bannerTimer) clearInterval(bannerTimer);
            bannerTimer = setInterval(() => {
                bannerIndex = (bannerIndex + 1) % totalBanners;
                updateBannerPosition();
            }, 3000); // Tự trượt chuẩn 3 giây
        }

        // Hỗ trợ vuốt cảm ứng (swipe) cho Banner trên điện thoại
        function initBannerTouchSwipe() {
            const slider = document.getElementById('hero-banner-slider');
            if (!slider) return;
            let startX = 0;
            slider.addEventListener('touchstart', e => {
                startX = e.touches[0].clientX;
            }, { passive: true });
            slider.addEventListener('touchend', e => {
                const endX = e.changedTouches[0].clientX;
                const diff = startX - endX;
                if (Math.abs(diff) > 35) {
                    if (diff > 0) nextBanner();
                    else prevBanner();
                }
            }, { passive: true });
        }

        /* =========================================================================
           6. GIỎ HÀNG & MODAL CHI TIẾT
           ========================================================================= */
        function addToCart(productId) {
            const product = PRODUCTS_DATA.find(p => p.id === productId);
            if (!product) return;
            const existing = cart.find(c => c.id === productId);
            if (existing) {
                existing.qty += 1;
            } else {
                cart.push({ ...product, qty: 1 });
            }
            updateCartUI();
            showToast(`Đã thêm "${product.name}" vào giỏ hàng`);
        }

        function changeCartQty(productId, delta) {
            const item = cart.find(c => c.id === productId);
            if (!item) return;
            item.qty += delta;
            if (item.qty <= 0) {
                cart = cart.filter(c => c.id !== productId);
            }
            updateCartUI();
        }

        function updateCartUI() {
            const badge = document.getElementById('cart-count-badge');
            const list = document.getElementById('cart-items-list');
            const totalEl = document.getElementById('cart-total-price');

            const totalQty = cart.reduce((sum, item) => sum + item.qty, 0);
            const totalPrice = cart.reduce((sum, item) => sum + item.price * item.qty, 0);

            badge.textContent = totalQty;
            totalEl.textContent = formatVND(totalPrice);

            if (cart.length === 0) {
                list.innerHTML = `
                    <div class="text-center py-10 text-slate-400 space-y-2">
                        <i class="fa-solid fa-bag-shopping text-3xl text-slate-300"></i>
                        <p class="text-xs">Giỏ hàng của bạn đang trống.</p>
                    </div>
                `;
                return;
            }

            list.innerHTML = cart.map(item => `
                <div class="flex items-start gap-2.5 p-2.5 rounded-lg border border-slate-200 bg-white">
                    <img src="${getDriveImageUrl(item.driveId)}" alt="${item.name}"
                         onerror="handleDriveImgError(this, '${item.driveId}', 'SP')"
                         class="w-14 h-14 object-cover rounded shrink-0 bg-slate-100">
                    <div class="flex-1 min-w-0">
                        <p class="text-xs font-semibold text-slate-800 leading-snug break-words">${item.name}</p>
                        <p class="text-xs font-bold text-brand-primary mt-1">${formatVND(item.price)} <span class="text-[10px] font-normal text-slate-500">${item.unit}</span></p>
                        <div class="flex items-center gap-2 mt-2">
                            <button type="button" onclick="changeCartQty('${item.id}', -1)" class="w-6 h-6 rounded border border-slate-300 text-xs font-bold hover:bg-slate-100">-</button>
                            <span class="text-xs font-semibold w-5 text-center">${item.qty}</span>
                            <button type="button" onclick="changeCartQty('${item.id}', 1)" class="w-6 h-6 rounded border border-slate-300 text-xs font-bold hover:bg-slate-100">+</button>
                        </div>
                    </div>
                </div>
            `).join('');
        }

        function toggleCartDrawer(open) {
            const drawer = document.getElementById('cart-drawer');
            const overlay = document.getElementById('cart-overlay');
            if (open) {
                overlay.classList.remove('hidden');
                drawer.classList.remove('translate-x-full');
            } else {
                overlay.classList.add('hidden');
                drawer.classList.add('translate-x-full');
            }
        }

        function proceedCartToQuote() {
            if (cart.length === 0) {
                showToast('Vui lòng chọn ít nhất 1 sản phẩm trước khi gửi báo giá.');
                return;
            }
            const summary = cart.map(i => `- ${i.name} (SL: ${i.qty})`).join('\n');
            document.getElementById('q-note').value = `Yêu cầu báo giá cho các hạng mục:\n${summary}`;
            toggleCartDrawer(false);
            document.getElementById('form-bao-gia').scrollIntoView({ behavior: 'smooth' });
            showToast('Đã chuyển danh sách sản phẩm xuống Form báo giá!');
        }

        function openProductModal(productId) {
            const item = PRODUCTS_DATA.find(p => p.id === productId);
            if (!item) return;
            const modalBody = document.getElementById('detail-modal-body');
            modalBody.innerHTML = `
                <div class="grid grid-cols-1 md:grid-cols-2 gap-5 items-start">
                    <div class="relative rounded-lg overflow-hidden border border-slate-200 bg-slate-100 aspect-[4/3]">
                        <span class="flatsome-sale-badge">-${item.discount}%</span>
                        <img src="${getDriveImageUrl(item.driveId)}" alt="${item.name}"
                             onerror="handleDriveImgError(this, '${item.driveId}', '${item.name}')"
                             class="w-full h-full object-cover">
                    </div>
                    <div class="space-y-3">
                        <p class="text-xs font-semibold text-brand-primary uppercase">${item.subType}</p>
                        <h3 class="text-base md:text-lg font-bold text-slate-900 leading-snug">${item.name}</h3>
                        <div class="flex items-baseline gap-2">
                            <span class="text-sm text-slate-400 line-through">${formatVND(item.oldPrice)}</span>
                            <span class="text-lg font-extrabold text-brand-primary">${formatVND(item.price)}<span class="text-xs font-normal text-slate-500">${item.unit}</span></span>
                        </div>
                        <p class="text-xs md:text-sm text-slate-600 leading-relaxed">${item.desc}</p>
                        <div class="pt-2 flex flex-wrap gap-2">
                            <button type="button" onclick="addToCart('${item.id}'); closeDetailModal();"
                                    class="flex-1 py-2.5 px-4 bg-brand-primary hover:bg-red-800 text-white text-xs font-bold rounded-lg transition">
                                <i class="fa-solid fa-cart-plus mr-1.5"></i>Thêm vào giỏ hàng
                            </button>
                            <a href="tel:0981747491"
                               class="py-2.5 px-4 bg-brand-dark hover:bg-slate-800 text-white text-xs font-bold rounded-lg transition">
                                <i class="fa-solid fa-phone mr-1"></i>0981.747.491
                            </a>
                        </div>
                    </div>
                </div>
            `;
            showDetailModal();
        }

        function openProjectModal(projectId) {
            const proj = PROJECTS_DATA.find(p => p.id === projectId);
            if (!proj) return;
            const modalBody = document.getElementById('detail-modal-body');
            modalBody.innerHTML = `
                <div class="space-y-4">
                    <div class="rounded-lg overflow-hidden border border-slate-200 bg-slate-100 max-h-[380px]">
                        <img src="${getDriveImageUrl(proj.driveId)}" alt="${proj.name}"
                             onerror="handleDriveImgError(this, '${proj.driveId}', '${proj.name}')"
                             class="w-full h-full object-cover">
                    </div>
                    <div class="space-y-2">
                        <span class="text-xs font-bold uppercase text-brand-primary">${proj.categoryLabel}</span>
                        <h3 class="text-lg font-bold text-slate-900">${proj.name}</h3>
                        <p class="text-xs text-slate-500"><i class="fa-solid fa-location-dot mr-1"></i>Địa điểm thi công: ${proj.location}</p>
                        <p class="text-sm text-slate-600 leading-relaxed">${proj.desc}</p>
                        <div class="pt-2">
                            <a href="#form-bao-gia" onclick="closeDetailModal(); prefillQuote('${proj.name}')"
                               class="inline-flex items-center gap-1.5 px-5 py-2.5 bg-brand-primary text-white text-xs font-bold rounded-lg hover:bg-red-800 transition">
                                <span>Yêu cầu làm mẫu tương tự</span>
                                <i class="fa-solid fa-arrow-right"></i>
                            </a>
                        </div>
                    </div>
                </div>
            `;
            showDetailModal();
        }

        function openNewsModal(newsId) {
            const post = NEWS_DATA.find(n => n.id === newsId);
            if (!post) return;
            const modalBody = document.getElementById('detail-modal-body');
            modalBody.innerHTML = `
                <div class="space-y-4">
                    <div class="rounded-lg overflow-hidden border border-slate-200 max-h-[300px]">
                        <img src="${getDriveImageUrl(post.driveId)}" alt="${post.title}"
                             onerror="handleDriveImgError(this, '${post.driveId}', 'Tin tức')"
                             class="w-full h-full object-cover">
                    </div>
                    <div class="space-y-2.5">
                        <p class="text-xs text-slate-400"><i class="fa-regular fa-calendar mr-1"></i>${post.date} • CCDESIGN Đà Nẵng</p>
                        <h3 class="text-base md:text-xl font-bold text-slate-900 leading-snug">${post.title}</h3>
                        <p class="text-sm text-slate-700 leading-relaxed">${post.content}</p>
                    </div>
                </div>
            `;
            showDetailModal();
        }

        function showDetailModal() {
            const modal = document.getElementById('detail-modal');
            modal.classList.remove('hidden');
            modal.classList.add('flex');
        }

        function closeDetailModal() {
            const modal = document.getElementById('detail-modal');
            modal.classList.add('hidden');
            modal.classList.remove('flex');
        }

        /* =========================================================================
           7. FORM BÁO GIÁ, MENU ĐIỆN THOẠI & TOAST THÔNG BÁO
           ========================================================================= */
        function prefillQuote(serviceText) {
            const noteEl = document.getElementById('q-note');
            if (noteEl) {
                noteEl.value = `Tôi muốn nhận báo giá chi tiết cho hạng mục: ${serviceText}`;
            }
        }

        function handleQuoteSubmit(e) {
            e.preventDefault();
            const name = document.getElementById('q-name').value.trim();
            const phone = document.getElementById('q-phone').value.trim();
            const service = document.getElementById('q-service').value;
            const box = document.getElementById('quote-feedback-box');

            box.className = 'rounded-lg p-3 text-xs md:text-sm font-medium bg-emerald-50 border border-emerald-200 text-emerald-800';
            box.innerHTML = `<i class="fa-solid fa-circle-check mr-1.5"></i>Cảm ơn <strong>${name}</strong>! CCDESIGN đã nhận yêu cầu báo giá mục <strong>${service}</strong> và sẽ liên hệ qua số <strong>${phone}</strong> trong ít phút.`;
            box.classList.remove('hidden');

            document.getElementById('quote-request-form').reset();
            showToast('Gửi yêu cầu báo giá thành công!');
        }

        function toggleMobileMenu(open) {
            const drawer = document.getElementById('mobile-drawer');
            const overlay = document.getElementById('mobile-drawer-overlay');
            if (open) {
                overlay.classList.remove('hidden');
                setTimeout(() => overlay.classList.remove('opacity-0'), 10);
                drawer.classList.remove('-translate-x-full');
            } else {
                overlay.classList.add('opacity-0');
                drawer.classList.add('-translate-x-full');
                setTimeout(() => overlay.classList.add('hidden'), 200);
            }
        }

        function toggleMobileSubmenu(subId, iconId) {
            const sub = document.getElementById(subId);
            const icon = document.getElementById(iconId);
            if (!sub) return;
            sub.classList.toggle('hidden');
            if (icon) icon.classList.toggle('rotate-180');
        }

        let toastTimer = null;
        function showToast(msg) {
            const toast = document.getElementById('toast-box');
            toast.textContent = msg;
            toast.classList.remove('hidden');
            if (toastTimer) clearTimeout(toastTimer);
            toastTimer = setTimeout(() => {
                toast.classList.add('hidden');
            }, 2800);
        }

        /* =========================================================================
           8. KHỞI TẠO TOÀN BỘ ỨNG DỤNG KHI TẢI TRANG
           ========================================================================= */
        window.addEventListener('DOMContentLoaded', () => {
            document.getElementById('mobile-menu-btn').addEventListener('click', () => toggleMobileMenu(true));

            // Đóng modal khi nhấn ra ngoài
            document.getElementById('detail-modal').addEventListener('click', (e) => {
                if (e.target.id === 'detail-modal') closeDetailModal();
            });

            renderServicesCatalog();
            renderProjects();
            renderNews();
            updateCartUI();
            updateBannerPosition();
            resetBannerAutoSlide();
            initBannerTouchSwipe();
        });
    </script>
</body>
</html>
