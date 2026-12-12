# План реализации: Музыкальный контент и поиск музыки

Данный документ содержит подробный технический план реализации всех задач из раздела **«Музыкальный контент и поиск музыки»** файла [TODO.md](../TODO.md), а также перенос и адаптацию наработок из ветки `feature/artist-video-clips`.

---

## 1. Текущий статус задач

| Пункт в TODO.md | Статус | Где находится / Что требуется |
| :--- | :---: | :--- |
| **Добавить раздел с видеоклипами артиста** | 🔄 Готово в ветке | В ветке `feature/artist-video-clips` (коммит `4c92cdb`). Требуется перенос в `v2`. |
| **Реализовать видеоплеер для клипов артистов** | 🔄 Готово в ветке | В ветке `feature/artist-video-clips`. HLS-плеер на `hls.js`, стор `useVideoStore`. |
| **Получать и отображать информацию о лейбле артиста** | ⏳ Ожидает | Доработка бэкенда (`brief-info`) + UI в `ArtistPage.vue` и `ArtistInfoDialog.vue`. |
| **Получать и отображать информацию о донатах артиста** | ⏳ Ожидает | Парсинг ссылок BandLink / Яндекс Чаевые (`tips.yandex.ru`) + кнопка доната на `ArtistPage.vue`. |
| **Получать и отображать похожих артистов** | ✅ Готово | Реализовано в `v2`: бэкенд `similar_artists`, грид с пагинацией на `ArtistPage.vue`. |
| **Получать и отображать похожие плейлисты** | ⏳ Ожидает | Чтение `similarPlaylists` из ответа плейлиста + блок на `PlaylistPage.vue`. |
| **Получать и отображать похожие треки** | ⏳ Ожидает UI | Бэкенд `similar_tracks` готов (`api.similarTracks`). Требуется UI-окно/панель просмотра и управления. |
| **Отдельные страницы понравившихся треков, альбомов и артистов** | ✅ Готово | Реализовано в `v2`: вкладки в `LikedPage.vue`, команды `liked_artists`, `liked_albums`. |
| **Отдельные страницы непонравившихся треков, альбомов и артистов** | ⏳ Ожидает | Бэкенд `/dislikes/*` + страница `DislikedPage.vue` с вкладками треки / альбомы / исполнители. |
| **Возможность закреплять и откреплять «Мою волну» и артистов** | ⏳ Ожидает | Расширение `library.ts` (`pinnedWave`, `pinnedArtists`), UI в `MainLayout.vue` и `ArtistPage.vue`. |
| *Редизайн страницы поиска* | 🔄 Готово в ветке | Реализовано в ветке `feature/search-redesign`. |

---

## 2. Архитектура и этапы реализации

```mermaid
flowchart TD
    Step1["Этап 1: Интеграция клипов (feature/artist-video-clips)"]
    Step2["Этап 2: Лейбл и донаты артиста"]
    Step3["Этап 3: Похожие треки (UI) и похожие плейлисты"]
    Step4["Этап 4: Страница дизлайков (DislikedPage)"]
    Step5["Этап 5: Закрепление «Моей волны» и артистов"]
    Step6["Этап 6: Тестирование и обновление TODO.md"]

    Step1 --> Step2 --> Step3 --> Step4 --> Step5 --> Step6
```

---

### Этап 1. Интеграция видеоклипов артиста и HLS-видеоплеера

Перенос функционала из ветки `feature/artist-video-clips` с разрешением конфликтов с недавними изменениями по концертам:

1. **Rust-бэкенд:**
   * **`catalog.rs`:**
     * Метод `artist_clips(&self, artist_id: &str) -> Result<Vec<ClipDto>, String>`:
       * Запрос `/artists/{artist_id}/brief-info` (поля `videos` и `clips`).
       * Fallback на `/artists/{artist_id}/blocks/artist-clips`.
     * Метод `resolve_clip_stream(&self, clip_id: &str, embed_url: Option<&str>) -> Result<ClipStreamDto, String>`:
       * Разрешение прямых `.m3u8` (HLS) и `.mp4`.
       * Парсинг iframe/embed страниц сервисов Яндекса (`frontend.vh.yandex.ru`, `dzen.ru`, `yandex.ru/efir`).
     * Метод `clip(&self, clip_id: &str) -> Result<ClipDto, String>`.
     * Хелпер `map_clip(raw: &Value) -> Option<ClipDto>`.
   * **`commands/catalog.rs`:**
     * Команды: `get_artist_clips`, `get_clip`, `get_clip_stream`, `open_video_window`.
   * **`dto.rs`:**
     * Структуры `ClipDto`, `ClipStreamDto`.
   * **`lib.rs`:**
     * Регистрация команд в `tauri::generate_handler!`.

