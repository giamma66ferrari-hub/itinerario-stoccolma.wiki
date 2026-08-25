<!DOCTYPE html>
<html lang="it">
<head>
    <meta charset="UTF-8">
    <!-- Viewport ottimizzato per iOS: previene lo zoom accidentale dell'intera pagina -->
    <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no">
    <title>Itinerario Interattivo: Stoccolma</title>
    
    <link rel="stylesheet" href="https://unpkg.com/leaflet@1.9.4/dist/leaflet.css" />
    <script src="https://unpkg.com/leaflet@1.9.4/dist/leaflet.js"></script>
    
    <style>
        body {
            /* Font di sistema Apple per un look nativo */
            font-family: -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, Helvetica, sans-serif;
            margin: 0;
            padding: 0;
            display: flex;
            flex-direction: row;
            height: 100vh;
            color: #333;
            overflow: hidden;
        }
        #sidebar {
            width: 350px;
            background-color: #f8f9fa;
            padding: 15px;
            overflow-y: auto;
            border-right: 1px solid #ccc;
            box-sizing: border-box;
            /* Abilita lo scrolling fluido su dispositivi iOS */
            -webkit-overflow-scrolling: touch;
        }
        #map {
            flex-grow: 1;
            height: 100%;
        }
        h1 { font-size: 20px; color: #1a365d; margin-top: 5px; }
        h2 { font-size: 16px; color: #2b6cb0; margin-top: 20px; border-bottom: 1px solid #ccc; padding-bottom: 5px; }
        .location-item {
            cursor: pointer;
            padding: 10px;
            margin-bottom: 8px;
            background-color: #fff;
            border: 1px solid #e2e8f0;
            border-radius: 6px;
            font-size: 14px;
            box-shadow: 0 1px 2px rgba(0,0,0,0.05);
        }
        .location-item:hover, .location-item:active { 
            background-color: #ebf8ff; 
            border-color: #bee3f8;
        }
        .popup-content h3 { margin: 0 0 8px 0; font-size: 16px; color: #1a365d; }
        .popup-content p { margin: 0; font-size: 14px; line-height: 1.4; }
        
        /* Media Query per iPhone e iPad (fino a 820px) */
        @media (max-width: 820px) {
            body {
                flex-direction: column-reverse; /* Mappa in alto, lista in basso */
            }
            #sidebar {
                width: 100%;
                height: 50%; /* Occupa metà schermo */
                border-right: none;
                border-top: 2px solid #cbd5e0;
                box-shadow: 0 -2px 10px rgba(0,0,0,0.1);
                z-index: 1000;
            }
            #map {
                width: 100%;
                height: 50%; /* Occupa metà schermo */
                flex-grow: 0;
            }
        }
    </style>
</head>
<body>

    <div id="sidebar">
        <h1>Itinerario Stoccolma</h1>
        <p style="font-size: 13px; color: #4a5568;">Tocca un luogo nell'elenco per visualizzarlo sulla mappa.</p>
        
        <h2>Giorno 1: Gamla Stan</h2>
        <div id="day1-list"></div>
        
        <h2>Giorno 2: Musei & SoFo</h2>
        <div id="day2-list"></div>
        
        <h2>Giorno 3: Arcipelago</h2>
        <div id="day3-list"></div>
        
        <h2>Giorno 4: Design & Partenza</h2>
        <div id="day4-list"></div>
    </div>

    <div id="map"></div>

    <script>
        const map = L.map('map', {
            zoomControl: false // Spostiamo lo zoom control in modo che non si sovrapponga su mobile
        }).setView([59.3293, 18.0686], 13);

        // Riposizionamento dei controlli di zoom in alto a destra
        L.control.zoom({
            position: 'topright'
        }).addTo(map);

        L.tileLayer('https://{s}.tile.openstreetmap.org/{z}/{x}/{y}.png', {
            attribution: '&copy; OpenStreetMap contributors'
        }).addTo(map);

        const locations = [
            { day: 1, lat: 59.330556, lon: 18.058889, name: "Stockholm Centralstation", info: "Polo ferroviario e intermodale della Svezia. Gestisce treni SJ e l'Arlanda Express." },
            { day: 1, lat: 59.325833, lon: 18.065556, name: "Riddarhuset & Riddarholmen", info: "La Casa della Nobiltà e la chiesa conventuale duecentesca, pantheon dei monarchi svedesi." },
            { day: 1, lat: 59.325031, lon: 18.070742, name: "Stortorget", info: "La piazza più antica di Stoccolma. Ospita il Museo Nobel." },
            { day: 1, lat: 59.322806, lon: 18.072972, name: "Mårten Trotzigs Gränd", info: "La via più stretta di Stoccolma (90 cm). Testimonianza dell'urbanistica medievale." },
            { day: 1, lat: 59.324444, lon: 18.073611, name: "Österlånggatan", info: "Antica arteria commerciale con botteghe di artigianato locale." },
            { day: 1, lat: 59.326944, lon: 18.071667, name: "Kungliga Slottet", info: "Palazzo Reale barocco con gli Appartamenti di Stato e la Camera del Tesoro." },
            
            { day: 2, lat: 59.328056, lon: 18.091389, name: "Vasamuseet", info: "Conserva il galeone da guerra Vasa, affondato nel 1628." },
            { day: 2, lat: 59.325000, lon: 18.103611, name: "Skansen", info: "Il museo all'aperto più antico del mondo con architettura storica svedese." },
            { day: 2, lat: 59.324167, lon: 18.096389, name: "Molo Allmänna Gränd & Slussen", info: "Traversata di 10 minuti in traghetto per raggiungere Södermalm." },
            { day: 2, lat: 59.312500, lon: 18.083056, name: "Piazza Nytorget (SoFo)", info: "Fulcro culturale di SoFo, perfetto per il rito della fika." },
            { day: 2, lat: 59.314444, lon: 18.082222, name: "Botteghe di Design (SoFo)", info: "Area ricca di boutique: Grandpa, Konst-ig e Tambur Store." },
            { day: 2, lat: 59.318056, lon: 18.086389, name: "Fotografiska", info: "Centro internazionale per la fotografia contemporanea con ristorante panoramico." },

            { day: 3, lat: 59.328333, lon: 18.075833, name: "Molo Strömkajen", info: "Principale terminal d'imbarco marittimo verso l'arcipelago." },
            { day: 3, lat: 59.288333, lon: 18.915000, name: "Isola di Sandhamn", info: "Capitale velica svedese, nota per la pineta e i cottage in legno rosso." },
            { day: 3, lat: 59.403056, lon: 18.358056, name: "Vaxholm & Kastell", info: "La capitale dell'arcipelago con la sua maestosa fortezza militare." },

            { day: 4, lat: 59.327500, lon: 18.054444, name: "Stockholms Stadshus", info: "Sede del banchetto dei Premi Nobel nella Sala Blu." },
            { day: 4, lat: 59.332222, lon: 18.065278, name: "Designtorget & NK", info: "Poli dello shopping per design svedese e cristalli di pregio." },
            { day: 4, lat: 59.336111, lon: 18.078056, name: "Östermalms Saluhall", info: "Storico mercato alimentare coperto di alta gastronomia (1888)." },
            { day: 4, lat: 59.332222, lon: 18.077222, name: "Svenskt Tenn", info: "Icona dell'interior design modernista e delle stampe di Josef Frank." }
        ];

        const markers = [];

        locations.forEach((loc) => {
            const marker = L.marker([loc.lat, loc.lon]).addTo(map);
            const popupContent = `<div class="popup-content"><h3>${loc.name}</h3><p>${loc.info}</p></div>`;
            marker.bindPopup(popupContent);
            markers.push(marker);

            const listItem = document.createElement('div');
            listItem.className = 'location-item';
            listItem.innerHTML = `<strong>${loc.name}</strong>`;
            
            listItem.onclick = () => {
                // Offset per dispositivi mobili (compensa l'altezza occupata dalla lista)
                const isMobile = window.innerWidth <= 820;
                let targetLat = loc.lat;
                
                if(isMobile) {
                    // Sposta leggermente il centro verso il basso sulla mappa visibile
                    targetLat = loc.lat + 0.003; 
                }
                
                map.setView([targetLat, loc.lon], 15);
                marker.openPopup();
            };

            document.getElementById(`day${loc.day}-list`).appendChild(listItem);
        });
    </script>
</body>
</html>