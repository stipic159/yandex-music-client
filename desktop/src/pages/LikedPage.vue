<template>
  <q-page
    class="flex flex-col h-[calc(100vh_-_52px_-_var(--player-height,_78px))] pt-[var(--page-top-gap)] px-[var(--page-padding,40px)] pb-0 !min-h-0 !overflow-hidden"
  >
    <div class="flex-none pb-[14px]">
      <div class="row items-end no-wrap" style="gap: 26px">
        <div
          class="cover rounded-[calc(var(--radius)*0.8333)] overflow-hidden bg-[var(--surface-2)] flex items-center justify-center flex-none [&_img]:w-full [&_img]:h-full [&_img]:object-cover [&_img]:block"
          style="
            width: 132px;
            height: 132px;
            border-radius: 16px;
            background: var(--surface-2);
          "
        >
          <Icon name="mingcute:heart-fill" :size="40" class="text-[var(--accent)]" />
        </div>
        <div class="col min-w-0">
          <div
            class="text-[color:var(--fg-dim)] text-[calc(12px*var(--text-scale,1))]"
            style="letter-spacing: 0.08em; text-transform: uppercase"
          >
            {{ headerSubtitle }}
          </div>
          <div
            class="text-[calc(30px*var(--text-scale,1))] font-semibold tracking-[-0.03em] leading-[1.15] q-mt-xs"
          >
            {{ headerTitle }}
          </div>
          <div
            class="text-[color:var(--fg-faint)] text-[calc(13px*var(--text-scale,1))] q-mt-sm"
          >
            {{ headerCountLabel }}
          </div>

          <div
            v-if="currentTab === 'tracks'"
            class="row items-center q-mt-md"
            style="gap: 10px"
          >
            <div
              class="inline-flex h-[34px] items-center justify-center px-[18px] py-0 border-0 rounded-[calc(var(--radius)*0.6667)] !bg-[var(--accent)] text-[color:#fff] cursor-pointer text-[calc(12px*var(--text-scale,1))] font-medium gap-[7px] select-none transition-opacity duration-[120ms] ease-[ease] hover:opacity-[0.85] disabled:cursor-default disabled:opacity-[0.45] disabled:pointer-events-none"
              @click="playFrom(0)"
            >
              <Icon name="mingcute:play-fill" :size="15" />
              <span>Слушать</span>
            </div>
            <div
              class="inline-flex h-[32px] items-center justify-center px-[14px] py-0 border border-solid border-[color:var(--line)] rounded-[calc(var(--radius)*0.6667)] text-[color:var(--fg-dim)] cursor-pointer text-[calc(12px*var(--text-scale,1))] font-medium gap-[7px] select-none transition-[background,border-color,color] duration-[120ms] ease-[ease] hover:bg-[var(--hover)] hover:text-[color:var(--fg)] disabled:cursor-default disabled:opacity-[0.45] disabled:pointer-events-none"
              @click="shufflePlay"
            >
              <Icon name="mingcute:shuffle-line" :size="15" />
              <span>Перемешать</span>
            </div>
          </div>
        </div>
      </div>

      <!-- Navigation Tabs -->
      <div
        class="flex items-center gap-[6px] border-b border-[var(--line)] pt-[16px] pb-[8px] mt-[10px]"
      >
        <button
          type="button"
          class="inline-flex items-center gap-[6px] h-[30px] px-[14px] rounded-[calc(var(--radius)*0.5)] text-[12px] font-medium border cursor-pointer select-none transition-colors"
          :class="
            currentTab === 'tracks'
              ? 'bg-[var(--accent)] text-white border-transparent'
              : 'bg-transparent text-[color:var(--fg-dim)] border-[color:var(--line)] hover:bg-[var(--hover)] hover:text-[color:var(--fg)]'
          "
          @click="currentTab = 'tracks'"
        >
          <Icon name="mingcute:music-2-line" :size="14" />
          <span>Треки</span>
          <span
            v-if="tracks.length"
            class="text-[10px] px-[5px] py-[1px] rounded-full"
            :class="
              currentTab === 'tracks'
                ? 'bg-white/20 text-white'
                : 'bg-[var(--surface-2)] text-[color:var(--fg-faint)]'
            "
          >
            {{ tracks.length }}
          </span>
        </button>

        <button
          type="button"
          class="inline-flex items-center gap-[6px] h-[30px] px-[14px] rounded-[calc(var(--radius)*0.5)] text-[12px] font-medium border cursor-pointer select-none transition-colors"
          :class="
            currentTab === 'albums'
              ? 'bg-[var(--accent)] text-white border-transparent'
              : 'bg-transparent text-[color:var(--fg-dim)] border-[color:var(--line)] hover:bg-[var(--hover)] hover:text-[color:var(--fg)]'
          "
          @click="currentTab = 'albums'"
        >
          <Icon name="mingcute:album-line" :size="14" />
          <span>Альбомы</span>
          <span
            v-if="albums.length"
            class="text-[10px] px-[5px] py-[1px] rounded-full"
            :class="
              currentTab === 'albums'
                ? 'bg-white/20 text-white'
                : 'bg-[var(--surface-2)] text-[color:var(--fg-faint)]'
            "
          >
            {{ albums.length }}
          </span>
        </button>

        <button
          type="button"
          class="inline-flex items-center gap-[6px] h-[30px] px-[14px] rounded-[calc(var(--radius)*0.5)] text-[12px] font-medium border cursor-pointer select-none transition-colors"
          :class="
            currentTab === 'artists'
              ? 'bg-[var(--accent)] text-white border-transparent'
              : 'bg-transparent text-[color:var(--fg-dim)] border-[color:var(--line)] hover:bg-[var(--hover)] hover:text-[color:var(--fg)]'
          "
          @click="currentTab = 'artists'"
        >
          <Icon name="mingcute:user-2-line" :size="14" />
          <span>Исполнители</span>
          <span
            v-if="artists.length"
            class="text-[10px] px-[5px] py-[1px] rounded-full"
            :class="
              currentTab === 'artists'
                ? 'bg-white/20 text-white'
                : 'bg-[var(--surface-2)] text-[color:var(--fg-faint)]'
            "
          >
            {{ artists.length }}
          </span>
        </button>
      </div>
    </div>

    <!-- Tab 1: Tracks -->
    <div
      v-if="currentTab === 'tracks'"
      class="flex flex-auto flex-col min-h-0 overflow-hidden overscroll-contain"
    >
      <div v-if="loadingTracks" class="flex items-center justify-center flex-auto">
        <q-spinner size="24px" color="primary" />
      </div>

      <template v-else>
        <div
          class="flex-none flex items-center gap-[14px] h-[32px] px-[12px] py-0 text-[11px] font-semibold tracking-[0.06em] uppercase text-[color:var(--fg-faint)] border-b border-[var(--line)]"
        >
          <div style="width: 20px; text-align: center">#</div>
          <div style="width: 38px" />
          <div class="col">Название</div>
          <div class="gt-sm" style="width: 190px">Альбом</div>
          <div style="width: 40px; text-align: right">Время</div>
        </div>

        <q-virtual-scroll
          v-if="tracks.length"
          v-slot="{ item, index }"
          class="flex-auto min-h-0 overflow-x-hidden overflow-y-auto pb-[18px] overscroll-contain [&_.q-virtual-scroll__content]:min-w-0"
          :items="tracks"
          :virtual-scroll-item-size="52"
          :virtual-scroll-slice-size="20"
        >
          <TrackRow
            :key="`${item.id}-${index}`"
            :track="item"
            :index="index"
            @play="playFrom(index)"
          />
        </q-virtual-scroll>

        <div
          v-else
          class="text-[color:var(--fg-dim)] text-[calc(13px*var(--text-scale,1))] q-py-xl"
        >
          Здесь пока ничего нет
        </div>
      </template>
    </div>

    <!-- Tab 2: Albums -->
    <div
      v-else-if="currentTab === 'albums'"
      class="flex-auto min-h-0 overflow-x-hidden overflow-y-auto pb-[24px]"
    >
      <div v-if="loadingAlbums" class="flex items-center justify-center h-[200px]">
        <q-spinner size="24px" color="primary" />
      </div>

      <div
        v-else-if="albums.length"
        class="grid grid-cols-4 gap-[16px] q-pt-md max-[1100px]:grid-cols-3 max-[860px]:grid-cols-2 max-[560px]:grid-cols-1"
      >
        <div v-for="album in albums" :key="album.id">
          <div
            class="group relative mx-auto w-full max-w-[200px] rounded-[calc(var(--radius)*1.1667)] p-[10px] cursor-pointer transition-[background] duration-[160ms] hover:bg-[var(--surface)]"
            @click="router.push(`/album/${album.id}`)"
          >
            <div
              class="cover relative w-full aspect-square overflow-hidden bg-[var(--surface-2)] flex items-center justify-center flex-none rounded-[calc(var(--radius)*0.8333)] [&_img]:w-full [&_img]:h-full [&_img]:object-cover [&_img]:block"
            >
              <img
                v-if="album.cover_url"
                loading="lazy"
                decoding="async"
                :src="album.cover_url"
              />
              <Icon
                v-else
                name="mingcute:album-line"
                :size="26"
                class="text-[color:var(--fg-faint)]"
              />

              <button
                class="absolute right-[8px] bottom-[8px] flex w-[36px] h-[36px] items-center justify-center p-0 border-0 rounded-full bg-[var(--accent)] text-white cursor-pointer opacity-0 translate-y-[6px] shadow-[0_8px_18px_-8px_rgba(0,0,0,0.55)] transition-[opacity,transform] duration-[140ms] ease-out group-hover:opacity-100 group-hover:translate-y-0"
                type="button"
                title="Слушать альбом"
                @click.stop="playAlbum(album.id)"
              >
                <Icon name="mingcute:play-fill" :size="16" />
              </button>
            </div>
            <div
              class="text-[calc(13px*var(--text-scale,1))] font-medium truncate mt-[8px]"
            >
              {{ album.title }}
            </div>
            <div
              class="text-[color:var(--fg-faint)] text-[calc(11px*var(--text-scale,1))] truncate"
            >
              {{ album.artist }}<span v-if="album.year"> · {{ album.year }}</span>
            </div>
          </div>
        </div>
      </div>

      <div
        v-else
        class="text-[color:var(--fg-dim)] text-[calc(13px*var(--text-scale,1))] q-py-xl"
      >
        Нет понравившихся альбомов
      </div>
    </div>

    <!-- Tab 3: Artists -->
    <div
      v-else-if="currentTab === 'artists'"
      class="flex-auto min-h-0 overflow-x-hidden overflow-y-auto pb-[24px]"
    >
      <div v-if="loadingArtists" class="flex items-center justify-center h-[200px]">
        <q-spinner size="24px" color="primary" />
      </div>

      <div
        v-else-if="artists.length"
        class="grid grid-cols-6 gap-[14px] q-pt-md max-[1280px]:grid-cols-5 max-[1024px]:grid-cols-4 max-[768px]:grid-cols-3 max-[480px]:grid-cols-2"
      >
        <div
          v-for="a in artists"
          :key="a.id"
          class="group text-center rounded-[calc(var(--radius)*1.1667)] p-[10px] cursor-pointer transition-[background] duration-[160ms] ease-out hover:bg-[var(--surface)] select-none"
          @click="router.push(`/artist/${a.id}`)"
        >
          <div
            class="cover cover-round rounded-full overflow-hidden bg-[var(--surface-2)] flex items-center justify-center flex-none w-full aspect-square transition-transform duration-[160ms] group-hover:scale-[1.03] [&_img]:w-full [&_img]:h-full [&_img]:object-cover [&_img]:block"
          >
            <img
              v-if="a.cover_url"
              loading="lazy"
              decoding="async"
              :src="a.cover_url"
            />
            <Icon
              v-else
              name="mingcute:user-2-line"
              :size="32"
              class="text-[color:var(--fg-faint)]"
            />
          </div>
          <div
            class="text-[calc(13px*var(--text-scale,1))] font-medium truncate mt-[10px] text-[color:var(--fg)] group-hover:text-[color:var(--accent)] transition-colors"
          >
            {{ a.name }}
          </div>
        </div>
      </div>

      <div
        v-else
        class="text-[color:var(--fg-dim)] text-[calc(13px*var(--text-scale,1))] q-py-xl"
      >
        Нет понравившихся исполнителей
      </div>
    </div>
  </q-page>
