# magnamtaranews
News
<!DOCTYPE html>
<html lang="pl">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Magnam Tara | Dziennikarz i Storyteller z PNG (Wiadomości i Rozrywka)</title>
    <meta name="description" content="Profesjonalne portfolio Magnama Tary, prezentujące publikacje: wiadomości, reportaże rozrywkowe i historie kulturowe z Papui-Nowej Gwinei.">
    <meta name="keywords" content="Magnam Tara, dziennikarz PNG, Post-Courier, redaktor rozrywkowy, Papua-Nowa Gwinea wiadomości, historie kulturowe, portfolio">
    
    <meta property="og:title" content="Magnam Tara | Dziennikarz i Storyteller">
    <meta property="og:description" content="Profesjonalne portfolio Magnama Tary, prezentujące publikacje: wiadomości, reportaże rozrywkowe i historie kulturowe z Papui-Nowej Gwinei.">
    <meta property="og:image" content="https://via.placeholder.com/1200x630?text=Magnam+Tara+Dziennikarz+PNG">
    <meta property="og:url" content="TWOJ_ADRES_STRONY_TUTAJ">
    <meta name="twitter:card" content="summary_large_image">

    <script src="https://cdn.tailwindcss.com"></script>
    
    <style>
        /* Stylizacja karty opowieści i tła bohatera */
        .story-card-img {
            height: 200px;
            object-fit: cover;
        }
        .hero-background {
            background-image: url('https://via.placeholder.com/1600x600?text=Wzorzyste+Tlo+Kulturowe+PNG');
            background-size: cover;
            background-position: center;
        }
    </style>
</head>

