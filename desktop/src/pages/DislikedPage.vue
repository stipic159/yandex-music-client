<template>
  <q-page
    class="flex flex-col h-[calc(100vh_-_52px_-_var(--player-height,_78px))] pt-[var(--page-top-gap)] px-[var(--page-padding,40px)] pb-0 !min-h-0 !overflow-hidden"
  >
    <div class="flex-none pb-[14px]">
      <div class="row items-end no-wrap" style="gap: 26px">
        <div
          class="cover rounded-[calc(var(--radius)*0.8333)] overflow-hidden bg-[var(--surface-2)] flex items-center justify-center flex-none"
          style="
            width: 132px;
            height: 132px;
            border-radius: 16px;
            background: var(--surface-2);
          "
        >
          <Icon name="mingcute:heart-crack-fill" :size="42" class="text-[color:var(--fg-dim)]" />
        </div>
        <div class="col min-w-0">
          <div
            class="text-[color:var(--fg-dim)] text-[calc(12px*var(--text-scale,1))]"
            style="letter-spacing: 0.08em; text-transform: uppercase"
          >
            Черный список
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
          v-if="tracks.length"
          class="flex-none flex items-center gap-[14px] h-[32px] px-[12px] py-0 text-[11px] font-semibold tracking-[0.06em] uppercase text-[color:var(--fg-faint)] border-b border-[var(--line)]"
        >
          <div style="width: 20px; text-align: center">#</div>
          <div style="width: 38px" />
          <div class="col">Название</div>
          <div class="gt-sm" style="width: 190px">Альбом</div>
          <div style="width: 90px; text-align: right">Действие</div>
        </div>

        <q-virtual-scroll
          v-if="tracks.length"
          v-slot="{ item, index }"
          class="flex-auto min-h-0 overflow-x-hidden overflow-y-auto pb-[18px] overscroll-contain [&_.q-virtual-scroll__content]:min-w-0"
          :items="tracks"
          :virtual-scroll-item-size="52"
          :virtual-scroll-slice-size="20"
        >
          <div class="flex items-center gap-[8px] hover:bg-[var(--hover)] rounded-[var(--radius)] pr-2 transition-colors">
            <div class="flex-1 min-w-0">
              <TrackRow
                :key="`${item.id}-${index}`"
                :track="item"
                :index="index"
                @play="playFrom(index)"
              />
            </div>
            <button
              type="button"
              class="flex items-center gap-1 px-2.5 py-1 rounded-[calc(var(--radius)*0.5)] border border-[color:var(--line)] bg-[var(--surface-2)] hover:bg-[var(--hover)] text-[color:var(--fg-dim)] hover:text-[color:var(--fg)] text-[11px] font-medium cursor-pointer transition-colors"
              title="Снять дизлайк"
              @click.stop="undislikeTrack(item, index)"
            >
              <Icon name="mingcute:delete-2-line" :size="13" />
              <span class="hidden sm:inline">Снять</span>
            </button>
          </div>
        </q-virtual-scroll>

        <div
          v-else
          class="text-[color:var(--fg-dim)] text-[calc(13px*var(--text-scale,1))] q-py-xl"
        >
          В черном списке нет треков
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
        <div v-for="(album, index) in albums" :key="album.id">
          <div
            class="group relative mx-auto w-full max-w-[200px] rounded-[calc(var(--radius)*1.1667)] p-[10px] cursor-pointer transition-[background] duration-[160ms] hover:bg-[var(--surface)] bg-[var(--surface-2)]/30"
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
                class="absolute right-[8px] bottom-[8px] flex h-[30px] px-2.5 items-center justify-center gap-1 border-0 rounded-full bg-[rgba(0,0,0,0.75)] text-white text-[11px] font-medium cursor-pointer opacity-0 group-hover:opacity-100 transition-opacity hover:bg-[var(--accent)]"
                title="Снять дизлайк с альбома"
                @click.stop="undislikeAlbum(album, index)"
              >
                <Icon name="mingcute:delete-2-line" :size="13" />
                <span>Снять</span>
              </button>
            </div>

            <div
              class="q-mt-sm text-[calc(13px*var(--text-scale,1))] font-medium truncate"
            >
              {{ album.title }}
            </div>
            <div
              class="text-[color:var(--fg-faint)] text-[calc(11px*var(--text-scale,1))] truncate"
            >
              {{ album.artist || album.year || "" }}
            </div>
          </div>
        </div>
      </div>

      <div
        v-else
        class="text-[color:var(--fg-dim)] text-[calc(13px*var(--text-scale,1))] q-py-xl"
      >
        В черном списке нет альбомов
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
        class="grid grid-cols-6 gap-[16px] q-pt-md max-[1400px]:grid-cols-5 max-[1100px]:grid-cols-4 max-[860px]:grid-cols-3 max-[560px]:grid-cols-2"
      >
        <div
          v-for="(a, index) in artists"
          :key="a.id"
          class="group relative text-center rounded-[calc(var(--radius)*1.1667)] p-[10px] cursor-pointer transition-[background] duration-[160ms] ease-[ease] hover:bg-[var(--surface)] select-none bg-[var(--surface-2)]/30"
          @click="router.push(`/artist/${a.id}`)"
        >
          <div
            class="cover cover-round relative rounded-full overflow-hidden bg-[var(--surface-2)] flex items-center justify-center flex-none w-full aspect-square transition-transform duration-[160ms] group-hover:scale-[1.03] [&_img]:w-full [&_img]:h-full [&_img]:object-cover [&_img]:block"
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

            <button
              class="absolute right-[4px] bottom-[4px] flex h-[28px] px-2 items-center justify-center gap-1 border-0 rounded-full bg-[rgba(0,0,0,0.75)] text-white text-[11px] font-medium cursor-pointer opacity-0 group-hover:opacity-100 transition-opacity hover:bg-[var(--accent)]"
              title="Снять дизлайк с исполнителя"
              @click.stop="undislikeArtist(a, index)"
            >
              <Icon name="mingcute:delete-2-line" :size="13" />
              <span>Снять</span>
            </button>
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
        В черном списке нет исполнителей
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
import { useLibraryStore } from "@/stores/library";