</template>

<script setup lang="ts">
import { computed, onMounted, ref } from "vue";
import { useRouter } from "vue-router";
import { Notify } from "quasar";
import TrackRow from "@/components/common/TrackRow.vue";
import { api } from "@/api/client";
import type { AlbumBrief, Artist, Track } from "@/api/types";
import { plural, pluralWord } from "@/lib/format";
import { readCache, swr } from "@/lib/cache";
import { usePlayerStore } from "@/stores/player/index";

type Tab = "tracks" | "albums" | "artists";
const currentTab = ref<Tab>("tracks");

const router = useRouter();
const player = usePlayerStore();

const tracks = ref<Track[]>([]);
const albums = ref<AlbumBrief[]>([]);
const artists = ref<Artist[]>([]);

const loadingTracks = ref(false);
const loadingAlbums = ref(false);
const loadingArtists = ref(false);

const headerSubtitle = computed(() => {
  if (currentTab.value === "tracks") return "Плейлист";
  return "Коллекция";
});

const headerTitle = computed(() => {
  if (currentTab.value === "tracks") return "Мне нравится";
  if (currentTab.value === "albums") return "Любимые альбомы";
  return "Любимые исполнители";
});

const headerCountLabel = computed(() => {
  if (currentTab.value === "tracks") {
    return plural(tracks.value.length, "трек", "трека", "треков");
  }
  if (currentTab.value === "albums") {
    return plural(albums.value.length, "альбом", "альбома", "альбомов");
  }
  return pluralWord(
    artists.value.length,
    "исполнитель",
    "исполнителя",
    "исполнителей",
  );
});