<body>
    <div id="app" class="min-h-screen bg-gray-50 text-gray-900">
    </div>

    <script>
        // Dane strony (Historie i Kontakt)
        const initialStories = [
            { id: 1, title: "Modernizacja zagraża tradycji fletów w PNG", category: "Kultura / Reportaż", date: "Paź 22, 2024", excerpt: "Dogłębna analiza walki o zachowanie tradycyjnych fletów Sepik w obliczu współczesnego życia i trendów muzycznych.", image: "https://via.placeholder.com/600x400?text=Sepik+Flet+Tradycja", url: "https://www.postcourier.com.pg/modernization-imperils-pngs-traditional-flute-tradition/" },
            { id: 2, title: "Niezniszczalny duch Mamy: Historia społeczności Port Moresby", category: "Wiadomości / Interes Ludzki", date: "Sty 17, 2025", excerpt: "Potężny profil o odporności lokalnej kobiety i jej wpływie na społeczność w Port Moresby.", image: "https://via.placeholder.com/600x400?text=Port+Moresby+Odporność", url: "https://www.postcourier.com.pg/mamas-unbreakable-spirit/" },
            { id: 3, title: "Trudności wzmacniają człowieka", category: "Reportaż / Profil", date: "Sie 8, 2025", excerpt: "Przejmująca historia o tym, jak osobiste trudności ukształtowały życie i wybory pewnego mężczyzny w PNG.", image: "https://via.placeholder.com/600x400?text=PNG+Mężczyzna+Profil", url: "https://www.postcourier.com.pg/hardship-makes-a-man-stronger/" },
            { id: 4, title: "Fundacja Ultimax Tribal dąży do wzmocnienia młodzieży", category: "Społeczność", date: "Sie 30, 2024", excerpt: "Relacja z działalności fundacji wspierającej młodzież i zajmującej się przyczynami przestępczości w Port Moresby.", image: "https://via.placeholder.com/600x400?text=PNG+Wzmocnienie+Młodzieży", url: "https://www.postcourier.com.pg/tag/ultimax-tribal-foundation-utf/" },
            { id: 5, title: "Recenzja: Rapowanie w rytmie Port Moresby – Nowy talent muzyczny", category: "Rozrywka / Recenzja Muzyczna", date: "Wrz 15, 2025", excerpt: "Recenzja najnowszego albumu wschodzącego lokalnego artysty hip-hopowego, oddająca aktualne brzmienie miasta.", image: "https://via.placeholder.com/600x400?text=Port+Moresby+Muzyka", url: "#" },
        ];

        const contactInfo = {
            call: '+675 77903859',
            whatsapp: '+675 81725459',
            email1: 'mtara@spp.com.pg',
            email2: 'mtara059@gmail.com'
        };

        let currentView = 'home';
        let selectedStory = null;

        // --- Funkcje Pomocnicze ---

        const changeView = (newView, story = null) => {
            currentView = newView;
            selectedStory = story;
            renderApp();
            window.scrollTo(0, 0); // Przewiń do góry przy nawigacji
        };

        const NavLink = (target, label) => `
            <button onclick="changeView('${target}')" 
                class="px-3 py-2 rounded-md text-sm font-medium transition duration-150 ease-in-out 
                ${currentView === target ? 'bg-indigo-600 text-white' : 'text-gray-600 hover:bg-gray-100 hover:text-gray-900'}">
                ${label}
            </button>
        `;
        
        const StoryCard = (story) => `
            <div class="bg-white rounded-xl shadow-lg hover:shadow-xl transition duration-300 overflow-hidden">
                <img src="${story.image}" alt="${story.title}" class="w-full story-card-img object-cover" />
                <div class="p-5">
                    <div class="text-sm font-medium text-indigo-600">${story.category}</div>
                    <h3 class="mt-2 text-xl font-bold leading-snug">${story.title}</h3>
                    <p class="mt-2 text-gray-600 text-base">${story.excerpt}</p>
                    <a href="${story.url}" target="_blank" rel="noreferrer" 
                       class="mt-4 inline-block text-indigo-600 font-semibold hover:text-indigo-800">
                        Czytaj Oryginał →
                    </a>
                </div>
            </div>
        `;

        // --- Renderowanie Widoków ---

        const renderHeader = () => `
            <header class="bg-white shadow-md sticky top-0 z-40">
                <div class="max-w-6xl mx-auto px-4 sm:px-6 lg:px-8">
                    <div class="flex justify-between items-center h-16">
                        <div class="flex items-center">
                            <button onclick="changeView('home')" class="text-2xl font-extrabold text-gray-900 hover:text-indigo-600 transition">
                                Magnam Tara
                            </button>
                        </div>
                        <nav class="flex items-center gap-2 sm:gap-4">
                            ${NavLink('home', 'Start')}
                            ${NavLink('stories', 'Historie')}
                            ${NavLink('gallery', 'Galeria')}
                            ${NavLink('about', 'O Mnie')}
                            ${NavLink('contact', 'Kontakt')}
                        </nav>
                    </div>
                </div>
            </header>
        `;

        const renderHome = () => `
            <div class="space-y-12">
                <div class="relative bg-gray-900 rounded-xl overflow-hidden shadow-xl">
                    <div class="absolute inset-0 hero-background opacity-30" aria-label="Tło przedstawiające tradycyjną sztukę PNG"></div>
                    <div class="relative p-12 text-white">
                        <h1 class="text-4xl font-extrabold tracking-tight sm:text-5xl">
                            Magnam Tara
                        </h1>
                        <p class="mt-3 text-xl">
                            Dziennikarz • Redaktor Rozrywki • Storyteller z Papui-Nowej Gwinei
                        </p>
                        <div class="mt-6">
                            <button onclick="changeView('stories')" class="bg-indigo-600 hover:bg-indigo-700 text-white font-semibold py-2 px-6 rounded-full transition duration-150 ease-in-out">
                                Czytaj Najnowsze Historie
                            </button>
                        </div>
                    </div>
                </div>
                
                <h2 class="text-3xl font-bold border-b pb-2">Polecane Historie</h2>
                <div class="grid grid-cols-1 md:grid-cols-2 gap-8">
                    ${initialStories.slice(0, 4).map(StoryCard).join('')}
                </div>
            </div>
        `;

        const renderStories = () => {
            const newsStories = initialStories.filter(s => s.category.includes('Wiadomości') || s.category.includes('Reportaż') || s.category.includes('Kultura') || s.category.includes('Społeczność') || s.category.includes('News') || s.category.includes('Feature') || s.category.includes('Culture') || s.category.includes('Community'));
            const entertainmentStories = initialStories.filter(s => s.category.includes('Rozrywka') || s.category.includes('Recenzja') || s.category.includes('Entertainment') || s.category.includes('Review'));

            return `
                <div class="space-y-10">
                    <h2 class="text-3xl font-bold">Wszystkie Opublikowane Historie</h2>

                    <section>
                        <h3 class="text-2xl font-semibold border-b pb-2 mb-6">Wiadomości i Reportaże 🗞️</h3>
                        <div class="grid grid-cols-1 md:grid-cols-2 gap-6">
                            ${newsStories.map(StoryCard).join('')}
                        </div>
                    </section>

                    <section>
                        <h3 class="text-2xl font-semibold border-b pb-2 mb-6">Puls Rozrywki 🎬</h3>
                        <div class="grid grid-cols-1 md:grid-cols-2 gap-6">
                            ${entertainmentStories.map(StoryCard).join('')}
                        </div>
                    </section>
                </div>
            `;
        };

        const renderGallery = () => `
            <div>
                <h2 class="text-3xl font-bold mb-6">Galeria: Momenty z wydarzeń i kultury PNG</h2>
                <p class="mb-8 text-gray-600">Archiwum wizualne ludzi, muzyki i kultury, którą relacjonowałem w mojej karierze dziennikarskiej.</p>

                <div class="grid grid-cols-2 md:grid-cols-3 lg:grid-cols-4 gap-4">
                    ${['Huli Wigman', 'Panorama Port Moresby', 'Tradycyjne Kanoe Lakatoi', 'Tłum na Koncercie Muzycznym'].map(tag => `
                        <div class="relative group rounded-lg overflow-hidden shadow-md">
                            <img src="https://via.placeholder.com/400x400?text=${tag.replace(/ /g, '+')}" 
                                alt="${tag}" 
                                class="w-full h-48 object-cover transition duration-300 group-hover:scale-105" 
                            />
                            <div class="absolute inset-0 bg-black bg-opacity-40 flex items-end opacity-0 group-hover:opacity-100 transition duration-300">
                                <p class="text-white p-3 text-sm font-medium">${tag}</p>
                            </div>
                        </div>
                    `).join('')}
                </div>
            </div>
        `;

        const renderAbout = () => `
            <div class="max-w-3xl mx-auto space-y-6">
                <h2 class="text-3xl font-bold mb-4">O Magnamie Tarze, Dziennikarzu i Storytellerze</h2>
                <p class="text-lg text-gray-700">
                    <strong>Magnam Tara</strong> to dziennikarz z Papui-Nowej Gwinei, redaktor rozrywki i autor wiadomości. Z pasją zarówno do twardych wiadomości, jak i do tętniącej życiem sceny kreatywnej, poświęcam swoją pracę dokumentowaniu ważnych historii — od zachowania kultury po najnowsze talenty muzyczne.
                </p>
                <p class="text-gray-700">
                    Ta strona służy jako moje profesjonalne archiwum, prezentujące opublikowane reportaże, dogłębne wywiady i relacje z wydarzeń dla działów Wiadomości i Rozrywka w gazecie Post-Courier. Moim celem jest dostarczanie **jasnego, ludzkiego i kulturowo powiązanego dziennikarstwa**, które rezonuje z lokalnymi i międzynarodowymi odbiorcami.
                </p>
                <div class="mt-8 border-t pt-6">
                    <h3 class="text-xl font-semibold mb-3">Specjalizacje</h3>
                    <ul class="list-disc list-inside space-y-1 text-gray-700">
                        <li>Dziennikarstwo Rozrywkowe (Muzyka, Sztuka, Kultura)</li>
                        <li>Pisanie Reportaży i Profili</li>
                        <li>Relacjonowanie Spraw Społecznościowych i Rozwoju</li>
                        <li>PR i Relacje z Mediami</li>
                    </ul>
                </div>
            </div>
        `;

        const renderContact = () => `
            <div class="max-w-xl mx-auto space-y-8 bg-white p-8 rounded-xl shadow-lg">
                <h2 class="text-3xl font-bold border-b pb-3">Skontaktuj Się</h2>
                <p class="text-gray-600">Jestem dostępny do propozycji tematów, relacjonowania wydarzeń i profesjonalnej współpracy. Skontaktuj się ze mną bezpośrednio za pomocą poniższych danych:</p>

                <div class="space-y-4">
                    <div class="flex items-center gap-4 p-3 bg-gray-50 rounded-lg">
                        <div class="font-semibold text-gray-700 w-24">Telefon:</div>
                        <a href="tel:${contactInfo.call.replace(/ /g, '')}" class="text-indigo-600 hover:text-indigo-800 font-medium break-all">
                            ${contactInfo.call}
                        </a>
                    </div>
                    <div class="flex items-center gap-4 p-3 bg-gray-50 rounded-lg">
                        <div class="font-semibold text-gray-700 w-24">WhatsApp:</div>
                        <a href="https://wa.me/${contactInfo.whatsapp.replace(/ /g, '')}" target="_blank" rel="noopener noreferrer" class="text-indigo-600 hover:text-indigo-800 font-medium break-all">
                            ${contactInfo.whatsapp}
                        </a>
                    </div>
                    <div class="flex items-center gap-4 p-3 bg-gray-50 rounded-lg">
                        <div class="font-semibold text-gray-700 w-24">Email (Praca):</div>
                        <a href="mailto:${contactInfo.email1}" class="text-indigo-600 hover:text-indigo-800 font-medium break-all">
                            ${contactInfo.email1}
                        </a>
                    </div>
                    <div class="flex items-center gap-4 p-3 bg-gray-50 rounded-lg">
                        <div class="font-semibold text-gray-700 w-24">Email (Osobisty):</div>
                        <a href="mailto:${contactInfo.email2}" class="text-indigo-600 hover:text-indigo-800 font-medium break-all">
                            ${contactInfo.email2}
                        </a>
                    </div>
                </div>

                <div class="mt-8">
                    <h3 class="text-xl font-semibold mb-3">Wyślij Wiadomość (Placeholder)</h3>
                    <p class="text-sm text-gray-500">W tym miejscu zostałby zintegrowany profesjonalny formularz kontaktowy do zarządzania zapytaniami.</p>
                    <div class="bg-gray-50 p-6 rounded-lg mt-4 space-y-4">
                        <input type="text" placeholder="Twoje Imię" class="w-full p-3 border border-gray-300 rounded focus:ring-indigo-500 focus:border-indigo-500" />
                        <input type="email" placeholder="Twój Email" class="w-full p-3 border border-gray-300 rounded focus:ring-indigo-500 focus:border-indigo-500" />
                        <textarea rows="4" placeholder="Twoja Wiadomość" class="w-full p-3 border border-gray-300 rounded focus:ring-indigo-500 focus:border-indigo-500"></textarea>
                        <button class="w-full bg-indigo-600 hover:bg-indigo-700 text-white font-semibold py-3 rounded transition">Wyślij Zapytanie</button>
                    </div>
                </div>
            </div>
        `;

        const renderMainContent = () => {
            switch (currentView) {
                case 'home':
                    return renderHome();
                case 'stories':
                    return renderStories();
                case 'gallery':
                    return renderGallery();
                case 'about':
                    return renderAbout();
                case 'contact':
                    return renderContact();
                default:
                    return renderHome();
            }
        };

        const renderFooter = () => `
            <footer class="bg-gray-800 border-t mt-12 py-8">
                <div class="max-w-6xl mx-auto px-4 sm:px-6 lg:px-8 text-white text-sm">
                    <div class="flex flex-col md:flex-row justify-between items-start md:items-center gap-4">
                        <div class="text-gray-400">
                            © ${new Date().getFullYear()} Magnam Tara. Wszelkie Prawa Zastrzeżone.
                        </div>
                        <div class="flex gap-6 text-gray-300">
                            <a href="tel:${contactInfo.call.replace(/ /g, '')}" class="hover:text-indigo-400">Zadzwoń</a>
                            <a href="https://wa.me/${contactInfo.whatsapp.replace(/ /g, '')}" target="_blank" rel="noopener noreferrer" class="hover:text-indigo-400">WhatsApp</a>
                            <a href="mailto:${contactInfo.email1}" class="hover:text-indigo-400">Email</a>
                        </div>
                    </div>
                </div>
            </footer>
        `;


        // --- Główna Funkcja Renderowania ---
        const renderApp = () => {
            const appDiv = document.getElementById('app');
            appDiv.innerHTML = `
                ${renderHeader()}
                <main class="max-w-6xl mx-auto px-4 sm:px-6 lg:px-8 py-10">
                    ${renderMainContent()}
                </main>
                ${renderFooter()}
            `;
        };

        // Uruchomienie początkowe
        document.addEventListener('DOMContentLoaded', renderApp);
    </script>
</body>
</html>
