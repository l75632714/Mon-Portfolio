<!DOCTYPE html>
<html lang="fr">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Louise Émilie Schreiber - Mon Portfolio Atelier Mixed Media</title>
    <!-- Import Google Fonts dynamique -->
    <link id="googleFontLink" rel="stylesheet">
    <style>
        :root {
            --bg-color: #F7F5F0;
            --text-color: #2C3E50;
            --accent-sage: #8A9A86;
            --accent-sand: #D4B996;
            --accent-rose: #D6A28E;
            --accent-blue: #9FB1C1;
            --card-bg: #FFFFFF;
            --custom-font: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
        }

        * {
            box-sizing: border-box;
            margin: 0;
            padding: 0;
        }

        body {
            background-color: var(--bg-color);
            color: var(--text-color);
            font-family: var(--custom-font);
            padding: 40px 20px 20px 20px;
            position: relative;
            min-height: 100vh;
            display: flex;
            flex-direction: column;
        }

        /* En-tête */
        header {
            max-width: 1200px;
            width: 100%;
            margin: 0 auto 40px auto;
            display: flex;
            justify-content: space-between;
            align-items: center;
            border-bottom: 2px solid var(--text-color);
            padding-bottom: 20px;
            flex-wrap: wrap;
            gap: 15px;
        }

        .header-titles h1 {
            font-size: 2.2rem;
            letter-spacing: -0.5px;
            cursor: pointer; /* Double-clic ici pour l'accès admin */
        }

        .header-titles p {
            font-size: 1rem;
            opacity: 0.8;
            margin-top: 4px;
        }

        .header-actions {
            display: flex;
            gap: 10px;
            flex-wrap: wrap;
            align-items: center;
        }

        .btn-header {
            background-color: var(--accent-sage);
            color: white;
            border: 2px solid var(--text-color);
            padding: 10px 16px;
            font-weight: bold;
            border-radius: 4px;
            cursor: pointer;
            box-shadow: 3px 3px 0px var(--text-color);
            transition: all 0.2s ease;
            text-decoration: none;
            display: inline-flex;
            align-items: center;
            gap: 6px;
            font-size: 0.9rem;
        }

        .btn-header:hover {
            transform: translate(-2px, -2px);
            box-shadow: 5px 5px 0px var(--text-color);
        }

        /* Admin & Stats masqués par défaut hors mode édition */
        #adminControlsGroup {
            display: none;
            gap: 10px;
            align-items: center;
        }
        .mode-edition-actif #adminControlsGroup {
            display: inline-flex;
        }

        /* Grille Masonry d'Affiches */
        .grid-affiches {
            column-count: 3;
            column-gap: 24px;
            max-width: 1200px;
            width: 100%;
            margin: 0 auto;
            flex: 1;
        }

        @media (max-width: 900px) { .grid-affiches { column-count: 2; } }
        @media (max-width: 600px) { .grid-affiches { column-count: 1; } }

        /* Composant Affiche */
        .affiche-wrapper {
            break-inside: avoid;
            margin-bottom: 24px;
            display: block;
        }

        .affiche {
            background-color: var(--card-bg);
            border: 2px solid var(--text-color);
            box-shadow: 4px 4px 0px var(--text-color);
            position: relative;
            transition: transform 0.2s ease, box-shadow 0.2s ease;
            overflow: hidden;
        }

        .affiche:hover {
            transform: translate(-2px, -2px);
            box-shadow: 6px 6px 0px var(--text-color);
        }

        /* Formes de cadre & Variations de lignes */
        .shape-droite { border-radius: 4px; border-style: solid; }
        .shape-tirets { border-radius: 4px; border-style: dashed; border-width: 3px; }
        .shape-pointilles { border-radius: 4px; border-style: dotted; border-width: 3px; }
        .shape-asymetrique { border-radius: 24px 4px 18px 4px; border-style: solid; }
        .shape-organique { border-radius: 40px 15px 35px 20px / 20px 35px 15px 40px; border-style: solid; }
        .shape-polaroid { border-radius: 2px; padding: 12px 12px 0 12px; background: #fff; border-style: solid; }
        /* Textures */
        .texture-lisse { background-image: none; }
        .texture-papier {
            background-image: radial-gradient(#000000 0.5px, transparent 0.5px);
            background-size: 8px 8px;
            background-color: rgba(255, 255, 255, 0.95);
            background-blend-mode: overlay;
        }
        .texture-kraft {
            background-color: #E8D3B9;
            background-image: repeating-linear-gradient(45deg, rgba(0,0,0,0.02) 0px, rgba(0,0,0,0.02) 2px, transparent 2px, transparent 4px);
        }
        .texture-grain {
            background-image: repeating-radial-gradient(circle at 17% 32%, rgba(0,0,0,0.05), rgba(0,0,0,0.05) 1px, transparent 1px, transparent 100px);
        }
        .texture-rayures {
            background-image: repeating-linear-gradient(0deg, rgba(0,0,0,0.03), rgba(0,0,0,0.03) 1px, transparent 1px, transparent 10px);
        }
        .texture-carreaux {
            background-image: linear-gradient(rgba(0,0,0,0.04) 1px, transparent 1px), linear-gradient(90deg, rgba(0,0,0,0.04) 1px, transparent 1px);
            background-size: 15px 15px;
        }

        /* Zone visuel de l'affiche */
        .affiche-visuel {
            width: 100%;
            display: flex;
            align-items: center;
            justify-content: center;
            color: white;
            font-weight: bold;
            font-size: 1.2rem;
            text-align: center;
            padding: 20px;
            background-position: center;
            background-size: cover;
            position: relative;
            cursor: pointer;
        }

        .affiche-visuel span {
            background: rgba(0, 0, 0, 0.4);
            padding: 6px 12px;
            border-radius: 4px;
            backdrop-filter: blur(2px);
        }

        .h-petite { height: 180px; }
        .h-moyenne { height: 260px; }
        .h-grande { height: 350px; }

        /* Icone lien externe */
        .affiche-link-icon {
            position: absolute;
            top: 8px;
            left: 8px;
            background: rgba(255, 255, 255, 0.9);
            border: 1.5px solid var(--text-color);
            border-radius: 50%;
            width: 26px;
            height: 26px;
            display: flex;
            align-items: center;
            justify-content: center;
            font-size: 0.75rem;
            color: var(--text-color);
        }

        /* Contenu de l'affiche */
        .affiche-corps {
            padding: 16px;
            border-top: 2px solid var(--text-color);
        }

        .affiche-titre {
            font-size: 1.1rem;
            margin-bottom: 10px;
            font-weight: 700;
        }

        .affiche-footer {
            display: flex;
            justify-content: space-between;
            align-items: center;
            margin-top: 10px;
        }

        .affiche-badge {
            display: inline-block;
            padding: 4px 10px;
            border-radius: 3px;
            font-size: 0.75rem;
            font-weight: bold;
            text-transform: uppercase;
            border: 1.5px solid var(--text-color);
            box-shadow: 2px 2px 0px var(--text-color);
        }

        /* Barre d'interaction */
        .affiche-interactions {
            display: flex;
            gap: 8px;
            align-items: center;
        }

        .btn-interact {
            background: white;
            border: 1.5px solid var(--text-color);
            padding: 4px 8px;
            font-size: 0.85rem;
            font-weight: bold;
            cursor: pointer;
            border-radius: 4px;
            display: flex;
            align-items: center;
            gap: 5px;
            box-shadow: 2px 2px 0px var(--text-color);
            transition: all 0.15s ease;
        }

        .btn-interact svg {
            width: 15px;
            height: 15px;
            fill: none;
            stroke: var(--text-color);
            stroke-width: 2;
            stroke-linecap: round;
            stroke-linejoin: round;
        }

        .btn-interact:hover {
            transform: translateY(-1px);
            background: var(--bg-color);
        }

        /* Commandes d'édition */
        .affiche-actions {
            position: absolute;
            top: 10px;
            right: 10px;
            display: none;
            gap: 6px;
            z-index: 10;
        }

        .mode-edition-actif .affiche-actions {
            display: flex;
        }

        .btn-action {
            background: white;
            border: 1.5px solid var(--text-color);
            padding: 4px 8px;
            font-size: 0.75rem;
            font-weight: bold;
            cursor: pointer;
            border-radius: 3px;
            box-shadow: 2px 2px 0px var(--text-color);
        }

        /* Bouton Ajouter Affiche Flottant */
        .btn-ajouter-affiche {
            position: fixed;
            bottom: 30px;
            right: 30px;
            width: 60px;
            height: 60px;
            border-radius: 50%;
            background-color: var(--accent-rose);
            color: white;
            font-size: 2rem;
            border: 2px solid var(--text-color);
            box-shadow: 4px 4px 0px var(--text-color);
            cursor: pointer;
            display: none;
            align-items: center;
            justify-content: center;
            transition: all 0.2s ease;
            z-index: 99;
        }

        .mode-edition-actif .btn-ajouter-affiche {
            display: flex;
        }

        /* Pied de page */
        footer {
            max-width: 1200px;
            width: 100%;
            margin: 60px auto 0 auto;
            padding-top: 20px;
            border-top: 2px solid var(--text-color);
            text-align: center;
            font-size: 0.9rem;
            font-weight: 600;
            color: var(--text-color);
            opacity: 0.85;
            display: flex;
            flex-direction: column;
            gap: 6px;
        }

        /* Modals */
        .modal-overlay {
            position: fixed;
            top: 0; left: 0; right: 0; bottom: 0;
            background: rgba(0,0,0,0.5);
            display: none;
            align-items: center;
            justify-content: center;
            z-index: 1000;
        }

        .modal-fenetre {
            background: var(--bg-color);
            border: 2px solid var(--text-color);
            box-shadow: 8px 8px 0px var(--text-color);
            width: 90%;
            max-width: 580px;
            padding: 24px;
            border-radius: 8px;
            max-height: 90vh;
            overflow-y: auto;
        }

        .modal-titre {
            font-size: 1.4rem;
            margin-bottom: 16px;
            border-bottom: 2px solid var(--text-color);
            padding-bottom: 8px;
        }

        .form-champ { margin-bottom: 14px; }
        .form-champ label {
            display: block;
            font-size: 0.85rem;
            font-weight: bold;
            margin-bottom: 4px;
            text-transform: uppercase;
        }
        .form-champ input, .form-champ select, .form-champ textarea {
            width: 100%;
            padding: 8px;
            border: 2px solid var(--text-color);
            border-radius: 4px;
            font-family: inherit;
        }

        .legal-desc-box {
            margin-top: 8px;
            padding: 10px 12px;
            background: #FFFFFF;
            border: 1.5px solid var(--text-color);
            border-left: 4px solid var(--accent-sage);
            border-radius: 4px;
            font-size: 0.85rem;
            line-height: 1.4;
            color: var(--text-color);
        }

        .color-picker-row {
            display: flex;
            gap: 10px;
            align-items: center;
        }

        .color-picker-row input[type="color"] {
            width: 50px;
            height: 40px;
            padding: 2px;
            cursor: pointer;
        }

        .modal-boutons {
            display: flex;
            justify-content: flex-end;
            gap: 12px;
            margin-top: 20px;
        }

        .btn-secondaire {
            background: white;
            border: 2px solid var(--text-color);
            padding: 8px 16px;
            font-weight: bold;
            cursor: pointer;
            border-radius: 4px;
        }

        .btn-primaire {
            background: var(--accent-sage);
            color: white;
            border: 2px solid var(--text-color);
            padding: 8px 16px;
            font-weight: bold;
            cursor: pointer;
            border-radius: 4px;
            box-shadow: 2px 2px 0px var(--text-color);
        }

        .stats-grid {
            display: grid;
            grid-template-columns: 1fr 1fr;
            gap: 12px;
            margin-bottom: 20px;
        }
        .stat-card {
            background: white;
            border: 2px solid var(--text-color);
            padding: 12px;
            border-radius: 4px;
            text-align: center;
        }
        .stat-value {
            font-size: 1.6rem;
            font-weight: bold;
            color: var(--accent-sage);
        }

        .liste-commentaires {
            margin-top: 15px;
            max-height: 250px;
            overflow-y: auto;
        }
        .comm-item {
            background: white;
            border: 1.5px solid var(--text-color);
            padding: 8px 12px;
            margin-bottom: 8px;
            border-radius: 4px;
            font-size: 0.9rem;
        }
        .comm-auteur { font-weight: bold; font-size: 0.8rem; margin-bottom: 2px; }
        .comm-actions { display: flex; gap: 6px; margin-top: 4px; }
    </style>
</head>
<body>

    <header>
        <div class="header-titles">
            <h1 id="headerMainTitle" ondblclick="demanderAccesAdmin()" title="Double-cliquez ici pour vous connecter">Atelier Mixed Media</h1>
            <p id="headerSubTitle">Galerie de créations</p>
        </div>
        <div class="header-actions">
            <a id="buyDrinkBtn" href="https://buymeacoffee.com/votre_lien" target="_blank" class="btn-header" style="background-color: var(--accent-rose);" title="Buy me a drink">
                Buy me a drink if you like my art
            </a>
            <div id="adminControlsGroup">
                <button class="btn-header" style="background-color: var(--accent-sand);" id="btnAdminPanneau" onclick="ouvrirStats()">Stats & Modération</button>
                <button class="btn-header" id="toggleEditBtn" onclick="toggleModeEdition()" style="background-color: var(--accent-rose);">Mode Édition : ON</button>
                <button class="btn-header" style="background-color: #333; color: #fff;" onclick="exporterCodeJSON()">Exporter JSON</button>
            </div>
        </div>
    </header>

    <main class="grid-affiches" id="galerieAffiches"></main>

    <footer>
        <div id="footerCopyright"></div>
        <div id="footerBrandDetails" style="font-size: 0.8rem; opacity: 0.8;"></div>
        <div id="footerDisclaimer" style="font-size: 0.75rem; opacity: 0.7;"></div>
    </footer>

    <button class="btn-ajouter-affiche" onclick="ouvrirModalAjout()" title="Créer une nouvelle affiche">+</button>

    <div class="modal-overlay" id="modalForm">
        <div class="modal-fenetre">
            <h2 class="modal-titre" id="modalTitreText">Nouvelle Affiche</h2>
            <form id="afficheForm" onsubmit="sauvegarderAffiche(event)">
                <input type="hidden" id="afficheId">
                
                <div class="form-champ">
                    <label for="titreInput">Titre de l'affiche</label>
                    <input type="text" id="titreInput" required placeholder="Ex: Composition géométrique n°4">
                </div>

                <div class="form-champ">
                    <label for="bgImageInput">URL de l'image ou du GIF</label>
                    <input type="url" id="bgImageInput" placeholder="https://... (.jpg, .png, .gif)">
                </div>

                <div class="form-champ">
                    <label for="urlInput">Lien Web externe / Réseau Social (Cliquable)</label>
                    <input type="url" id="urlInput" placeholder="https://instagram.com/..., https://pinterest.com/...">
                </div>

                <div class="form-champ">
                    <label for="badgeInput">Type de contenu (Badge)</label>
                    <input type="text" id="badgeInput" required placeholder="Ex: Instagram, GIF, Article...">
                </div>

                <div class="form-champ">
                    <label for="tailleSelect">Format de l'affiche</label>
                    <select id="tailleSelect">
                        <option value="h-petite">Petite hauteur</option>
                        <option value="h-moyenne" selected>Hauteur moyenne</option>
                        <option value="h-grande">Grande hauteur</option>
                    </select>
                </div>

                <div class="form-champ">
                    <label for="couleurSelect">Couleur de fond (Palette libre)</label>
                    <div class="color-picker-row">
                        <input type="color" id="couleurPicker" value="#8A9A86" oninput="document.getElementById('couleurSelect').value = this.value;">
                        <input type="text" id="couleurSelect" value="#8A9A86" placeholder="#HEX ou nom de couleur">
                    </div>
                </div>
                <div class="form-champ">
                    <label for="harmonieSelect">Harmonie chromatique automatique</label>
                    <select id="harmonieSelect" onchange="appliquerHarmonie(this.value)">
                        <option value="">-- Choisir une harmonie --</option>
                        <option value="complementaire">2 Couleurs (Complémentaire)</option>
                        <option value="triadique">3 Couleurs (Triadique)</option>
                        <option value="tetradique">4 Couleurs (Tétradique)</option>
                    </select>
                    <small id="harmonieDetails" style="display:block; margin-top:4px; font-size:0.75rem; opacity:0.8;"></small>
                </div>

                <div class="form-champ">
                    <label for="formeSelect">Forme du cadre et variations de lignes</label>
                    <select id="formeSelect">
                        <option value="shape-droite">Lignes droites nettes (Solide)</option>
                        <option value="shape-tirets">Lignes discontinues (Tirets)</option>
                        <option value="shape-pointilles">Lignes discontinues (Pointillés)</option>
                        <option value="shape-asymetrique">Coins asymétriques</option>
                        <option value="shape-organique">Forme organique (Blob)</option>
                        <option value="shape-polaroid">Format Polaroid</option>
                    </select>
                </div>

                <div class="form-champ">
                    <label for="textureSelect">Texture de surface</label>
                    <select id="textureSelect">
                        <option value="texture-papier">Effet Papier Grainé</option>
                        <option value="texture-kraft">Effet Papier Kraft</option>
                        <option value="texture-grain">Effet Grain Photo</option>
                        <option value="texture-rayures">Effet Rayures fines</option>
                        <option value="texture-carreaux">Effet Carreaux / Grille</option>
                        <option value="texture-lisse">Lisse / Sans texture</option>
                    </select>
                </div>

                <hr style="margin: 20px 0; border: 1px solid var(--text-color);">
                <h3 style="font-size: 1rem; margin-bottom: 10px;">Paramètres globaux du Portfolio</h3>

                <div class="form-champ">
                    <label for="googleFontSelect">Police Google Fonts</label>
                    <select id="googleFontSelect" onchange="changerPoliceGoogle(this.value)">
                        <option value="Segoe UI">Segoe UI (Défaut)</option>
                        <option value="Playfair Display">Playfair Display</option>
                        <option value="Cormorant Garamond">Cormorant Garamond</option>
                        <option value="Montserrat">Montserrat</option>
                        <option value="Oswald">Oswald</option>
                        <option value="Cinzel">Cinzel</option>
                        <option value="Raleway">Raleway</option>
                        <option value="Quicksand">Quicksand</option>
                        <option value="Space Mono">Space Mono</option>
                    </select>
                </div>

                <div class="form-champ">
                    <label for="mediumUrlInput">Lien du profil Medium</label>
                    <input type="url" id="mediumUrlInput" value="https://medium.com/@louisemilieschreiber" placeholder="https://medium.com/@votre-profil">
                </div>

                <div class="form-champ">
                    <label for="adminPasswordInput">Mot de passe Administrateur</label>
                    <input type="text" id="adminPasswordInput" placeholder="Modifier votre mot de passe admin">
                </div>

                <div class="form-champ">
                    <label for="copyrightTypeSelect">Régime juridique & Propriété intellectuelle (19 options)</label>
                    <select id="copyrightTypeSelect" onchange="mettreAJourDescriptionJuridique(this.value)">
                        <option value="Aucun copyright">Aucun copyright (Libre de droits ou contenu tiers / lien posté)</option>
                        <option value="© Tous droits réservés">© Tous droits réservés</option>
                        <option value="© All rights reserved">© All rights reserved</option>
                        <option value="Copyright © All rights reserved">Copyright © All rights reserved</option>
                        <option value="Propriété intellectuelle — Droit d'auteur global (LDA / Berne)">Propriété intellectuelle — Droit d'auteur global (LDA / Berne)</option>
                        <option value="Droits moraux (Paternité, Divulgation & Intégrité)">Droits moraux (Paternité, Divulgation & Intégrité)</option>
                        <option value="Droits patrimoniaux (Exploitation économique & Diffusion)">Droits patrimoniaux (Exploitation économique & Diffusion)</option>
                        <option value="Protection contre la concurrence déloyale (Lutte contre le parasitisme)">Protection contre la concurrence déloyale (Lutte contre le parasitisme)</option>
                        <option value="Propriété industrielle — Brevets, Marques & Designs (Suisse - IPI)">Propriété industrielle — Brevets, Marques & Designs (Suisse - IPI)</option>
                        <option value="Propriété industrielle — Marques & Designs unitaires (Europe - EUIPO)">Propriété industrielle — Marques & Designs unitaires (Europe - EUIPO)</option>
                        <option value="Propriété industrielle — Systèmes internationaux (Madrid, PCT, La Haye)">Propriété industrielle — Systèmes internationaux (Madrid, PCT, La Haye)</option>
                        <option value="Domaine public / CC0 (International)">Domaine public / CC0 (International)</option>
                        <option value="CC BY (Attribution)">CC BY (Attribution)</option>
                        <option value="CC BY-SA (Attribution + Partage dans les mêmes conditions)">CC BY-SA (Attribution + Partage dans les mêmes conditions)</option>
                        <option value="CC BY-ND (Attribution + Pas de modification)">CC BY-ND (Attribution + Pas de modification)</option>
                        <option value="CC B
                        wrapper.appendChild(el);
                conteneur.appendChild(wrapper);
            });
        }

        function appliquerHarmonie(type) {
            const baseHex = document.getElementById('couleurSelect').value || '#8A9A86';
            const details = document.getElementById('harmonieDetails');
            if(!baseHex.startsWith('#')) return;

            let r = parseInt(baseHex.slice(1,3), 16)/255;
            let g = parseInt(baseHex.slice(3,5), 16)/255;
            let b = parseInt(baseHex.slice(5,7), 16)/255;
            let max = Math.max(r, g, b), min = Math.min(r, g, b);
            let h, s, l = (max + min) / 2;

            if(max === min) { h = s = 0; }
            else {
                let d = max - min;
                s = l > 0.5 ? d / (2 - max - min) : d / (max + min);
                switch(max) {
                    case r: h = (g - b) / d + (g < b ? 6 : 0); break;
                    case g: h = (b - r) / d + 2; break;
                    case b: h = (r - g) / d + 4; break;
                }
                h /= 6;
            }
            let hue = Math.round(h * 360);

            if(type === 'complementaire') {
                let compHue = (hue + 180) % 360;
                details.textContent = `Complémentaire suggérée (Hue ${compHue}°). Utilisez le sélecteur pour ajuster.`;
            } else if(type === 'triadique') {
                let h1 = (hue + 120) % 360;
                let h2 = (hue + 240) % 360;
                details.textContent = `Triadique suggérée (Hues ${h1}° et ${h2}°).`;
            } else if(type === 'tetradique') {
                let h1 = (hue + 90) % 360;
                let h2 = (hue + 180) % 360;
                let h3 = (hue + 270) % 360;
                details.textContent = `Tétradique suggérée (Hues ${h1}°, ${h2}°, ${h3}°).`;
            } else {
                details.textContent = '';
            }
        }

        function changerPoliceGoogle(fontName) {
            if(fontName !== "Segoe UI") {
                document.getElementById('googleFontLink').href = `https://fonts.googleapis.com/css2?family=${fontName.replace(/ /g, '+')}:wght@400;600;700&display=swap`;
            } else {
                document.getElementById('googleFontLink').href = "";
            }
            document.documentElement.style.setProperty('--custom-font', `'${fontName}', sans-serif`);
        }

        function likerAffiche(id) {
            const a = affiches.find(item => item.id === id);
            if (a) {
                a.likes = (a.likes || 0) + 1;
                sauvegarderDonnees();
                afficherAffiches();
            }
        }

        function partagerAffiche(titre, url) {
            const lienPartage = url || window.location.href;
            if (navigator.share) {
                navigator.share({ title: titre, url: lienPartage });
            } else {
                navigator.clipboard.writeText(lienPartage);
                alert("Lien de l'affiche copié dans le presse-papier !");
            }
        }

        function ouvrirLien(id, url) {
            if (!url || modeEdition) return;
            const a = affiches.find(item => item.id === id);
            if (a) {
                a.clics = (a.clics || 0) + 1;
                sauvegarderDonnees();
            }
            window.open(url, '_blank');
        }

        function verifierLiensIntegrees(texte) {
            const regexLien = /(https?:\/\/|www\.|[a-zA-Z0-9-]+\.[a-zA-Z]{2,})/i;
            return regexLien.test(texte);
        }

        function ajouterCommentaire(e) {
            e.preventDefault();
            const id = parseInt(document.getElementById('commAfficheId').value);
            const nom = document.getElementById('commNom').value;
            const texte = document.getElementById('commTexte').value;

            if (verifierLiensIntegrees(texte) || verifierLiensIntegrees(nom)) {
                alert("Désolé, les liens web ne sont pas autorisés dans les commentaires.");
                return;
            }

            commentaires.push({
                id: Date.now(),
                afficheId: id,
                auteur: nom,
                texte: texte,
                statut: 'en_attente'
            });

            sauvegarderDonnees();
            alert("Commentaire envoyé ! Il apparaîtra après modération.");
            document.getElementById('commTexte').value = '';
            fermerModal('modalCommentaires');
        }

        function ouvrirCommentaires(id) {
            document.getElementById('commAfficheId').value = id;
            const commsAffiche = commentaires.filter(c => c.afficheId === id && c.statut === 'approuve');
            const listeEl = document.getElementById('listeCommModal');
            
            listeEl.innerHTML = commsAffiche.length ? '' : '<p style="opacity: 0.7;">Aucun commentaire pour l\'instant.</p>';
            commsAffiche.forEach(c => {
                listeEl.innerHTML += `
                    <div class="comm-item">
                        <div class="comm-auteur">${c.auteur}</div>
                        <div>${c.texte}</div>
                    </div>
                `;
            });
            document.getElementById('modalCommentaires').style.display = 'flex';
        }

        function ouvrirStats() {
            document.getElementById('statVues').textContent = localStorage.getItem('statsVues') || 1;
            document.getElementById('statAffiches').textContent = affiches.length;
            document.getElementById('statLikes').textContent = affiches.reduce((acc, a) => acc + (a.likes || 0), 0);
            document.getElementById('statClics').textContent = affiches.reduce((acc, a) => acc + (a.clics || 0), 0);

            const modEl = document.getElementById('moderationListe');
            modEl.innerHTML = commentaires.length ? '' : '<p style="opacity: 0.7;">Aucun commentaire à modérer.</p>';
            
            commentaires.forEach(c => {
                modEl.innerHTML += `
                    <div class="comm-item">
                        <div class="comm-auteur">${c.auteur} - <small>Statut: ${c.statut}</small></div>
                        <div>${c.texte}</div>
                        <div class="comm-actions">
                            ${c.statut !== 'approuve' ? `<button class="btn-action" onclick="changerStatutComm(${c.id}, 'approuve')">Approuver</button>` : ''}
                            <button class="btn-action" style="color:red;" onclick="supprimerComm(${c.id})">Supprimer</button>
                        </div>
                    </div>
                `;
            });

            document.getElementById('modalStats').style.display = 'flex';
        }

        function changerStatutComm(id, statut) {
            const c = commentaires.find(item => item.id === id);
            if (c) {
                c.statut = statut;
                sauvegarderDonnees();
                ouvrirStats();
                afficherAffiches();
            }
        }

        function supprimerComm(id) {
            commentaires = commentaires.filter(item => item.id !== id);
            sauvegarderDonnees();
            ouvrirStats();
            afficherAffiches();
        }

        function chargerConfigDansFormulaire() {
            document.getElementById('googleFontSelect').value = configGlobal.font;
            document.getElementById('mediumUrlInput').value = configGlobal.mediumUrl || "https://medium.com/@louisemilieschreiber";
            document.getElementById('adminPasswordInput').value = configGlobal.adminPassword || "louise";

            const selectCp = document.getElementById('copyrightTypeSelect');
            const valeurCp = DESCRIPTIONS_JURIDIQUES[configGlobal.copyrightType] ? configGlobal.copyrightType : "© Tous droits réservés";
            selectCp.value = valeurCp;
            mettreAJourDescriptionJuridique(valeurCp);

            document.getElementById('ownerNameInput').value = configGlobal.ownerName;
            document.getElementById('companyNameInput').value = configGlobal.companyName;
            document.getElementById('brandNameInput').value = configGlobal.brandName;
            document.getElementById('yearInput').value = configGlobal.year || ANNEE_COURANTE;
            document.getElementById('disclaimerInput').value = configGlobal.disclaimer;
        }

        function ouvrirModalAjout() {
            document.getElementById('afficheForm').reset();
            document.getElementById('afficheId').value = '';
            document.getElementById('modalTitreText').textContent = 'Nouvelle Affiche';
            chargerConfigDansFormulaire();
            document.getElementById('modalForm').style.display = 'flex';
        }

        function editerAffiche(e, id) {
            e.stopPropagation();
            const a = affiches.find(item => item.id === id);
            if (!a) return;

            document.getElementById('afficheId').value = a.id;
            document.getElementById('titreInput').value = a.titre;
            document.getElementById('bgImageInput').value = a.bgImage || '';
            document.getElementById('urlInput').value = a.url || '';
            document.getElementById('badgeInput').value = a.badge;
            document.getElementById('tailleSelect').value = a.taille;
            document.getElementById('couleurSelect').value = a.couleur;
            if(a.couleur.startsWith('#')) {
                document.getElementById('couleurPicker').value = a.couleur;
            }
            document.getElementById('formeSelect').value = a.forme;
            document.getElementById('textureSelect').value = a.texture;

            chargerConfigDansFormulaire();

            document.getElementById('modalTitreText').textContent = 'Modifier l\'Affiche';
            document.getElementById('modalForm').style.display = 'flex';
        }

        function fermerModal(id) { document.getElementById(id).style.display = 'none'; }

        function sauvegarderAffiche(e) {
            e.preventDefault();
            const id = document.getElementById('afficheId').value;
            const nouvelleAffiche = {
                id: id ? parseInt(id) : Date.now(),
                titre: document.getElementById('titreInput').value,
                bgImage: document.getElementById('bgImageInput').value,
                url: document.getElementById('urlInput').value,
                badge: document.getElementById('badgeInput').value,
                taille: document.getElementById('tailleSelect').value,
                couleur: document.getElementById('couleurSelect').value,
                forme: document.getElementById('formeSelect').value,
                texture: document.getElementById('textureSelect').value,
                likes: id ? (affiches.find(a => a.id === parseInt(id))?.likes || 0) : 0,
                clics: id ? (affiches.find(a => a.id === parseInt(id))?.clics || 0) : 0
            };

            const nouveauMdp = document.getElementById('adminPasswordInput').value;

            configGlobal = {
                font: document.getElementById('googleFontSelect').value,
                mediumUrl: document.getElementById('mediumUrlInput') ? document.getElementById('mediumUrlInput').value : "https://medium.com/@louisemilieschreiber",
                adminPassword: nouveauMdp ? nouveauMdp : (configGlobal.adminPassword || "louise"),
                copyrightType: document.getElementById('copyrightTypeSelect').value,
                ownerName: document.getElementById('ownerNameInput').value,
                companyName: document.getElementById('companyNameInput').value,
                brandName: document.getElementById('brandNameInput').value,
                year: document.getElementById('yearInput').value || ANNEE_COURANTE,
                disclaimer: document.getElementById('disclaimerInput').value
            };

            if (id) {
                const index = affiches.findIndex(item => item.id === parseInt(id));
                affiches[index] = nouvelleAffiche;
            } else {
                affiches.push(nouvelleAffiche);
            }

            sauvegarderDonnees();
            appliquerConfigGlobale();
            afficherAffiches();
            fermerModal('modalForm');
        }

        function supprimerAffiche(e, id) {
            e.stopPropagation();
            if (confirm("Supprimer cette affiche ?")) {
                affiches = affiches.filter(item => item.id !== id);
                commentaires = commentaires.filter(c => c.afficheId !== id);
                sauvegarderDonnees();
                afficherAffiches();
            }
        }

        modeEdition = false;
        document.body.classList.remove('mode-edition-actif');

        initialiserMenuJuridique();
        appliquerConfigGlobale();
        afficherAffiches();
    </script>
</body>
</html>
