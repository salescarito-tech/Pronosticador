<!DOCTYPE html>
<html lang="es">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0">
    <title>Pronosticador Mundial 2026</title>
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.4.0/css/all.min.css">
    <style>
        :root {
            --primary: rgb(255, 229, 1);
            --primary-dark: rgb(230, 200, 0);
            --dark: #333;
            --light: #f8f9fa;
            --gray: #6c757d;
            --success: #28a745;
            --danger: #dc3545;
            --border-radius: 8px;
            --shadow: 0 4px 6px rgba(0, 0, 0, 0.1);
            --transition: all 0.3s ease;
        }
        
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
            font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
        }
        
        body {
            background-color: #f0f2f5;
            color: var(--dark);
            line-height: 1.6;
            max-width: 510px;
            margin: 0 auto;
        }
        
        .container {
            padding: 15px;
        }
        
        header {
            background-color: white;
            border-radius: var(--border-radius);
            padding: 20px;
            margin-bottom: 20px;
            box-shadow: var(--shadow);
            text-align: center;
            border-bottom: 4px solid var(--primary);
        }
        
        h1 {
            color: var(--dark);
            font-size: 1.8rem;
            margin-bottom: 10px;
        }
        
        .subtitle {
            color: var(--gray);
            font-size: 0.95rem;
            margin-bottom: 15px;
        }
        
        .controls {
            display: flex;
            flex-wrap: wrap;
            gap: 10px;
            justify-content: center;
            margin-top: 15px;
        }
        
        button {
            background-color: var(--primary);
            color: var(--dark);
            border: none;
            border-radius: var(--border-radius);
            padding: 10px 15px;
            cursor: pointer;
            font-weight: 600;
            transition: var(--transition);
            display: inline-flex;
            align-items: center;
            justify-content: center;
            gap: 5px;
        }
        
        button:hover {
            background-color: var(--primary-dark);
            transform: translateY(-2px);
        }
        
        button.secondary {
            background-color: white;
            border: 1px solid var(--gray);
            color: var(--dark);
        }
        
        button.secondary:hover {
            background-color: #f8f9fa;
        }
        
        button:disabled {
            opacity: 0.5;
            cursor: not-allowed;
            transform: none !important;
        }
        
        .badge {
            display: inline-block;
            padding: 4px 8px;
            border-radius: 20px;
            font-size: 0.75rem;
            font-weight: 600;
            text-transform: uppercase;
        }
        
        .badge.qualified {
            background-color: var(--primary);
            color: var(--dark);
        }
        
        .badge.group-progress {
            background-color: #007bff;
            color: white;
        }
        
        .tabs {
            display: flex;
            background-color: white;
            border-radius: var(--border-radius) var(--border-radius) 0 0;
            overflow: hidden;
            margin-bottom: 0;
            box-shadow: var(--shadow);
        }
        
        .tab {
            flex: 1;
            text-align: center;
            padding: 15px;
            cursor: pointer;
            font-weight: 600;
            transition: var(--transition);
            border-bottom: 3px solid transparent;
        }
        
        .tab.active {
            border-bottom: 3px solid var(--primary);
            color: var(--dark);
        }
        
        .tab-content {
            display: none;
            background-color: white;
            border-radius: 0 0 var(--border-radius) var(--border-radius);
            padding: 20px;
            margin-bottom: 20px;
            box-shadow: var(--shadow);
        }
        
        .tab-content.active {
            display: block;
            animation: fadeIn 0.5s ease;
        }
        
        @keyframes fadeIn {
            from { opacity: 0; }
            to { opacity: 1; }
        }
        
        .group-section {
            margin-bottom: 30px;
        }
        
        .group-title {
            background-color: #e9ecef;
            padding: 10px 15px;
            border-radius: var(--border-radius);
            font-weight: 700;
            font-size: 1.2rem;
            margin-bottom: 15px;
            display: flex;
            justify-content: space-between;
            align-items: center;
        }
        
        .group-title .group-info {
            display: flex;
            align-items: center;
            gap: 10px;
        }
        
        .group-table {
            width: 100%;
            border-collapse: collapse;
            margin-bottom: 20px;
        }
        
        .group-table th {
            background-color: #f8f9fa;
            padding: 12px 6px;
            text-align: center;
            font-weight: 600;
            font-size: 0.85rem;
            border-bottom: 2px solid #dee2e6;
        }
        
        .group-table td {
            padding: 12px 6px;
            text-align: center;
            border-bottom: 1px solid #dee2e6;
        }
        
        .team-cell {
            text-align: left !important;
            display: flex;
            align-items: center;
            gap: 8px;
            font-weight: 600;
        }
        
        .team-flag {
            width: 24px;
            height: 18px;
            background-color: #ddd;
            border-radius: 2px;
            display: flex;
            align-items: center;
            justify-content: center;
            font-size: 0.7rem;
            font-weight: bold;
        }
        
        .match-row {
            display: flex;
            justify-content: space-between;
            align-items: center;
            padding: 12px 0;
            border-bottom: 1px solid #eee;
        }
        
        .match-teams {
            flex: 1;
            display: flex;
            justify-content: space-between;
            align-items: center;
        }
        
        .match-inputs {
            display: flex;
            gap: 5px;
            align-items: center;
            margin-left: 15px;
        }
        
        .match-inputs input {
            width: 40px;
            padding: 8px;
            border: 1px solid #ddd;
            border-radius: 4px;
            text-align: center;
            font-weight: 600;
        }
        
        .match-inputs span {
            font-weight: 600;
        }
        
        .third-place-table {
            width: 100%;
            border-collapse: collapse;
            margin-top: 25px;
        }
        
        .third-place-table th {
            background-color: #f8f9fa;
            padding: 12px 6px;
            text-align: center;
            font-weight: 600;
            font-size: 0.85rem;
            border-bottom: 2px solid #dee2e6;
        }
        
        .third-place-table td {
            padding: 12px 6px;
            text-align: center;
            border-bottom: 1px solid #dee2e6;
        }
        
        .third-place-table .qualified-row {
            background-color: rgba(255, 229, 1, 0.15);
        }
        
        .knockout-container {
            display: flex;
            flex-direction: column;
            gap: 30px;
        }
        
        .round {
            background-color: #f8f9fa;
            border-radius: var(--border-radius);
            padding: 15px;
            box-shadow: var(--shadow);
        }
        
        .round-title {
            font-weight: 700;
            font-size: 1.2rem;
            margin-bottom: 15px;
            color: var(--dark);
            display: flex;
            align-items: center;
            gap: 8px;
        }
        
        .match-card {
            background-color: white;
            border-radius: var(--border-radius);
            padding: 15px;
            margin-bottom: 15px;
            box-shadow: 0 2px 4px rgba(0,0,0,0.05);
            border-left: 4px solid #ddd;
            transition: var(--transition);
        }
        
        .match-card:hover {
            transform: translateY(-2px);
            box-shadow: 0 4px 8px rgba(0,0,0,0.1);
        }
        
        .match-card.winner {
            border-left-color: var(--primary);
        }
        
        .match-teams-knockout {
            display: flex;
            flex-direction: column;
            gap: 10px;
        }
        
        .team-knockout {
            display: flex;
            justify-content: space-between;
            align-items: center;
            padding: 8px 10px;
            border-radius: 4px;
            cursor: pointer;
            transition: var(--transition);
        }
        
        .team-knockout:hover {
            background-color: #f8f9fa;
        }
        
        .team-knockout.winner {
            background-color: rgba(255, 229, 1, 0.2);
            font-weight: 600;
        }
        
        .team-knockout .team-info {
            display: flex;
            align-items: center;
            gap: 10px;
        }
        
        .team-knockout .team-select {
            width: 24px;
            height: 24px;
            border-radius: 50%;
            border: 2px solid #ddd;
            cursor: pointer;
            display: flex;
            align-items: center;
            justify-content: center;
        }
        
        .team-knockout.winner .team-select {
            background-color: var(--primary);
            border-color: var(--primary);
            color: var(--dark);
        }
        
        .summary-panel {
            background-color: white;
            border-radius: var(--border-radius);
            padding: 20px;
            margin-bottom: 20px;
            box-shadow: var(--shadow);
        }
        
        .summary-stats {
            display: grid;
            grid-template-columns: repeat(2, 1fr);
            gap: 15px;
            margin-bottom: 20px;
        }
        
        .stat-card {
            background-color: #f8f9fa;
            border-radius: var(--border-radius);
            padding: 15px;
            text-align: center;
        }
        
        .stat-value {
            font-size: 2rem;
            font-weight: 700;
            color: var(--dark);
            margin-bottom: 5px;
        }
        
        .stat-label {
            font-size: 0.85rem;
            color: var(--gray);
        }
        
        .alert {
            padding: 15px;
            border-radius: var(--border-radius);
            margin-bottom: 15px;
            background-color: #fff3cd;
            color: #856404;
            border-left: 4px solid #ffc107;
        }
        
        .alert.info {
            background-color: #d1ecf1;
            color: #0c5460;
            border-left-color: #17a2b8;
        }
        
        .modal {
            display: none;
            position: fixed;
            top: 0;
            left: 0;
            right: 0;
            bottom: 0;
            background-color: rgba(0, 0, 0, 0.5);
            z-index: 1000;
            align-items: center;
            justify-content: center;
            padding: 20px;
        }
        
        .modal-content {
            background-color: white;
            border-radius: var(--border-radius);
            padding: 25px;
            max-width: 500px;
            width: 100%;
            max-height: 90vh;
            overflow-y: auto;
            box-shadow: 0 10px 30px rgba(0, 0, 0, 0.2);
        }
        
        .modal-header {
            display: flex;
            justify-content: space-between;
            align-items: center;
            margin-bottom: 20px;
        }
        
        .modal-title {
            font-size: 1.5rem;
            font-weight: 700;
            color: var(--dark);
        }
        
        .modal-close {
            background: none;
            border: none;
            font-size: 1.5rem;
            cursor: pointer;
            color: var(--gray);
            padding: 5px;
        }
        
        .team-code {
            font-weight: 600;
            background-color: #f8f9fa;
            padding: 2px 6px;
            border-radius: 4px;
            font-size: 0.85rem;
        }
        
        .group-navigation {
            display: flex;
            justify-content: space-between;
            margin-top: 20px;
            padding-top: 20px;
            border-top: 1px solid #eee;
        }
        
        .group-progress {
            display: flex;
            justify-content: center;
            margin: 20px 0;
            flex-wrap: wrap;
            gap: 5px;
        }
        
        .group-progress-item {
            width: 30px;
            height: 30px;
            border-radius: 50%;
            background-color: #e9ecef;
            display: flex;
            align-items: center;
            justify-content: center;
            font-weight: 600;
            cursor: pointer;
            transition: var(--transition);
        }
        
        .group-progress-item.completed {
            background-color: var(--success);
            color: white;
        }
        
        .group-progress-item.current {
            background-color: var(--primary);
            color: var(--dark);
        }
        
        .group-progress-item:hover {
            transform: scale(1.1);
        }
        
        .capture-container {
            background-color: white;
            border-radius: var(--border-radius);
            padding: 30px;
            box-shadow: var(--shadow);
            margin: 20px auto;
            max-width: 800px;
            text-align: center;
        }
        
        .capture-title {
            font-size: 2rem;
            color: var(--dark);
            margin-bottom: 10px;
        }
        
        .capture-subtitle {
            color: var(--gray);
            margin-bottom: 30px;
        }
        
        .capture-content {
            display: grid;
            grid-template-columns: repeat(2, 1fr);
            gap: 30px;
            margin-bottom: 30px;
        }
        
        .capture-final {
            grid-column: span 2;
            background-color: #f8f9fa;
            padding: 20px;
            border-radius: var(--border-radius);
        }
        
        .capture-winner {
            font-size: 2.5rem;
            color: var(--primary);
            font-weight: 700;
            margin: 20px 0;
        }
        
        .capture-footer {
            margin-top: 30px;
            padding-top: 20px;
            border-top: 2px solid #eee;
            color: var(--gray);
            font-size: 0.9rem;
        }
        
        @media (max-width: 510px) {
            .group-table th, 
            .group-table td,
            .third-place-table th,
            .third-place-table td {
                padding: 8px 4px;
                font-size: 0.8rem;
            }
            
            .match-inputs input {
                width: 35px;
                padding: 6px;
            }
            
            .controls {
                flex-direction: column;
            }
            
            button {
                width: 100%;
            }
            
            .capture-content {
                grid-template-columns: 1fr;
                gap: 20px;
            }
            
            .capture-final {
                grid-column: span 1;
            }
        }
        
        @media (min-width: 768px) {
            .match-teams-knockout {
                flex-direction: row;
                justify-content: space-between;
            }
            
            .team-knockout {
                width: 48%;
            }
        }
        
        footer {
            text-align: center;
            padding: 20px;
            color: var(--gray);
            font-size: 0.85rem;
            margin-top: 20px;
        }
    </style>
