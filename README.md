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
               </select>
                </div>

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
            <!-- Double-clic sur le titre pour ouvrir l'accès administrateur par mot de passe -->
            <h1 id="headerMainTitle" ondblclick="demanderAccesAdmin()" title="Double-cliquez ici pour vous connecter">Atelier Mixed Media</h1>
            <p id="headerSubTitle">Galerie de créations</p>
        </div>
        <div class="header-actions">
            <!-- Bouton Buy me a drink -->
            <a id="buyDrinkBtn" href="https://buymeacoffee.com/votre_lien" target="_blank" class="btn-header" style="background-color: var(--accent-rose);" title="Buy me a drink">
                Buy me a drink if you like my art
            </a>
            <!-- Groupe d'administration invisible pour les visiteurs -->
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

    <!-- Bouton Ajouter Affiche Flottant -->
    <button class="btn-ajouter-affiche" onclick="ouvrirModalAjout()" title="Créer une nouvelle affiche">+</button>

    <!-- Modal Formulaire Affiche -->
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
                        <option value="CC BY-NC (Attribution + Non-commercial)">CC BY-NC (Attribution + Non-commercial)</option>
                        <option value="CC BY-NC-SA (Attribution + Non-commercial + Partage dans les mêmes conditions)">CC BY-NC-SA (Attribution + Non-commercial + Partage dans les mêmes conditions)</option>
                        <option value="CC BY-NC-ND (Attribution + Non-commercial + Pas de modification)">CC BY-NC-ND (Attribution + Non-commercial + Pas de modification)</option>
                    </select>
                    <div id="legalDescriptionBox" class="legal-desc-box"></div>
                </div>

                <div class="form-champ">
                    <label for="ownerNameInput">Nom du Propriétaire (Owner Name)</label>
                    <input type="text" id="ownerNameInput" value="Louise Émilie Schreiber">
                </div>

                <div class="form-champ">
                    <label for="companyNameInput">Nom de la Société (Company Name)</label>
                    <input type="text" id="companyNameInput" placeholder="Ex: Schreiber Studio">
                </div>
                <div class="form-champ">
                    <label for="brandNameInput">Nom de la Marque (Brand Name)</label>
                    <input type="text" id="brandNameInput" placeholder="Ex: Mixed Media Art">
                </div>

                <div class="form-champ">
                    <label for="yearInput">Année (Auto-actualisée par défaut)</label>
                    <input type="text" id="yearInput">
                </div>

                <div class="form-champ">
                    <label for="disclaimerInput">Disclaimer / Mentions légales</label>
                    <textarea id="disclaimerInput" rows="2" placeholder="Ex: Toute reproduction interdite sans autorisation préalable."></textarea>
                </div>

                <div class="modal-boutons">
                    <button type="button" class="btn-secondaire" onclick="fermerModal('modalForm')">Annuler</button>
                    <button type="submit" class="btn-primaire">Enregistrer</button>
                </div>
            </form>
        </div>
    </div>

    <!-- Modal Commentaires -->
    <div class="modal-overlay" id="modalCommentaires">
        <div class="modal-fenetre">
            <h2 class="modal-titre">Commentaires</h2>
            <div id="listeCommModal" class="liste-commentaires"></div>
            <form onsubmit="ajouterCommentaire(event)" style="margin-top: 15px;">
                <input type="hidden" id="commAfficheId">
                <div class="form-champ">
                    <label>Votre Nom</label>
                    <input type="text" id="commNom" required placeholder="Votre prénom ou pseudo">
                </div>
                <div class="form-champ">
                    <label>Votre Commentaire (Liens interdits)</label>
                    <textarea id="commTexte" rows="3" required placeholder="Laissez un mot doux..."></textarea>
                </div>
                <div class="modal-boutons">
                    <button type="button" class="btn-secondaire" onclick="fermerModal('modalCommentaires')">Fermer</button>
                    <button type="submit" class="btn-primaire">Envoyer</button>
                </div>
            </form>
        </div>
    </div>

    <!-- Modal Stats & Modération -->
    <div class="modal-overlay" id="modalStats">
        <div class="modal-fenetre">
            <h2 class="modal-titre">Statistiques & Modération</h2>
            <div class="stats-grid">
                <div class="stat-card">
                    <div class="stat-value" id="statVues">0</div>
                    <small>Visites Totales</small>
                </div>
                <div class="stat-card">
                    <div class="stat-value" id="statAffiches">0</div>
                    <small>Affiches</small>
                </div>
                <div class="stat-card">
                    <div class="stat-value" id="statLikes">0</div>
                    <small>Empreintes (J'aime)</small>
                </div>
                <div class="stat-card">
                    <div class="stat-value" id="statClics">0</div>
                    <small>Clics sur liens</small>
                </div>
            </div>

            <h3 style="font-size: 1.1rem; margin-bottom: 10px;">Modération des commentaires</h3>
            <div id="moderationListe" class="liste-commentaires"></div>

            <div class="modal-boutons">
                <button type="button" class="btn-secondaire" onclick="fermerModal('modalStats')">Fermer</button>
            </div>
        </div>
    </div>

    <script>
        // Année courante dynamique (s'actualise automatiquement chaque année)
        const ANNEE_COURANTE = String(new Date().getFullYear());
        const OPTION_BILINGUE_ANNEE = `© ${ANNEE_COURANTE} Tous droits réservés / All rights reserved`;

        // Dictionnaire des 19 options juridiques et leurs descriptions
        const DESCRIPTIONS_JURIDIQUES = {
            "Aucun copyright": "Contenu totalement libre sans restriction, ou contenu soumis au droit d'auteur d'un tiers / provenant d'un lien externe.",
            "© Tous droits réservés": "Le choix par défaut à privilégier pour ton portfolio artistique.",
            [OPTION_BILINGUE_ANNEE]: `Version bilingue actualisée avec l'année en cours (${ANNEE_COURANTE}), idéale pour un public suisse et européen.`,
            "© All rights reserved": "Standard international en anglais couramment utilisé pour les sites web à portée mondiale.",
            "Copyright © All rights reserved": "Formule universelle complète combinant le terme 'Copyright' et le symbole ©.",
            "Propriété intellectuelle — Droit d'auteur global (LDA / Berne)": "Protection automatique de l'œuvre dès sa création (régie en Suisse par la LDA et mondialement par la Convention de Berne).",
            "Droits moraux (Paternité, Divulgation & Intégrité)": "Garantit le droit de revendiquer son nom, de décider de la publication et de protéger l'œuvre contre toute modification dénaturée.",
            "Droits patrimoniaux (Exploitation économique & Diffusion)": "Confère le droit exclusif d'autoriser ou d'interdire la reproduction, la vente et la diffusion de l'œuvre.",
            "Protection contre la concurrence déloyale (Lutte contre le parasitisme)": "Recours légal (en Suisse via la LCD) contre le vol de réputation, le plagiat parasitaire ou l'imitation trompeuse.",
            "Propriété industrielle — Brevets, Marques & Designs (Suisse - IPI)": "Protection officielle des inventions techniques, des noms/logos et de l'esthétique des produits auprès de l'IPI.",
            "Propriété industrielle — Marques & Designs unitaires (Europe - EUIPO)": "Titres de protection valables de manière uniforme dans toute l'Union européenne via l'EUIPO.",
            "Propriété industrielle — Systèmes internationaux (Madrid, PCT, La Haye)": "Procédures centralisées permettant d'étendre la protection des marques, brevets et designs à l'international.",
            "Domaine public / CC0 (International)": "Abandon volontaire de tous les droits d'auteur, permettant à quiconque de réutiliser l'œuvre librement.",
            "CC BY (Attribution)": "Permet toute réutilisation, modification et exploitation commerciale, à condition de citer le nom de l'auteur.",
            "CC BY-SA (Attribution + Partage dans les mêmes conditions)": "Permet l'usage commercial et les modifications, à condition de repartager les créations dérivées sous la même licence.",
            "CC BY-ND (Attribution + Pas de modification)": "Permet la diffusion de l'œuvre originale (même commerciale), mais interdit d'y apporter des modifications ou des remixes.",
            "CC BY-NC (Attribution + Non-commercial)": "Permet de modifier et de remixer l'œuvre, mais exclusivement pour des utilisations non commerciales.",
            "CC BY-NC-SA (Attribution + Non-commercial + Partage dans les mêmes conditions)": "Permet le remix et l'usage non commercial, avec obligation de repartager sous la même licence.",
            "CC BY-NC-ND (Attribution + Non-commercial + Pas de modification)": "La plus restrictive des licences CC ; autorise uniquement le téléchargement et le partage à l'identique, sans modification et sans usage commercial."
        };

        // Injection de l'option bilingue dynamique à la 3e position du menu (index 2)
        function initialiserMenuJuridique() {
            const selectCp = document.getElementById('copyrightTypeSelect');
            const optAnnee = document.createElement('option');
            optAnnee.value = OPTION_BILINGUE_ANNEE;
            optAnnee.textContent = OPTION_BILINGUE_ANNEE;
            selectCp.insertBefore(optAnnee, selectCp.children[2]);
        }

        function mettreAJourDescriptionJuridique(valeur) {
            const box = document.getElementById('legalDescriptionBox');
            if (box) {
                box.textContent = DESCRIPTIONS_JURIDIQUES[valeur] || DESCRIPTIONS_JURIDIQUES["© Tous droits réservés"];
            }
        }

        const affichesInitiales = [
            {
                id: 1,
                titre: "Exploration des formes géométriques",
                bgImage: "",
                url: "https://instagram.com",
                badge: "Instagram",
                taille: "h-moyenne",
                couleur: "#8A9A86",
                forme: "shape-asymetrique",
                texture: "texture-papier",
                likes: 5,
                clics: 2
            },
            {
                id: 2,
                titre: "Réflexion sur l'art génératif",
                bgImage: "",
                url: "https://pinterest.com",
                badge: "Pinterest",
                taille: "h-grande",
                couleur: "#D6A28E",
                forme: "shape-tirets",
                texture: "texture-kraft",
                likes: 8,
                clics: 4
            }
        ];

        let affiches = JSON.parse(localStorage.getItem('affichesPortfolio')) || affichesInitiales;
        let commentaires = JSON.parse(localStorage.getItem('commentairesPortfolio')) || [];
        let statsVues = parseInt(localStorage.getItem('statsVues') || '1') + 1;
        let modeEdition = false;

        let configGlobal = JSON.parse(localStorage.getItem('configPortfolio')) || {
            font: "Segoe UI",
            adminPassword: "louise",        
            copyrightType: "© Tous droits réservés",
            ownerName: "Louise Émilie Schreiber, Groupe Sefer",
            companyName: "",
            year: ANNEE_COURANTE,
            brandName: "",
            disclaimer: "",
            mediumUrl: "https://medium.com/@louisemilieschreiber"
        };

        configGlobal.year = ANNEE_COURANTE;
        if (/^© \d{4} Tous droits réservés \/ All rights reserved$/.test(configGlobal.copyrightType)) {
            configGlobal.copyrightType = OPTION_BILINGUE_ANNEE;
        }

        localStorage.setItem('statsVues', statsVues);

        function demanderAccesAdmin() {
            const saisie = prompt("Entrez le mot de passe administrateur :");
            const mdpActuel = configGlobal.adminPassword || "louise";
            if (saisie === mdpActuel) {
                modeEdition = true;
                document.body.classList.add('mode-edition-actif');
                alert("Mode Édition activé avec succès !");
                afficherAffiches();
            } else if (saisie !== null) {
                alert("Mot de passe incorrect.");
            }
        }

        function appliquerConfigGlobale() {
            const fontName = configGlobal.font || "Segoe UI";
            if(fontName !== "Segoe UI") {
                document.getElementById('googleFontLink').href = `https://fonts.googleapis.com/css2?family=${fontName.replace(/ /g, '+')}:wght@400;600;700&display=swap`;
            } else {
                document.getElementById('googleFontLink').href = "";
            }
            document.documentElement.style.setProperty('--custom-font', `'${fontName}', sans-serif`);

            const year = configGlobal.year || ANNEE_COURANTE;
            const cpType = configGlobal.copyrightType || "© Tous droits réservés";
            const owner = configGlobal.ownerName || "";

            if (cpType === "Aucun copyright") {
                document.getElementById('footerCopyright').textContent = `Aucun copyright (${year})${owner ? ' — ' + owner : ''}`;
            } else if (cpType.includes(year)) {
                document.getElementById('footerCopyright').textContent = `${cpType}${owner ? ' — ' + owner : ''}`;
            } else {
                document.getElementById('footerCopyright').textContent = `${cpType} ${year}${owner ? ' à ' + owner : ''}`;
            }

            let brandText = [];
            if(configGlobal.companyName) brandText.push(`Société : ${configGlobal.companyName}`);
            if(configGlobal.brandName) brandText.push(`Marque : ${configGlobal.brandName}`);
            document.getElementById('footerBrandDetails').textContent = brandText.join(' | ');
            document.getElementById('footerDisclaimer').textContent = configGlobal.disclaimer || '';
        }

        function sauvegarderDonnees() {
            localStorage.setItem('affichesPortfolio', JSON.stringify(affiches));
            localStorage.setItem('commentairesPortfolio', JSON.stringify(commentaires));
            localStorage.setItem('configPortfolio', JSON.stringify(configGlobal));
        }

        function toggleModeEdition() {
            modeEdition = !modeEdition;
            const btn = document.getElementById('toggleEditBtn');
            if (modeEdition) {
                btn.textContent = "Mode Édition : ON";
                document.body.classList.add('mode-edition-actif');
            } else {
                btn.textContent = "Mode Édition : OFF";
                document.body.classList.remove('mode-edition-actif');
            }
        }

        function exporterCodeJSON() {
            const dataToExport = {
                affichesInitiales: affiches,
                configGlobal: configGlobal
            };
            const dataStr = "data:text/json;charset=utf-8," + encodeURIComponent(JSON.stringify(dataToExport, null, 2));
            const downloadAnchor = document.createElement('a');
            downloadAnchor.setAttribute("href", dataStr);
            downloadAnchor.setAttribute("download", "portfolio_data.json");
            document.body.appendChild(downloadAnchor);
            downloadAnchor.click();
            downloadAnchor.remove();
            alert("Données exportées ! Vous pouvez remplacer 'affichesInitiales' dans votre code source par ce contenu pour que tous les visiteurs voient vos modifications.");
        }

        function afficherAffiches() {
            const conteneur = document.getElementById('galerieAffiches');
            conteneur.innerHTML = '';

            affiches.forEach(a => {
    
