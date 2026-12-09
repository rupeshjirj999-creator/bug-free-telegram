```html
<!DOCTYPE html>
<html lang="hi" class="scroll-smooth">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>विधिकारक पंडित रूपेश जैन | पारंपरिक जैन धार्मिक अनुष्ठान - इंदौर</title>
    
    <!-- Tailwind CSS -->
    <script src="https://cdn.tailwindcss.com"></script>
    
    <!-- Google Fonts for Devanagari -->
    <link rel="preconnect" href="https://fonts.googleapis.com">
    <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
    <link href="https://fonts.googleapis.com/css2?family=Noto+Sans+Devanagari:wght@400;500;600;700&family=Noto+Serif+Devanagari:wght@600;700;800&display=swap" rel="stylesheet">
    
    <!-- Font Awesome Icons -->
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.5.1/css/all.min.css">

    <script>
        tailwind.config = {
            theme: {
                extend: {
                    fontFamily: {
                        sans: ['"Noto Sans Devanagari"', 'sans-serif'],
                        serif: ['"Noto Serif Devanagari"', 'serif'],
                    },
                    colors: {
                        jain: {
                            saffron: '#E65100',
                            kesariya: '#FF6F00',
                            maroon: '#6A1B1A',
                            deepMaroon: '#4A0E0E',
                            gold: '#D4AF37',
                            lightGold: '#F9E79F',
                            cream: '#FFFDF7',
                            warmBg: '#FDF6E9'
                        }
                    }
                }
            }
        }
    </script>
</head>
<body class="bg-jain-cream text-stone-800 font-sans antialiased selection:bg-jain-kesariya selection:text-white">

    <!-- Top Auspicious Navkar Mantra Banner -->
    <div class="bg-jain-deepMaroon text-jain-lightGold text-center py-2 px-3 text-xs sm:text-sm font-medium border-b border-jain-gold/40">
        <div class="max-w-5xl mx-auto flex flex-col sm:flex-row items-center justify-between gap-1">
            <span class="tracking-wide font-serif">॥ ॐ ह्रीं श्रीं क्लीं ऐं अर्हं नमः ॥</span>
            <span class="text-amber-200/90 text-xs">णमो अरिहंताणं • णमो सिद्धाणं • णमो आइरियाणं</span>
        </div>
    </div>

    <!-- Navigation Bar -->
    <header class="sticky top-0 z-40 bg-white/95 backdrop-blur-md shadow-sm border-b border-amber-200/70">
        <div class="max-w-5xl mx-auto px-4 py-3 flex items-center justify-between">
            <a href="#" class="flex items-center gap-2.5">
                <!-- Traditional Jain Swastika / Hand Ahimsa Emblem SVG -->
                <div class="w-10 h-10 rounded-full bg-gradient-to-br from-jain-kesariya to-jain-maroon flex items-center justify-center text-white shadow-md shrink-0 border border-jain-gold">
                    <svg class="w-6 h-6" viewBox="0 0 100 100" fill="none" stroke="currentColor" stroke-width="7" stroke-linecap="round">
                        <!-- Auspicious Swastika -->
                        <path d="M50 20 V80 M20 50 H80 M50 20 H75 M80 50 V75 M50 80 H25 M20 50 V25"/>
                        <circle cx="35" cy="35" r="3" fill="currentColor" stroke="none"/>
                        <circle cx="65" cy="35" r="3" fill="currentColor" stroke="none"/>
                        <circle cx="35" cy="65" r="3" fill="currentColor" stroke="none"/>
                        <circle cx="65" cy="65" r="3" fill="currentColor" stroke="none"/>
                    </svg>
                </div>
                <div>
                    <span class="block font-serif font-bold text-jain-maroon text-base sm:text-lg leading-tight">पंडित रूपेश जैन</span>
                    <span class="block text-[11px] sm:text-xs text-jain-saffron font-medium">विधिकारक • इंदौर (म.प्र.)</span>
                </div>
            </a>

            <div class="flex items-center gap-2">
                <a href="#booking" class="bg-jain-saffron hover:bg-jain-maroon text-white text-xs sm:text-sm font-semibold px-3.5 py-2 rounded-full shadow-sm transition-all flex items-center gap-1.5">
                    <i class="fa-regular fa-calendar-check"></i>
                    <span>बुकिंग करें</span>
                </a>
                <button onclick="openSettingsModal()" title="संपर्क नंबर सेट करें" class="p-2 text-stone-600 hover:text-jain-maroon hover:bg-amber-100 rounded-full transition-colors">
                    <i class="fa-solid fa-gear text-base"></i>
                </button>
            </div>
        </div>
    </header>

    <!-- Hero Section -->
    <section class="relative overflow-hidden bg-gradient-to-b from-jain-warmBg via-amber-50/70 to-jain-cream pt-8 pb-12 sm:py-16 border-b border-amber-200/60">
        <!-- Decorative Subtle Background Motif -->
        <div class="max-w-4xl mx-auto px-4 text-center relative z-10">
            
            <!-- Jain Flag Color Strip -->
            <div class="inline-flex rounded-full overflow-hidden shadow-sm border border-amber-300 mb-5">
                <span class="w-6 h-2 bg-red-600"></span>
                <span class="w-6 h-2 bg-yellow-400"></span>
                <span class="w-6 h-2 bg-white"></span>
                <span class="w-6 h-2 bg-green-600"></span>
                <span class="w-6 h-2 bg-blue-800"></span>
            </div>

            <div class="inline-block bg-amber-100/90 text-jain-maroon border border-amber-300/80 px-4 py-1 rounded-full text-xs sm:text-sm font-semibold mb-4 shadow-2xs">
                <i class="fa-solid fa-om text-jain-saffron mr-1"></i> आगम सम्मत एवं शास्त्रोक्त विधि-विधान
            </div>

            <h1 class="font-serif text-3xl sm:text-5xl font-extrabold text-jain-maroon tracking-tight mb-3 leading-snug">
                विधिकारक पंडित रूपेश जैन
            </h1>

            <p class="text-base sm:text-xl text-stone-700 font-medium max-w-2xl mx-auto mb-2">
                पारंपरिक जैन वैदिक एवं आगम विधि-विधान विशेषज्ञ
            </p>
            <p class="text-sm sm:text-base text-jain-saffron font-semibold mb-7 flex items-center justify-center gap-1.5">
                <i class="fa-solid fa-location-dot"></i> इंदौर, उज्जैन, रतलाम एवं संपूर्ण मालवा क्षेत्र
            </p>

            <!-- Primary CTA Buttons -->
            <div class="flex flex-col sm:flex-row items-center justify-center gap-3.5 max-w-md sm:max-w-xl mx-auto">
                <a id="heroCallBtn" href="tel:+919826000000" class="w-full sm:w-auto flex-1 bg-gradient-to-r from-jain-maroon to-jain-deepMaroon hover:from-jain-deepMaroon hover:to-black text-white font-semibold py-3.5 px-6 rounded-2xl shadow-md hover:shadow-lg transition-all flex items-center justify-center gap-2.5 text-base">
                    <i class="fa-solid fa-phone-volume text-jain-lightGold"></i>
                    <span>सीधे कॉल करें</span>
                </a>

                <a id="heroWaBtn" href="https://wa.me/919826000000?text=%E0%A4%9C%E0%A4%AF%20%E0%A4%9C%E0%A4%BF%E0%A4%A8%E0%A5%87%E0%A4%82%E0%A4%A6%E0%A5%8D%E0%A4%B0%20%E0%A4%AA%E0%A4%82%E0%A4%A1%E0%A4%BF%E0%A4%A4%20%E0%A4%9C%E0%A5%80%2C%20%E0%A4%AE%E0%A5%81%E0%A4%9D%E0%A5%87%20%E0%A4%A7%E0%A4%BE%E0%A4%B0%E0%A5%8D%E0%A4%AE%E0%A4%BF%E0%A4%95%20%E0%A4%85%E0%A4%A8%E0%A5%81%E0%A4%B7%E0%A5%8D%E0%A4%A0%E0%A4%BE%E0%A4%A8%20%E0%A4%95%E0%A5%87%20%E0%A4%B2%E0%A4%BF%E0%A4%8F%20%E0%A4%B8%E0%A4%82%E0%A4%AA%E0%A4%B0%E0%A5%8D%E0%A4%95%20%E0%A4%95%E0%A4%B0%E0%A4%A8%E0%A4%BE%20%E0%A4%B9%E0%A5%88%E0%A5%A4" target="_blank" rel="noopener noreferrer" class="w-full sm:w-auto flex-1 bg-gradient-to-r from-emerald-600 to-green-700 hover:from-emerald-700 hover:to-green-800 text-white font-semibold py-3.5 px-6 rounded-2xl shadow-md hover:shadow-lg transition-all flex items-center justify-center gap-2.5 text-base">
                    <i class="fa-brands fa-whatsapp text-xl"></i>
                    <span>WhatsApp पर बुकिंग करें</span>
                </a>
            </div>

            <!-- Phone Display Pill with Quick Edit -->
            <div class="mt-5 inline-flex items-center gap-2 bg-white px-4 py-1.5 rounded-full border border-amber-200 text-xs sm:text-sm text-stone-700 shadow-2xs">
                <span class="text-stone-500">संपर्क सूत्र:</span>
                <strong id="displayPhoneText" class="text-jain-maroon font-bold tracking-wide">+91 98260-00000</strong>
                <button onclick="openSettingsModal()" class="text-jain-saffron hover:underline font-medium ml-1 text-xs">
                    (नंबर बदलें)
                </button>
            </div>
        </div>
    </section>

    <!-- About / परिचय Section -->
    <section id="about" class="py-10 sm:py-14 px-4 max-w-5xl mx-auto">
        <div class="bg-white rounded-3xl p-6 sm:p-9 shadow-sm border border-amber-200/80 relative overflow-hidden">
            <div class="flex flex-col md:flex-row items-center gap-6 sm:gap-8">
                <!-- Traditional Emblem Badge -->
                <div class="w-24 h-24 sm:w-32 sm:h-32 rounded-3xl bg-gradient-to-br from-amber-100 to-orange-100 border-2 border-jain-gold flex flex-col items-center justify-center shrink-0 text-jain-maroon shadow-inner p-3 text-center">
                    <span class="font-serif text-3xl sm:text-4xl font-bold text-jain-saffron leading-none mb-1">ॐ</span>
                    <span class="text-[11px] sm:text-xs font-bold text-jain-maroon">जय जिनेन्द्र</span>
                    <span class="text-[10px] text-stone-600 mt-0.5">शुद्ध आगम विधि</span>
                </div>

                <div>
                    <div class="flex items-center gap-2 mb-2">
                        <span class="h-1 w-8 bg-jain-saffron rounded-full"></span>
                        <span class="text-xs font-bold uppercase tracking-wider text-jain-saffron">परिचय एवं विशेषताएं</span>
                    </div>
                    <h2 class="font-serif text-2xl sm:text-3xl font-bold text-jain-maroon mb-3">
                        शुद्धता, भक्ति और शास्त्रोक्त विधान का संगम
                    </h2>
                    <p class="text-stone-700 text-sm sm:text-base leading-relaxed mb-4">
                        <strong>विधिकारक पंडित रूपेश जैन</strong> इंदौर एवं संपूर्ण मालवा क्षेत्र में पारंपरिक जैन आगम एवं शास्त्रोक्त रीति-रिवाजों के अनुसार समस्त मांगलिक व धार्मिक अनुष्ठान संपन्न कराते हैं। प्रत्येक मंत्रोच्चार एवं क्रिया का सरल हिंदी भावार्थ यजमान एवं परिवार को समझाया जाता है, जिससे संपूर्ण परिवार भक्तिभाव से अनुष्ठान का लाभ ले सके।
                    </p>
                    <div class="grid grid-cols-2 sm:grid-cols-3 gap-2.5 text-xs sm:text-sm font-medium text-stone-700">
                        <div class="flex items-center gap-2 bg-jain-warmBg px-3 py-2 rounded-xl border border-amber-200/60">
                            <i class="fa-solid fa-check-circle text-jain-saffron"></i>
                            <span>स्पष्ट मंत्रोच्चार व अर्थ</span>
                        </div>
                        <div class="flex items-center gap-2 bg-jain-warmBg px-3 py-2 rounded-xl border border-amber-200/60">
                            <i class="fa-solid fa-check-circle text-jain-saffron"></i>
                            <span>संपूर्ण पूजा सामग्री मार्गदर्शन</span>
                        </div>
                        <div class="flex items-center gap-2 bg-jain-warmBg px-3 py-2 rounded-xl border border-amber-200/60 col-span-2 sm:col-span-1">
                            <i class="fa-solid fa-check-circle text-jain-saffron"></i>
                            <span>इंदौर व बाहर भी उपलब्ध</span>
                        </div>
                    </div>
                </div>
            </div>
        </div>
    </section>

    <!-- Major Services / प्रमुख धार्मिक अनुष्ठान एवं सेवाएं -->
    <section id="services" class="py-8 sm:py-12 px-4 max-w-5xl mx-auto">
        <div class="text-center mb-8 sm:mb-10">
            <span class="text-xs font-bold tracking-wider text-jain-saffron bg-amber-100 px-3 py-1 rounded-full">धार्मिक सेवाएं</span>
            <h2 class="font-serif text-2xl sm:text-3xl font-bold text-jain-maroon mt-2.5 mb-2">
                प्रमुख धार्मिक अनुष्ठान एवं संस्कार
            </h2>
            <p class="text-stone-600 text-sm sm:text-base max-w-xl mx-auto">
                किसी भी मांगलिक कार्य या विधान की बुकिंग के लिए नीचे दिए गए कार्ड पर क्लिक करें।
            </p>
        </div>

        <div class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-3 gap-4 sm:gap-6">
            
            <!-- Service 1 -->
            <div class="bg-white rounded-2xl p-5 sm:p-6 shadow-sm hover:shadow-md transition-all border border-amber-200/80 flex flex-col justify-between group">
                <div>
                    <div class="w-12 h-12 rounded-2xl bg-red-50 text-jain-maroon flex items-center justify-center text-xl mb-4 border border-red-200 group-hover:bg-jain-maroon group-hover:text-white transition-colors">
                        <i class="fa-solid fa-rings-wedding"></i>
                        <span class="font-serif font-bold text-lg">वि</span>
                    </div>
                    <h3 class="font-serif text-lg sm:text-xl font-bold text-jain-maroon mb-2">
                        जैन विवाह संस्कार
                    </h3>
                    <p class="text-stone-600 text-sm leading-relaxed mb-4">
                        सगाई, लग्न लेखन, हल्दी-मेहंदी पूजन, सातों वादे (सप्तपदी) एवं वैदिक जैन पाणिग्रहण संस्कार संपूर्ण विधि-विधान और हिंदी भावार्थ सहित।
                    </p>
                </div>
                <button onclick="selectServiceForBooking('जैन विवाह संस्कार')" class="w-full py-2.5 px-4 rounded-xl bg-jain-warmBg hover:bg-jain-saffron text-jain-maroon hover:text-white font-semibold text-sm transition-colors flex items-center justify-center gap-2 border border-amber-200">
                    <span>इस अनुष्ठान हेतु पूछें</span>
                    <i class="fa-solid fa-arrow-right text-xs"></i>
                </button>
            </div>

            <!-- Service 2 -->
            <div class="bg-white rounded-2xl p-5 sm:p-6 shadow-sm hover:shadow-md transition-all border border-amber-200/80 flex flex-col justify-between group">
                <div>
                    <div class="w-12 h-12 rounded-2xl bg-amber-50 text-jain-saffron flex items-center justify-center text-xl mb-4 border border-amber-200 group-hover:bg-jain-saffron group-hover:text-white transition-colors">
                        <i class="fa-solid fa-house-chimney"></i>
                    </div>
                    <h3 class="font-serif text-lg sm:text-xl font-bold text-jain-maroon mb-2">
                        गृह प्रवेश एवं वास्तु शांति
                    </h3>
                    <p class="text-stone-600 text-sm leading-relaxed mb-4">
                        नवीन भवन, फ्लैट या बंगले में प्रवेश से पूर्व वास्तु दोष निवारण, नवग्रह शांति विधान, रत्नत्रय पूजन एवं मंगल कलश प्रवेश।
                    </p>
                </div>
                <button onclick="selectServiceForBooking('गृह प्रवेश एवं वास्तु शांति')" class="w-full py-2.5 px-4 rounded-xl bg-jain-warmBg hover:bg-jain-saffron text-jain-maroon hover:text-white font-semibold text-sm transition-colors flex items-center justify-center gap-2 border border-amber-200">
                    <span>इस अनुष्ठान हेतु पूछें</span>
                    <i class="fa-solid fa-arrow-right text-xs"></i>
                </button>
            </div>

            <!-- Service 3 -->
            <div class="bg-white rounded-2xl p-5 sm:p-6 shadow-sm hover:shadow-md transition-all border border-amber-200/80 flex flex-col justify-between group">
                <div>
                    <div class="w-12 h-12 rounded-2xl bg-orange-50 text-orange-600 flex items-center justify-center text-xl mb-4 border border-orange-200 group-hover:bg-orange-600 group-hover:text-white transition-colors">
                        <i class="fa-solid fa-dharmachakra"></i>
                    </div>
                    <h3 class="font-serif text-lg sm:text-xl font-bold text-jain-maroon mb-2">
                        अभिषेक, शांतिधारा एवं विधान
                    </h3>
                    <p class="text-stone-600 text-sm leading-relaxed mb-4">
                        श्री सिद्धचक्र महामंडल विधान, भक्तामर विधान, शांतिनाथ विधान, रत्नत्रय विधान, पंचकल्याणक प्रतिष्ठा एवं विशेष अभिषेक-शांतिधारा।
                    </p>
                </div>
                <button onclick="selectServiceForBooking('अभिषेक, शांतिधारा एवं विधान')" class="w-full py-2.5 px-4 rounded-xl bg-jain-warmBg hover:bg-jain-saffron text-jain-maroon hover:text-white font-semibold text-sm transition-colors flex items-center justify-center gap-2 border border-amber-200">
                    <span>इस अनुष्ठान हेतु पूछें</span>
                    <i class="fa-solid fa-arrow-right text-xs"></i>
                </button>
            </div>

            <!-- Service 4 -->
            <div class="bg-white rounded-2xl p-5 sm:p-6 shadow-sm hover:shadow-md transition-all border border-amber-200/80 flex flex-col justify-between group">
                <div>
                    <div class="w-12 h-12 rounded-2xl bg-yellow-50 text-amber-700 flex items-center justify-center text-xl mb-4 border border-amber-200 group-hover:bg-amber-600 group-hover:text-white transition-colors">
                        <i class="fa-solid fa-gopuram"></i>
                    </div>
                    <h3 class="font-serif text-lg sm:text-xl font-bold text-jain-maroon mb-2">
                        मंगल कलश स्थापना एवं भूमि पूजन
                    </h3>
                    <p class="text-stone-600 text-sm leading-relaxed mb-4">
                        नवीन निर्माण कार्य शुभारंभ हेतु शिलान्यास, भूमि पूजन, ध्वजारोहण एवं मंगल कलश स्थापना आगम पद्धति से।
                    </p>
                </div>
                <button onclick="selectServiceForBooking('मंगल कलश स्थापना एवं भूमि पूजन')" class="w-full py-2.5 px-4 rounded-xl bg-jain-warmBg hover:bg-jain-saffron text-jain-maroon hover:text-white font-semibold text-sm transition-colors flex items-center justify-center gap-2 border border-amber-200">
                    <span>इस अनुष्ठान हेतु पूछें</span>
                    <i class="fa-solid fa-arrow-right text-xs"></i>
                </button>
            </div>

            <!-- Service 5 -->
            <div class="bg-white rounded-2xl p-5 sm:p-6 shadow-sm hover:shadow-md transition-all border border-amber-200/80 flex flex-col justify-between group">
                <div>
                    <div class="w-12 h-12 rounded-2xl bg-emerald-50 text-emerald-700 flex items-center justify-center text-xl mb-4 border border-emerald-200 group-hover:bg-emerald-700 group-hover:text-white transition-colors">
                        <i class="fa-solid fa-store"></i>
                    </div>
                    <h3 class="font-serif text-lg sm:text-xl font-bold text-jain-maroon mb-2">
                        नवीन प्रतिष्ठान / व्यापार मुहूर्त पूजा
                    </h3>
                    <p class="text-stone-600 text-sm leading-relaxed mb-4">
                        दुकान, ऑफिस, फैक्ट्री या शोरूम के उद्घाटन अवसर पर बही-खाता पूजन, महालक्ष्मी-सरस्वती पूजन एवं सर्वारिष्ट शांति पाठ।
                    </p>
                </div>
                <button onclick="selectServiceForBooking('नवीन प्रतिष्ठान / व्यापार मुहूर्त पूजा')" class="w-full py-2.5 px-4 rounded-xl bg-jain-warmBg hover:bg-jain-saffron text-jain-maroon hover:text-white font-semibold text-sm transition-colors flex items-center justify-center gap-2 border border-amber-200">
                    <span>इस अनुष्ठान हेतु पूछें</span>
                    <i class="fa-solid fa-arrow-right text-xs"></i>
                </button>
            </div>

            <!-- Service 6 -->
            <div class="bg-white rounded-2xl p-5 sm:p-6 shadow-sm hover:shadow-md transition-all border border-amber-200/80 flex flex-col justify-between group">
                <div>
                    <div class="w-12 h-12 rounded-2xl bg-purple-50 text-purple-800 flex items-center justify-center text-xl mb-4 border border-purple-200 group-hover:bg-purple-800 group-hover:text-white transition-colors">
                        <i class="fa-solid fa-hands-praying"></i>
                    </div>
                    <h3 class="font-serif text-lg sm:text-xl font-bold text-jain-maroon mb-2">
                        जन्म संस्कार, नामकरण एवं शांति पाठ
                    </h3>
                    <p class="text-stone-600 text-sm leading-relaxed mb-4">
                        नवजात शिशु के नामकरण संस्कार, अन्नप्राशन, जन्मदिन पर विशेष शांति विधान, वाहन पूजन एवं पारिवारिक सुख-समृद्धि हेतु शांति पाठ।
                    </p>
                </div>
                <button onclick="selectServiceForBooking('जन्म संस्कार, नामकरण एवं शांति पाठ')" class="w-full py-2.5 px-4 rounded-xl bg-jain-warmBg hover:bg-jain-saffron text-jain-maroon hover:text-white font-semibold text-sm transition-colors flex items-center justify-center gap-2 border border-amber-200">
                    <span>इस अनुष्ठान हेतु पूछें</span>
                    <i class="fa-solid fa-arrow-right text-xs"></i>
                </button>
            </div>

        </div>
    </section>

    <!-- Interactive Booking Section -->
    <section id="booking" class="py-10 sm:py-16 px-4 max-w-3xl mx-auto">
        <div class="bg-white rounded-3xl shadow-md border-2 border-jain-gold/60 overflow-hidden">
            <!-- Form Header -->
            <div class="bg-gradient-to-r from-jain-maroon to-jain-deepMaroon px-6 py-6 text-center text-white">
                <span class="text-jain-lightGold text-xs font-semibold tracking-wider uppercase block mb-1">ऑनलाइन अनुरोध</span>
                <h2 class="font-serif text-2xl sm:text-3xl font-bold">तिथि एवं अनुष्ठान बुकिंग फॉर्म</h2>
                <p class="text-amber-100/90 text-xs sm:text-sm mt-1">
                    विवरण भरें और सीधे WhatsApp पर पंडित जी को भेजें
                </p>
            </div>

            <!-- Form Body -->
            <form id="bookingForm" onsubmit="handleBookingSubmit(event)" class="p-6 sm:p-8 space-y-5">
                <div class="grid grid-cols-1 sm:grid-cols-2 gap-5">
                    <!-- Client Name -->
                    <div>
                        <label for="clientName" class="block text-sm font-semibold text-stone-700 mb-1.5">
                            यजमान का नाम <span class="text-red-600">*</span>
                        </label>
                        <input type="text" id="clientName" required placeholder="उदा. राजेश कुमार जैन"
                            class="w-full px-4 py-3 rounded-xl border border-stone-300 focus:border-jain-saffron focus:ring-2 focus:ring-jain-saffron/20 outline-none transition-all text-sm sm:text-base bg-jain-cream/40">
                    </div>

                    <!-- Phone Number -->
                    <div>
                        <label for="clientPhone" class="block text-sm font-semibold text-stone-700 mb-1.5">
                            मोबाइल नंबर <span class="text-red-600">*</span>
                        </label>
                        <input type="tel" id="clientPhone" required placeholder="10 अंकों का मोबाइल नंबर" pattern="[0-9+\s-]{10,15}"
                            class="w-full px-4 py-3 rounded-xl border border-stone-300 focus:border-jain-saffron focus:ring-2 focus:ring-jain-saffron/20 outline-none transition-all text-sm sm:text-base bg-jain-cream/40">
                    </div>
                </div>

                <div class="grid grid-cols-1 sm:grid-cols-2 gap-5">
                    <!-- Ritual Type -->
                    <div>
                        <label for="ritualType" class="block text-sm font-semibold text-stone-700 mb-1.5">
                            अनुष्ठान का प्रकार <span class="text-red-600">*</span>
                        </label>
                        <select id="ritualType" required
                            class="w-full px-4 py-3 rounded-xl border border-stone-300 focus:border-jain-saffron focus:ring-2 focus:ring-jain-saffron/20 outline-none transition-all text-sm sm:text-base bg-jain-cream/40">
                            <option value="जैन विवाह संस्कार">जैन विवाह संस्कार</option>
                            <option value="गृह प्रवेश एवं वास्तु शांति">गृह प्रवेश एवं वास्तु शांति</option>
                            <option value="अभिषेक, शांतिधारा एवं विधान">अभिषेक, शांतिधारा एवं विधान</option>
                            <option value="मंगल कलश स्थापना एवं भूमि पूजन">मंगल कलश स्थापना एवं भूमि पूजन</option>
                            <option value="नवीन प्रतिष्ठान / व्यापार मुहूर्त पूजा">नवीन प्रतिष्ठान / व्यापार मुहूर्त पूजा</option>
                            <option value="जन्म संस्कार, नामकरण एवं शांति पाठ">जन्म संस्कार, नामकरण एवं शांति पाठ</option>
                            <option value="अन्य धार्मिक अनुष्ठान / मुहूर्त विचार">अन्य धार्मिक अनुष्ठान / मुहूर्त विचार</option>
                        </select>
                    </div>

                    <!-- Preferred Date -->
                    <div>
                        <label for="eventDate" class="block text-sm font-semibold text-stone-700 mb-1.5">
                            संभावित तिथि <span class="text-red-600">*</span>
                        </label>
                        <input type="date" id="eventDate" required
                            class="w-full px-4 py-3 rounded-xl border border-stone-300 focus:border-jain-saffron focus:ring-2 focus:ring-jain-saffron/20 outline-none transition-all text-sm sm:text-base bg-jain-cream/40">
                    </div>
                </div>

                <!-- City / Location -->
                <div>
                    <label for="eventLocation" class="block text-sm font-semibold text-stone-700 mb-1.5">
                        स्थान / शहर <span class="text-red-600">*</span>
                    </label>
                    <input type="text" id="eventLocation" required value="इंदौर, मध्य प्रदेश" placeholder="शहर या कॉलोनी का नाम"
                        class="w-full px-4 py-3 rounded-xl border border-stone-300 focus:border-jain-saffron focus:ring-2 focus:ring-jain-saffron/20 outline-none transition-all text-sm sm:text-base bg-jain-cream/40">
                </div>

                <!-- Additional Notes -->
                <div>
                    <label for="eventNotes" class="block text-sm font-semibold text-stone-700 mb-1.5">
                        विशेष विवरण (वैकल्पिक)
                    </label>
                    <textarea id="eventNotes" rows="3" placeholder="मुहूर्त समय, पूजा सामग्री या कोई अन्य विशेष जानकारी लिखें..."
                        class="w-full px-4 py-3 rounded-xl border border-stone-300 focus:border-jain-saffron focus:ring-2 focus:ring-jain-saffron/20 outline-none transition-all text-sm sm:text-base bg-jain-cream/40"></textarea>
                </div>

                <button type="submit"
                    class="w-full bg-gradient-to-r from-jain-saffron to-jain-maroon hover:from-jain-maroon hover:to-jain-deepMaroon text-white font-bold py-4 px-6 rounded-2xl shadow-md hover:shadow-lg transition-all flex items-center justify-center gap-2.5 text-base sm:text-lg">
                    <i class="fa-brands fa-whatsapp text-2xl"></i>
                    <span>बुकिंग संदेश तैयार करें</span>
                </button>
            </form>
        </div>
    </section>

    <!-- Footer -->
    <footer class="bg-jain-deepMaroon text-amber-100 pt-10 pb-8 px-4 border-t-4 border-jain-gold">
        <div class="max-w-5xl mx-auto text-center">
            <p class="font-serif text-lg sm:text-xl text-jain-lightGold font-bold mb-2">
                ॥ मंगलम् भगवान वीरो, मंगलम् गौतमो गणी ।<br class="sm:hidden"> मंगलम् कुन्दकुन्दार्यो, जैन धर्मोऽस्तु मंगलम् ॥
            </p>
            <div class="w-24 h-0.5 bg-jain-gold/40 mx-auto my-5"></div>
            
            <h3 class="font-serif text-xl font-bold text-white mb-1">विधिकारक पंडित रूपेश जैन</h3>
            <p class="text-sm text-amber-200/90 mb-3">
                <i class="fa-solid fa-location-dot text-jain-gold mr-1"></i> इंदौर, मध्य प्रदेश (452001)
            </p>
            
            <div class="flex flex-wrap items-center justify-center gap-4 text-sm mb-6">
                <a id="footerCallLink" href="tel:+919826000000" class="hover:text-white flex items-center gap-1.5 bg-white/10 px-4 py-2 rounded-full">
                    <i class="fa-solid fa-phone text-jain-gold"></i>
                    <span id="footerPhoneText">+91 98260-00000</span>
                </a>
                <button onclick="openSettingsModal()" class="text-xs text-jain-lightGold underline hover:text-white">
                    मोबाइल नंबर अपडेट करें
                </button>
            </div>

            <p class="text-xs text-amber-200/60">
                © <span id="currentYear"></span> विधिकारक पंडित रूपेश जैन • सर्वाधिकार सुरक्षित
            </p>
        </div>
    </footer>

    <!-- Booking Preview & WhatsApp Send Modal -->
    <div id="bookingModal" class="fixed inset-0 z-50 hidden bg-black/60 backdrop-blur-xs flex items-center justify-center p-4">
        <div class="bg-white rounded-3xl max-w-md w-full overflow-hidden shadow-2xl border border-amber-300 animate-fade-in">
            <div class="bg-jain-maroon text-white px-5 py-4 flex items-center justify-between">
                <h3 class="font-serif font-bold text-lg flex items-center gap-2">
                    <i class="fa-solid fa-check-circle text-jain-lightGold"></i>
                    <span>बुकिंग संदेश तैयार है</span>
                </h3>
                <button onclick="closeBookingModal()" class="text-white/80 hover:text-white p-1">
                    <i class="fa-solid fa-xmark text-xl"></i>
                </button>
            </div>

            <div class="p-5 sm:p-6">
                <p class="text-xs sm:text-sm text-stone-600 mb-3">
                    नीचे दिए गए विवरण की जांच करें और <strong>"WhatsApp पर भेजें"</strong> बटन दबाएं:
                </p>

                <!-- Formatted Message Box -->
                <div class="bg-jain-warmBg border border-amber-300 rounded-2xl p-4 mb-5">
                    <pre id="generatedMessagePreview" class="whitespace-pre-wrap font-sans text-xs sm:text-sm text-stone-800 leading-relaxed"></pre>
                </div>

                <div class="space-y-2.5">
                    <a id="modalWhatsappLink" href="#" target="_blank" rel="noopener noreferrer"
                        class="w-full bg-emerald-600 hover:bg-emerald-700 text-white font-bold py-3.5 px-5 rounded-xl shadow-md transition-all flex items-center justify-center gap-2 text-base">
                        <i class="fa-brands fa-whatsapp text-xl"></i>
                        <span>WhatsApp पर भेजें</span>
                    </a>

                    <button onclick="copyBookingMessage()" id="copyMsgBtn"
                        class="w-full bg-stone-100 hover:bg-stone-200 text-stone-800 font-semibold py-3 px-5 rounded-xl transition-all flex items-center justify-center gap-2 text-sm">
                        <i class="fa-regular fa-copy"></i>
                        <span>संदेश कॉपी करें</span>
                    </button>
                </div>
            </div>
        </div>
    </div>

    <!-- Settings Modal to Customize Pandit Ji's Contact Number -->
    <div id="settingsModal" class="fixed inset-0 z-50 hidden bg-black/60 backdrop-blur-xs flex items-center justify-center p-4">
        <div class="bg-white rounded-3xl max-w-md w-full overflow-hidden shadow-2xl border border-amber-300">
            <div class="bg-jain-deepMaroon text-white px-5 py-4 flex items-center justify-between">
                <h3 class="font-serif font-bold text-lg flex items-center gap-2">
                    <i class="fa-solid fa-gear text-jain-lightGold"></i>
                    <span>पंडित जी का संपर्क नंबर सेट करें</span>
                </h3>
                <button onclick="closeSettingsModal()" class="text-white/80 hover:text-white p-1">
                    <i class="fa-solid fa-xmark text-xl"></i>
                </button>
            </div>

            <div class="p-5 sm:p-6 space-y-4">
                <p class="text-xs sm:text-sm text-stone-600">
                    यहाँ अपना 10 अंकों का मोबाइल / WhatsApp नंबर दर्ज करें। सभी कॉल और WhatsApp बुकिंग बटन तुरंत आपके नंबर पर सेट हो जाएंगे।
                </p>

                <div>
                    <label for="panditPhoneInput" class="block text-sm font-semibold text-stone-700 mb-1.5">
                        मोबाइल / WhatsApp नंबर (10 अंक)
                    </label>
                    <div class="flex items-center border border-stone-300 rounded-xl overflow-hidden focus-within:border-jain-saffron focus-within:ring-2 focus-within:ring-jain-saffron/20">
                        <span class="bg-stone-100 px-3.5 py-3 text-stone-600 font-semibold text-sm border-r border-stone-300">+91</span>
                        <input type="tel" id="panditPhoneInput" maxlength="10" placeholder="98260XXXXX"
                            class="w-full px-3.5 py-3 outline-none text-base font-medium">
                    </div>
                    <p id="phoneErrorMsg" class="text-red-600 text-xs mt-1.5 hidden">कृपया सही 10 अंकों का मोबाइल नंबर दर्ज करें।</p>
                </div>

                <div class="flex gap-2.5 pt-2">
                    <button onclick="closeSettingsModal()" class="flex-1 py-3 px-4 rounded-xl bg-stone-100 hover:bg-stone-200 text-stone-700 font-semibold text-sm">
                        रद्द करें
                    </button>
                    <button onclick="savePanditPhone()" class="flex-1 py-3 px-4 rounded-xl bg-jain-saffron hover:bg-jain-maroon text-white font-bold text-sm shadow-sm">
                        नंबर सेव करें
                    </button>
                </div>
            </div>
        </div>
    </div>

    <!-- JavaScript Logic -->
    <script>
        // Default fallback number (can be customized anytime by Pandit Ji via UI)
        const DEFAULT_PHONE = '9826000000';
        const STORAGE_KEY = 'pandit_rupesh_jain_phone';

        // Initialize page on load
        document.addEventListener('DOMContentLoaded', () => {
            document.getElementById('currentYear').textContent = new Date().getFullYear();
            
            // Set minimum date in date picker to today
            const today = new Date().toISOString().split('T')[0];
            document.getElementById('eventDate').setAttribute('min', today);

            // Load saved phone number
            updateDisplayedPhone(getSavedPhone());
        });

        function getSavedPhone() {
            const saved = localStorage.getItem(STORAGE_KEY);
            return (saved && /^\d{10}$/.test(saved)) ? saved : DEFAULT_PHONE;
        }

        function formatPhoneDisplay(tenDigit) {
            return `+91 ${tenDigit.slice(0, 5)}-${tenDigit.slice(5)}`;
        }

        function updateDisplayedPhone(tenDigit) {
            const formatted = formatPhoneDisplay(tenDigit);
            const fullIntl = `91${tenDigit}`;

            // Update texts
            document.getElementById('displayPhoneText').textContent = formatted;
            document.getElementById('footerPhoneText').textContent = formatted;

            // Update Call links
            document.getElementById('heroCallBtn').href = `tel:+${fullIntl}`;
            document.getElementById('footerCallLink').href = `tel:+${fullIntl}`;

            // Update Direct WhatsApp link
            const defaultGreeting = encodeURIComponent('जय जिनेन्द्र पंडित रूपेश जी, मुझे धार्मिक अनुष्ठान के लिए संपर्क करना है।');
            document.getElementById('heroWaBtn').href = `https://wa.me/${fullIntl}?text=${defaultGreeting}`;
        }

        // Pre-select ritual from service cards and scroll to form
        function selectServiceForBooking(serviceName) {
            const selectEl = document.getElementById('ritualType');
            for (let i = 0; i < selectEl.options.length; i++) {
                if (selectEl.options[i].value === serviceName) {
                    selectEl.selectedIndex = i;
                    break;
                }
            }
            const bookingSection = document.getElementById('booking');
            bookingSection.scrollIntoView({ behavior: 'smooth' });
            setTimeout(() => {
                document.getElementById('clientName').focus();
            }, 600);
        }

        // Handle Booking Form Submission
        function handleBookingSubmit(event) {
            event.preventDefault();

            const name = document.getElementById('clientName').value.trim();
            const phone = document.getElementById('clientPhone').value.trim();
            const ritual = document.getElementById('ritualType').value;
            const rawDate = document.getElementById('eventDate').value;
            const location = document.getElementById('eventLocation').value.trim();
            const notes = document.getElementById('eventNotes').value.trim();

            // Format date nicely (DD-MM-YYYY)
            let formattedDate = rawDate;
            if (rawDate && rawDate.includes('-')) {
                const parts = rawDate.split('-');
                formattedDate = `${parts[2]}-${parts[1]}-${parts[0]}`;
            }

            // Construct auspicious Hindi message
            let message = `॥ जय जिनेन्द्र पंडित रूपेश जी ॥\n\n`;
            message += `धार्मिक अनुष्ठान बुकिंग विवरण:\n`;
            message += `• यजमान का नाम: ${name}\n`;
            message += `• मोबाइल नंबर: ${phone}\n`;
            message += `• अनुष्ठान: ${ritual}\n`;
            message += `• संभावित तिथि: ${formattedDate}\n`;
            message += `• स्थान / शहर: ${location}\n`;
            if (notes) {
                message += `• विशेष विवरण: ${notes}\n`;
            }
            message += `\nकृपया अपनी उपलब्धता एवं मार्गदर्शन प्रदान करें। धन्यवाद।`;

            // Populate Modal
            document.getElementById('generatedMessagePreview').textContent = message;
            const panditPhone = getSavedPhone();
            const waUrl = `https://wa.me/91${panditPhone}?text=${encodeURIComponent(message)}`;
            document.getElementById('modalWhatsappLink').href = waUrl;

            // Reset copy button text
            const copyBtn = document.getElementById('copyMsgBtn');
            copyBtn.innerHTML = `<i class="fa-regular fa-copy"></i><span>संदेश कॉपी करें</span>`;

            // Show Modal
            document.getElementById('bookingModal').classList.remove('hidden');
        }

        function closeBookingModal() {
            document.getElementById('bookingModal').classList.add('hidden');
        }

        // Copy message using execCommand fallback for seamless mobile/iframe support
        function copyBookingMessage() {
            const text = document.getElementById('generatedMessagePreview').textContent;
            const textArea = document.createElement('textarea');
            textArea.value = text;
            textArea.style.position = 'fixed';
            textArea.style.left = '-9999px';
            document.body.appendChild(textArea);
            textArea.select();
            try {
                document.execCommand('copy');
                const copyBtn = document.getElementById('copyMsgBtn');
                copyBtn.innerHTML = `<i class="fa-solid fa-check text-emerald-600"></i><span class="text-emerald-700">संदेश कॉपी हो गया!</span>`;
            } catch (err) {
                console.error('Copy failed', err);
            }
            document.body.removeChild(textArea);
        }

        // Settings Modal Functions
        function openSettingsModal() {
            const current = getSavedPhone();
            document.getElementById('panditPhoneInput').value = (current === DEFAULT_PHONE) ? '' : current;
            document.getElementById('phoneErrorMsg').classList.add('hidden');
            document.getElementById('settingsModal').classList.remove('hidden');
        }

        function closeSettingsModal() {
            document.getElementById('settingsModal').classList.add('hidden');
        }

        function savePanditPhone() {
            const input = document.getElementById('panditPhoneInput').value.replace(/\D/g, '');
            const errorEl = document.getElementById('phoneErrorMsg');

            if (input.length !== 10) {
                errorEl.classList.remove('hidden');
                return;
            }

            errorEl.classList.add('hidden');
            localStorage.setItem(STORAGE_KEY, input);
            updateDisplayedPhone(input);
            closeSettingsModal();
        }
    </script>
</body>
</html>
```