</head>
<body>
    <div class="container">
        <header>
            <h1>Pronosticador Mundial 2026</h1>
            <p class="subtitle">Simula los resultados y crea tu pronóstico para la Copa del Mundo 2026</p>
            <div class="controls">
                <button id="generateBtn">
                    <i class="fas fa-chart-line"></i> Generar Eliminatorias
                </button>
                <button id="resetBtn" class="secondary">
                    <i class="fas fa-redo"></i> Reiniciar
                </button>
                <button id="downloadBtn" class="secondary">
                    <i class="fas fa-camera"></i> Capturar Resultado
                </button>
                <button id="summaryBtn" class="secondary">
                    <i class="fas fa-chart-pie"></i> Resumen
                </button>
            </div>
        </header>
        
        <div class="tabs">
            <div class="tab active" data-tab="groups">Fase de Grupos</div>
            <div class="tab" data-tab="knockout">Eliminatorias</div>
            <div class="tab" data-tab="third">Mejores Terceros</div>
        </div>
        
        <div class="tab-content active" id="groups-content">
            <div class="alert info">
                <strong>Completa los grupos en orden:</strong> Empieza con el Grupo A, luego B, C, etc. 
                Puedes saltar a cualquier grupo usando la barra de progreso inferior.
            </div>
            <div id="current-group-container">
                <!-- El grupo actual se cargará aquí -->
            </div>
            <div class="group-navigation">
                <button id="prevGroupBtn" disabled>
                    <i class="fas fa-arrow-left"></i> Grupo Anterior
                </button>
                <button id="nextGroupBtn">
                    Siguiente Grupo <i class="fas fa-arrow-right"></i>
                </button>
            </div>
            <div class="group-progress" id="group-progress">
                <!-- La barra de progreso se generará dinámicamente -->
            </div>
        </div>
        
        <div class="tab-content" id="knockout-content">
            <!-- El cuadro de eliminatorias se generará dinámicamente con JavaScript -->
        </div>
        
        <div class="tab-content" id="third-content">
            <!-- La tabla de mejores terceros se generará dinámicamente con JavaScript -->
        </div>
        
        <div class="summary-panel" id="summary-panel">
            <h3>Resumen del Pronóstico</h3>
            <div class="summary-stats">
                <div class="stat-card">
                    <div class="stat-value" id="qualified-count">0</div>
                    <div class="stat-label">Equipos Clasificados</div>
                </div>
                <div class="stat-card">
                    <div class="stat-value" id="matches-played">0</div>
                    <div class="stat-label">Partidos Jugados</div>
                </div>
                <div class="stat-card">
                    <div class="stat-value" id="groups-completed">0/12</div>
                    <div class="stat-label">Grupos Completados</div>
                </div>
                <div class="stat-card">
                    <div class="stat-value" id="knockout-matches">0</div>
                    <div class="stat-label">Partidos en Eliminatorias</div>
                </div>
            </div>
            <div id="alerts-container">
                <!-- Las alertas se generarán dinámicamente -->
            </div>
        </div>
    </div>
    
    <!-- Modal para capturar resultado -->
    <div class="modal" id="captureModal">
        <div class="modal-content">
            <div class="modal-header">
                <h3 class="modal-title">Capturar Resultado Final</h3>
                <button class="modal-close" id="closeCaptureModal">&times;</button>
            </div>
            <p>Se generará una imagen con tu pronóstico final que podrás descargar y compartir.</p>
            <div id="capture-preview">
                <!-- Vista previa para captura -->
            </div>
            <div class="controls" style="margin-top: 20px;">
                <button id="generateImageBtn">
                    <i class="fas fa-download"></i> Generar y Descargar Imagen
                </button>
                <button id="shareImageBtn" class="secondary">
                    <i class="fas fa-share-alt"></i> Compartir
                </button>
            </div>
        </div>
    </div>
    
    <!-- Modal para resumen detallado -->
    <div class="modal" id="summaryModal">
        <div class="modal-content">
            <div class="modal-header">
                <h3 class="modal-title">Resumen Detallado</h3>
                <button class="modal-close" id="closeSummaryModal">&times;</button>
            </div>
            <div id="detailed-summary">
                <!-- El resumen detallado se generará dinámicamente -->
            </div>
        </div>
    </div>
    
    <footer>
        <p>Pronosticador Mundial 2026 - Diseñado para simular todos los partidos del torneo</p>
        <p>Los datos iniciales corresponden al sorteo oficial del Mundial 2026</p>
    </footer>

    <script src="https://html2canvas.hertzen.com/dist/html2canvas.min.js"></script>
    <script>
        // Datos iniciales basados en el sorteo proporcionado
        const initialGroups = {
            'A': ['MX MEX', 'KR KOR', 'SA KSA', 'R-A'],
            'B': ['CA CAN', 'HR CRO', 'PA PAN', 'R-1'],
            'C': ['ENG', 'UV URU', 'ZA RSA', 'R-C'],
            'D': ['US USA', 'IR IRN', 'UZ UZB', 'HT HAI'],
            'E': ['AR ARG', 'AT AUT', 'QA QAT', 'R-2'],
            'F': ['NL NED', 'EC ECU', 'CT CIV', 'R-B'],
            'G': ['FR FRA', 'SN SEN', 'PY PAR', 'GH GHA'],
            'H': ['DE GER', 'AU AUS', 'DZ ALG', 'CW CUW'],
            'I': ['ES ESP', 'JP JPN', 'EG EGY', 'R-D'],
            'J': ['BE BEL', 'CH SUI', 'TN TUN', 'CV CPV'],
            'K': ['BR BRA', 'MA MAR', 'NO NOR', 'NZ NZL'],
            'L': ['PT POR', 'CO COL', 'SCO', 'JO JOR']
        };

        // Estructura para almacenar los datos del torneo
        let tournament = {
            groups: {},
            knockout: {
                roundOf32: [],
                roundOf16: [],
                quarterFinals: [],
                semiFinals: [],
                final: []
            },
            qualifiedTeams: [],
            thirdPlaceComparison: []
        };

        // Estado de la aplicación
        let appState = {
            matchesPlayed: 0,
            currentGroupIndex: 0,
            groupOrder: ['A', 'B', 'C', 'D', 'E', 'F', 'G', 'H', 'I', 'J', 'K', 'L']
        };

        // Inicializar la aplicación
        document.addEventListener('DOMContentLoaded', function() {
            initTournament();
            renderCurrentGroup();
            setupEventListeners();
            loadFromLocalStorage();
            updateSummary();
            renderGroupProgress();
        });

        // Inicializar la estructura del torneo
        function initTournament() {
            Object.keys(initialGroups).forEach(groupId => {
                tournament.groups[groupId] = {
                    teams: initialGroups[groupId],
                    matches: generateMatches(initialGroups[groupId]),
                    standings: [],
                    completed: false
                };
            });
        }

        // Generar los partidos para un grupo (todos contra todos)
        function generateMatches(teams) {
            const matches = [];
            for (let i = 0; i < teams.length; i++) {
                for (let j = i + 1; j < teams.length; j++) {
                    matches.push({
                        home: i,
                        away: j,
                        homeScore: null,
                        awayScore: null
                    });
                }
            }
            return matches;
        }

        // Renderizar el grupo actual
        function renderCurrentGroup() {
            const container = document.getElementById('current-group-container');
            const currentGroupId = appState.groupOrder[appState.currentGroupIndex];
            const group = tournament.groups[currentGroupId];
            
            calculateGroupStandings(currentGroupId);
            
            container.innerHTML = '';
            
            const groupSection = document.createElement('div');
            groupSection.className = 'group-section';
            
            // Título del grupo
            const groupTitle = document.createElement('div');
            groupTitle.className = 'group-title';
            groupTitle.innerHTML = `
                <div class="group-info">
                    <span>Grupo ${currentGroupId}</span>
                    ${group.completed ? '<span class="badge group-progress">COMPLETADO</span>' : ''}
                </div>
            `;
            
            // Tabla de clasificación
            const table = document.createElement('table');
            table.className = 'group-table';
            table.innerHTML = `
                <thead>
                    <tr>
                        <th>Equipo</th>
                        <th>Pts</th>
                        <th>PJ</th>
                        <th>PG</th>
                        <th>PE</th>
                        <th>PP</th>
                        <th>GF</th>
                        <th>GC</th>
                        <th>DG</th>
                    </tr>
                </thead>
                <tbody id="standings-${currentGroupId}">
                    <!-- Las filas se generarán dinámicamente -->
                </tbody>
            `;
            
            // Partidos del grupo
            const matchesContainer = document.createElement('div');
            matchesContainer.className = 'group-matches';
            matchesContainer.innerHTML = '<h4 style="margin: 15px 0 10px 0; font-size: 1rem;">Partidos</h4>';
            
            group.matches.forEach((match, index) => {
                const matchRow = document.createElement('div');
                matchRow.className = 'match-row';
                matchRow.innerHTML = `
                    <div class="match-teams">
                        <span>${group.teams[match.home]}</span>
                        <span>vs</span>
                        <span>${group.teams[match.away]}</span>
                    </div>
                    <div class="match-inputs">
                        <input type="number" min="0" max="20" 
                               data-group="${currentGroupId}" data-match="${index}" data-team="home" 
                               value="${match.homeScore !== null ? match.homeScore : ''}" 
                               placeholder="0">
                        <span>-</span>
                        <input type="number" min="0" max="20" 
                               data-group="${currentGroupId}" data-match="${index}" data-team="away" 
                               value="${match.awayScore !== null ? match.awayScore : ''}" 
                               placeholder="0">
                    </div>
                `;
                matchesContainer.appendChild(matchRow);
            });
            
            groupSection.appendChild(groupTitle);
            groupSection.appendChild(table);
            groupSection.appendChild(matchesContainer);
            container.appendChild(groupSection);
            
            // Renderizar la tabla de posiciones
            renderGroupStandings(currentGroupId);
            
            // Configurar eventos para los inputs de partidos
            setupMatchInputs(currentGroupId);
            
            // Actualizar botones de navegación
            updateNavigationButtons();
        }

        // Renderizar la barra de progreso de grupos
        function renderGroupProgress() {
            const progressContainer = document.getElementById('group-progress');
            progressContainer.innerHTML = '';
            
            appState.groupOrder.forEach((groupId, index) => {
                const groupItem = document.createElement('div');
                groupItem.className = 'group-progress-item';
                
                if (index === appState.currentGroupIndex) {
                    groupItem.classList.add('current');
                } else if (tournament.groups[groupId].completed) {
                    groupItem.classList.add('completed');
                }
                
                groupItem.textContent = groupId;
                groupItem.title = `Grupo ${groupId}`;
                
                groupItem.addEventListener('click', () => {
                    appState.currentGroupIndex = index;
                    renderCurrentGroup();
                    renderGroupProgress();
                });
                
                progressContainer.appendChild(groupItem);
            });
        }

        // Actualizar botones de navegación
        function updateNavigationButtons() {
            const prevBtn = document.getElementById('prevGroupBtn');
            const nextBtn = document.getElementById('nextGroupBtn');
            const currentGroupId = appState.groupOrder[appState.currentGroupIndex];
            
            // Actualizar botón anterior
            prevBtn.disabled = appState.currentGroupIndex === 0;
            
            // Actualizar botón siguiente
            if (appState.currentGroupIndex === appState.groupOrder.length - 1) {
                nextBtn.innerHTML = 'Finalizar Fase de Grupos <i class="fas fa-check"></i>';
            } else {
                nextBtn.innerHTML = 'Siguiente Grupo <i class="fas fa-arrow-right"></i>';
            }
            
            // Verificar si el grupo actual está completo
            const group = tournament.groups[currentGroupId];
            const allMatchesPlayed = group.matches.every(match => 
                match.homeScore !== null && match.awayScore !== null
            );
            
            if (allMatchesPlayed && !group.completed) {
                group.completed = true;
                saveToLocalStorage();
                renderGroupProgress();
            }
        }

        // Configurar eventos para los inputs de partidos
        function setupMatchInputs(groupId) {
            const inputs = document.querySelectorAll(`input[data-group="${groupId}"]`);
            inputs.forEach(input => {
                input.addEventListener('change', function() {
                    const groupId = this.dataset.group;
                    const matchIndex = parseInt(this.dataset.match);
                    const teamType = this.dataset.team;
                    const value = this.value === '' ? null : parseInt(this.value);
                    
                    updateMatchScore(groupId, matchIndex, teamType, value);
                    calculateGroupStandings(groupId);
                    renderGroupStandings(groupId);
                    updateThirdPlaceTable();
                    updateSummary();
                    saveToLocalStorage();
                    
                    // Verificar si el grupo está completo
                    const group = tournament.groups[groupId];
                    const allMatchesPlayed = group.matches.every(match => 
                        match.homeScore !== null && match.awayScore !== null
                    );
                    
                    if (allMatchesPlayed && !group.completed) {
                        group.completed = true;
                        renderGroupProgress();
                        updateNavigationButtons();
                        
                        // Mostrar notificación si no es el último grupo
                        if (groupId !== appState.groupOrder[appState.groupOrder.length - 1]) {
                            showNotification(`¡Grupo ${groupId} completado!`);
                        }
                    }
                });
            });
        }

        // Actualizar el marcador de un partido
        function updateMatchScore(groupId, matchIndex, teamType, score) {
            const match = tournament.groups[groupId].matches[matchIndex];
            
            if (teamType === 'home') {
                match.homeScore = score;
            } else {
                match.awayScore = score;
            }
            
            // Si ambos equipos tienen marcador, contar como partido jugado
            if (match.homeScore !== null && match.awayScore !== null) {
                appState.matchesPlayed++;
            }
        }

        // Calcular la tabla de posiciones de un grupo
        function calculateGroupStandings(groupId) {
            const group = tournament.groups[groupId];
            const teams = group.teams;
            
            // Inicializar estadísticas para cada equipo
            const standings = teams.map((team, index) => ({
                team: team,
                index: index,
                points: 0,
                played: 0,
                wins: 0,
                draws: 0,
                losses: 0,
                goalsFor: 0,
                goalsAgainst: 0,
                goalDifference: 0
            }));
            
            // Procesar cada partido
            group.matches.forEach(match => {
                if (match.homeScore !== null && match.awayScore !== null) {
                    const homeTeam = standings[match.home];
                    const awayTeam = standings[match.away];
                    
                    homeTeam.played++;
                    awayTeam.played++;
                    
                    homeTeam.goalsFor += match.homeScore;
                    homeTeam.goalsAgainst += match.awayScore;
                    
                    awayTeam.goalsFor += match.awayScore;
                    awayTeam.goalsAgainst += match.homeScore;
                    
                    if (match.homeScore > match.awayScore) {
                        homeTeam.wins++;
                        homeTeam.points += 3;
                        awayTeam.losses++;
                    } else if (match.homeScore < match.awayScore) {
                        awayTeam.wins++;
                        awayTeam.points += 3;
                        homeTeam.losses++;
                    } else {
                        homeTeam.draws++;
                        homeTeam.points += 1;
                        awayTeam.draws++;
                        awayTeam.points += 1;
                    }
                }
            });
            
            // Calcular diferencia de goles
            standings.forEach(team => {
                team.goalDifference = team.goalsFor - team.goalsAgainst;
            });
            
            // Ordenar por los criterios de desempate
            standings.sort((a, b) => {
                // 1. Puntos
                if (b.points !== a.points) return b.points - a.points;
                
                // 2. Diferencia de goles
                if (b.goalDifference !== a.goalDifference) return b.goalDifference - a.goalDifference;
                
                // 3. Goles a favor
                if (b.goalsFor !== a.goalsFor) return b.goalsFor - a.goalsFor;
                
                // 4. Orden alfabético
                return a.team.localeCompare(b.team);
            });
            
            group.standings = standings;
        }

        // Renderizar la tabla de posiciones de un grupo
        function renderGroupStandings(groupId) {
            const group = tournament.groups[groupId];
            const tbody = document.getElementById(`standings-${groupId}`);
            
            if (!tbody) return;
            
            tbody.innerHTML = '';
            
            group.standings.forEach((team, index) => {
                const row = document.createElement('tr');
                
                // Determinar si el equipo está clasificado (posiciones 1 y 2)
                let qualifiedBadge = '';
                if (index < 2) {
                    qualifiedBadge = '<span class="badge qualified" style="margin-left: 5px;">CLASIFICADO</span>';
                }
                
                row.innerHTML = `
                    <td class="team-cell">
                        <div class="team-flag">${groupId}</div>
                        <span>${team.team}</span>
                        ${qualifiedBadge}
                    </td>
                    <td><strong>${team.points}</strong></td>
                    <td>${team.played}</td>
                    <td>${team.wins}</td>
                    <td>${team.draws}</td>
                    <td>${team.losses}</td>
                    <td>${team.goalsFor}</td>
                    <td>${team.goalsAgainst}</td>
                    <td>${team.goalDifference}</td>
                `;
                
                tbody.appendChild(row);
            });
        }

        // Actualizar la tabla de mejores terceros
        function updateThirdPlaceTable() {
            const thirdPlaceTable = [];
            
            // Recolectar los terceros lugares de cada grupo
            Object.keys(tournament.groups).forEach(groupId => {
                const group = tournament.groups[groupId];
                if (group.standings.length >= 3) {
                    const thirdPlace = group.standings[2];
                    thirdPlaceTable.push({
                        group: groupId,
                        team: thirdPlace.team,
                        points: thirdPlace.points,
                        goalDifference: thirdPlace.goalDifference,
                        goalsFor: thirdPlace.goalsFor,
                        completed: group.completed
                    });
                }
            });
            
            // Ordenar por los criterios de desempate
            thirdPlaceTable.sort((a, b) => {
                if (b.points !== a.points) return b.points - a.points;
                if (b.goalDifference !== a.goalDifference) return b.goalDifference - a.goalDifference;
                if (b.goalsFor !== a.goalsFor) return b.goalsFor - a.goalsFor;
                return a.team.localeCompare(b.team);
            });
            
            tournament.thirdPlaceComparison = thirdPlaceTable;
            renderThirdPlaceTable();
        }

        // Renderizar la tabla de mejores terceros
        function renderThirdPlaceTable() {
            const thirdContent = document.getElementById('third-content');
            thirdContent.innerHTML = '';
            
            if (tournament.thirdPlaceComparison.length === 0) {
                thirdContent.innerHTML = '<p class="alert">Completa al menos un grupo para ver los terceros lugares.</p>';
                return;
            }
            
            const table = document.createElement('table');
            table.className = 'third-place-table';
            table.innerHTML = `
                <thead>
                    <tr>
                        <th>Grupo</th>
                        <th>Equipo</th>
                        <th>Pts</th>
                        <th>DG</th>
                        <th>GF</th>
                        <th>Clasifica</th>
                    </tr>
                </thead>
                <tbody>
                    <!-- Las filas se generarán dinámicamente -->
                </tbody>
            `;
            
            const tbody = table.querySelector('tbody');
            
            tournament.thirdPlaceComparison.forEach((team, index) => {
                const row = document.createElement('tr');
                const qualifies = index < 8; // Los 8 mejores se clasifican
                
                if (qualifies) {
                    row.className = 'qualified-row';
                }
                
                row.innerHTML = `
                    <td><strong>${team.group}</strong></td>
                    <td class="team-cell">
                        <div class="team-flag">${team.group}</div>
                        <span>${team.team}</span>
                        ${!team.completed ? '<span style="color: #dc3545; font-size: 0.7rem;">(pendiente)</span>' : ''}
                    </td>
                    <td><strong>${team.points}</strong></td>
                    <td>${team.goalDifference}</td>
                    <td>${team.goalsFor}</td>
                    <td>${qualifies ? '<span class="badge qualified">SÍ</span>' : 'No'}</td>
                `;
                
                tbody.appendChild(row);
            });
            
            thirdContent.appendChild(table);
        }

        // Generar el cuadro de eliminatorias
        function generateKnockoutBracket() {
            // Verificar que todos los grupos estén completados
            const incompleteGroups = appState.groupOrder.filter(groupId => 
                !tournament.groups[groupId].completed
            );
            
            if (incompleteGroups.length > 0) {
                showNotification(`Complete los grupos ${incompleteGroups.join(', ')} primero.`, 'error');
                document.querySelector('.tab[data-tab="groups"]').click();
                return;
            }
            
            // Primero, determinar los equipos clasificados
            const qualifiedTeams = [];
            
            // Agregar primeros y segundos de cada grupo
            Object.keys(tournament.groups).forEach(groupId => {
                const group = tournament.groups[groupId];
                if (group.standings.length >= 2) {
                    qualifiedTeams.push({
                        team: group.standings[0].team,
                        group: groupId,
                        position: 1
                    });
                    qualifiedTeams.push({
                        team: group.standings[1].team,
                        group: groupId,
                        position: 2
                    });
                }
            });
            
            // Agregar los 8 mejores terceros
            for (let i = 0; i < 8 && i < tournament.thirdPlaceComparison.length; i++) {
                const thirdPlace = tournament.thirdPlaceComparison[i];
                qualifiedTeams.push({
                    team: thirdPlace.team,
                    group: thirdPlace.group,
                    position: 3
                });
            }
            
            tournament.qualifiedTeams = qualifiedTeams;
            
            // Generar los partidos de la ronda de 32
            generateRoundOf32();
            
            // Renderizar el cuadro de eliminatorias
            renderKnockoutBracket();
            
            showNotification('¡Cuadro de eliminatorias generado!');
        }

        // Generar la ronda de 32
        function generateRoundOf32() {
            // Para simplificar, emparejamos equipos en el orden en que aparecen
            const teams = [...tournament.qualifiedTeams];
            tournament.knockout.roundOf32 = [];
            
            for (let i = 0; i < 16; i++) {
                tournament.knockout.roundOf32.push({
                    id: `r32-${i}`,
                    home: teams[i * 2] || null,
                    away: teams[i * 2 + 1] || null,
                    winner: null
                });
            }
            
            // Generar las siguientes rondas vacías
            tournament.knockout.roundOf16 = generateEmptyRound(8, 'r16');
            tournament.knockout.quarterFinals = generateEmptyRound(4, 'qf');
            tournament.knockout.semiFinals = generateEmptyRound(2, 'sf');
            tournament.knockout.final = generateEmptyRound(1, 'f');
        }

        // Generar una ronda vacía
        function generateEmptyRound(count, prefix) {
            const round = [];
            for (let i = 0; i < count; i++) {
                round.push({
                    id: `${prefix}-${i}`,
                    home: null,
                    away: null,
                    winner: null
                });
            }
            return round;
        }

        // Renderizar el cuadro de eliminatorias
        function renderKnockoutBracket() {
            const knockoutContent = document.getElementById('knockout-content');
            knockoutContent.innerHTML = '';
            
            if (tournament.knockout.roundOf32.length === 0) {
                knockoutContent.innerHTML = `
                    <div class="alert">
                        <strong>Genera primero el cuadro de eliminatorias</strong> completando todos los grupos 
                        y haciendo clic en "Generar Eliminatorias".
                    </div>
                `;
                return;
            }
            
            const container = document.createElement('div');
            container.className = 'knockout-container';
            
            // Ronda de 32
            if (tournament.knockout.roundOf32.length > 0) {
                const round32 = createRoundElement('Ronda de 32', tournament.knockout.roundOf32);
                container.appendChild(round32);
            }
            
            // Ronda de 16
            if (tournament.knockout.roundOf16.length > 0) {
                const round16 = createRoundElement('Octavos de Final', tournament.knockout.roundOf16);
                container.appendChild(round16);
            }
            
            // Cuartos de final
            if (tournament.knockout.quarterFinals.length > 0) {
                const quarterFinals = createRoundElement('Cuartos de Final', tournament.knockout.quarterFinals);
                container.appendChild(quarterFinals);
            }
            
            // Semifinales
            if (tournament.knockout.semiFinals.length > 0) {
                const semiFinals = createRoundElement('Semifinales', tournament.knockout.semiFinals);
                container.appendChild(semiFinals);
            }
            
            // Final
            if (tournament.knockout.final.length > 0) {
                const final = createRoundElement('Final', tournament.knockout.final);
                container.appendChild(final);
            }
            
            knockoutContent.appendChild(container);
        }

        // Crear un elemento de ronda
        function createRoundElement(title, matches) {
            const round = document.createElement('div');
            round.className = 'round';
            
            const roundTitle = document.createElement('div');
            roundTitle.className = 'round-title';
            roundTitle.innerHTML = `<i class="fas fa-trophy"></i> ${title}`;
            round.appendChild(roundTitle);
            
            matches.forEach(match => {
                const matchCard = document.createElement('div');
                matchCard.className = 'match-card';
                matchCard.id = match.id;
                
                const teamsDiv = document.createElement('div');
                teamsDiv.className = 'match-teams-knockout';
                
                // Equipo local
                const homeTeam = document.createElement('div');
                homeTeam.className = `team-knockout ${match.winner === 'home' ? 'winner' : ''}`;
                homeTeam.dataset.match = match.id;
                homeTeam.dataset.team = 'home';
                homeTeam.innerHTML = `
                    <div class="team-info">
                        <div class="team-select">${match.winner === 'home' ? '✓' : ''}</div>
                        <span>${match.home ? match.home.team : 'Por definir'}</span>
                    </div>
                    ${match.home ? `<span class="team-code">${match.home.group}${match.home.position}</span>` : ''}
                `;
                
                // Equipo visitante
                const awayTeam = document.createElement('div');
                awayTeam.className = `team-knockout ${match.winner === 'away' ? 'winner' : ''}`;
                awayTeam.dataset.match = match.id;
                awayTeam.dataset.team = 'away';
                awayTeam.innerHTML = `
                    <div class="team-info">
                        <div class="team-select">${match.winner === 'away' ? '✓' : ''}</div>
                        <span>${match.away ? match.away.team : 'Por definir'}</span>
                    </div>
                    ${match.away ? `<span class="team-code">${match.away.group}${match.away.position}</span>` : ''}
                `;
                
                teamsDiv.appendChild(homeTeam);
                teamsDiv.appendChild(awayTeam);
                matchCard.appendChild(teamsDiv);
                round.appendChild(matchCard);
                
                // Agregar eventos para seleccionar ganador
                homeTeam.addEventListener('click', () => selectKnockoutWinner(match.id, 'home'));
                awayTeam.addEventListener('click', () => selectKnockoutWinner(match.id, 'away'));
            });
            
            return round;
        }

        // Seleccionar ganador de un partido de eliminatorias
        function selectKnockoutWinner(matchId, winner) {
            // Encontrar el partido en la estructura adecuada
            let match = findMatchInKnockout(matchId);
            
            if (match && match.home && match.away) {
                match.winner = winner;
                
                // Actualizar la visualización
                const matchElement = document.getElementById(matchId);
                if (matchElement) {
                    const homeTeam = matchElement.querySelector('.team-knockout[data-team="home"]');
                    const awayTeam = matchElement.querySelector('.team-knockout[data-team="away"]');
                    
                    homeTeam.classList.remove('winner');
                    awayTeam.classList.remove('winner');
                    
                    if (winner === 'home') {
                        homeTeam.classList.add('winner');
                        homeTeam.querySelector('.team-select').textContent = '✓';
                        awayTeam.querySelector('.team-select').textContent = '';
                    } else {
                        awayTeam.classList.add('winner');
                        awayTeam.querySelector('.team-select').textContent = '✓';
                        homeTeam.querySelector('.team-select').textContent = '';
                    }
                }
                
                // Actualizar las siguientes rondas
                updateNextRound(matchId, match);
                updateSummary();
                saveToLocalStorage();
            }
        }

        // Encontrar un partido en la estructura de eliminatorias
        function findMatchInKnockout(matchId) {
            // Buscar en todas las rondas
            for (const round of ['roundOf32', 'roundOf16', 'quarterFinals', 'semiFinals', 'final']) {
                const match = tournament.knockout[round].find(m => m.id === matchId);
                if (match) return match;
            }
            return null;
        }

        // Actualizar la siguiente ronda después de un partido
        function updateNextRound(matchId, match) {
            // Determinar la ronda actual y la posición
            let round, nextRound, index, nextIndex;
            
            if (matchId.startsWith('r32-')) {
                round = 'roundOf32';
                nextRound = 'roundOf16';
                index = parseInt(matchId.split('-')[1]);
                nextIndex = Math.floor(index / 2);
            } else if (matchId.startsWith('r16-')) {
                round = 'roundOf16';
                nextRound = 'quarterFinals';
                index = parseInt(matchId.split('-')[1]);
                nextIndex = Math.floor(index / 2);
            } else if (matchId.startsWith('qf-')) {
                round = 'quarterFinals';
                nextRound = 'semiFinals';
                index = parseInt(matchId.split('-')[1]);
                nextIndex = Math.floor(index / 2);
            } else if (matchId.startsWith('sf-')) {
                round = 'semiFinals';
                index = parseInt(matchId.split('-')[1]);
                
                if (index === 0) {
                    // Primera semifinal va a la final
                    nextRound = 'final';
                    nextIndex = 0;
                } else {
                    // Segunda semifinal: el ganador va a la final
                    nextRound = 'final';
                    nextIndex = 0;
                }
            }
            
            // Actualizar el partido en la siguiente ronda
            if (nextRound && tournament.knockout[nextRound] && tournament.knockout[nextRound][nextIndex]) {
                const nextMatch = tournament.knockout[nextRound][nextIndex];
                const winnerTeam = match.winner === 'home' ? match.home : match.away;
                
                // Determinar si es local o visitante en la siguiente ronda
                if (index % 2 === 0) {
                    nextMatch.home = winnerTeam;
                } else {
                    nextMatch.away = winnerTeam;
                }
                
                // Renderizar de nuevo la siguiente ronda
                renderKnockoutBracket();
            }
        }

        // Actualizar el resumen
        function updateSummary() {
            // Contar equipos clasificados
            let qualifiedCount = 0;
            let groupsCompleted = 0;
            let knockoutMatches = 0;
            
            Object.keys(tournament.groups).forEach(groupId => {
                qualifiedCount += Math.min(2, tournament.groups[groupId].standings.length);
                if (tournament.groups[groupId].completed) {
                    groupsCompleted++;
                }
            });
            
            // Agregar los 8 mejores terceros
            qualifiedCount += Math.min(8, tournament.thirdPlaceComparison.length);
            
            // Contar partidos de eliminatorias con ganador
            ['roundOf32', 'roundOf16', 'quarterFinals', 'semiFinals', 'final'].forEach(round => {
                tournament.knockout[round].forEach(match => {
                    if (match.winner) knockoutMatches++;
                });
            });
            
            document.getElementById('qualified-count').textContent = qualifiedCount;
            document.getElementById('matches-played').textContent = appState.matchesPlayed;
            document.getElementById('groups-completed').textContent = `${groupsCompleted}/12`;
            document.getElementById('knockout-matches').textContent = knockoutMatches;
            
            // Actualizar alertas
            const alertsContainer = document.getElementById('alerts-container');
            alertsContainer.innerHTML = '';
            
            // Verificar empates en los grupos
            Object.keys(tournament.groups).forEach(groupId => {
                const group = tournament.groups[groupId];
                if (group.standings.length >= 2) {
                    const first = group.standings[0];
                    const second = group.standings[1];
                    
                    if (first.points === second.points) {
                        const alert = document.createElement('div');
                        alert.className = 'alert';
                        alert.innerHTML = `<strong>¡Empate en el Grupo ${groupId}!</strong> Revisar criterios de desempate.`;
                        alertsContainer.appendChild(alert);
                    }
                }
            });
        }

        // Configurar event listeners
        function setupEventListeners() {
            // Tabs
            document.querySelectorAll('.tab').forEach(tab => {
                tab.addEventListener('click', function() {
                    const tabId = this.dataset.tab;
                    
                    // Desactivar todas las pestañas
                    document.querySelectorAll('.tab').forEach(t => t.classList.remove('active'));
                    document.querySelectorAll('.tab-content').forEach(c => c.classList.remove('active'));
                    
                    // Activar la pestaña seleccionada
                    this.classList.add('active');
                    document.getElementById(`${tabId}-content`).classList.add('active');
                });
            });
            
            // Botón Generar Eliminatorias
            document.getElementById('generateBtn').addEventListener('click', function() {
                generateKnockoutBracket();
            });
            
            // Botón Reiniciar
            document.getElementById('resetBtn').addEventListener('click', function() {
                if (confirm('¿Estás seguro de que quieres reiniciar todos los datos? Se perderá tu pronóstico actual.')) {
                    localStorage.removeItem('worldCupPredictor');
                    location.reload();
                }
            });
            
            // Botón Capturar Resultado
            document.getElementById('downloadBtn').addEventListener('click', function() {
                showCaptureModal();
            });
            
            // Botón Resumen
            document.getElementById('summaryBtn').addEventListener('click', function() {
                showSummaryModal();
            });
            
            // Navegación entre grupos
            document.getElementById('prevGroupBtn').addEventListener('click', function() {
                if (appState.currentGroupIndex > 0) {
                    appState.currentGroupIndex--;
                    renderCurrentGroup();
                    renderGroupProgress();
                }
            });
            
            document.getElementById('nextGroupBtn').addEventListener('click', function() {
                if (appState.currentGroupIndex < appState.groupOrder.length - 1) {
                    appState.currentGroupIndex++;
                    renderCurrentGroup();
                    renderGroupProgress();
                } else {
                    // Finalizar fase de grupos
                    generateKnockoutBracket();
                    document.querySelector('.tab[data-tab="knockout"]').click();
                    showNotification('¡Fase de grupos completada!');
                }
            });
            
            // Modal de captura
            document.getElementById('closeCaptureModal').addEventListener('click', function() {
                document.getElementById('captureModal').style.display = 'none';
            });
            
            document.getElementById('generateImageBtn').addEventListener('click', function() {
                generateAndDownloadImage();
            });
            
            document.getElementById('shareImageBtn').addEventListener('click', function() {
                shareImage();
            });
            
            // Modal de resumen
            document.getElementById('closeSummaryModal').addEventListener('click', function() {
                document.getElementById('summaryModal').style.display = 'none';
            });
            
            // Cerrar modales al hacer clic fuera
            window.addEventListener('click', function(event) {
                if (event.target.id === 'captureModal') {
                    document.getElementById('captureModal').style.display = 'none';
                }
                if (event.target.id === 'summaryModal') {
                    document.getElementById('summaryModal').style.display = 'none';
                }
            });
        }

        // Mostrar modal de captura
        function showCaptureModal() {
            // Crear vista previa para captura
            const capturePreview = document.getElementById('capture-preview');
            capturePreview.innerHTML = '';
            
            // Crear contenedor para la captura
            const captureContainer = document.createElement('div');
            captureContainer.className = 'capture-container';
            
            // Obtener el campeón
            let champion = 'Por definir';
            if (tournament.knockout.final.length > 0 && tournament.knockout.final[0].winner) {
                const finalMatch = tournament.knockout.final[0];
                champion = finalMatch.winner === 'home' ? finalMatch.home.team : finalMatch.away.team;
            }
            
            // Obtener el subcampeón
            let runnerUp = 'Por definir';
            
            if (tournament.knockout.final.length > 0 && tournament.knockout.final[0].home && tournament.knockout.final[0].away) {
                const finalMatch = tournament.knockout.final[0];
                runnerUp = finalMatch.winner === 'home' ? finalMatch.away.team : finalMatch.home.team;
            }
            
            // Contar grupos completados
            const groupsCompleted = appState.groupOrder.filter(groupId => 
                tournament.groups[groupId].completed
            ).length;
            
            captureContainer.innerHTML = `
                <div class="capture-title">Mi Pronóstico Mundial 2026</div>
                <div class="capture-subtitle">Generado el ${new Date().toLocaleDateString()}</div>
                
                <div class="capture-content">
                    <div class="stat-card">
                        <div class="stat-value">${groupsCompleted}/12</div>
                        <div class="stat-label">Grupos Completados</div>
                    </div>
                    <div class="stat-card">
                        <div class="stat-value">${appState.matchesPlayed}</div>
                        <div class="stat-label">Partidos Jugados</div>
                    </div>
                </div>
                
                <div class="capture-final">
                    <h3>Final del Torneo</h3>
                    <div class="capture-winner">🏆 ${champion}</div>
                    <div style="font-size: 1.5rem; margin: 10px 0;">🥈 ${runnerUp}</div>
                </div>
                
                <div class="capture-footer">
                    <p>Generado con el Pronosticador Mundial 2026</p>
                    <p>mundial2026.com/pronosticador</p>
                </div>
            `;
            
            capturePreview.appendChild(captureContainer);
            document.getElementById('captureModal').style.display = 'flex';
        }

        // Generar y descargar imagen
        function generateAndDownloadImage() {
            const capturePreview = document.getElementById('capture-preview');
            
            html2canvas(capturePreview, {
                scale: 2,
                backgroundColor: '#ffffff',
                useCORS: true
            }).then(canvas => {
                const link = document.createElement('a');
                link.download = `pronostico_mundial2026_${new Date().toISOString().slice(0, 10)}.png`;
                link.href = canvas.toDataURL('image/png');
                link.click();
                
                showNotification('¡Imagen descargada exitosamente!');
                document.getElementById('captureModal').style.display = 'none';
            });
        }

        // Compartir imagen
        function shareImage() {
            const capturePreview = document.getElementById('capture-preview');
            
            html2canvas(capturePreview, {
                scale: 2,
                backgroundColor: '#ffffff',
                useCORS: true
            }).then(canvas => {
                canvas.toBlob(blob => {
                    const file = new File([blob], 'pronostico_mundial2026.png', { type: 'image/png' });
                    
                    if (navigator.canShare && navigator.canShare({ files: [file] })) {
                        navigator.share({
                            files: [file],
                            title: 'Mi Pronóstico Mundial 2026',
                            text: '¡Mira mi pronóstico para el Mundial 2026!'
                        });
                    } else {
                        // Fallback: descargar imagen
                        const link = document.createElement('a');
                        link.download = `pronostico_mundial2026_${new Date().toISOString().slice(0, 10)}.png`;
                        link.href = URL.createObjectURL(blob);
                        link.click();
                        showNotification('¡Imagen descargada! Compártela manualmente.');
                    }
                });
            });
        }

        // Mostrar modal de resumen
        function showSummaryModal() {
            const detailedSummary = document.getElementById('detailed-summary');
            
            // Contar grupos completados
            const groupsCompleted = appState.groupOrder.filter(groupId => 
                tournament.groups[groupId].completed
            ).length;
            
            let html = `
                <div class="summary-stats" style="grid-template-columns: repeat(2, 1fr);">
                    <div class="stat-card">
                        <div class="stat-value">${appState.matchesPlayed}</div>
                        <div class="stat-label">Partidos Jugados</div>
                    </div>
                    <div class="stat-card">
                        <div class="stat-value">${tournament.qualifiedTeams.length}</div>
                        <div class="stat-label">Equipos Clasificados</div>
                    </div>
                    <div class="stat-card">
                        <div class="stat-value">${groupsCompleted}/12</div>
                        <div class="stat-label">Grupos Completados</div>
                    </div>
                </div>
                <h4 style="margin: 20px 0 10px 0;">Progreso por Grupo</h4>
            `;
            
            // Listar estado de cada grupo
            appState.groupOrder.forEach(groupId => {
                const group = tournament.groups[groupId];
                const completed = group.completed ? '✅ Completado' : '⏳ Pendiente';
                html += `<p><strong>Grupo ${groupId}:</strong> ${completed}</p>`;
            });
            
            detailedSummary.innerHTML = html;
            document.getElementById('summaryModal').style.display = 'flex';
        }

        // Mostrar notificación
        function showNotification(message, type = 'success') {
            // Crear elemento de notificación
            const notification = document.createElement('div');
            notification.style.cssText = `
                position: fixed;
                top: 20px;
                right: 20px;
                background-color: ${type === 'error' ? 'var(--danger)' : 'var(--primary)'};
                color: ${type === 'error' ? 'white' : 'var(--dark)'};
                padding: 15px 20px;
                border-radius: var(--border-radius);
                box-shadow: var(--shadow);
                z-index: 1000;
                font-weight: 600;
                animation: slideIn 0.3s ease;
            `;
            
            notification.textContent = message;
            document.body.appendChild(notification);
            
            // Eliminar después de 3 segundos
            setTimeout(() => {
                notification.style.animation = 'slideOut 0.3s ease';
                setTimeout(() => {
                    document.body.removeChild(notification);
                }, 300);
            }, 3000);
            
            // Agregar estilos de animación si no existen
            if (!document.querySelector('#notification-styles')) {
                const style = document.createElement('style');
                style.id = 'notification-styles';
                style.textContent = `
                    @keyframes slideIn {
                        from { transform: translateX(100%); opacity: 0; }
                        to { transform: translateX(0); opacity: 1; }
                    }
                    @keyframes slideOut {
                        from { transform: translateX(0); opacity: 1; }
                        to { transform: translateX(100%); opacity: 0; }
                    }
                `;
                document.head.appendChild(style);
            }
        }

        // Guardar en localStorage
        function saveToLocalStorage() {
            const saveData = {
                tournament: tournament,
                appState: appState,
                saveDate: new Date().toISOString()
            };
            
            localStorage.setItem('worldCupPredictor', JSON.stringify(saveData));
        }

        // Cargar desde localStorage
        function loadFromLocalStorage() {
            const savedData = localStorage.getItem('worldCupPredictor');
            
            if (savedData) {
                try {
                    const parsedData = JSON.parse(savedData);
                    tournament = parsedData.tournament || tournament;
                    appState = parsedData.appState || appState;
                    
                    // Re-renderizar todo
                    renderCurrentGroup();
                    updateThirdPlaceTable();
                    if (tournament.qualifiedTeams.length > 0) {
                        renderKnockoutBracket();
                    }
                    updateSummary();
                    renderGroupProgress();
                    
                    showNotification('Pronóstico cargado desde tu última sesión');
                } catch (e) {
                    console.error('Error al cargar datos guardados:', e);
                }
            }
        }
    </script>
</body>
</html>

