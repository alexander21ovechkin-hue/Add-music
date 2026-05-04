<!DOCTYPE html>
<html lang="ru">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Music App</title>
    <style>
        body { background: #0f0f12; color: #fff; font-family: sans-serif; margin: 0; padding: 15px; padding-bottom: 120px; }
        .search-box { width: 100%; padding: 12px; border-radius: 10px; border: none; background: #1a1a20; color: #fff; margin-bottom: 20px; box-sizing: border-box; }
        .song-item { background: #1a1a20; padding: 15px; border-radius: 12px; display: flex; justify-content: space-between; align-items: center; margin-bottom: 8px; }
        .play-btn { background: #00ff88; border: none; border-radius: 50%; width: 40px; height: 40px; font-weight: bold; cursor: pointer; }
        .player-bar { position: fixed; bottom: 0; left: 0; width: 100%; background: #1e1e26; padding: 15px; border-top: 2px solid #00ff88; text-align: center; box-sizing: border-box; }
        audio { width: 100%; filter: invert(1); }
        .upload-section { margin-top: 20px; border: 2px dashed #444; padding: 15px; border-radius: 10px; text-align: center; }
        h2 { color: #00ff88; }
    </style>
</head>
<body>
    <h2>Music Player</h2>
    <input type="text" class="search-box" placeholder="Поиск песен..." id="searchInput">
    <div id="library"></div>
    <div class="upload-section">
        <p>Загрузить трек с iPhone</p>
        <input type="file" id="fileInput" accept="audio/*">
    </div>
    <div class="player-bar">
        <div id="nowPlaying" style="margin-bottom: 10px;">Выбери трек</div>
        <audio id="audioPlayer" controls></audio>
    </div>

    <script>
        const library = document.getElementById('library');
        const fileInput = document.getElementById('fileInput');
        const audioPlayer = document.getElementById('audioPlayer');
        const nowPlaying = document.getElementById('nowPlaying');
        const searchInput = document.getElementById('searchInput');
        let songs = [];

        fileInput.addEventListener('change', (e) => {
            const file = e.target.files[0];
            if (file) {
                const url = URL.createObjectURL(file);
                songs.push({ name: file.name, url: url });
                renderSongs(songs);
            }
        });

        function renderSongs(list) {
            library.innerHTML = '';
            list.forEach((song) => {
                const item = document.createElement('div');
                item.className = 'song-item';
                item.innerHTML = `<span>${song.name}</span><button class="play-btn">▶</button>`;
                item.querySelector('button').onclick = () => {
                    audioPlayer.src = song.url;
                    audioPlayer.play();
                    nowPlaying.innerText = "Играет: " + song.name;
                };
                library.appendChild(item);
            });
        }

        searchInput.addEventListener('input', (e) => {
            const query = e.target.value.toLowerCase();
            const filtered = songs.filter(s => s.name.toLowerCase().includes(query));
            renderSongs(filtered);
        });
    </script>
</body>
</html>