2. **Frontend Стор и API:**
   * **`api/types.ts`:** интерфейсы `Clip`, `ClipStream`.
   * **`api/client.ts`:** `api.artistClips`, `api.clip`, `api.clipStream`, `api.openVideoWindow`.
   * **`stores/video.ts`:** стор управления окном плеера, плейлистом клипов, паузой основного аудио и возобновлением при закрытии.

3. **Frontend Компоненты:**
   * **`components/player/VideoPlayerModal.vue`:**
     * HLS воспроизведение (`hls.js`), кастомный интерфейс, таймлайн, PiP, громкость, полноэкранный режим, клавиатурные сокращения.
   * **`layouts/MainLayout.vue`:** подключение `<VideoPlayerModal />`.
   * **`pages/ArtistPage.vue`:** секция «Клипы» с карточками 16:9, бейджами времени и запуском видео.

---

### Этап 2. Получение и отображение лейбла и донатов артиста

1. **Лейбл артиста:**
   * **Бэкенд (`yandex/catalog.rs`):**
     * В методе `artist(artist_id)` при получении `/artists/{artist_id}/brief-info`:
       * Проверять `artist.labels` / `artist.label`.
       * Если поле отсутствует, извлекать лейбл/мейджор из первых альбомов артиста (`albums` или `alsoAlbums` -> `item.get("major")`, `item.get("labels")` с вызовом существующих функций `major_name()` и `distributor()`).
     * Добавить в `ArtistPageDto`:
       ```rust
       pub labels: Vec<String>,
       pub major: Option<String>,
       ```
   * **Frontend (`ArtistPage.vue` и `ArtistInfoDialog.vue`):**
     * В шапке `ArtistPage.vue` отображать строку с лейблом рядом с жанрами и годом/статистикой.
     * В диалоге `ArtistInfoDialog.vue` в список фактов добавить пункт «Лейбл / Дистрибьютор».

2. **Донаты артиста:**
   * **Бэкенд (`yandex/catalog.rs`):**
     * В `/artists/{artist_id}/brief-info` парсить наличие интеграции с **Яндекс Чаевыми** (BandLink):
       * Проверять `artist.get("donate")`, `artist.get("tips")`, `artist.get("donation")`.
       * Проверять массив `links`: искать элемент с `socialNetwork == "tips"`, `type == "donate"`, или `href`, содержащий `tips.yandex.ru`, `band.link`, `tinkoff.ru/tips`.
     * Добавить в `ArtistPageDto`:
       ```rust
       pub donate_url: Option<String>,
       ```
   * **Frontend (`ArtistPage.vue`):**
     * Если `artist.donate_url` присутствует, рендерить акцентную кнопку «Поддержать донатом» (с иконкой `mingcute:currency-rub-line` или `mingcute:heart-hand-line`) рядом с кнопками «Волна по артисту» и «Мне нравится».
     * При клике открывать ссылку в браузере через системный URL opener.

---

### Этап 3. Отображение похожих треков и похожих плейлистов

1. **Похожие треки (UI):**
   * **Текущее состояние:** бэкенд-метод `get_similar_tracks(track_id)` и клиент `api.similarTracks(id)` уже реализованы. В меню трека есть пункт «Включить похожие треки».
   * **Новая функциональность:**
     * Создать компонент `SimilarTracksDialog.vue` (или выдвижной Drawer/Panel).
     * В `TrackMenu.vue` добавить пункт «Показать похожие треки».
     * В диалоге отображать:
       * Исходный трек (название, артист, обложка).
       * Список найденных похожих треков через `TrackRow.vue`.
       * Кнопки «Слушать все», «Перемешать», «Добавить в очередь».