type Tab = "tracks" | "albums" | "artists";
const currentTab = ref<Tab>("tracks");

const router = useRouter();
const player = usePlayerStore();
const library = useLibraryStore();

const tracks = ref<Track[]>([]);
const albums = ref<AlbumBrief[]>([]);
const artists = ref<Artist[]>([]);

const loadingTracks = ref(false);
const loadingAlbums = ref(false);
const loadingArtists = ref(false);

const headerTitle = computed(() => {
  if (currentTab.value === "tracks") return "Не понравившиеся треки";
  if (currentTab.value === "albums") return "Не понравившиеся альбомы";
  return "Не понравившиеся исполнители";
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

async function undislikeTrack(t: Track, index: number) {
  tracks.value.splice(index, 1);
  library.dislikedIds = library.dislikedIds.filter((id) => id !== t.id);
  try {
    await api.removeDislikeTrack(t.id);
    Notify.create({ message: `Трек «${t.title}» убран из черного списка` });
  } catch {
    Notify.create({ message: "Не удалось снять дизлайк с трека" });
  }
}

async function undislikeAlbum(alb: AlbumBrief, index: number) {
  albums.value.splice(index, 1);
  try {
    await api.removeDislikeAlbum(alb.id);
    Notify.create({ message: `Альбом «${alb.title}» убран из черного списка` });
  } catch {
    Notify.create({ message: "Не удалось снять дизлайк с альбома" });
  }
}

async function undislikeArtist(a: Artist, index: number) {
  artists.value.splice(index, 1);
  try {
    await api.removeDislikeArtist(a.id);
    Notify.create({ message: `Исполнитель «${a.name}» убран из черного списка` });
  } catch {
    Notify.create({ message: "Не удалось снять дизлайк с исполнителя" });
  }
}

async function loadTracks() {
  const cached = readCache<Track[]>("disliked.tracks");
  tracks.value = cached ?? [];
  loadingTracks.value = !cached;

  await swr<Track[]>("disliked.tracks", () => api.dislikedTracks(), {
    onData: (data) => {
      tracks.value = data;
    },
    onSettled: () => {
      loadingTracks.value = false;
    },
  });
}

async function loadAlbums() {
  const cached = readCache<AlbumBrief[]>("disliked.albums");
  albums.value = cached ?? [];
  loadingAlbums.value = !cached;

  await swr<AlbumBrief[]>("disliked.albums", () => api.dislikedAlbums(), {
    onData: (data) => {
      albums.value = data;
    },
    onSettled: () => {
      loadingAlbums.value = false;
    },
  });
}

async function loadArtists() {
  const cached = readCache<Artist[]>("disliked.artists");
  artists.value = cached ?? [];
  loadingArtists.value = !cached;

  await swr<Artist[]>("disliked.artists", () => api.dislikedArtists(), {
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
