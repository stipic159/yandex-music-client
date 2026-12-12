<template>
  <q-dialog v-model="open">
    <div
      class="flex flex-col w-[min(640px,94vw)] max-h-[82vh] border border-[color:var(--line)] rounded-[calc(var(--radius)+6px)] bg-[var(--surface)] overflow-hidden shadow-2xl"
    >
      <!-- Header -->
      <div class="flex items-center gap-[14px] pt-[18px] pr-[18px] pb-[14px] pl-[20px] border-b border-[color:var(--line)]">
        <div
          class="relative flex-none w-[56px] h-[56px] rounded-[var(--radius)] overflow-hidden bg-[var(--surface-2)]"
        >
          <img
            v-if="track?.cover_url"
            :src="track.cover_url"
            class="block w-full h-full object-cover"
            alt=""
          />
          <Icon
            v-else
            name="mingcute:music-2-line"
            :size="24"
            class="absolute inset-0 m-auto text-[color:var(--fg-faint)]"
          />
        </div>

        <div class="flex-1 min-w-0">
          <div class="flex items-center gap-2">
            <span class="text-[17px] font-bold leading-[1.2] truncate">
              {{ track?.title || "Похожие треки" }}
            </span>
          </div>
          <div class="mt-[2px] text-[13px] text-[color:var(--fg-dim)] truncate">
            <ArtistsLine v-if="track?.artists?.length" :artists="track.artists" />
            <span v-else>Исходный трек</span>
          </div>
          <div class="mt-[4px] text-[11px] font-medium text-[color:var(--accent)] flex items-center gap-1.5">
            <Icon name="mingcute:route-line" :size="13" />
            <span>Похожие треки</span>
            <span
              v-if="tracks.length"
              class="px-1.5 py-0.2 rounded-full bg-[var(--surface-2)] text-[color:var(--fg-dim)] text-[10px]"
            >
              {{ tracks.length }}
            </span>
          </div>
        </div>

        <button
          class="flex h-[32px] w-[32px] flex-none items-center justify-center rounded-full border-0 bg-[var(--surface-2)] text-[color:var(--fg-dim)] cursor-pointer transition-[background,color] duration-[120ms] ease-[ease] hover:bg-[var(--hover)] hover:text-[color:var(--fg)]"
          type="button"
          title="Закрыть"
          @click="open = false"
        >
          <Icon name="mingcute:close-line" :size="17" />
        </button>
      </div>

      <!-- Action buttons -->
      <div
        v-if="tracks.length && !loading"
        class="flex items-center gap-2 px-[20px] py-[10px] bg-[var(--surface-2)]/40 border-b border-[color:var(--line)]"
      >
        <button
          type="button"
          class="flex items-center gap-1.5 px-3 py-1.5 rounded-[calc(var(--radius)*0.75)] bg-[var(--accent)] text-white text-[12px] font-semibold border-0 cursor-pointer transition-opacity hover:opacity-90 active:scale-[0.98]"
          @click="playAll"
        >
          <Icon name="mingcute:play-fill" :size="14" />
          <span>Слушать все</span>
        </button>

        <button
          type="button"
          class="flex items-center gap-1.5 px-3 py-1.5 rounded-[calc(var(--radius)*0.75)] bg-[var(--surface-2)] hover:bg-[var(--hover)] text-[color:var(--fg)] text-[12px] font-medium border border-[color:var(--line)] cursor-pointer transition-[background,color]"
          @click="shufflePlay"
        >
          <Icon name="mingcute:shuffle-line" :size="14" />
          <span>Перемешать</span>
        </button>

        <button
          type="button"
          class="flex items-center gap-1.5 px-3 py-1.5 rounded-[calc(var(--radius)*0.75)] bg-[var(--surface-2)] hover:bg-[var(--hover)] text-[color:var(--fg)] text-[12px] font-medium border border-[color:var(--line)] cursor-pointer transition-[background,color]"
          @click="enqueueAll"
        >
          <Icon name="mingcute:add-circle-line" :size="14" />
          <span>В очередь</span>
        </button>
      </div>

      <!-- Content -->
      <div class="flex-auto min-h-0 overflow-y-auto px-[12px] py-[8px]">
        <div v-if="loading" class="flex flex-col items-center justify-center py-[50px] gap-3">
          <q-spinner size="28px" color="primary" />
          <div class="text-[12px] text-[color:var(--fg-faint)]">Поиск похожих треков...</div>
        </div>

        <div
          v-else-if="error"
          class="px-[16px] py-[40px] text-center text-[13px] text-[color:var(--fg-dim)]"
        >
          {{ error }}
        </div>

        <div
          v-else-if="!tracks.length"
          class="px-[16px] py-[40px] text-center text-[13px] text-[color:var(--fg-dim)]"
        >
          Похожих треков не нашлось
        </div>

        <div v-else class="flex flex-col gap-0.5">
          <TrackRow
            v-for="(t, i) in tracks"
            :key="t.id"
            :track="t"
            :index="i"
            @play="playFrom(i)"
          />
        </div>
      </div>
    </div>
  </q-dialog>
</template>

<script setup lang="ts">
import { computed, ref, watch } from "vue";
import { Notify } from "quasar";
import TrackRow from "@/components/common/TrackRow.vue";
import ArtistsLine from "@/components/common/ArtistsLine.vue";
import { similarTracksDialog } from "@/lib/dialogs";
import { api } from "@/api/client";
import type { Track } from "@/api/types";
import { usePlayerStore } from "@/stores/player/index";

const player = usePlayerStore();

const open = computed({
  get: () => similarTracksDialog.open,
  set: (v) => {
    similarTracksDialog.open = v;
  },
});

const track = computed(() => similarTracksDialog.track);
const tracks = ref<Track[]>([]);
const loading = ref(false);
const error = ref("");

async function loadSimilar(id: string) {
  loading.value = true;
  error.value = "";
  tracks.value = [];
  try {
    const list = await api.similarTracks(id);
    tracks.value = list;
    if (!list.length) {
      error.value = "Похожих треков не нашлось";
    }
  } catch (err) {
    error.value = err instanceof Error ? err.message : "Не удалось загрузить похожие треки";
  } finally {
    loading.value = false;
  }
}

watch(
  () => [similarTracksDialog.open, similarTracksDialog.track?.id],
  ([isOpen, trackId]) => {
    if (isOpen && trackId) {
      void loadSimilar(String(trackId));
    }
  },
);

function playFrom(index: number) {
  if (tracks.value.length) {
    void player.playQueue(tracks.value, index);
  }
}

function playAll() {
  playFrom(0);
}

function shufflePlay() {
  if (!tracks.value.length) return;
  const shuffled = [...tracks.value];
  for (let i = shuffled.length - 1; i > 0; i--) {
    const j = Math.floor(Math.random() * (i + 1));
    const tmp = shuffled[i];
    shuffled[i] = shuffled[j]!;
    shuffled[j] = tmp!;
  }
  void player.playQueue(shuffled, 0);
}

function enqueueAll() {
  if (!tracks.value.length) return;
  for (const t of tracks.value) {
    player.enqueue(t);
  }
  Notify.create({ message: `Добавлено в очередь: ${tracks.value.length}` });
}
</script>
