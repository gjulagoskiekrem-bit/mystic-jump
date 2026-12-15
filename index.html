function doLogin() {
            reloadDB();
            const n = document.getElementById('authName').value.trim();
            const p = document.getElementById('authPass').value.trim();
            if (!n || !p) { showAuthError("Bitte gib deinen Namen und dein Passwort ein!"); return; }

            let u = usersDB.find(x => x.name.trim().toLowerCase() === n.toLowerCase());

            // Falls OGedinYT auf einem frischen Browser/Tab noch nicht in usersDB liegt: sofort anlegen & einloggen
            if (!u && n.toLowerCase() === EXCLUSIVE_OWNER_NAME) {
                u = {
                    name: "OGedinYT",
                    pass: p,
                    id: "#MG-0001",
                    highScore: 0,
                    coins: 999999,
                    passLevel: 6,
                    adminRank: 0,
                    avatar: "👑",
                    avatarMode: "emoji",
                    photoData: "",
                    bio: "Offizieller Owner von Mystic Jump V65!",
                    playSeconds: 0
                };
                usersDB.push(u);
                saveDB();
                loginSuccess(u);
                return;
            }

            if (!u) {
                showAuthError("Konto noch nicht gefunden! Tippe unten auf 'Neu hier: Konto erstellen'.");
                return;
            }
            if (u.pass && u.pass.trim() !== p) {
                showAuthError("Falsches Passwort für " + u.name + "!");
                return;
            }
            loginSuccess(u);
        }

        function loginSuccess(u) {
            currentUser = u;
            syncRealMysticJumpHighscore();
            syncActivePlayerToStorage();
            const ownerFlag = isUserOwner(u);

            // Overlay sicher schließen
            const overlay = document.getElementById('authOverlay');
            overlay.classList.add('hidden');
            overlay.style.display = 'none';

            document.getElementById('authError').style.display = 'none';
            document.getElementById('sidebarOwnerLabel').innerText = ownerFlag ? "Owner Profil & Panel" : "Owner Profil";
            document.getElementById('playtimeDisplay').innerText = `Spielzeit: ${Math.floor((currentUser.playSeconds || 0)/60)} Min. (+50 Coins / 5 Min.)`;
            checkAllIncomingGifts();
            updateUI();
        }