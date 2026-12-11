<html lang="vi">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=5.0">
    <title>Nội Thất Ô Tô Thịnh Phát Đà Nẵng - noithatotothinhphat.com</title>
    <meta name="description" content="Nội thất ô tô Thịnh Phát - 48 Phần Lăng 19, Thanh Khê, Đà Nẵng. Chuyên màn hình Android, Camera 360, độ loa, bọc ghế da, phim cách nhiệt 3M, độ đèn chính hãng. Hotline: 0934.968.859">

    <!-- Ảnh thumbnail (Open Graph & Twitter Card) là ảnh logo khi chia sẻ link trang web -->
    <link rel="icon" type="image/png" href="https://drive.google.com/thumbnail?id=1Dv2jtorDyg30LghkmoJNYWICpVr22KH5&sz=w512">
    <meta property="og:type" content="website">
    <meta property="og:url" content="https://noithatotothinhphat.com/">
    <meta property="og:site_name" content="Nội Thất Ô Tô Thịnh Phát">
    <meta property="og:title" content="Nội Thất Ô Tô Thịnh Phát - Chuyên Phụ Kiện & Độ Xe Chuyên Nghiệp Tại Đà Nẵng">
    <meta property="og:description" content="Địa chỉ: 48 Phần Lăng 19, Thanh Khê, Đà Nẵng - Hotline/Zalo: 0934.968.859. Màn hình Android, Camera 360, Độ đèn, Bọc ghế da, Phim cách nhiệt 3M chính hãng.">
    <meta property="og:image" content="https://drive.google.com/thumbnail?id=1Dv2jtorDyg30LghkmoJNYWICpVr22KH5&sz=w1000">
    <meta property="og:image:secure_url" content="https://drive.google.com/thumbnail?id=1Dv2jtorDyg30LghkmoJNYWICpVr22KH5&sz=w1000">
    <meta property="og:image:width" content="1000">
    <meta property="og:image:height" content="1000">
    <meta name="twitter:card" content="summary_large_image">
    <meta name="twitter:title" content="Nội Thất Ô Tô Thịnh Phát - noithatotothinhphat.com">
    <meta name="twitter:description" content="48 Phần Lăng 19, Thanh Khê, Đà Nẵng - Hotline: 0934.968.859">
    <meta name="twitter:image" content="https://drive.google.com/thumbnail?id=1Dv2jtorDyg30LghkmoJNYWICpVr22KH5&sz=w1000">

    <!-- Google Fonts: Inter chuẩn rõ nét cho Flatsome -->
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
                        sans: ['Inter', 'sans-serif'],
                    },
                    colors: {
                        brand: {
                            red: '#C8102E',
                            redDark: '#9E0B23',
                            dark: '#14171A',
                            charcoal: '#22262B',
                            gold: '#D99B26',
                            light: '#F6F7F9'
                        }
                    }
                }
            }
        }
    </script>

    <style>
        /* Reset chống tràn viền ngang và chống lệch phải tuyệt đối */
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
            background-color: #FFFFFF;
            color: #22262B;
            scroll-behavior: smooth;
        }

        /* Chiều ngang giao diện trên máy tính bằng 98% màn hình, điện thoại gọn đẹp không tràn viền */
        .tp-container {
            width: 100%;
            max-width: 100%;
            margin-left: auto;
            margin-right: auto;
            padding-left: 10px;
            padding-right: 10px;
        }
        @media (min-width: 1024px) {
            .tp-container {
                width: 98%;
                max-width: 98%;
                padding-left: 12px;
                padding-right: 12px;
            }
        }

        /* Chuẩn tiêu đề Section phong cách Flatsome UX Builder (dễ thiết kế lại) */
        .flatsome-section-title {
            position: relative;
            display: flex;
            align-items: center;
            justify-content: space-between;
            border-bottom: 2px solid #E5E7EB;
            margin-bottom: 18px;
            padding-bottom: 8px;
            gap: 8px;
        }
        .flatsome-section-title h2 {
            position: relative;
            font-weight: 700;
            text-transform: uppercase;
            color: #14171A;
            margin: 0;
            line-height: 1.3;
        }
        .flatsome-section-title h2::after {
            content: '';
            position: absolute;
            left: 0;
            bottom: -10px;
            width: 100%;
            height: 2px;
            background-color: #C8102E;
        }

        /* Navigation Dropdown chuẩn Flatsome */
        .nav-item {
            position: relative;
        }
        .nav-dropdown {
            display: none;
            position: absolute;
            top: 100%;
            left: 0;
            min-width: 255px;
            background: #FFFFFF;
            border: 1px solid #E5E7EB;
            border-top: 2px solid #C8102E;
            box-shadow: 0 10px 25px rgba(0, 0, 0, 0.12);
            border-radius: 0 0 8px 8px;
            z-index: 60;
            padding: 6px 0;
        }
        .nav-item:hover > .nav-dropdown {
            display: block;
        }
        /* Dropdown ở phía cuối bên phải tránh tràn mép phải */
        .nav-item.dropdown-right .nav-dropdown {
            left: auto;
            right: 0;
        }

        /* Banner Slider chuẩn kích thước: 300x250 trên điện thoại, 1920x1000 trên máy tính */
        .hero-slider-wrapper {
            position: relative;
            width: 100%;
            overflow: hidden;
            background-color: #14171A;
            border-radius: 8px;
            /* Điện thoại: tỷ lệ đúng 300 x 250 */
            aspect-ratio: 300 / 250;
        }
        @media (min-width: 768px) {
            .hero-slider-wrapper {
                /* Máy tính: tỷ lệ đúng 1920 x 1000 */
                aspect-ratio: 1920 / 1000;
                max-height: 1000px;
            }
        }
        .hero-slide {
            position: absolute;
            inset: 0;
            width: 100%;
            height: 100%;
            opacity: 0;
            pointer-events: none;
            transition: opacity 0.65s ease-in-out;
            display: flex;
            align-items: center;
        }
        .hero-slide.active {
            opacity: 1;
            pointer-events: auto;
            z-index: 2;
        }

        /* Huy hiệu % giảm giá góc trái bên trên chuẩn Flatsome */
        .flatsome-sale-badge {
            position: absolute;
            top: 8px;
            left: 8px;
            z-index: 10;
            background-color: #C8102E;
            color: #FFFFFF;
            font-size: 11px;
            font-weight: 700;
            width: 38px;
            height: 38px;
            border-radius: 9999px;
            display: flex;
            align-items: center;
            justify-content: center;
            box-shadow: 0 2px 6px rgba(200, 16, 46, 0.35);
            line-height: 1;
        }

        /* Card sản phẩm chuẩn Flatsome */
        .product-card {
            background: #FFFFFF;
            border: 1px solid #ECEEF2;
            border-radius: 8px;
            overflow: hidden;
            display: flex;
            flex-direction: column;
            transition: box-shadow 0.25s ease, transform 0.25s ease, border-color 0.25s ease;
        }
        .product-card:hover {
            box-shadow: 0 8px 20px rgba(0, 0, 0, 0.08);
            border-color: #D1D5DB;
            transform: translateY(-2px);
        }
        .product-img-wrap {
            position: relative;
            width: 100%;
            aspect-ratio: 1 / 1;
            background-color: #F9FAFB;
            overflow: hidden;
        }
        .product-img-wrap img {
            width: 100%;
            height: 100%;
            object-fit: cover;
            transition: transform 0.4s ease;
        }
        .product-card:hover .product-img-wrap img {
            transform: scale(1.04);
        }

        /* Nút liên hệ nổi Zalo, Facebook, Hotline */
        @keyframes pulseRing {
            0% { transform: scale(0.95); box-shadow: 0 0 0 0 rgba(200, 16, 46, 0.55); }
            70% { transform: scale(1); box-shadow: 0 0 0 10px rgba(200, 16, 46, 0); }
            100% { transform: scale(0.95); box-shadow: 0 0 0 0 rgba(200, 16, 46, 0); }
        }
        .hotline-pulse {
            animation: pulseRing 2s infinite;
        }

        /* Thanh cuộn tinh gọn cho giỏ hàng & menu mobile */
        ::-webkit-scrollbar {
            width: 6px;
            height: 6px;
        }
        ::-webkit-scrollbar-thumb {
            background: #CBD5E1;
            border-radius: 9999px;
        }
        ::-webkit-scrollbar-thumb:hover {
            background: #94A3B8;
        }
    </style>