function playFrom(i: number) {
  if (tracks.value.length) void player.playQueue(tracks.value, i);
}

function shufflePlay() {
  if (!tracks.value.length) return;
  const start = Math.floor(Math.random() * tracks.value.length);
  void player.playQueue(tracks.value, start).then(() => {
    if (!player.shuffle) player.toggleShuffle();
  });
}

async function playAlbum(id: string) {
  try {
    const alb = await api.album(id);
    if (!alb.tracks.length) {
      Notify.create({ message: "В альбоме нет доступных треков" });
      return;
    }
    await player.playQueue(alb.tracks, 0);
  } catch {
    Notify.create({ message: "Не удалось загрузить альбом" });
  }
}

async function loadTracks() {
  const cached = readCache<Track[]>("liked.tracks");
  tracks.value = cached ?? [];
  loadingTracks.value = !cached;

  await swr<Track[]>("liked.tracks", () => api.likedTracks(), {
    onData: (data) => {
      tracks.value = data;
    },
    onSettled: () => {
      loadingTracks.value = false;
    },
  });
}

async function loadAlbums() {
  const cached = readCache<AlbumBrief[]>("liked.albums");
  albums.value = cached ?? [];
  loadingAlbums.value = !cached;

  await swr<AlbumBrief[]>("liked.albums", () => api.likedAlbums(), {
    onData: (data) => {
      albums.value = data;
    },
    onSettled: () => {
      loadingAlbums.value = false;
    },
  });
}

async function loadArtists() {
  const cached = readCache<Artist[]>("liked.artists");
  artists.value = cached ?? [];
  loadingArtists.value = !cached;

  await swr<Artist[]>("liked.artists", () => api.likedArtists(), {
    onData: (data) => {
      artists.value = data;
    },
    onSettled: () => {
      loadingArtists.value = false;
    },
  });
}

onMounted(() => {
  void loadTracks();
  void loadAlbums();
  void loadArtists();
});
</script>