2. **Похожие плейлисты:**
   * **Бэкенд (`yandex/library.rs`):**
     * Метод `similar_playlists(&self, uid: i64, kind: i64) -> Result<Vec<PlaylistDto>, String>`:
       * Извлекать массив `similarPlaylists` из `/users/{uid}/playlists/{kind}` либо вызывать эндпоинт `/users/{uid}/playlists/{kind}/similar`.
       * Маппить элементы в `PlaylistDto`.
     * Добавить команду `get_similar_playlists` в `commands/library.rs` и `lib.rs`.
   * **Frontend:**
     * Добавить `api.similarPlaylists(uid, kind)` в `client.ts`.
     * В `PlaylistPage.vue` добавить секцию «Похожие плейлисты» внизу страницы:
       * Карточки плейлистов с обложкой, названием, владельцем, кнопкой воспроизведения и переходом на `/playlists/:kind`.

---

### Этап 4. Страница непонравившихся треков, альбомов и артистов (Дизлайки)

1. **Rust-бэкенд (`yandex/library.rs`):**
   * `disliked_tracks(&self, uid: i64) -> Result<Vec<TrackDto>, String>`:
     * Получение id из `/users/{uid}/dislikes/tracks`.
     * Батч-загрузка полных объектов треков через `/tracks?track-ids=...`.
   * `disliked_artists(&self, uid: i64) -> Result<Vec<ArtistDto>, String>`:
     * Запрос `/users/{uid}/dislikes/artists`.
   * `disliked_albums(&self, uid: i64) -> Result<Vec<AlbumBriefDto>, String>`:
     * Запрос `/users/{uid}/dislikes/albums`.
   * Команды снятия дизлайка:
     * Для треков: `remove_dislike_track` (вызов `set_like(uid, id, dislike=true, remove=true)`).
     * Для артистов: `remove_dislike_artist` (POST `/users/{uid}/dislikes/artists/remove`).
     * Для альбомов: `remove_dislike_album` (POST `/users/{uid}/dislikes/albums/remove`).

2. **Frontend:**
   * Добавить методы в `api/client.ts`.
   * Создать страницу **`DislikedPage.vue`** (по архитектуре аналогичную `LikedPage.vue`):
     * Вкладки: «Треки», «Альбомы», «Исполнители».
     * Действие у каждого элемента: кнопка «Убрать из черного списка» / «Снять дизлайк».
     * Кеширование через `swr` (`disliked.tracks`, `disliked.albums`, `disliked.artists`).
   * Зарегистрировать маршрут `/disliked` в `routes.ts`.
   * Добавить ссылку на страницу дизлайков в меню профиля / страницы медиатеки `LibraryPage.vue`.

---

### Этап 5. Закрепление и открепление «Моей волны» и артистов

1. **Стор (`stores/library.ts`):**
   * Расширить стейт:
     ```ts
     pinnedWave: boolean;
     pinnedArtists: Array<{ id: string; name: string; cover_url: string | null }>;
     ```
   * Ключи локального хранилища: `mashiro.pinnedWave.${uid}`, `mashiro.pinnedArtists.${uid}`.
   * Методы стора:
     * `isWavePinned: computed<boolean>`
     * `togglePinWave(): void`
     * `isArtistPinned(id: string): boolean`
     * `togglePinArtist(artist: { id: string; name: string; cover_url?: string | null }): void`

2. **Страница артиста (`ArtistPage.vue`):**
   * В шапке рядом с кнопками управления добавить кнопку «Закрепить» / «Открепить» с иконкой `mingcute:pin-2-line` / `gravity-ui:pin-slash`.
   * Добавить пункт «Закрепить в меню» в контекстное меню карточек артистов.

3. **Боковая панель (`MainLayout.vue`):**
   * В блоке быстрого доступа / закрепленных элементов:
     * **Закрепленная «Моя волна»:** плашка с градиентным бейджем, быстрой кнопкой запуска волны и контекстным меню открепления.
     * **Закрепленные артисты:** аватарка, имя, клик — переход на `/artist/:id`, контекстное меню («Открыть артиста», «Запустить волну по артисту», «Открепить»).
     * **Закрепленные плейлисты:** существующий список.

---

### Этап 6. Тестирование, компиляция и финализация

1. Проверка компиляции Rust-бэкенда: `cargo check` в директории `desktop/src-tauri`.
2. Проверка сборки и линтинга фронтенда: `pnpm build` в директории `desktop`.
3. Обновление чеклиста в `TODO.md` с отметкой выполненных пунктов.
4. Создание понятных коммитов по каждому этапу.