</head>
<body class="bg-white text-brand-charcoal antialiased">

    <!-- ==================== HEADER CHUẨN FLATSOME (2 HÀNG GỌN ĐẸP, KHÔNG NÚT GỌI NGAY) ==================== -->
    <header id="top" class="sticky top-0 z-50 bg-white shadow-sm border-b border-gray-200 w-full">
        <!-- HÀNG TRÊN: Logo (gọn nhỏ), Thanh tìm kiếm, Giỏ hàng -->
        <div class="bg-white py-2 md:py-2.5 border-b border-gray-100">
            <div class="tp-container flex items-center justify-between gap-2 md:gap-5">
                <!-- Nút Menu Mobile + Logo -->
                <div class="flex items-center gap-2 shrink-0">
                    <button id="mobileMenuBtn" type="button" aria-label="Mở danh mục" class="lg:hidden p-2 rounded-lg text-brand-dark hover:bg-gray-100 transition">
                        <i class="fa-solid fa-bars text-lg"></i>
                    </button>
                    <a href="#trang-chu" onclick="resetCategoryFilter()" class="flex items-center gap-2 shrink-0">
                        <img
                            src="https://drive.google.com/thumbnail?id=1Dv2jtorDyg30LghkmoJNYWICpVr22KH5&sz=w400"
                            data-drive-id="1Dv2jtorDyg30LghkmoJNYWICpVr22KH5"
                            onerror="handleImgFallback(this, 'THỊNH PHÁT')"
                            alt="Logo Nội thất ô tô Thịnh Phát"
                            class="h-9 sm:h-10 md:h-11 w-auto max-w-[115px] sm:max-w-[140px] object-contain rounded"
                        >
                        <div class="hidden sm:flex flex-col leading-tight">
                            <span class="text-xs md:text-sm font-extrabold tracking-tight text-brand-dark uppercase">NỘI THẤT Ô TÔ</span>
                            <span class="text-xs md:text-sm font-extrabold tracking-wide text-brand-red uppercase">THỊNH PHÁT</span>
                        </div>
                    </a>
                </div>

                <!-- Thanh tìm kiếm ở giữa -->
                <div class="flex-1 max-w-xl">
                    <form id="searchForm" onsubmit="handleSearchSubmit(event)" class="relative flex items-center w-full">
                        <input
                            id="searchInput"
                            type="text"
                            placeholder="Tìm màn hình Android, camera 360, loa, phim 3M..."
                            class="w-full h-9 md:h-10 pl-3.5 pr-10 text-xs sm:text-sm bg-gray-50 border border-gray-300 rounded-lg focus:outline-none focus:border-brand-red focus:bg-white transition"
                        >
                        <button type="submit" aria-label="Tìm kiếm" class="absolute right-0 top-0 h-9 md:h-10 px-3 bg-brand-red hover:bg-brand-redDark text-white rounded-r-lg transition flex items-center justify-center">
                            <i class="fa-solid fa-magnifying-glass text-xs sm:text-sm"></i>
                        </button>
                    </form>
                </div>

                <!-- Giỏ hàng bên phải -->
                <div class="flex items-center shrink-0">
                    <button id="cartOpenBtn" type="button" onclick="toggleCartDrawer(true)" class="relative flex items-center gap-2 px-2.5 sm:px-3.5 py-2 rounded-lg bg-gray-50 hover:bg-red-50 border border-gray-200 hover:border-brand-red text-brand-dark transition">
                        <i class="fa-solid fa-cart-shopping text-brand-red text-base md:text-lg"></i>
                        <span class="hidden md:inline text-xs font-semibold">Giỏ hàng</span>
                        <span id="cartCountBadge" class="inline-flex items-center justify-center min-w-[20px] h-5 px-1.5 text-[11px] font-bold text-white bg-brand-red rounded-full">0</span>
                    </button>
                </div>
            </div>
        </div>

        <!-- HÀNG DƯỚI: Thanh Danh Mục (Desktop viết liền 1 hàng hoặc xuống hàng 2 nguyên mục, KHÔNG ngắt dòng trong tên danh mục) -->
        <nav class="hidden lg:block bg-brand-dark text-white w-full">
            <div class="tp-container">
                <ul class="flex flex-wrap items-center justify-center gap-x-0.5 xl:gap-x-1.5 py-1">
                    <li class="nav-item">
                        <a href="#trang-chu" onclick="resetCategoryFilter()" class="block whitespace-nowrap px-2 xl:px-2.5 py-2 text-[11px] xl:text-[12px] font-semibold uppercase tracking-tight hover:text-brand-gold transition">
                            TRANG CHỦ
                        </a>
                    </li>
                    <li class="nav-item">
                        <a href="#gioi-thieu" class="block whitespace-nowrap px-2 xl:px-2.5 py-2 text-[11px] xl:text-[12px] font-semibold uppercase tracking-tight hover:text-brand-gold transition">
                            GIỚI THIỆU
                        </a>
                    </li>
                    <li class="nav-item">
                        <a href="#san-pham" onclick="resetCategoryFilter()" class="flex items-center gap-1 whitespace-nowrap px-2 xl:px-2.5 py-2 text-[11px] xl:text-[12px] font-semibold uppercase tracking-tight hover:text-brand-gold transition">
                            SẢN PHẨM <i class="fa-solid fa-angle-down text-[10px]"></i>
                        </a>
                        <div class="nav-dropdown text-brand-charcoal">
                            <a href="#cat-man-hinh" onclick="filterByCategory('man-hinh-am-thanh')" class="block px-4 py-2 text-xs font-semibold hover:bg-red-50 hover:text-brand-red transition">Màn hình &amp; Âm thanh</a>
                            <a href="#cat-camera" onclick="filterByCategory('camera-an-toan')" class="block px-4 py-2 text-xs font-semibold hover:bg-red-50 hover:text-brand-red transition">Camera &amp; Thiết bị an toàn</a>
                            <a href="#cat-noi-that" onclick="filterByCategory('noi-that-tien-nghi')" class="block px-4 py-2 text-xs font-semibold hover:bg-red-50 hover:text-brand-red transition">Nội thất &amp; Tiện nghi trong xe</a>
                            <a href="#cat-do-den" onclick="filterByCategory('do-den-ngoai-that')" class="block px-4 py-2 text-xs font-semibold hover:bg-red-50 hover:text-brand-red transition">Độ đèn &amp; Ngoại thất</a>
                            <a href="#dich-vu" class="block px-4 py-2 text-xs font-semibold hover:bg-red-50 hover:text-brand-red transition">Dịch vụ lắp đặt &amp; Độ xe</a>
                        </div>
                    </li>
                    <li class="nav-item">
                        <a href="#cat-man-hinh" onclick="filterByCategory('man-hinh-am-thanh')" class="flex items-center gap-1 whitespace-nowrap px-2 xl:px-2.5 py-2 text-[11px] xl:text-[12px] font-semibold tracking-tight hover:text-brand-gold transition">
                            Màn hình &amp; Âm thanh <i class="fa-solid fa-angle-down text-[10px]"></i>
                        </a>
                        <div class="nav-dropdown text-brand-charcoal">
                            <a href="#cat-man-hinh" onclick="filterBySub('Màn hình Android ô tô')" class="block px-4 py-2 text-xs hover:bg-red-50 hover:text-brand-red transition">Màn hình Android ô tô (Zestech, OledPro, Gotech, Teyes...)</a>
                            <a href="#cat-man-hinh" onclick="filterBySub('Android Box ô tô')" class="block px-4 py-2 text-xs hover:bg-red-50 hover:text-brand-red transition">Android Box ô tô</a>
                            <a href="#cat-man-hinh" onclick="filterBySub('Độ loa & Âm thanh')" class="block px-4 py-2 text-xs hover:bg-red-50 hover:text-brand-red transition">Độ loa &amp; Âm thanh (Loa Sub, loa cánh, amply...)</a>
                        </div>
                    </li>
                    <li class="nav-item">
                        <a href="#cat-camera" onclick="filterByCategory('camera-an-toan')" class="flex items-center gap-1 whitespace-nowrap px-2 xl:px-2.5 py-2 text-[11px] xl:text-[12px] font-semibold tracking-tight hover:text-brand-gold transition">
                            Camera &amp; Thiết bị an toàn <i class="fa-solid fa-angle-down text-[10px]"></i>
                        </a>
                        <div class="nav-dropdown text-brand-charcoal">
                            <a href="#cat-camera" onclick="filterBySub('Camera hành trình')" class="block px-4 py-2 text-xs hover:bg-red-50 hover:text-brand-red transition">Camera hành trình (Vietmap, 70mai...)</a>
                            <a href="#cat-camera" onclick="filterBySub('Camera 360 độ ô tô')" class="block px-4 py-2 text-xs hover:bg-red-50 hover:text-brand-red transition">Camera 360 độ ô tô</a>
                            <a href="#cat-camera" onclick="filterBySub('Cảm biến áp suất lốp')" class="block px-4 py-2 text-xs hover:bg-red-50 hover:text-brand-red transition">Cảm biến áp suất lốp (TPMS)</a>
                            <a href="#cat-camera" onclick="filterBySub('Cảm biến va chạm')" class="block px-4 py-2 text-xs hover:bg-red-50 hover:text-brand-red transition">Cảm biến va chạm / Cảnh báo điểm mù</a>
                        </div>
                    </li>
                    <li class="nav-item">
                        <a href="#cat-noi-that" onclick="filterByCategory('noi-that-tien-nghi')" class="flex items-center gap-1 whitespace-nowrap px-2 xl:px-2.5 py-2 text-[11px] xl:text-[12px] font-semibold tracking-tight hover:text-brand-gold transition">
                            Nội thất &amp; Tiện nghi trong xe <i class="fa-solid fa-angle-down text-[10px]"></i>
                        </a>
                        <div class="nav-dropdown text-brand-charcoal">
                            <a href="#cat-noi-that" onclick="filterBySub('Bọc ghế da ô tô')" class="block px-4 py-2 text-xs hover:bg-red-50 hover:text-brand-red transition">Bọc ghế da ô tô (Da Nappa, da công nghiệp, simili)</a>
                            <a href="#cat-noi-that" onclick="filterBySub('Thảm lót sàn')" class="block px-4 py-2 text-xs hover:bg-red-50 hover:text-brand-red transition">Thảm lót sàn (Thảm 360, thảm đúc TPE, 5D/6D)</a>
                            <a href="#cat-noi-that" onclick="filterBySub('Độ trần sao')" class="block px-4 py-2 text-xs hover:bg-red-50 hover:text-brand-red transition">Độ trần sao / Bọc trần da lộn</a>
                            <a href="#cat-noi-that" onclick="filterBySub('Cửa hít tự động')" class="block px-4 py-2 text-xs hover:bg-red-50 hover:text-brand-red transition">Cửa hít tự động / Cốp điện tự động</a>
                            <a href="#cat-noi-that" onclick="filterBySub('Đề nổ từ xa Smartkey')" class="block px-4 py-2 text-xs hover:bg-red-50 hover:text-brand-red transition">Đề nổ từ xa Smartkey</a>
                        </div>
                    </li>
                    <li class="nav-item dropdown-right">
                        <a href="#cat-do-den" onclick="filterByCategory('do-den-ngoai-that')" class="flex items-center gap-1 whitespace-nowrap px-2 xl:px-2.5 py-2 text-[11px] xl:text-[12px] font-semibold tracking-tight hover:text-brand-gold transition">
                            Độ đèn &amp; Ngoại thất <i class="fa-solid fa-angle-down text-[10px]"></i>
                        </a>
                        <div class="nav-dropdown text-brand-charcoal">
                            <a href="#cat-do-den" onclick="filterBySub('Độ đèn tăng sáng')" class="block px-4 py-2 text-xs hover:bg-red-50 hover:text-brand-red transition">Độ đèn tăng sáng (Bi Laser, Bi LED, Bi gầm)</a>
                            <a href="#cat-do-den" onclick="filterBySub('Đèn LED nội thất')" class="block px-4 py-2 text-xs hover:bg-red-50 hover:text-brand-red transition">Đèn LED nội thất (Ambient Light)</a>
                            <a href="#cat-do-den" onclick="filterBySub('Dán phim cách nhiệt')" class="block px-4 py-2 text-xs hover:bg-red-50 hover:text-brand-red transition">Dán phim cách nhiệt (3M, Llumar, Xpel, Ceramax...)</a>
                            <a href="#cat-do-den" onclick="filterBySub('Phụ kiện trang trí')" class="block px-4 py-2 text-xs hover:bg-red-50 hover:text-brand-red transition">Phụ kiện trang trí (Vè che mưa, bệ bước, ốp chống trầy...)</a>
                        </div>
                    </li>
                    <li class="nav-item">
                        <a href="#dich-vu" class="block whitespace-nowrap px-2 xl:px-2.5 py-2 text-[11px] xl:text-[12px] font-semibold tracking-tight hover:text-brand-gold transition">
                            Dịch vụ lắp đặt &amp; Độ xe
                        </a>
                    </li>
                    <li class="nav-item">
                        <a href="#tin-tuc" class="block whitespace-nowrap px-2 xl:px-2.5 py-2 text-[11px] xl:text-[12px] font-semibold tracking-tight hover:text-brand-gold transition">
                            Tin tức
                        </a>
                    </li>
                    <li class="nav-item">
                        <a href="#lien-he" class="block whitespace-nowrap px-2 xl:px-2.5 py-2 text-[11px] xl:text-[12px] font-semibold tracking-tight hover:text-brand-gold transition">
                            Liên hệ
                        </a>
                    </li>
                </ul>
            </div>
        </nav>

        <!-- Thanh danh mục cuộn ngang nhanh trên Điện thoại (Chữ nhỏ gọn, không tràn viền) -->
        <div class="lg:hidden bg-brand-dark text-white border-t border-gray-800">
            <div class="flex items-center overflow-x-auto gap-1 px-2 py-1.5 no-scrollbar">
                <a href="#trang-chu" onclick="resetCategoryFilter()" class="whitespace-nowrap px-2.5 py-1 text-[11px] font-medium rounded bg-brand-red text-white shrink-0">Trang chủ</a>
                <a href="#cat-man-hinh" onclick="filterByCategory('man-hinh-am-thanh')" class="whitespace-nowrap px-2.5 py-1 text-[11px] font-medium rounded bg-white/10 hover:bg-brand-red text-gray-100 shrink-0">Màn hình &amp; Âm thanh</a>
                <a href="#cat-camera" onclick="filterByCategory('camera-an-toan')" class="whitespace-nowrap px-2.5 py-1 text-[11px] font-medium rounded bg-white/10 hover:bg-brand-red text-gray-100 shrink-0">Camera &amp; An toàn</a>
                <a href="#cat-noi-that" onclick="filterByCategory('noi-that-tien-nghi')" class="whitespace-nowrap px-2.5 py-1 text-[11px] font-medium rounded bg-white/10 hover:bg-brand-red text-gray-100 shrink-0">Nội thất &amp; Tiện nghi</a>
                <a href="#cat-do-den" onclick="filterByCategory('do-den-ngoai-that')" class="whitespace-nowrap px-2.5 py-1 text-[11px] font-medium rounded bg-white/10 hover:bg-brand-red text-gray-100 shrink-0">Độ đèn &amp; Ngoại thất</a>
                <a href="#dich-vu" class="whitespace-nowrap px-2.5 py-1 text-[11px] font-medium rounded bg-white/10 hover:bg-brand-red text-gray-100 shrink-0">Dịch vụ độ xe</a>
                <a href="#tin-tuc" class="whitespace-nowrap px-2.5 py-1 text-[11px] font-medium rounded bg-white/10 hover:bg-brand-red text-gray-100 shrink-0">Tin tức</a>
                <a href="#lien-he" class="whitespace-nowrap px-2.5 py-1 text-[11px] font-medium rounded bg-white/10 hover:bg-brand-red text-gray-100 shrink-0">Liên hệ</a>
            </div>
        </div>
    </header>

    <!-- ==================== MENU DRAWER MOBILE ĐẸP & TRỰC QUAN ==================== -->
    <div id="mobileDrawerOverlay" onclick="toggleMobileMenu(false)" class="fixed inset-0 bg-black/50 z-50 hidden transition-opacity"></div>
    <aside id="mobileDrawer" class="fixed top-0 left-0 h-full w-[82%] max-w-[320px] bg-white z-50 transform -translate-x-full transition-transform duration-300 shadow-2xl flex flex-col">
        <div class="flex items-center justify-between p-3.5 bg-brand-dark text-white">
            <div class="flex items-center gap-2">
                <img src="https://drive.google.com/thumbnail?id=1Dv2jtorDyg30LghkmoJNYWICpVr22KH5&sz=w200" data-drive-id="1Dv2jtorDyg30LghkmoJNYWICpVr22KH5" onerror="handleImgFallback(this, 'TP')" alt="Logo" class="h-8 w-auto object-contain rounded bg-white p-0.5">
                <span class="text-xs font-bold uppercase tracking-wide">Danh Mục Sản Phẩm</span>
            </div>
            <button type="button" onclick="toggleMobileMenu(false)" class="p-1.5 text-gray-300 hover:text-white">
                <i class="fa-solid fa-xmark text-lg"></i>
            </button>
        </div>
        <div class="flex-1 overflow-y-auto divide-y divide-gray-100 text-sm">
            <a href="#trang-chu" onclick="resetCategoryFilter(); toggleMobileMenu(false)" class="block px-4 py-3 font-semibold text-brand-dark hover:bg-red-50 hover:text-brand-red">TRANG CHỦ</a>
            <a href="#gioi-thieu" onclick="toggleMobileMenu(false)" class="block px-4 py-3 font-semibold text-brand-dark hover:bg-red-50 hover:text-brand-red">GIỚI THIỆU</a>

            <!-- Accordion Màn hình & Âm thanh -->
            <div>
                <button type="button" onclick="toggleSubmenu('mob-sub-1')" class="w-full flex items-center justify-between px-4 py-3 font-semibold text-brand-dark hover:bg-red-50">
                    <span>Màn hình &amp; Âm thanh</span>
                    <i class="fa-solid fa-chevron-down text-xs text-gray-400"></i>
                </button>
                <div id="mob-sub-1" class="hidden bg-gray-50 px-5 py-1.5 space-y-2 text-xs text-gray-700">
                    <a href="#cat-man-hinh" onclick="filterBySub('Màn hình Android ô tô'); toggleMobileMenu(false)" class="block py-1.5 hover:text-brand-red">• Màn hình Android ô tô (Zestech, OledPro, Gotech, Teyes...)</a>
                    <a href="#cat-man-hinh" onclick="filterBySub('Android Box ô tô'); toggleMobileMenu(false)" class="block py-1.5 hover:text-brand-red">• Android Box ô tô</a>
                    <a href="#cat-man-hinh" onclick="filterBySub('Độ loa & Âm thanh'); toggleMobileMenu(false)" class="block py-1.5 hover:text-brand-red">• Độ loa &amp; Âm thanh (Loa Sub, loa cánh...)</a>
                </div>
            </div>

            <!-- Accordion Camera & Thiết bị an toàn -->
            <div>
                <button type="button" onclick="toggleSubmenu('mob-sub-2')" class="w-full flex items-center justify-between px-4 py-3 font-semibold text-brand-dark hover:bg-red-50">
                    <span>Camera &amp; Thiết bị an toàn</span>
                    <i class="fa-solid fa-chevron-down text-xs text-gray-400"></i>
                </button>
                <div id="mob-sub-2" class="hidden bg-gray-50 px-5 py-1.5 space-y-2 text-xs text-gray-700">
                    <a href="#cat-camera" onclick="filterBySub('Camera hành trình'); toggleMobileMenu(false)" class="block py-1.5 hover:text-brand-red">• Camera hành trình (Vietmap, 70mai...)</a>
                    <a href="#cat-camera" onclick="filterBySub('Camera 360 độ ô tô'); toggleMobileMenu(false)" class="block py-1.5 hover:text-brand-red">• Camera 360 độ ô tô</a>
                    <a href="#cat-camera" onclick="filterBySub('Cảm biến áp suất lốp'); toggleMobileMenu(false)" class="block py-1.5 hover:text-brand-red">• Cảm biến áp suất lốp (TPMS)</a>
                    <a href="#cat-camera" onclick="filterBySub('Cảm biến va chạm'); toggleMobileMenu(false)" class="block py-1.5 hover:text-brand-red">• Cảm biến va chạm / Cảnh báo điểm mù</a>
                </div>
            </div>

            <!-- Accordion Nội thất & Tiện nghi -->
            <div>
                <button type="button" onclick="toggleSubmenu('mob-sub-3')" class="w-full flex items-center justify-between px-4 py-3 font-semibold text-brand-dark hover:bg-red-50">
                    <span>Nội thất &amp; Tiện nghi trong xe</span>
                    <i class="fa-solid fa-chevron-down text-xs text-gray-400"></i>
                </button>
                <div id="mob-sub-3" class="hidden bg-gray-50 px-5 py-1.5 space-y-2 text-xs text-gray-700">
                    <a href="#cat-noi-that" onclick="filterBySub('Bọc ghế da ô tô'); toggleMobileMenu(false)" class="block py-1.5 hover:text-brand-red">• Bọc ghế da ô tô (Da Nappa, da công nghiệp, simili)</a>
                    <a href="#cat-noi-that" onclick="filterBySub('Thảm lót sàn'); toggleMobileMenu(false)" class="block py-1.5 hover:text-brand-red">• Thảm lót sàn (360, đúc TPE, 5D/6D)</a>
                    <a href="#cat-noi-that" onclick="filterBySub('Độ trần sao'); toggleMobileMenu(false)" class="block py-1.5 hover:text-brand-red">• Độ trần sao / Bọc trần da lộn</a>
                    <a href="#cat-noi-that" onclick="filterBySub('Cửa hít tự động'); toggleMobileMenu(false)" class="block py-1.5 hover:text-brand-red">• Cửa hít tự động / Cốp điện tự động</a>
                    <a href="#cat-noi-that" onclick="filterBySub('Đề nổ từ xa Smartkey'); toggleMobileMenu(false)" class="block py-1.5 hover:text-brand-red">• Đề nổ từ xa Smartkey</a>
                </div>
            </div>

            <!-- Accordion Độ đèn & Ngoại thất -->
            <div>
                <button type="button" onclick="toggleSubmenu('mob-sub-4')" class="w-full flex items-center justify-between px-4 py-3 font-semibold text-brand-dark hover:bg-red-50">
                    <span>Độ đèn &amp; Ngoại thất</span>
                    <i class="fa-solid fa-chevron-down text-xs text-gray-400"></i>
                </button>
                <div id="mob-sub-4" class="hidden bg-gray-50 px-5 py-1.5 space-y-2 text-xs text-gray-700">
                    <a href="#cat-do-den" onclick="filterBySub('Độ đèn tăng sáng'); toggleMobileMenu(false)" class="block py-1.5 hover:text-brand-red">• Độ đèn tăng sáng (Bi Laser, Bi LED, Bi gầm)</a>
                    <a href="#cat-do-den" onclick="filterBySub('Đèn LED nội thất'); toggleMobileMenu(false)" class="block py-1.5 hover:text-brand-red">• Đèn LED nội thất (Ambient Light)</a>
                    <a href="#cat-do-den" onclick="filterBySub('Dán phim cách nhiệt'); toggleMobileMenu(false)" class="block py-1.5 hover:text-brand-red">• Dán phim cách nhiệt (3M, Llumar, Xpel...)</a>
                    <a href="#cat-do-den" onclick="filterBySub('Phụ kiện trang trí'); toggleMobileMenu(false)" class="block py-1.5 hover:text-brand-red">• Phụ kiện trang trí (Vè che mưa, bệ bước...)</a>
                </div>
            </div>

            <a href="#dich-vu" onclick="toggleMobileMenu(false)" class="block px-4 py-3 font-semibold text-brand-dark hover:bg-red-50 hover:text-brand-red">Dịch vụ lắp đặt &amp; Độ xe</a>
            <a href="#tin-tuc" onclick="toggleMobileMenu(false)" class="block px-4 py-3 font-semibold text-brand-dark hover:bg-red-50 hover:text-brand-red">Tin tức</a>
            <a href="#lien-he" onclick="toggleMobileMenu(false)" class="block px-4 py-3 font-semibold text-brand-dark hover:bg-red-50 hover:text-brand-red">Liên hệ</a>
        </div>
        <div class="p-3.5 bg-gray-50 border-t border-gray-200 text-xs text-gray-600 space-y-1">
            <p class="font-semibold text-brand-dark"><i class="fa-solid fa-location-dot text-brand-red mr-1.5"></i>48 Phần Lăng 19, Thanh Khê, Đà Nẵng</p>
            <p class="font-semibold text-brand-red"><i class="fa-solid fa-phone mr-1.5"></i>Hotline: 0934.968.859</p>
        </div>
    </aside>

    <!-- ==================== NỘI DUNG CHÍNH TRANG CHỦ ==================== -->
    <main id="trang-chu" class="w-full">

        <!-- SECTION 1: 2 BANNER TỰ TRƯỢT CHUYÊN NGHIỆP (3 GIÂY, 1920x1000 DESKTOP / 300x250 MOBILE, CHỮ CÁCH XA VIỀN) -->
        <section class="pt-2.5 md:pt-4 pb-4 md:pb-6">
            <div class="tp-container">
                <div id="heroSlider" class="hero-slider-wrapper shadow-md">
                    <!-- BANNER 1 -->
                    <div class="hero-slide active">
                        <img
                            src="https://drive.google.com/thumbnail?id=1USKuXko3x7S8Ms0Bv7_ueLHD2iI46WqJ&sz=w1600"
                            data-drive-id="1USKuXko3x7S8Ms0Bv7_ueLHD2iI46WqJ"
                            onerror="handleImgFallback(this, 'NỘI THẤT Ô TÔ THỊNH PHÁT')"
                            alt="Nội thất ô tô Thịnh Phát Đà Nẵng"
                            class="absolute inset-0 w-full h-full object-cover object-center"
                        >
                        <!-- Lớp phủ gradient giúp chữ nổi bật và sắc nét -->
                        <div class="absolute inset-0 bg-gradient-to-r from-black/85 via-black/65 to-black/35"></div>
                        <!-- Vùng chữ an toàn cách xa 4 viền banner trên cả điện thoại và máy tính -->
                        <div class="relative z-10 w-full px-8 py-6 sm:px-12 md:px-20 lg:px-28">
                            <div class="max-w-full md:max-w-2xl lg:max-w-3xl space-y-2 md:space-y-4">
                                <p class="text-[10px] sm:text-xs md:text-sm font-bold uppercase tracking-widest text-brand-gold">
                                    NOITHATOTOTHINHPHAT.COM • ĐÀ NẴNG
                                </p>
                                <h1 class="text-base sm:text-xl md:text-4xl lg:text-5xl font-extrabold text-white leading-snug md:leading-tight">
                                    NỘI THẤT Ô TÔ THỊNH PHÁT<br>
                                    <span class="text-red-400">NÂNG TẦM ĐẲNG CẤP XẾ YÊU</span>
                                </h1>
                                <p class="text-[11px] sm:text-xs md:text-base lg:text-lg text-gray-200 leading-relaxed max-w-xl">
                                    Chuyên Màn hình Android, Camera 360, Bọc ghế da Nappa, Độ đèn Bi Laser &amp; Phim cách nhiệt 3M chính hãng.
                                </p>
                                <div class="pt-1 md:pt-2 flex flex-wrap items-center gap-2 md:gap-3">
                                    <a href="#san-pham" class="inline-flex items-center gap-1.5 px-3.5 py-1.5 md:px-6 md:py-3 rounded-lg bg-brand-red hover:bg-brand-redDark text-white text-[11px] sm:text-xs md:text-sm font-bold transition shadow">
                                        Xem sản phẩm <i class="fa-solid fa-arrow-right text-[10px]"></i>
                                    </a>
                                    <a href="#bao-gia" class="inline-flex items-center gap-1.5 px-3.5 py-1.5 md:px-6 md:py-3 rounded-lg bg-white/15 hover:bg-white/25 border border-white/40 text-white text-[11px] sm:text-xs md:text-sm font-semibold transition">
                                        Nhận báo giá
                                    </a>
                                </div>
                            </div>
                        </div>
                    </div>

                    <!-- BANNER 2 -->
                    <div class="hero-slide">
                        <img
                            src="https://drive.google.com/thumbnail?id=1MNb6aSWUDnvmTpBsEkFSINoWqw-baB8F&sz=w1600"
                            data-drive-id="1MNb6aSWUDnvmTpBsEkFSINoWqw-baB8F"
                            onerror="handleImgFallback(this, 'LẮP ĐẶT CHUYÊN NGHIỆP')"
                            alt="Dịch vụ lắp đặt và độ xe chuyên nghiệp tại Thịnh Phát"
                            class="absolute inset-0 w-full h-full object-cover object-center"
                        >
                        <div class="absolute inset-0 bg-gradient-to-r from-[#14171A]/90 via-[#14171A]/70 to-brand-red/30"></div>
                        <div class="relative z-10 w-full px-8 py-6 sm:px-12 md:px-20 lg:px-28">
                            <div class="max-w-full md:max-w-2xl lg:max-w-3xl space-y-2 md:space-y-4">
                                <p class="text-[10px] sm:text-xs md:text-sm font-bold uppercase tracking-widest text-brand-gold">
                                    LẮP ĐẶT CHUẨN ZIN • BẢO HÀNH ĐIỆN TỬ
                                </p>
                                <h2 class="text-base sm:text-xl md:text-4xl lg:text-5xl font-extrabold text-white leading-snug md:leading-tight">
                                    ƯU ĐÃI NÂNG CẤP TRỌN GÓI<br>
                                    <span class="text-brand-gold">ÂM THANH - ÁNH SÁNG - AN TOÀN</span>
                                </h2>
                                <p class="text-[11px] sm:text-xs md:text-base lg:text-lg text-gray-200 leading-relaxed max-w-xl">
                                    Thi công chuẩn kỹ thuật, cắm giắc zin 100% không ảnh hưởng điện xe tại 48 Phần Lăng 19, Thanh Khê, Đà Nẵng.
                                </p>
                                <div class="pt-1 md:pt-2 flex flex-wrap items-center gap-2 md:gap-3">
                                    <a href="#dich-vu" class="inline-flex items-center gap-1.5 px-3.5 py-1.5 md:px-6 md:py-3 rounded-lg bg-brand-red hover:bg-brand-redDark text-white text-[11px] sm:text-xs md:text-sm font-bold transition shadow">
                                        Dịch vụ độ xe <i class="fa-solid fa-wrench text-[10px]"></i>
                                    </a>
                                    <a href="tel:0934968859" class="inline-flex items-center gap-1.5 px-3.5 py-1.5 md:px-6 md:py-3 rounded-lg bg-white text-brand-dark hover:bg-gray-100 text-[11px] sm:text-xs md:text-sm font-bold transition">
                                        0934.968.859
                                    </a>
                                </div>
                            </div>
                        </div>
                    </div>

                    <!-- Nút điều hướng banner (đặt sát mép gọn gàng, không che chữ) -->
                    <button type="button" onclick="prevSlide()" aria-label="Banner trước" class="absolute left-2 md:left-4 top-1/2 -translate-y-1/2 z-20 w-7 h-7 md:w-10 md:h-10 rounded-full bg-black/40 hover:bg-brand-red text-white flex items-center justify-center transition">
                        <i class="fa-solid fa-chevron-left text-xs md:text-sm"></i>
                    </button>
                    <button type="button" onclick="nextSlide()" aria-label="Banner tiếp theo" class="absolute right-2 md:right-4 top-1/2 -translate-y-1/2 z-20 w-7 h-7 md:w-10 md:h-10 rounded-full bg-black/40 hover:bg-brand-red text-white flex items-center justify-center transition">
                        <i class="fa-solid fa-chevron-right text-xs md:text-sm"></i>
                    </button>

                    <!-- Chấm chỉ báo slide -->
                    <div class="absolute bottom-2.5 md:bottom-4 left-1/2 -translate-x-1/2 z-20 flex items-center gap-2">
                        <button type="button" onclick="goToSlide(0)" class="hero-dot w-5 h-1.5 md:w-7 md:h-2 rounded-full bg-brand-red transition-all" aria-label="Slide 1"></button>
                        <button type="button" onclick="goToSlide(1)" class="hero-dot w-2 h-1.5 md:w-2.5 md:h-2 rounded-full bg-white/60 transition-all" aria-label="Slide 2"></button>
                    </div>
                </div>
            </div>
        </section>

        <!-- SECTION 2: THANH LỌC KẾT QUẢ TÌM KIẾM / DANH MỤC (Chỉ hiện khi đang lọc hoặc tìm kiếm) -->
        <section id="filterResultSection" class="hidden pb-6">
            <div class="tp-container">
                <div class="bg-gray-50 border border-gray-200 rounded-lg p-3 md:p-4">
                    <div class="flex flex-wrap items-center justify-between gap-2 mb-3">
                        <h2 id="filterResultTitle" class="text-sm md:text-base font-bold text-brand-dark">Kết quả lọc</h2>
                        <button type="button" onclick="resetCategoryFilter()" class="text-xs font-semibold text-brand-red hover:underline flex items-center gap-1">
                            <i class="fa-solid fa-rotate-left"></i> Xem tất cả sản phẩm
                        </button>
                    </div>
                    <div id="filterResultGrid" class="grid grid-cols-2 sm:grid-cols-3 lg:grid-cols-4 xl:grid-cols-5 gap-2.5 md:gap-4"></div>
                </div>
            </div>
        </section>

        <!-- SECTION 3: DANH MỤC SẢN PHẨM CHÍNH CHUẨN FLATSOME (2 CỘT TRÊN MOBILE, 4-5 CỘT TRÊN DESKTOP) -->
        <div id="san-pham" class="space-y-8 md:space-y-10 py-2">

            <!-- DANH MỤC 1: MÀN HÌNH & ÂM THANH -->
            <section id="cat-man-hinh" class="tp-container">
                <div class="flatsome-section-title">
                    <h2 class="text-sm sm:text-base md:text-lg">Màn hình &amp; Âm thanh</h2>
                    <div class="hidden md:flex items-center gap-3 text-xs text-gray-600">
                        <button type="button" onclick="renderSectionProducts('man-hinh-am-thanh', null, 'grid-man-hinh')" class="hover:text-brand-red font-semibold">Tất cả</button>
                        <button type="button" onclick="renderSectionProducts('man-hinh-am-thanh', 'Màn hình Android ô tô', 'grid-man-hinh')" class="hover:text-brand-red">Màn hình Android</button>
                        <button type="button" onclick="renderSectionProducts('man-hinh-am-thanh', 'Android Box ô tô', 'grid-man-hinh')" class="hover:text-brand-red">Android Box</button>
                        <button type="button" onclick="renderSectionProducts('man-hinh-am-thanh', 'Độ loa & Âm thanh', 'grid-man-hinh')" class="hover:text-brand-red">Độ loa &amp; Âm thanh</button>
                    </div>
                </div>
                <div id="grid-man-hinh" class="grid grid-cols-2 sm:grid-cols-3 lg:grid-cols-4 xl:grid-cols-5 gap-2.5 md:gap-4"></div>
            </section>

            <!-- DANH MỤC 2: CAMERA & THIẾT BỊ AN TOÀN -->
            <section id="cat-camera" class="tp-container">
                <div class="flatsome-section-title">
                    <h2 class="text-sm sm:text-base md:text-lg">Camera &amp; Thiết bị an toàn</h2>
                    <div class="hidden md:flex items-center gap-3 text-xs text-gray-600">
                        <button type="button" onclick="renderSectionProducts('camera-an-toan', null, 'grid-camera')" class="hover:text-brand-red font-semibold">Tất cả</button>
                        <button type="button" onclick="renderSectionProducts('camera-an-toan', 'Camera hành trình', 'grid-camera')" class="hover:text-brand-red">Camera hành trình</button>
                        <button type="button" onclick="renderSectionProducts('camera-an-toan', 'Camera 360 độ ô tô', 'grid-camera')" class="hover:text-brand-red">Camera 360</button>
                        <button type="button" onclick="renderSectionProducts('camera-an-toan', 'Cảm biến áp suất lốp', 'grid-camera')" class="hover:text-brand-red">Cảm biến lốp</button>
                        <button type="button" onclick="renderSectionProducts('camera-an-toan', 'Cảm biến va chạm', 'grid-camera')" class="hover:text-brand-red">Cảm biến lùi</button>
                    </div>
                </div>
                <div id="grid-camera" class="grid grid-cols-2 sm:grid-cols-3 lg:grid-cols-4 xl:grid-cols-5 gap-2.5 md:gap-4"></div>
            </section>

            <!-- DANH MỤC 3: NỘI THẤT & TIỆN NGHI TRONG XE -->
            <section id="cat-noi-that" class="tp-container">
                <div class="flatsome-section-title">
                    <h2 class="text-sm sm:text-base md:text-lg">Nội thất &amp; Tiện nghi trong xe</h2>
                    <div class="hidden md:flex items-center gap-3 text-xs text-gray-600">
                        <button type="button" onclick="renderSectionProducts('noi-that-tien-nghi', null, 'grid-noi-that')" class="hover:text-brand-red font-semibold">Tất cả</button>
                        <button type="button" onclick="renderSectionProducts('noi-that-tien-nghi', 'Bọc ghế da ô tô', 'grid-noi-that')" class="hover:text-brand-red">Bọc ghế da</button>
                        <button type="button" onclick="renderSectionProducts('noi-that-tien-nghi', 'Thảm lót sàn', 'grid-noi-that')" class="hover:text-brand-red">Thảm lót sàn</button>
                        <button type="button" onclick="renderSectionProducts('noi-that-tien-nghi', 'Độ trần sao', 'grid-noi-that')" class="hover:text-brand-red">Độ trần sao</button>
                        <button type="button" onclick="renderSectionProducts('noi-that-tien-nghi', 'Cửa hít tự động', 'grid-noi-that')" class="hover:text-brand-red">Cửa hít</button>
                        <button type="button" onclick="renderSectionProducts('noi-that-tien-nghi', 'Đề nổ từ xa Smartkey', 'grid-noi-that')" class="hover:text-brand-red">Smartkey</button>
                    </div>
                </div>
                <div id="grid-noi-that" class="grid grid-cols-2 sm:grid-cols-3 lg:grid-cols-4 xl:grid-cols-5 gap-2.5 md:gap-4"></div>
            </section>

            <!-- DANH MỤC 4: ĐỘ ĐÈN & NGOẠI THẤT -->
            <section id="cat-do-den" class="tp-container">
                <div class="flatsome-section-title">
                    <h2 class="text-sm sm:text-base md:text-lg">Độ đèn &amp; Ngoại thất</h2>
                    <div class="hidden md:flex items-center gap-3 text-xs text-gray-600">
                        <button type="button" onclick="renderSectionProducts('do-den-ngoai-that', null, 'grid-do-den')" class="hover:text-brand-red font-semibold">Tất cả</button>
                        <button type="button" onclick="renderSectionProducts('do-den-ngoai-that', 'Độ đèn tăng sáng', 'grid-do-den')" class="hover:text-brand-red">Độ đèn Bi Laser</button>
                        <button type="button" onclick="renderSectionProducts('do-den-ngoai-that', 'Đèn LED nội thất', 'grid-do-den')" class="hover:text-brand-red">LED Ambient Light</button>
                        <button type="button" onclick="renderSectionProducts('do-den-ngoai-that', 'Dán phim cách nhiệt', 'grid-do-den')" class="hover:text-brand-red">Phim cách nhiệt 3M</button>
                        <button type="button" onclick="renderSectionProducts('do-den-ngoai-that', 'Phụ kiện trang trí', 'grid-do-den')" class="hover:text-brand-red">Phụ kiện trang trí</button>
                    </div>
                </div>
                <div id="grid-do-den" class="grid grid-cols-2 sm:grid-cols-3 lg:grid-cols-4 xl:grid-cols-5 gap-2.5 md:gap-4"></div>
            </section>
        </div>

        <!-- SECTION 4: DỊCH VỤ LẮP ĐẶT & ĐỘ XE -->
        <section id="dich-vu" class="py-8 md:py-10 bg-brand-light mt-8 border-y border-gray-200">
            <div class="tp-container">
                <div class="flatsome-section-title">
                    <h2 class="text-sm sm:text-base md:text-lg">Dịch vụ lắp đặt &amp; Độ xe</h2>
                </div>
                <div class="grid grid-cols-1 lg:grid-cols-12 gap-5 md:gap-7 items-center bg-white p-4 md:p-6 rounded-xl border border-gray-200 shadow-sm">
                    <div class="lg:col-span-5">
                        <div class="rounded-lg overflow-hidden aspect-[4/3] bg-gray-100">
                            <img
                                src="https://drive.google.com/thumbnail?id=14brMmXnyYxL__j_eKB6ISLpzq8jbh7Hz&sz=w1000"
                                data-drive-id="14brMmXnyYxL__j_eKB6ISLpzq8jbh7Hz"
                                onerror="handleImgFallback(this, 'DỊCH VỤ LẮP ĐẶT & ĐỘ XE')"
                                alt="Dịch vụ lắp đặt và độ xe tại Nội thất ô tô Thịnh Phát"
                                class="w-full h-full object-cover"
                            >
                        </div>
                    </div>
                    <div class="lg:col-span-7 space-y-4">
                        <h3 class="text-base md:text-xl font-bold text-brand-dark">
                            Quy trình thi công chuẩn hãng – Cắm giắc zin 100% tại Đà Nẵng
                        </h3>
                        <p class="text-xs sm:text-sm text-gray-600 leading-relaxed">
                            Nội thất ô tô Thịnh Phát sở hữu đội ngũ kỹ thuật viên giàu kinh nghiệm, chuyên lắp đặt và nâng cấp phụ kiện cho mọi dòng xe từ phổ thông đến xe sang (VinFast, Toyota, Honda, Mazda, Hyundai, Kia, Ford, Mitsubishi, Mercedes...).
                        </p>
                        <div class="grid grid-cols-1 sm:grid-cols-2 gap-3 text-xs sm:text-sm">
                            <div class="flex items-start gap-2.5 p-3 rounded-lg bg-gray-50 border border-gray-100">
                                <i class="fa-solid fa-screwdriver-wrench text-brand-red mt-0.5"></i>
                                <div>
                                    <p class="font-semibold text-brand-dark">Lắp màn hình &amp; Camera 360</p>
                                    <p class="text-xs text-gray-500">Đi dây gọn gàng, căn chỉnh bạt 360 chuẩn xác từng milimet.</p>
                                </div>
                            </div>
                            <div class="flex items-start gap-2.5 p-3 rounded-lg bg-gray-50 border border-gray-100">
                                <i class="fa-solid fa-lightbulb text-brand-red mt-0.5"></i>
                                <div>
                                    <p class="font-semibold text-brand-dark">Độ đèn Bi Laser / Bi LED</p>
                                    <p class="text-xs text-gray-500">Sử dụng pat chuyên dụng, canh tâm sáng không gây chói mắt.</p>
                                </div>
                            </div>
                            <div class="flex items-start gap-2.5 p-3 rounded-lg bg-gray-50 border border-gray-100">
                                <i class="fa-solid fa-volume-high text-brand-red mt-0.5"></i>
                                <div>
                                    <p class="font-semibold text-brand-dark">Độ âm thanh &amp; Cách âm</p>
                                    <p class="text-xs text-gray-500">Căn chỉnh DSP mượt mà, triệt tiêu ù ồn khoang cabin hiệu quả.</p>
                                </div>
                            </div>
                            <div class="flex items-start gap-2.5 p-3 rounded-lg bg-gray-50 border border-gray-100">
                                <i class="fa-solid fa-shield-halved text-brand-red mt-0.5"></i>
                                <div>
                                    <p class="font-semibold text-brand-dark">Dán phim 3M &amp; Bọc ghế da</p>
                                    <p class="text-xs text-gray-500">Phòng dán phim kín bụi tiêu chuẩn, bảo hành điện tử chính hãng.</p>
                                </div>
                            </div>
                        </div>
                        <div class="pt-1">
                            <a href="#bao-gia" class="inline-flex items-center gap-2 px-5 py-2.5 rounded-lg bg-brand-red hover:bg-brand-redDark text-white text-xs sm:text-sm font-bold transition">
                                Đặt lịch lắp đặt ngay <i class="fa-solid fa-calendar-check"></i>
                            </a>
                        </div>
                    </div>
                </div>
            </div>
        </section>

        <!-- SECTION 5: GIỚI THIỆU CỬA HÀNG (ẢNH CỬA HÀNG THỰC TẾ) -->
        <section id="gioi-thieu" class="py-8 md:py-10">
            <div class="tp-container">
                <div class="flatsome-section-title">
                    <h2 class="text-sm sm:text-base md:text-lg">Giới thiệu Nội thất ô tô Thịnh Phát</h2>
                </div>
                <div class="grid grid-cols-1 lg:grid-cols-12 gap-5 md:gap-7 items-center">
                    <div class="lg:col-span-6 space-y-3.5 order-2 lg:order-1">
                        <h3 class="text-base md:text-xl font-bold text-brand-dark">
                            Địa chỉ nâng cấp phụ kiện &amp; chăm sóc nội thất ô tô uy tín tại Thanh Khê, Đà Nẵng
                        </h3>
                        <p class="text-xs sm:text-sm text-gray-600 leading-relaxed">
                            <strong>Nội thất ô tô Thịnh Phát</strong> (tại địa chỉ <strong>48 Phần Lăng 19, Thanh Khê, Đà Nẵng</strong>) là trung tâm phân phối và lắp đặt đồ chơi, phụ kiện ô tô chính hãng từ các thương hiệu hàng đầu như Zestech, OledPro, Gotech, Teyes, TexPad, Vietmap, 70mai, Audison, Rainbow, 3M, Kata, Kardo, X-Light...
                        </p>
                        <p class="text-xs sm:text-sm text-gray-600 leading-relaxed">
                            Với phương châm đặt chất lượng và sự an toàn của khách hàng lên hàng đầu, Thịnh Phát cam kết báo giá minh bạch, sản phẩm nguồn gốc rõ ràng, chế độ bảo hành điện tử dài hạn cùng dịch vụ hậu mãi tận tâm.
                        </p>
                        <ul class="space-y-2 text-xs sm:text-sm text-gray-700 pt-1">
                            <li class="flex items-center gap-2"><i class="fa-solid fa-circle-check text-brand-red"></i> 100% sản phẩm chính hãng, bảo hành theo tiêu chuẩn nhà sản xuất.</li>
                            <li class="flex items-center gap-2"><i class="fa-solid fa-circle-check text-brand-red"></i> Lắp đặt an toàn, giữ nguyên bảo hành hãng cho xe mới.</li>
                            <li class="flex items-center gap-2"><i class="fa-solid fa-circle-check text-brand-red"></i> Không gian xưởng rộng rãi, đỗ xe thuận tiện tại 48 Phần Lăng 19.</li>
                        </ul>
                    </div>
                    <div class="lg:col-span-6 order-1 lg:order-2">
                        <div class="rounded-xl overflow-hidden border border-gray-200 shadow-sm aspect-[16/10] bg-gray-100">
                            <img
                                src="https://drive.google.com/thumbnail?id=1USKuXko3x7S8Ms0Bv7_ueLHD2iI46WqJ&sz=w1200"
                                data-drive-id="1USKuXko3x7S8Ms0Bv7_ueLHD2iI46WqJ"
                                onerror="handleImgFallback(this, 'CỬA HÀNG NỘI THẤT Ô TÔ THỊNH PHÁT')"
                                alt="Hình ảnh cửa hàng Nội thất ô tô Thịnh Phát 48 Phần Lăng 19 Đà Nẵng"
                                class="w-full h-full object-cover"
                            >
                        </div>
                    </div>
                </div>
            </div>
        </section>

        <!-- SECTION 6: HÌNH ẢNH THI CÔNG THỰC TẾ (10 ẢNH THỰC TẾ ĐƯỢC PHÂN LOẠI GỌN ĐẸP) -->
        <section id="anh-thuc-te" class="py-8 md:py-10 bg-brand-light border-y border-gray-200">
            <div class="tp-container">
                <div class="flatsome-section-title">
                    <h2 class="text-sm sm:text-base md:text-lg">Hình ảnh thi công thực tế</h2>
                    <span class="text-xs text-gray-500 hidden sm:inline">Nhấn vào ảnh để phóng to</span>
                </div>
                <div id="realGalleryGrid" class="grid grid-cols-2 sm:grid-cols-3 md:grid-cols-5 gap-2.5 md:gap-3.5"></div>
            </div>
        </section>

        <!-- SECTION 7: DANH MỤC CÁC BÀI VIẾT TRANG CHỦ (TIN TỨC) -->
        <section id="tin-tuc" class="py-8 md:py-10">
            <div class="tp-container">
                <div class="flatsome-section-title">
                    <h2 class="text-sm sm:text-base md:text-lg">Tin tức &amp; Kinh nghiệm độ xe</h2>
                    <div class="flex items-center gap-2 text-xs overflow-x-auto">
                        <button type="button" onclick="renderArticles('all')" class="article-tab whitespace-nowrap px-2.5 py-1 rounded bg-brand-red text-white font-semibold">Tất cả</button>
                        <button type="button" onclick="renderArticles('tu-van')" class="article-tab whitespace-nowrap px-2.5 py-1 rounded bg-gray-100 text-gray-700 hover:bg-gray-200">Tư vấn chọn đồ</button>
                        <button type="button" onclick="renderArticles('ky-thuat')" class="article-tab whitespace-nowrap px-2.5 py-1 rounded bg-gray-100 text-gray-700 hover:bg-gray-200">Kinh nghiệm lắp đặt</button>
                    </div>
                </div>
                <div id="articlesGrid" class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-4 gap-4"></div>
            </div>
        </section>

        <!-- SECTION 8: FORM YÊU CẦU TƯ VẤN & BÁO GIÁ TRANG CHỦ -->
        <section id="bao-gia" class="py-8 md:py-10 bg-brand-dark text-white">
            <div class="tp-container">
                <div class="grid grid-cols-1 lg:grid-cols-12 gap-6 items-center">
                    <div class="lg:col-span-5 space-y-3">
                        <p class="text-xs font-bold uppercase tracking-widest text-brand-gold">HỖ TRỢ NHANH TRONG 5 PHÚT</p>
                        <h2 class="text-xl md:text-2xl font-extrabold leading-snug">
                            ĐĂNG KÝ TƯ VẤN &amp; NHẬN BÁO GIÁ ƯU ĐÃI
                        </h2>
                        <p class="text-xs sm:text-sm text-gray-300 leading-relaxed">
                            Quý khách cần báo giá màn hình Android, camera 360, dán phim cách nhiệt 3M, bọc ghế da hoặc lên cấu hình độ xe trọn gói theo dòng xe? Hãy để lại thông tin, kỹ thuật viên Thịnh Phát sẽ liên hệ tư vấn chi tiết và báo giá tốt nhất.
                        </p>
                        <div class="pt-2 space-y-2 text-xs sm:text-sm text-gray-200">
                            <p><i class="fa-solid fa-phone-volume text-brand-gold w-5"></i> Hotline / Zalo: <a href="tel:0934968859" class="font-bold text-white hover:text-brand-gold">0934.968.859</a></p>
                            <p><i class="fa-solid fa-location-dot text-brand-gold w-5"></i> Địa chỉ: 48 Phần Lăng 19, Thanh Khê, Đà Nẵng</p>
                            <p><i class="fa-solid fa-clock text-brand-gold w-5"></i> Giờ làm việc: 08:00 – 18:30 (Tất cả các ngày trong tuần)</p>
                        </div>
                    </div>

                    <div class="lg:col-span-7">
                        <form id="quoteForm" onsubmit="handleQuoteSubmit(event)" class="bg-white text-brand-charcoal p-4 sm:p-6 rounded-xl shadow-lg space-y-3.5">
                            <div class="grid grid-cols-1 sm:grid-cols-2 gap-3.5">
                                <div>
                                    <label for="qName" class="block text-xs font-semibold text-gray-700 mb-1">Họ và tên *</label>
                                    <input id="qName" type="text" required placeholder="Nhập họ tên của bạn" class="w-full px-3 py-2 text-sm border border-gray-300 rounded-lg focus:outline-none focus:border-brand-red">
                                </div>
                                <div>
                                    <label for="qPhone" class="block text-xs font-semibold text-gray-700 mb-1">Số điện thoại / Zalo *</label>
                                    <input id="qPhone" type="tel" required placeholder="VD: 0934.968.859" class="w-full px-3 py-2 text-sm border border-gray-300 rounded-lg focus:outline-none focus:border-brand-red">
                                </div>
                            </div>
                            <div class="grid grid-cols-1 sm:grid-cols-2 gap-3.5">
                                <div>
                                    <label for="qCar" class="block text-xs font-semibold text-gray-700 mb-1">Dòng xe &amp; Đời xe</label>
                                    <input id="qCar" type="text" placeholder="VD: Mazda CX-5 2024, Xpander..." class="w-full px-3 py-2 text-sm border border-gray-300 rounded-lg focus:outline-none focus:border-brand-red">
                                </div>
                                <div>
                                    <label for="qService" class="block text-xs font-semibold text-gray-700 mb-1">Danh mục quan tâm</label>
                                    <select id="qService" class="w-full px-3 py-2 text-sm border border-gray-300 rounded-lg focus:outline-none focus:border-brand-red bg-white">
                                        <option value="Màn hình Android & Android Box">Màn hình Android &amp; Android Box</option>
                                        <option value="Độ loa & Âm thanh">Độ loa &amp; Âm thanh</option>
                                        <option value="Camera hành trình / Camera 360 / Cảm biến">Camera hành trình / Camera 360 / Cảm biến</option>
                                        <option value="Bọc ghế da / Thảm lót sàn / Trần sao">Bọc ghế da / Thảm lót sàn / Trần sao</option>
                                        <option value="Cửa hít / Cốp điện / Smartkey">Cửa hít / Cốp điện / Smartkey</option>
                                        <option value="Độ đèn tăng sáng / LED nội thất / Phim 3M">Độ đèn tăng sáng / LED nội thất / Phim 3M</option>
                                        <option value="Tư vấn nâng cấp trọn gói">Tư vấn nâng cấp trọn gói</option>
                                    </select>
                                </div>
                            </div>
                            <div>
                                <label for="qNote" class="block text-xs font-semibold text-gray-700 mb-1">Nội dung yêu cầu chi tiết</label>
                                <textarea id="qNote" rows="2" placeholder="Ghi chú sản phẩm hoặc lịch hẹn lắp đặt mong muốn..." class="w-full px-3 py-2 text-sm border border-gray-300 rounded-lg focus:outline-none focus:border-brand-red"></textarea>
                            </div>
                            <button type="submit" class="w-full sm:w-auto px-6 py-2.5 rounded-lg bg-brand-red hover:bg-brand-redDark text-white text-sm font-bold transition shadow">
                                <i class="fa-solid fa-paper-plane mr-1.5"></i> Gửi yêu cầu báo giá
                            </button>
                        </form>
                    </div>
                </div>
            </div>
        </section>

        <!-- SECTION 9: LIÊN HỆ - BẢN ĐỒ GOOGLE MAP & FANPAGE FACEBOOK RA NGOÀI TRANG CHỦ -->
        <section id="lien-he" class="py-8 md:py-10 bg-white">
            <div class="tp-container">
                <div class="flatsome-section-title">
                    <h2 class="text-sm sm:text-base md:text-lg">Bản đồ chỉ đường &amp; Fanpage Facebook</h2>
                </div>

                <div class="grid grid-cols-1 lg:grid-cols-12 gap-5 md:gap-6">
                    <!-- Google Map 48 Phần Lăng 19, Thanh Khê, Đà Nẵng -->
                    <div class="lg:col-span-7 flex flex-col bg-gray-50 rounded-xl border border-gray-200 overflow-hidden">
                        <div class="p-3.5 bg-white border-b border-gray-200 flex flex-wrap items-center justify-between gap-2">
                            <div class="flex items-center gap-2">
                                <i class="fa-solid fa-map-location-dot text-brand-red text-base"></i>
                                <span class="text-xs sm:text-sm font-bold text-brand-dark">48 Phần Lăng 19, Thanh Khê, Đà Nẵng</span>
                            </div>
                            <a href="https://www.google.com/maps/search/?api=1&query=48+Ph%E1%BA%A7n+L%C4%83ng+19,+Thanh+Kh%C3%AA,+%C4%90%C3%A0+N%E1%BA%B5ng" target="_blank" rel="noopener" class="text-xs font-semibold text-brand-red hover:underline">
                                Mở trên Google Maps <i class="fa-solid fa-up-right-from-square text-[10px] ml-0.5"></i>
                            </a>
                        </div>
                        <div class="w-full h-[320px] sm:h-[360px] bg-gray-200">
                            <iframe
                                title="Bản đồ Nội thất ô tô Thịnh Phát - 48 Phần Lăng 19, Thanh Khê, Đà Nẵng"
                                src="https://maps.google.com/maps?q=48%20Ph%E1%BA%A7n%20L%C4%83ng%2019%2C%20Thanh%20Kh%C3%AA%2C%20%C4%90%C3%A0%20N%E1%BA%B5ng&t=&z=16&ie=UTF8&iwloc=&output=embed"
                                class="w-full h-full border-0"
                                loading="lazy"
                                referrerpolicy="no-referrer-when-downgrade"
                                allowfullscreen
                            ></iframe>
                        </div>
                    </div>

                    <!-- Fanpage Facebook chính thức -->
                    <div class="lg:col-span-5 flex flex-col bg-gray-50 rounded-xl border border-gray-200 overflow-hidden">
                        <div class="p-3.5 bg-white border-b border-gray-200 flex items-center justify-between gap-2">
                            <div class="flex items-center gap-2">
                                <i class="fa-brands fa-facebook text-[#1877F2] text-lg"></i>
                                <span class="text-xs sm:text-sm font-bold text-brand-dark">Fanpage Nội thất ô tô Thịnh Phát</span>
                            </div>
                            <a href="https://www.facebook.com/profile.php?id=100063767363275" target="_blank" rel="noopener" class="text-xs font-semibold text-[#1877F2] hover:underline">
                                Theo dõi <i class="fa-solid fa-up-right-from-square text-[10px] ml-0.5"></i>
                            </a>
                        </div>

                        <!-- Card nhận diện Fanpage + Iframe Facebook Page Plugin -->
                        <div class="p-3.5 flex-1 flex flex-col gap-3">
                            <div class="flex items-center gap-3 bg-white p-3 rounded-lg border border-gray-200">
                                <img
                                    src="https://drive.google.com/thumbnail?id=1Dv2jtorDyg30LghkmoJNYWICpVr22KH5&sz=w200"
                                    data-drive-id="1Dv2jtorDyg30LghkmoJNYWICpVr22KH5"
                                    onerror="handleImgFallback(this, 'TP')"
                                    alt="Avatar Fanpage Nội thất ô tô Thịnh Phát"
                                    class="w-12 h-12 rounded-full object-contain border border-gray-200 bg-white p-0.5 shrink-0"
                                >
                                <div class="min-w-0 flex-1">
                                    <a href="https://www.facebook.com/profile.php?id=100063767363275" target="_blank" rel="noopener" class="block text-sm font-bold text-brand-dark hover:text-[#1877F2] truncate">
                                        Nội Thất Ô Tô Thịnh Phát
                                    </a>
                                    <p class="text-[11px] text-gray-500 truncate">48 Phần Lăng 19, Thanh Khê, Đà Nẵng • 0934.968.859</p>
                                </div>
                                <a href="https://www.facebook.com/profile.php?id=100063767363275" target="_blank" rel="noopener" class="shrink-0 px-3 py-1.5 rounded-md bg-[#1877F2] hover:bg-blue-700 text-white text-xs font-semibold transition">
                                    <i class="fa-brands fa-facebook-f mr-1"></i>Xem trang
                                </a>
                            </div>

                            <div class="w-full flex-1 min-h-[245px] bg-white rounded-lg border border-gray-200 overflow-hidden flex items-center justify-center">
                                <iframe
                                    title="Fanpage Facebook Nội thất ô tô Thịnh Phát"
                                    src="https://www.facebook.com/plugins/page.php?href=https%3A%2F%2Fwww.facebook.com%2Fprofile.php%3Fid%3D100063767363275&tabs=timeline&width=500&height=260&small_header=true&adapt_container_width=true&hide_cover=false&show_facepile=true"
                                    class="w-full h-[260px] border-0"
                                    scrolling="no"
                                    frameborder="0"
                                    allowfullscreen="true"
                                    allow="autoplay; clipboard-write; encrypted-media; picture-in-picture; web-share"
                                ></iframe>
                            </div>
                        </div>
                    </div>
                </div>
            </div>
        </section>
    </main>

    <!-- ==================== FOOTER CHUẨN FLATSOME ==================== -->
    <footer class="bg-brand-dark text-gray-300 border-t-4 border-brand-red pt-8 pb-6">
        <div class="tp-container">
            <div class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-4 gap-6 pb-6 border-b border-gray-800 text-xs sm:text-sm">
                <!-- Cột 1: Thông tin thương hiệu -->
                <div class="space-y-3">
                    <div class="flex items-center gap-2.5">
                        <img
                            src="https://drive.google.com/thumbnail?id=1Dv2jtorDyg30LghkmoJNYWICpVr22KH5&sz=w300"
                            data-drive-id="1Dv2jtorDyg30LghkmoJNYWICpVr22KH5"
                            onerror="handleImgFallback(this, 'THỊNH PHÁT')"
                            alt="Logo Nội thất ô tô Thịnh Phát"
                            class="h-10 w-auto object-contain rounded bg-white p-1"
                        >
                        <div>
                            <p class="font-extrabold text-white text-sm uppercase">Nội Thất Ô Tô Thịnh Phát</p>
                            <p class="text-[11px] text-brand-gold">noithatotothinhphat.com</p>
                        </div>
                    </div>
                    <p class="text-xs text-gray-400 leading-relaxed">
                        Trung tâm chăm sóc, lắp đặt phụ kiện và nâng cấp nội ngoại thất ô tô chuyên nghiệp tại Đà Nẵng. Cam kết hàng chính hãng &amp; bảo hành điện tử.
                    </p>
                </div>

                <!-- Cột 2: Thông tin liên hệ -->
                <div class="space-y-2.5">
                    <h4 class="text-white font-bold uppercase text-xs tracking-wider border-b border-gray-700 pb-2">Thông tin liên hệ</h4>
                    <p class="text-xs flex items-start gap-2"><i class="fa-solid fa-location-dot text-brand-red mt-0.5"></i> <span>48 Phần Lăng 19, Thanh Khê, Đà Nẵng</span></p>
                    <p class="text-xs flex items-center gap-2"><i class="fa-solid fa-phone text-brand-red"></i> <a href="tel:0934968859" class="hover:text-white font-semibold">0934.968.859</a></p>
                    <p class="text-xs flex items-center gap-2"><i class="fa-solid fa-globe text-brand-red"></i> <span>noithatotothinhphat.com</span></p>
                    <p class="text-xs flex items-center gap-2"><i class="fa-brands fa-facebook text-[#1877F2]"></i> <a href="https://www.facebook.com/profile.php?id=100063767363275" target="_blank" rel="noopener" class="hover:text-white">Fanpage Nội thất ô tô Thịnh Phát</a></p>
                </div>

                <!-- Cột 3: Danh mục sản phẩm -->
                <div class="space-y-2">
                    <h4 class="text-white font-bold uppercase text-xs tracking-wider border-b border-gray-700 pb-2">Danh mục chính</h4>
                    <ul class="space-y-1.5 text-xs">
                        <li><a href="#cat-man-hinh" onclick="filterByCategory('man-hinh-am-thanh')" class="hover:text-brand-gold transition">• Màn hình &amp; Âm thanh</a></li>
                        <li><a href="#cat-camera" onclick="filterByCategory('camera-an-toan')" class="hover:text-brand-gold transition">• Camera &amp; Thiết bị an toàn</a></li>
                        <li><a href="#cat-noi-that" onclick="filterByCategory('noi-that-tien-nghi')" class="hover:text-brand-gold transition">• Nội thất &amp; Tiện nghi trong xe</a></li>
                        <li><a href="#cat-do-den" onclick="filterByCategory('do-den-ngoai-that')" class="hover:text-brand-gold transition">• Độ đèn &amp; Ngoại thất</a></li>
                        <li><a href="#dich-vu" class="hover:text-brand-gold transition">• Dịch vụ lắp đặt &amp; Độ xe</a></li>
                    </ul>
                </div>

                <!-- Cột 4: Chính sách & Hỗ trợ -->
                <div class="space-y-2">
                    <h4 class="text-white font-bold uppercase text-xs tracking-wider border-b border-gray-700 pb-2">Cam kết khách hàng</h4>
                    <ul class="space-y-1.5 text-xs text-gray-400">
                        <li>• Sản phẩm chính hãng 100%, nguồn gốc rõ ràng</li>
                        <li>• Bảo hành điện tử chính hãng từ 12 - 36 tháng</li>
                        <li>• Lắp đặt miễn phí hoàn thiện tại cửa hàng</li>
                        <li>• Hỗ trợ kỹ thuật trọn đời qua Zalo / Hotline</li>
                    </ul>
                </div>
            </div>

            <div class="pt-4 flex flex-col sm:flex-row items-center justify-between gap-2 text-[11px] sm:text-xs text-gray-400">
                <p>© 2026 Nội thất ô tô Thịnh Phát - noithatotothinhphat.com. All rights reserved.</p>
                <p>48 Phần Lăng 19, Thanh Khê, Đà Nẵng • Hotline: 0934.968.859</p>
            </div>
        </div>
    </footer>

    <!-- ==================== CÁC NÚT LIÊN HỆ NỔI BẬT: ZALO, FACEBOOK, HOTLINE (TƯƠNG THÍCH MOBILE & DESKTOP) ==================== -->
    <div class="fixed right-3 bottom-4 md:right-5 md:bottom-6 z-40 flex flex-col items-end gap-2.5">
        <!-- Nút Zalo -->
        <a href="https://zalo.me/0934968859" target="_blank" rel="noopener" aria-label="Chat Zalo 0934.968.859" class="group flex items-center gap-2 bg-[#0068FF] hover:bg-blue-700 text-white rounded-full shadow-lg p-2.5 md:px-4 md:py-2.5 transition">
            <span class="hidden md:inline text-xs font-bold">Chat Zalo</span>
            <span class="w-7 h-7 md:w-6 md:h-6 rounded-full bg-white text-[#0068FF] font-extrabold text-[11px] flex items-center justify-center leading-none">Zalo</span>
        </a>

        <!-- Nút Facebook Fanpage -->
        <a href="https://www.facebook.com/profile.php?id=100063767363275" target="_blank" rel="noopener" aria-label="Facebook Nội thất ô tô Thịnh Phát" class="group flex items-center gap-2 bg-[#1877F2] hover:bg-blue-800 text-white rounded-full shadow-lg p-2.5 md:px-4 md:py-2.5 transition">
            <span class="hidden md:inline text-xs font-bold">Facebook</span>
            <span class="w-7 h-7 md:w-6 md:h-6 rounded-full bg-white/15 flex items-center justify-center">
                <i class="fa-brands fa-facebook-f text-sm"></i>
            </span>
        </a>

        <!-- Nút Hotline -->
        <a href="tel:0934968859" aria-label="Gọi Hotline 0934.968.859" class="hotline-pulse flex items-center gap-2 bg-brand-red hover:bg-brand-redDark text-white rounded-full shadow-xl p-2.5 md:px-4 md:py-2.5 transition">
            <span class="hidden md:inline text-xs font-bold tracking-wide">0934.968.859</span>
            <span class="w-7 h-7 md:w-6 md:h-6 rounded-full bg-white/20 flex items-center justify-center">
                <i class="fa-solid fa-phone text-sm"></i>
            </span>
        </a>
    </div>

    <!-- ==================== MODAL CHI TIẾT SẢN PHẨM ==================== -->
    <div id="productModal" class="fixed inset-0 z-50 hidden items-center justify-center p-3 bg-black/60 backdrop-blur-[1px]">
        <div class="bg-white rounded-xl max-w-2xl w-full max-h-[90vh] overflow-y-auto shadow-2xl relative">
            <button type="button" onclick="closeProductModal()" aria-label="Đóng" class="absolute top-3 right-3 z-10 w-8 h-8 rounded-full bg-gray-100 hover:bg-brand-red hover:text-white flex items-center justify-center transition">
                <i class="fa-solid fa-xmark"></i>
            </button>
            <div id="productModalContent" class="p-4 sm:p-6"></div>
        </div>
    </div>

    <!-- ==================== MODAL ĐỌC BÀI VIẾT ==================== -->
    <div id="articleModal" class="fixed inset-0 z-50 hidden items-center justify-center p-3 bg-black/60">
        <div class="bg-white rounded-xl max-w-2xl w-full max-h-[88vh] overflow-y-auto shadow-2xl relative">
            <button type="button" onclick="closeArticleModal()" aria-label="Đóng" class="absolute top-3 right-3 z-10 w-8 h-8 rounded-full bg-gray-100 hover:bg-brand-red hover:text-white flex items-center justify-center transition">
                <i class="fa-solid fa-xmark"></i>
            </button>
            <div id="articleModalContent" class="p-5 sm:p-6"></div>
        </div>
    </div>

    <!-- ==================== LIGHTBOX XEM ẢNH THỰC TẾ ==================== -->
    <div id="lightboxModal" onclick="closeLightbox()" class="fixed inset-0 z-50 hidden items-center justify-center p-3 bg-black/85">
        <button type="button" onclick="closeLightbox()" aria-label="Đóng ảnh" class="absolute top-4 right-4 w-9 h-9 rounded-full bg-white/20 hover:bg-brand-red text-white flex items-center justify-center">
            <i class="fa-solid fa-xmark text-lg"></i>
        </button>
        <img id="lightboxImg" src="" alt="Ảnh thực tế" class="max-w-full max-h-[85vh] rounded-lg shadow-2xl object-contain" onclick="event.stopPropagation()">
        <p id="lightboxCaption" class="absolute bottom-5 left-1/2 -translate-x-1/2 bg-black/70 text-white text-xs sm:text-sm px-4 py-1.5 rounded-full max-w-[90%] text-center"></p>
    </div>

    <!-- ==================== NGĂN KÉO GIỎ HÀNG ==================== -->
    <div id="cartOverlay" onclick="toggleCartDrawer(false)" class="fixed inset-0 bg-black/50 z-50 hidden"></div>
    <aside id="cartDrawer" class="fixed top-0 right-0 h-full w-[90%] max-w-[380px] bg-white z-50 transform translate-x-full transition-transform duration-300 shadow-2xl flex flex-col">
        <div class="flex items-center justify-between p-4 bg-brand-dark text-white">
            <h3 class="text-sm font-bold uppercase flex items-center gap-2">
                <i class="fa-solid fa-cart-shopping text-brand-gold"></i> Giỏ hàng của bạn
            </h3>
            <button type="button" onclick="toggleCartDrawer(false)" class="p-1 text-gray-300 hover:text-white">
                <i class="fa-solid fa-xmark text-lg"></i>
            </button>
        </div>
        <div id="cartItemsContainer" class="flex-1 overflow-y-auto p-4 space-y-3"></div>
        <div class="p-4 border-t border-gray-200 bg-gray-50 space-y-3">
            <div class="flex items-center justify-between text-sm">
                <span class="font-semibold text-gray-600">Tạm tính:</span>
                <span id="cartTotalPrice" class="text-base font-extrabold text-brand-red">0₫</span>
            </div>
            <button type="button" onclick="checkoutFromCart()" class="w-full py-2.5 rounded-lg bg-brand-red hover:bg-brand-redDark text-white text-sm font-bold transition">
                Gửi đơn đặt hàng / Lịch lắp đặt
            </button>
        </div>
    </aside>

    <!-- ==================== THÔNG BÁO TOAST (KHÔNG DÙNG ALERT) ==================== -->
    <div id="toastBox" class="fixed top-20 right-4 z-[70] hidden max-w-xs sm:max-w-sm bg-brand-dark text-white px-4 py-3 rounded-lg shadow-xl border-l-4 border-brand-red text-xs sm:text-sm">
        <span id="toastText"></span>
    </div>

    <!-- ==================== JAVASCRIPT DỮ LIỆU & TƯƠNG TÁC ==================== -->
    <script>
        /**
         * Tạo URL ảnh trực tiếp từ Google Drive ID (ổn định nhất cho trình duyệt)
         */
        function driveImgUrl(id, size = 800) {
            return `https://drive.google.com/thumbnail?id=${id}&sz=w${size}`;
        }

        /**
         * Xử lý fallback ảnh tự động nếu đường dẫn đầu bị gián đoạn
         */
        function handleImgFallback(img, label) {
            const step = Number(img.dataset.fallbackStep || 0);
            const id = img.dataset.driveId;
            if (step === 0 && id) {
                img.dataset.fallbackStep = '1';
                img.src = `https://lh3.googleusercontent.com/d/${id}=w800`;
            } else if (step <= 1) {
                img.dataset.fallbackStep = '2';
                const safeText = encodeURIComponent(label || 'Thinh Phat Auto');
                img.src = `https://placehold.co/600x600/1F2937/FFFFFF?text=${safeText}`;
            }
        }

        /**
         * Định dạng tiền tệ chuẩn VNĐ Flatsome
         */
        function formatVND(amount) {
            return amount.toString().replace(/\B(?=(\d{3})+(?!\d))/g, '.') + '₫';
        }

        /**
         * Tính phần trăm giảm giá chuẩn Flatsome
         */
        function calcDiscountPercent(original, sale) {
            if (!original || original <= sale) return 0;
            return Math.round(((original - sale) / original) * 100);
        }

        /* ==================== DANH SÁCH 23 SẢN PHẨM CHÍNH HÃNG ==================== */
        const PRODUCTS = [
            // 1. Màn hình & Âm thanh
            {
                id: 1,
                category: 'man-hinh-am-thanh',
                subCategory: 'Màn hình Android ô tô',
                name: 'Màn Hình Z100 Zestech',
                driveId: '1LzU7l66kXTclnBLUJcEV1PgZ9s0lRwNg',
                originalPrice: 8400000,
                salePrice: 7400000,
                warranty: '24 tháng chính hãng',
                desc: 'Màn hình Android Zestech Z100 thiết kế sang trọng, hỗ trợ ra lệnh giọng nói Kiki thông minh, cảnh báo tốc độ, giải trí đa phương tiện mượt mà và cắm giắc zin 100%.'
            },
            {
                id: 2,
                category: 'man-hinh-am-thanh',
                subCategory: 'Màn hình Android ô tô',
                name: 'Màn Hình DVD Android OledPro A3 PlaTinum',
                driveId: '1tZC9e54fy_V52g31HKq3MqvNLmComkRC',
                originalPrice: 4500000,
                salePrice: 2990000,
                warranty: '18 tháng chính hãng',
                desc: 'Màn hình quốc dân OledPro A3 Platinum tấm nền QLED sắc nét, kết nối 4G, Apple CarPlay, dẫn đường thông minh với chi phí cực kỳ hợp lý.'
            },
            {
                id: 3,
                category: 'man-hinh-am-thanh',
                subCategory: 'Màn hình Android ô tô',
                name: 'Màn hình ô tô thông minh Gotech G3',
                driveId: '14rvKFzdePxGGwnTkt-nEpg1_Q_9NoPvF',
                originalPrice: 8900000,
                salePrice: 7900000,
                warranty: '24 tháng 1 đổi 1',
                desc: 'Gotech G3 nổi bật với trợ lý giọng nói Gotech Assistant nhạy bén, giao diện thân thiện, chia đôi màn hình chạy đa nhiệm mượt mà.'
            },
            {
                id: 4,
                category: 'man-hinh-am-thanh',
                subCategory: 'Màn hình Android ô tô',
                name: 'Màn Hình Teyes CC4 Pro',
                driveId: '1TaiIihAQVy2N-zHEvZw99XhYloiNvsxv',
                originalPrice: 26990000,
                salePrice: 23990000,
                warranty: '24 tháng chính hãng',
                desc: 'Siêu phẩm màn hình Android phân khúc cao cấp Teyes CC4 Pro sở hữu màn hình 2K siêu nét, chip xử lý mạnh mẽ, âm thanh DSP đỉnh cao và cảnh báo ADAS.'
            },
            {
                id: 5,
                category: 'man-hinh-am-thanh',
                subCategory: 'Android Box ô tô',
                name: 'Android Box Texpad TP650 Plus',
                driveId: '1lzzCpPziESmFucaObp6M-ZVho3eYKE8q',
                originalPrice: 7800000,
                salePrice: 6500000,
                warranty: '24 tháng chính hãng',
                desc: 'Chuyển đổi màn hình zin có CarPlay thành màn hình Android thông minh chỉ bằng 1 thao tác cắm cổng USB, giữ nguyên zin hoàn toàn cho xe.'
            },
            {
                id: 6,
                category: 'man-hinh-am-thanh',
                subCategory: 'Độ loa & Âm thanh',
                name: 'Loa Sub ô tô Audison APBX 10DS',
                driveId: '1H3diUFgbZoVctUdN1hFFoMQdDNXvrvdT',
                originalPrice: 7500000,
                salePrice: 6800000,
                warranty: '24 tháng chính hãng',
                desc: 'Loa Sub hơi cao cấp thương hiệu Audison (Ý), thiết kế thùng siêu mỏng gọn gàng, tái tạo dải trầm sâu, chắc và uy lực cho khoang nội thất.'
            },
            {
                id: 7,
                category: 'man-hinh-am-thanh',
                subCategory: 'Độ loa & Âm thanh',
                name: 'Loa cánh Rainbow SL C6.2',
                driveId: '1lFGu32Ejw8_AWZ4Ip2LHSZwxm7kz-GNt',
                originalPrice: 7000000,
                salePrice: 6600000,
                warranty: '24 tháng chính hãng',
                desc: 'Loa phân tần 2 đường tiếng công nghệ Đức Rainbow SL C6.2 mang lại chất âm chi tiết, dải trung ngọt ngào và treble tơi sáng.'
            },

            // 2. Camera & Thiết bị an toàn
            {
                id: 8,
                category: 'camera-an-toan',
                subCategory: 'Camera hành trình',
                name: 'Camera hành trình Vietmap S720',
                driveId: '1rJTqf-IudE7Z-I9PNF_d9SloT7XOeYuR',
                originalPrice: 3590000,
                salePrice: 3190000,
                warranty: '12 tháng chính hãng',
                desc: 'Camera hành trình ghi hình siêu nét 4K, thiết kế nhỏ gọn giấu sau gương, tích hợp cảnh báo giao thông và kết nối Wifi trích xuất video nhanh.'
            },
            {
                id: 9,
                category: 'camera-an-toan',
                subCategory: 'Camera hành trình',
                name: 'Camera hành trình 70mai A800SE SpeedEye',
                driveId: '1y7tzFaEj9B0_47ZOA7vFBUIIRW_DzdW-',
                originalPrice: 3490000,
                salePrice: 2890000,
                warranty: '12 tháng chính hãng',
                desc: 'Camera hành trình 4K ghi hình rõ nét ngày và đêm, tích hợp GPS hiển thị tốc độ, hỗ trợ giám sát đỗ xe 24/7 và cảnh báo ADAS.'
            },
            {
                id: 10,
                category: 'camera-an-toan',
                subCategory: 'Camera 360 độ ô tô',
                name: 'Camera 360 ô tô TexPad Zone 4 Plus',
                driveId: '1cVhdCOBPo1PBcysohPNzWues-typv640',
                originalPrice: 16560000,
                salePrice: 13800000,
                warranty: '24 tháng chính hãng',
                desc: 'Hệ thống 4 mắt camera Sony siêu nét toàn cảnh quanh xe, xóa tan điểm mù, kiêm ghi hình hành trình 4 hướng và hỗ trợ đánh lái theo vô lăng.'
            },
            {
                id: 11,
                category: 'camera-an-toan',
                subCategory: 'Cảm biến áp suất lốp',
                name: 'Cảm Biến Áp Suất Lốp Ô Tô TexPad TX900',
                driveId: '1grVSNuxtImpuFVIvnDrUikuaaJ00GA2Q',
                originalPrice: 2800000,
                salePrice: 2350000,
                warranty: '24 tháng chính hãng',
                desc: 'Cảm biến van trong chính xác cao, theo dõi áp suất và nhiệt độ 4 lốp theo thời gian thực, cảnh báo kịp thời khi lốp non hơi hoặc quá áp.'
            },
            {
                id: 12,
                category: 'camera-an-toan',
                subCategory: 'Cảm biến va chạm',
                name: 'Cảm biến lùi TexPad Zone 3 Sensor',
                driveId: '1QrWiXWd-GC15sU3o5Y8jpiheFbtMyVTp',
                originalPrice: 1800000,
                salePrice: 1450000,
                warranty: '18 tháng chính hãng',
                desc: 'Cảm biến lùi phát hiện vật cản chính xác với tín hiệu âm thanh và vạch khoảng cách, hỗ trợ lùi chuồng và đỗ xe an toàn trong không gian hẹp.'
            },

            // 3. Nội thất & Tiện nghi trong xe
            {
                id: 13,
                category: 'noi-that-tien-nghi',
                subCategory: 'Bọc ghế da ô tô',
                name: 'Bọc Ghế Da Ô Tô Nappa',
                driveId: '1gHpjY5t6n2WyMBIHO5VSk-S3-QT46akc',
                originalPrice: 9800000,
                salePrice: 8500000,
                warranty: '36 tháng bong tróc',
                desc: 'Da Nappa cao cấp bề mặt mịn màng, thoáng khí, không mùi, may đo chuẩn phom ôm sát từng chi tiết ghế mang lại cảm giác sang trọng như xe hạng sang.'
            },
            {
                id: 14,
                category: 'noi-that-tien-nghi',
                subCategory: 'Bọc ghế da ô tô',
                name: 'Bọc ghế da công nghiệp cho ô tô',
                driveId: '1Nb5-cO3brIj2ezYl0DM2FeToraLmQPUN',
                originalPrice: 5600000,
                salePrice: 4800000,
                warranty: '24 tháng',
                desc: 'Da công nghiệp bền bỉ, chống bám bẩn, dễ vệ sinh và đa dạng màu sắc phối theo sở thích, nâng cấp khoang nội thất sạch đẹp với mức giá tiết kiệm.'
            },
            {
                id: 15,
                category: 'noi-that-tien-nghi',
                subCategory: 'Thảm lót sàn',
                name: 'Thảm Lót Sàn ô tô Kata',
                driveId: '1lg3cEcllr-CQMEXT4vCo3EIiejl74Ip2',
                originalPrice: 2290000,
                salePrice: 1990000,
                warranty: '24 tháng chính hãng',
                desc: 'Thảm PVC nguyên sinh cao cấp Kata không mùi, chống thấm nước, chống trơn trượt và cắt CNC vừa khít tuyệt đối theo từng phiên bản xe.'
            },
            {
                id: 16,
                category: 'noi-that-tien-nghi',
                subCategory: 'Thảm lót sàn',
                name: 'Thảm lót sàn ô tô Kardo',
                driveId: '1AWSosI9HzvhRmlz5FkRY0CCtgurHa-A6',
                originalPrice: 2500000,
                salePrice: 2150000,
                warranty: '24 tháng chính hãng',
                desc: 'Thảm đúc khuôn TPE nguyên khối Kardo thiết kế tràn viền giữ bụi bẩn và nước cực tốt, an toàn sức khỏe và vệ sinh nhanh chóng chỉ trong 2 phút.'
            },
            {
                id: 17,
                category: 'noi-that-tien-nghi',
                subCategory: 'Độ trần sao',
                name: 'Led trần sao rơi (360 bóng)',
                driveId: '1DG7Gt4dP9Zhkc4D1NexfMX48CtneVjOA',
                originalPrice: 5500000,
                salePrice: 4500000,
                warranty: '24 tháng',
                desc: 'Trần sao rơi 360 sợi quang lung linh phong cách Rolls-Royce, đổi màu linh hoạt qua app điện thoại, tạo không gian thư giãn đầy ấn tượng về đêm.'
            },
            {
                id: 18,
                category: 'noi-that-tien-nghi',
                subCategory: 'Cửa hít tự động',
                name: 'Cửa hít ô tô tự động Master Door',
                driveId: '1Yu_EACTGqjhRSOd1hFlC5PZKncWrW1nW',
                originalPrice: 16500000,
                salePrice: 14500000,
                warranty: '36 tháng chính hãng',
                desc: 'Đóng cửa nhẹ nhàng, êm ái và tự động hít chặt an toàn, bảo vệ trẻ nhỏ và người lớn tuổi, thiết kế ngàm zin theo xe không đục khoét.'
            },
            {
                id: 19,
                category: 'noi-that-tien-nghi',
                subCategory: 'Đề nổ từ xa Smartkey',
                name: 'Smartkey Ô Tô DSmart - Chìa Khóa Thông Minh Thế Hệ Mới',
                driveId: '16-iOHohmiLJS43Rglte04zGcrSRyZvlT',
                originalPrice: 4900000,
                salePrice: 4200000,
                warranty: '24 tháng chính hãng',
                desc: 'Đề nổ từ xa làm mát khoang xe trước khi bước lên, tự động lock/unlock khi lại gần hoặc rời xa xe, tích hợp nút bấm Start/Stop hiện đại.'
            },

            // 4. Độ đèn & Ngoại thất
            {
                id: 20,
                category: 'do-den-ngoai-that',
                subCategory: 'Độ đèn tăng sáng',
                name: 'Đèn bi Laser Mini Xlight F+ Ultra',
                driveId: '1cJXv9u8ruNaqqHia9vMtct-HHPs81cwm',
                originalPrice: 11800000,
                salePrice: 10500000,
                warranty: '24 tháng chính hãng',
                desc: 'Thiết kế nhỏ gọn 1.8 inch lắp hoàn hảo cho chóa đèn hẹp, tích hợp Diode Laser chiếu xa vượt trội, đường cắt cos sắc nét bám đường an toàn.'
            },
            {
                id: 21,
                category: 'do-den-ngoai-that',
                subCategory: 'Đèn LED nội thất',
                name: 'Bộ đèn LED khoang nội thất Ambient light V3 cao cấp',
                driveId: '1RyV6gmXqICgSLpfOFsGL2SHiPeZ6agkx',
                originalPrice: 4200000,
                salePrice: 3600000,
                warranty: '18 tháng',
                desc: 'Hệ thống LED viền nội thất 64 màu chạy đuổi mượt mà, đồng bộ theo nhịp nhạc, điều khiển dễ dàng bằng ứng dụng điện thoại hoặc nút bấm.'
            },
            {
                id: 22,
                category: 'do-den-ngoai-that',
                subCategory: 'Dán phim cách nhiệt',
                name: 'Phim Cách Nhiệt 3M CR20 Cho Kính Sườn Giữa Xe Ô Tô',
                driveId: '1yTAntL8hY5wy3nkVgvMleeqsfP_MZVpV',
                originalPrice: 3800000,
                salePrice: 3200000,
                warranty: '10 năm điện tử 3M',
                desc: 'Phim cách nhiệt 3M Crystalline CR20 công nghệ quang học 200 lớp độc quyền, cản tia UV 99.9%, giảm chói tối ưu và bảo vệ sự riêng tư khoang xe.'
            },
            {
                id: 23,
                category: 'do-den-ngoai-that',
                subCategory: 'Phụ kiện trang trí',
                name: 'Vè che mưa xe Chevrolet Aveo (2011-2025) ABS cao cấp viền Inox',
                driveId: '1ulCe8i9-TnMJLsFirqc7Wa8p4zA3Q61I',
                originalPrice: 580000,
                salePrice: 450000,
                warranty: '12 tháng',
                desc: 'Chất liệu nhựa ABS cao cấp kết hợp viền Inox sáng bóng, ngăn nước mưa tạt vào xe khi hé kính, keo 3M chuyên dụng bám dính chắc chắn.'
            }
        ];

        /* ==================== 10 ẢNH THI CÔNG THỰC TẾ ==================== */
        const REAL_GALLERY = [
            { id: '1MNb6aSWUDnvmTpBsEkFSINoWqw-baB8F', caption: 'Thi công nâng cấp nội thất & phụ kiện thực tế tại Thịnh Phát' },
            { id: '1-cOVeygdnAjZKZh9qKAqkYu9_A0Oq5ZG', caption: 'Lắp đặt màn hình Android & kiểm tra hoàn thiện tại xưởng' },
            { id: '1zAxv0NsNXjnYdAxOqhk7UV7Vyu0G12i8', caption: 'Nâng cấp tiện nghi khoang lái chuẩn kỹ thuật Đà Nẵng' },
            { id: '1BGTBC42ViRdZ_x7rtrHaCT2MAGS8W1_3', caption: 'Thi công dán phim & chăm sóc nội thất chuyên nghiệp' },
            { id: '1rkxNAaXAOtlq8cc2EfadGJZhEwicVsaQ', caption: 'Lắp đặt phụ kiện chính hãng, cắm giắc zin an toàn' },
            { id: '1k6BtZB1YwuObW0aXq4DTPIi4OwntG4rv', caption: 'Hoàn thiện hạng mục độ xe theo yêu cầu khách hàng' },
            { id: '1n8yc-U7EmXg2r21HtTsMaFVM1-jthRQx', caption: 'Kiểm tra hệ thống ánh sáng & camera sau khi lắp đặt' },
            { id: '1joDyCJEgLyoIp4Sofge_dGFmTln2Y1V-', caption: 'Bọc ghế & nâng cấp thẩm mỹ khoang cabin sang trọng' },
            { id: '1dVHP6XVChVjierGMDZE3IwHHKs0Kh0Jm', caption: 'Khách hàng tin tưởng gửi gắm xế yêu tại 48 Phần Lăng 19' },
            { id: '152EvEMm724f4NKb5hm0b65odkey_FCYX', caption: 'Bàn giao xe hoàn thiện sạch đẹp tại Nội thất ô tô Thịnh Phát' }
        ];

        /* ==================== DANH MỤC BÀI VIẾT TRANG CHỦ ==================== */
        const ARTICLES = [
            {
                id: 1,
                cat: 'tu-van',
                catLabel: 'Tư vấn chọn đồ',
                date: '10/12/2026',
                driveId: '1LzU7l66kXTclnBLUJcEV1PgZ9s0lRwNg',
                title: 'Nên lắp Màn hình Android hay Android Box cho xe ô tô mới?',
                excerpt: 'So sánh chi tiết ưu nhược điểm giữa màn hình Android Zestech, Teyes và Android Box Texpad giúp chủ xe chọn giải pháp tối ưu nhất.',
                content: 'Với những dòng xe có màn hình nguyên bản nhỏ hoặc giao diện đơn giản, việc nâng cấp màn hình Android (như Zestech Z100, OledPro A3 Platinum hay Teyes CC4 Pro) mang lại trải nghiệm hình ảnh sắc nét, tích hợp camera 360 và âm thanh DSP vượt trội. Trong khi đó, nếu xe bạn đã có màn hình zin đẹp và hỗ trợ Apple CarPlay, Android Box Texpad TP650 Plus là lựa chọn hoàn hảo giúp giữ zin 100% chỉ bằng thao tác cắm cổng USB.'
            },
            {
                id: 2,
                cat: 'ky-thuat',
                catLabel: 'Kinh nghiệm lắp đặt',
                date: '06/12/2026',
                driveId: '1cJXv9u8ruNaqqHia9vMtct-HHPs81cwm',
                title: 'Kinh nghiệm độ đèn Bi Laser tăng sáng an toàn, đúng chuẩn đăng kiểm',
                excerpt: 'Những lưu ý quan trọng khi nâng cấp đèn Bi Laser Mini Xlight F+ Ultra để ánh sáng bám đường, không gây chói xe đối diện.',
                content: 'Độ đèn tăng sáng là nâng cấp thiết thực cho các chủ xe thường xuyên di chuyển đường trường hoặc đèo dốc miền Trung. Tại Nội thất ô tô Thịnh Phát, kỹ thuật viên sử dụng bộ pat chuyên dụng theo từng dòng xe, giắc chuyển đổi zin không cắt trích dây điện và căn chỉnh bằng máy canh tâm sáng để đảm bảo đường cắt cos sắc gọn, an toàn và đạt chuẩn.'
            },
            {
                id: 3,
                cat: 'tu-van',
                catLabel: 'Tư vấn chọn đồ',
                date: '02/12/2026',
                driveId: '1yTAntL8hY5wy3nkVgvMleeqsfP_MZVpV',
                title: 'Vì sao phim cách nhiệt 3M Crystalline được ưa chuộng tại Đà Nẵng?',
                excerpt: 'Khả năng chống nóng vượt trội dưới nắng gắt miền Trung, bảo vệ nội thất da và đảm bảo tầm nhìn rõ nét cả ban đêm.',
                content: 'Thời tiết nắng nóng cao điểm tại Đà Nẵng khiến khoang xe ô tô dễ hầm bí và nhanh bạc màu taplo. Phim cách nhiệt 3M Crystalline (như mã CR20 cho kính sườn) sử dụng công nghệ quang học 200 lớp phi kim loại, cản đến 99.9% tia UV, không gây cản sóng GPS/4G và được bảo hành điện tử chính hãng 10 năm.'
            },
            {
                id: 4,
                cat: 'ky-thuat',
                catLabel: 'Kinh nghiệm lắp đặt',
                date: '28/11/2026',
                driveId: '1gHpjY5t6n2WyMBIHO5VSk-S3-QT46akc',
                title: 'Cách phân biệt da Nappa và da công nghiệp khi bọc ghế da ô tô',
                excerpt: 'Hướng dẫn chọn chất liệu bọc ghế da phù hợp ngân sách và bí quyết vệ sinh giúp bộ ghế luôn mềm mịn như mới.',
                content: 'Da Nappa mang lại cảm giác sờ mềm mượt, bề mặt lỗ chân lông mịn thoáng khí và độ đàn hồi cao, phù hợp khách hàng yêu cầu sự sang trọng. Da công nghiệp có độ bền cơ học tốt, chống thấm hiệu quả và giá thành hợp lý hơn. Tại Thịnh Phát, khách hàng được xem trực tiếp mẫu da và chọn kiểu may, màu chỉ theo phong thủy.'
            }
        ];

        /* ==================== RENDER THẺ SẢN PHẨM CHUẨN FLATSOME ==================== */
        function createProductCardHTML(p) {
            const discount = calcDiscountPercent(p.originalPrice, p.salePrice);
            return `
                <article class="product-card group">
                    <div class="product-img-wrap cursor-pointer" onclick="openProductModal(${p.id})">
                        ${discount > 0 ? `<div class="flatsome-sale-badge">-${discount}%</div>` : ''}
                        <img
                            src="${driveImgUrl(p.driveId, 600)}"
                            data-drive-id="${p.driveId}"
                            onerror="handleImgFallback(this, '${p.name.replace(/'/g, '')}')"
                            alt="${p.name}"
                            loading="lazy"
                        >
                    </div>
                    <div class="p-2.5 md:p-3 flex flex-col flex-1 justify-between gap-2">
                        <div>
                            <p class="text-[10px] sm:text-[11px] text-gray-400 uppercase tracking-tight mb-0.5 break-words">${p.subCategory}</p>
                            <h3 onclick="openProductModal(${p.id})" class="text-[12.5px] sm:text-[13px] md:text-[13.5px] font-medium text-brand-dark hover:text-brand-red leading-[1.38] cursor-pointer break-words">
                                ${p.name}
                            </h3>
                        </div>
                        <div class="space-y-2 pt-1">
                            <!-- Giá và giảm giá chuẩn Flatsome -->
                            <div class="flex flex-wrap items-baseline gap-x-1.5 gap-y-0.5">
                                <span class="text-[11px] sm:text-[12px] text-gray-400 line-through">${formatVND(p.originalPrice)}</span>
                                <span class="text-[13px] sm:text-[14px] font-bold text-brand-red">${formatVND(p.salePrice)}</span>
                            </div>
                            <button
                                type="button"
                                onclick="addToCart(${p.id})"
                                class="w-full py-1.5 px-2 rounded-md bg-gray-100 hover:bg-brand-red text-brand-dark hover:text-white text-[11px] sm:text-xs font-semibold transition flex items-center justify-center gap-1.5"
                            >
                                <i class="fa-solid fa-cart-plus text-[11px]"></i> Thêm vào giỏ
                            </button>
                        </div>
                    </div>
                </article>
            `;
        }

        function renderSectionProducts(category, subCategory, gridId) {
            const container = document.getElementById(gridId);
            if (!container) return;
            const list = PRODUCTS.filter(p => p.category === category && (!subCategory || p.subCategory === subCategory));
            container.innerHTML = list.map(createProductCardHTML).join('');
        }

        function initAllProductSections() {
            renderSectionProducts('man-hinh-am-thanh', null, 'grid-man-hinh');
            renderSectionProducts('camera-an-toan', null, 'grid-camera');
            renderSectionProducts('noi-that-tien-nghi', null, 'grid-noi-that');
            renderSectionProducts('do-den-ngoai-that', null, 'grid-do-den');
        }

        /* ==================== RENDER 10 ẢNH THI CÔNG THỰC TẾ ==================== */
        function renderRealGallery() {
            const grid = document.getElementById('realGalleryGrid');
            if (!grid) return;
            grid.innerHTML = REAL_GALLERY.map((item, idx) => `
                <div onclick="openLightbox(${idx})" class="group relative aspect-square rounded-lg overflow-hidden bg-gray-200 border border-gray-200 cursor-pointer shadow-sm">
                    <img
                        src="${driveImgUrl(item.id, 600)}"
                        data-drive-id="${item.id}"
                        onerror="handleImgFallback(this, 'Ảnh thực tế ${idx + 1}')"
                        alt="${item.caption}"
                        loading="lazy"
                        class="w-full h-full object-cover group-hover:scale-105 transition duration-300"
                    >
                    <div class="absolute inset-0 bg-black/0 group-hover:bg-black/25 transition flex items-center justify-center">
                        <i class="fa-solid fa-magnifying-glass-plus text-white opacity-0 group-hover:opacity-100 text-lg transition"></i>
                    </div>
                </div>
            `).join('');
        }

        function openLightbox(index) {
            const item = REAL_GALLERY[index];
            if (!item) return;
            const modal = document.getElementById('lightboxModal');
            const img = document.getElementById('lightboxImg');
            const cap = document.getElementById('lightboxCaption');
            img.dataset.driveId = item.id;
            img.dataset.fallbackStep = '0';
            img.src = driveImgUrl(item.id, 1400);
            img.onerror = function () { handleImgFallback(img, item.caption); };
            cap.textContent = item.caption;
            modal.classList.remove('hidden');
            modal.classList.add('flex');
        }

        function closeLightbox() {
            const modal = document.getElementById('lightboxModal');
            modal.classList.add('hidden');
            modal.classList.remove('flex');
        }

        /* ==================== RENDER BÀI VIẾT TRANG CHỦ ==================== */
        function renderArticles(cat = 'all') {
            const grid = document.getElementById('articlesGrid');
            if (!grid) return;
            const filtered = cat === 'all' ? ARTICLES : ARTICLES.filter(a => a.cat === cat);

            document.querySelectorAll('.article-tab').forEach(btn => {
                const isActive = (cat === 'all' && btn.textContent.includes('Tất cả')) ||
                                 (cat === 'tu-van' && btn.textContent.includes('Tư vấn')) ||
                                 (cat === 'ky-thuat' && btn.textContent.includes('Kinh nghiệm'));
                btn.className = isActive
                    ? 'article-tab whitespace-nowrap px-2.5 py-1 rounded bg-brand-red text-white font-semibold'
                    : 'article-tab whitespace-nowrap px-2.5 py-1 rounded bg-gray-100 text-gray-700 hover:bg-gray-200';
            });

            grid.innerHTML = filtered.map(a => `
                <article onclick="openArticleModal(${a.id})" class="bg-white rounded-lg border border-gray-200 overflow-hidden hover:shadow-md transition cursor-pointer flex flex-col">
                    <div class="aspect-[16/10] bg-gray-100 overflow-hidden">
                        <img
                            src="${driveImgUrl(a.driveId, 600)}"
                            data-drive-id="${a.driveId}"
                            onerror="handleImgFallback(this, 'Tin tức Thịnh Phát')"
                            alt="${a.title}"
                            loading="lazy"
                            class="w-full h-full object-cover hover:scale-105 transition duration-300"
                        >
                    </div>
                    <div class="p-3.5 flex flex-col flex-1 justify-between space-y-2">
                        <div>
                            <div class="flex items-center justify-between text-[11px] text-gray-400 mb-1">
                                <span class="text-brand-red font-semibold">${a.catLabel}</span>
                                <span>${a.date}</span>
                            </div>
                            <h3 class="text-[13.5px] font-bold text-brand-dark hover:text-brand-red leading-snug mb-1.5">
                                ${a.title}
                            </h3>
                            <p class="text-xs text-gray-600 leading-relaxed">${a.excerpt}</p>
                        </div>
                        <span class="text-xs font-semibold text-brand-red inline-flex items-center gap-1 pt-1">
                            Đọc tiếp <i class="fa-solid fa-angle-right text-[10px]"></i>
                        </span>
                    </div>
                </article>
            `).join('');
        }

        function openArticleModal(id) {
            const a = ARTICLES.find(item => item.id === id);
            if (!a) return;
            const content = document.getElementById('articleModalContent');
            content.innerHTML = `
                <div class="space-y-3.5">
                    <span class="inline-block text-xs font-semibold text-brand-red">${a.catLabel} • ${a.date}</span>
                    <h3 class="text-lg sm:text-xl font-extrabold text-brand-dark leading-snug">${a.title}</h3>
                    <div class="rounded-lg overflow-hidden aspect-[16/9] bg-gray-100">
                        <img src="${driveImgUrl(a.driveId, 900)}" data-drive-id="${a.driveId}" onerror="handleImgFallback(this, 'Thịnh Phát')" alt="${a.title}" class="w-full h-full object-cover">
                    </div>
                    <p class="text-sm text-gray-700 leading-relaxed">${a.content}</p>
                    <div class="p-3.5 rounded-lg bg-gray-50 border border-gray-200 text-xs text-gray-700">
                        Cần tư vấn trực tiếp cho dòng xe của bạn? Liên hệ <strong>Nội thất ô tô Thịnh Phát</strong> – 48 Phần Lăng 19, Thanh Khê, Đà Nẵng | Hotline/Zalo: <a href="tel:0934968859" class="text-brand-red font-bold">0934.968.859</a>.
                    </div>
                </div>
            `;
            const modal = document.getElementById('articleModal');
            modal.classList.remove('hidden');
            modal.classList.add('flex');
        }

        function closeArticleModal() {
            const modal = document.getElementById('articleModal');
            modal.classList.add('hidden');
            modal.classList.remove('flex');
        }

        /* ==================== TÌM KIẾM & LỌC DANH MỤC ==================== */
        function showFilteredList(title, list) {
            const section = document.getElementById('filterResultSection');
            const titleEl = document.getElementById('filterResultTitle');
            const grid = document.getElementById('filterResultGrid');

            titleEl.textContent = `${title} (${list.length} sản phẩm)`;
            if (list.length === 0) {
                grid.innerHTML = `<div class="col-span-full py-8 text-center text-sm text-gray-500">Không tìm thấy sản phẩm phù hợp. Vui lòng thử từ khóa khác hoặc gọi <strong>0934.968.859</strong> để được hỗ trợ.</div>`;
            } else {
                grid.innerHTML = list.map(createProductCardHTML).join('');
            }
            section.classList.remove('hidden');
            section.scrollIntoView({ behavior: 'smooth', block: 'start' });
        }

        function handleSearchSubmit(event) {
            event.preventDefault();
            const keyword = document.getElementById('searchInput').value.trim().toLowerCase();
            if (!keyword) {
                resetCategoryFilter();
                return;
            }
            const matches = PRODUCTS.filter(p =>
                p.name.toLowerCase().includes(keyword) ||
                p.subCategory.toLowerCase().includes(keyword) ||
                p.desc.toLowerCase().includes(keyword)
            );
            showFilteredList(`Kết quả tìm kiếm: "${keyword}"`, matches);
        }

        function filterByCategory(catSlug) {
            const section = document.getElementById('filterResultSection');
            section.classList.add('hidden');
            initAllProductSections();
        }

        function filterBySub(subName) {
            const matches = PRODUCTS.filter(p => p.subCategory === subName);
            showFilteredList(`Danh mục: ${subName}`, matches);
        }

        function resetCategoryFilter() {
            document.getElementById('searchInput').value = '';
            document.getElementById('filterResultSection').classList.add('hidden');
            initAllProductSections();
        }

        /* ==================== MODAL CHI TIẾT SẢN PHẨM ==================== */
        function openProductModal(productId) {
            const p = PRODUCTS.find(item => item.id === productId);
            if (!p) return;
            const discount = calcDiscountPercent(p.originalPrice, p.salePrice);
            const content = document.getElementById('productModalContent');
            content.innerHTML = `
                <div class="grid grid-cols-1 sm:grid-cols-2 gap-5 items-start">
                    <div class="relative rounded-lg overflow-hidden border border-gray-200 bg-gray-50 aspect-square">
                        ${discount > 0 ? `<div class="flatsome-sale-badge">-${discount}%</div>` : ''}
                        <img src="${driveImgUrl(p.driveId, 800)}" data-drive-id="${p.driveId}" onerror="handleImgFallback(this, '${p.name.replace(/'/g, '')}')" alt="${p.name}" class="w-full h-full object-cover">
                    </div>
                    <div class="space-y-3">
                        <p class="text-xs font-semibold text-gray-400 uppercase">${p.subCategory}</p>
                        <h3 class="text-base sm:text-lg font-bold text-brand-dark leading-snug">${p.name}</h3>
                        <div class="flex items-baseline gap-2.5 border-y border-gray-100 py-2.5">
                            <span class="text-sm text-gray-400 line-through">${formatVND(p.originalPrice)}</span>
                            <span class="text-xl font-extrabold text-brand-red">${formatVND(p.salePrice)}</span>
                        </div>
                        <p class="text-xs sm:text-sm text-gray-600 leading-relaxed">${p.desc}</p>
                        <div class="text-xs text-gray-700 space-y-1 bg-gray-50 p-3 rounded-lg">
                            <p><i class="fa-solid fa-shield-halved text-brand-red mr-1.5"></i><strong>Bảo hành:</strong> ${p.warranty}</p>
                            <p><i class="fa-solid fa-screwdriver-wrench text-brand-red mr-1.5"></i><strong>Lắp đặt:</strong> Hoàn thiện trực tiếp tại 48 Phần Lăng 19, Đà Nẵng</p>
                        </div>
                        <div class="flex flex-col sm:flex-row gap-2 pt-1">
                            <button type="button" onclick="addToCart(${p.id}); closeProductModal();" class="flex-1 py-2.5 px-4 rounded-lg bg-brand-red hover:bg-brand-redDark text-white text-xs sm:text-sm font-bold transition">
                                <i class="fa-solid fa-cart-plus mr-1.5"></i> Thêm vào giỏ
                            </button>
                            <a href="https://zalo.me/0934968859" target="_blank" rel="noopener" class="flex-1 py-2.5 px-4 rounded-lg bg-[#0068FF] hover:bg-blue-700 text-white text-xs sm:text-sm font-bold text-center transition">
                                Tư vấn Zalo
                            </a>
                        </div>
                    </div>
                </div>
            `;
            const modal = document.getElementById('productModal');
            modal.classList.remove('hidden');
            modal.classList.add('flex');
        }

        function closeProductModal() {
            const modal = document.getElementById('productModal');
            modal.classList.add('hidden');
            modal.classList.remove('flex');
        }

        /* ==================== GIỎ HÀNG TƯƠNG TÁC ==================== */
        let cart = [];

        function addToCart(productId) {
            const p = PRODUCTS.find(item => item.id === productId);
            if (!p) return;
            const existing = cart.find(item => item.id === productId);
            if (existing) {
                existing.qty += 1;
            } else {
                cart.push({ ...p, qty: 1 });
            }
            updateCartUI();
            showToast(`Đã thêm "${p.name}" vào giỏ hàng.`);
        }

        function updateCartQty(productId, delta) {
            const item = cart.find(c => c.id === productId);
            if (!item) return;
            item.qty += delta;
            if (item.qty <= 0) {
                cart = cart.filter(c => c.id !== productId);
            }
            updateCartUI();
        }

        function updateCartUI() {
            const countBadge = document.getElementById('cartCountBadge');
            const container = document.getElementById('cartItemsContainer');
            const totalEl = document.getElementById('cartTotalPrice');

            const totalQty = cart.reduce((sum, item) => sum + item.qty, 0);
            const totalPrice = cart.reduce((sum, item) => sum + item.salePrice * item.qty, 0);

            countBadge.textContent = totalQty;
            totalEl.textContent = formatVND(totalPrice);

            if (cart.length === 0) {
                container.innerHTML = `
                    <div class="py-12 text-center text-gray-400 space-y-2">
                        <i class="fa-solid fa-cart-shopping text-3xl"></i>
                        <p class="text-xs sm:text-sm">Giỏ hàng của bạn đang trống.</p>
                    </div>
                `;
                return;
            }

            container.innerHTML = cart.map(item => `
                <div class="flex gap-3 p-2.5 rounded-lg border border-gray-200 bg-white">
                    <img src="${driveImgUrl(item.driveId, 200)}" data-drive-id="${item.driveId}" onerror="handleImgFallback(this, 'SP')" alt="${item.name}" class="w-16 h-16 rounded object-cover border border-gray-100 shrink-0">
                    <div class="flex-1 min-w-0">
                        <p class="text-xs font-semibold text-brand-dark leading-snug break-words">${item.name}</p>
                        <p class="text-xs font-bold text-brand-red mt-1">${formatVND(item.salePrice)}</p>
                        <div class="flex items-center gap-2 mt-1.5">
                            <button type="button" onclick="updateCartQty(${item.id}, -1)" class="w-6 h-6 rounded border border-gray-300 text-xs font-bold hover:bg-gray-100">-</button>
                            <span class="text-xs font-semibold w-5 text-center">${item.qty}</span>
                            <button type="button" onclick="updateCartQty(${item.id}, 1)" class="w-6 h-6 rounded border border-gray-300 text-xs font-bold hover:bg-gray-100">+</button>
                        </div>
                    </div>
                </div>
            `).join('');
        }

        function toggleCartDrawer(open) {
            const overlay = document.getElementById('cartOverlay');
            const drawer = document.getElementById('cartDrawer');
            if (open) {
                overlay.classList.remove('hidden');
                drawer.classList.remove('translate-x-full');
            } else {
                overlay.classList.add('hidden');
                drawer.classList.add('translate-x-full');
            }
        }

        function checkoutFromCart() {
            if (cart.length === 0) {
                showToast('Vui lòng chọn ít nhất 1 sản phẩm trước khi gửi yêu cầu.');
                return;
            }
            const summary = cart.map(c => `${c.name} (x${c.qty})`).join(', ');
            document.getElementById('qNote').value = `Đặt mua / lắp đặt: ${summary}`;
            toggleCartDrawer(false);
            document.getElementById('bao-gia').scrollIntoView({ behavior: 'smooth' });
            showToast('Đã điền danh sách giỏ hàng vào form báo giá bên dưới!');
        }

        /* ==================== FORM BÁO GIÁ ==================== */
        function handleQuoteSubmit(event) {
            event.preventDefault();
            const name = document.getElementById('qName').value.trim();
            const phone = document.getElementById('qPhone').value.trim();
            if (!name || !phone) {
                showToast('Vui lòng nhập đầy đủ họ tên và số điện thoại.');
                return;
            }
            document.getElementById('quoteForm').reset();
            showToast(`Cảm ơn ${name}! Thịnh Phát đã nhận yêu cầu và sẽ liên hệ SĐT ${phone} trong ít phút.`);
        }

        /* ==================== SLIDER BANNER TỰ TRƯỢT 3 GIÂY ==================== */
        let currentSlideIndex = 0;
        let sliderTimer = null;

        function updateSlider() {
            const slides = document.querySelectorAll('.hero-slide');
            const dots = document.querySelectorAll('.hero-dot');
            slides.forEach((s, i) => {
                s.classList.toggle('active', i === currentSlideIndex);
            });
            dots.forEach((d, i) => {
                if (i === currentSlideIndex) {
                    d.classList.add('bg-brand-red', 'w-5', 'md:w-7');
                    d.classList.remove('bg-white/60', 'w-2', 'md:w-2.5');
                } else {
                    d.classList.remove('bg-brand-red', 'w-5', 'md:w-7');
                    d.classList.add('bg-white/60', 'w-2', 'md:w-2.5');
                }
            });
        }

        function nextSlide() {
            const total = document.querySelectorAll('.hero-slide').length;
            currentSlideIndex = (currentSlideIndex + 1) % total;
            updateSlider();
            restartSliderTimer();
        }

        function prevSlide() {
            const total = document.querySelectorAll('.hero-slide').length;
            currentSlideIndex = (currentSlideIndex - 1 + total) % total;
            updateSlider();
            restartSliderTimer();
        }

        function goToSlide(idx) {
            currentSlideIndex = idx;
            updateSlider();
            restartSliderTimer();
        }

        function restartSliderTimer() {
            if (sliderTimer) clearInterval(sliderTimer);
            // Tự động trượt mỗi 3 giây (3000ms)
            sliderTimer = setInterval(() => {
                const total = document.querySelectorAll('.hero-slide').length;
                currentSlideIndex = (currentSlideIndex + 1) % total;
                updateSlider();
            }, 3000);
        }

        /* ==================== MENU MOBILE & TOAST ==================== */
        function toggleMobileMenu(open) {
            const overlay = document.getElementById('mobileDrawerOverlay');
            const drawer = document.getElementById('mobileDrawer');
            if (open) {
                overlay.classList.remove('hidden');
                drawer.classList.remove('-translate-x-full');
            } else {
                overlay.classList.add('hidden');
                drawer.classList.add('-translate-x-full');
            }
        }

        function toggleSubmenu(id) {
            const el = document.getElementById(id);
            if (el) el.classList.toggle('hidden');
        }

        let toastTimeout = null;
        function showToast(msg) {
            const box = document.getElementById('toastBox');
            const text = document.getElementById('toastText');
            text.textContent = msg;
            box.classList.remove('hidden');
            if (toastTimeout) clearTimeout(toastTimeout);
            toastTimeout = setTimeout(() => {
                box.classList.add('hidden');
            }, 3600);
        }

        /* ==================== KHỞI TẠO KHI TẢI TRANG ==================== */
        document.addEventListener('DOMContentLoaded', function () {
            document.getElementById('mobileMenuBtn').addEventListener('click', () => toggleMobileMenu(true));
            initAllProductSections();
            renderRealGallery();
            renderArticles('all');
            updateCartUI();
            updateSlider();
            restartSliderTimer();

            // Tạm dừng slider khi di chuột trên máy tính
            const sliderEl = document.getElementById('heroSlider');
            sliderEl.addEventListener('mouseenter', () => { if (sliderTimer) clearInterval(sliderTimer); });
            sliderEl.addEventListener('mouseleave', restartSliderTimer);

            // Hỗ trợ vuốt ngang banner trên điện thoại
            let touchStartX = 0;
            sliderEl.addEventListener('touchstart', (e) => { touchStartX = e.changedTouches[0].screenX; }, { passive: true });
            sliderEl.addEventListener('touchend', (e) => {
                const diff = e.changedTouches[0].screenX - touchStartX;
                if (Math.abs(diff) > 40) {
                    if (diff < 0) nextSlide();
                    else prevSlide();
                }
            }, { passive: true });
        });
    </script>
</body>
</html>
