<template>
  <div class="w-full max-w-md sm:max-w-lg md:max-w-xl lg:max-w-2xl mx-auto rounded-md shadow dark:shadow-gray-800 p-4 sm:p-6 lg:p-8 transition-colors duration-500 text-gray-800 dark:text-white">
    <section class="flex items-center p-2 mb-4 justify-center">
      <img src="../assets/spotify1.svg" class="w-9 h-9 md:w-14 md:h-14 mr-4" alt="spotify icon" />
      <h1 class="text-xl sm:text-2xl font-bold">Currently Playing</h1>
    </section>

    <section class="p-2">
      <ul id="playlist" class="flex-1 flex flex-col items-center h-fit sm:max-h-[560px] overflow-y-auto ">
        <SongListItem
          v-for="song in songs"
          :key="song.id"
          :song="song"
          :isPlaying="currentPlayingSongId === song.id && !isPaused"
          @play-song="playSong"
          @pause-song="pauseSong"
          @open-download-modal="openDownloadModal" @open-more-info-modal="openNotificationModal" :rotateContent="false"
          />
      </ul>
    </section>

    <div v-if="currentSong" class="mt-8 p-4 bg-gray-100 dark:bg-gray-800 rounded-lg shadow-inner">
      <h2 class="text-xl font-semibold mb-2">Reproduciendo:</h2>
      <div class="flex items-center space-x-2 sm:space-x-4">
        <div class="mx-2 p-3 border border-gray-400 rounded-full grid place-center">
          <font-awesome-icon :class="isPaused ? 'animate-none' : 'animate-spin transition-700 ' " :icon="['fas', 'music']" class="text-blue-500 size-5 sm:size-6 md:size-7" />
        </div>

        <img
          :src="currentSong.albumArt || 'https://via.placeholder.com/100/0000FF/FFFFFF?text=Album'"
          alt="Album Cover"
          class="w-16 h-16 rounded object-cover"
        />
        <div class="">
          <p class="font-bold">{{ currentSong.name }}</p>
          <p class="text-sm text-gray-600 dark:text-gray-400">{{ currentSong.artist }}</p>
        </div>
        <button @click="toggleGlobalPlayPause" class="relative ml-auto p-2.5 md:p-3 grid place-center rounded-full transition-colors"
          :class="isPaused ? 'bg-blue-500 hover:bg-blue-700 text-white' : 'bg-blue-500 hover:bg-blue-700 text-white'">
          <font-awesome-icon v-if="isPaused" :icon="['fas', 'play']" class="w-5 h-5 text-white" />
          <font-awesome-icon v-else :icon="['fas', 'pause']" class="w-5 h-5 text-white" />
        </button>
      </div>
    </div>

    <audio ref="audioPlayer" @ended="onSongEnded" @canplay="onCanPlay" @waiting="onWaiting" @error="onAudioError"></audio>

    <DownloadModal
      :is-open="isDownloadModalOpen"
      :song="songToDownload"
      @close="closeDownloadModal"
      @confirm="executeDownload"
    />

    <NotificationModal
      :is-open="isNotificationModalOpen"
      :title="notificationModalTitle"
      :message="notificationModalMessage"
      :type="notificationModalType"
      @close="closeNotificationModal"
    />

    </div>
</template>

<script setup>
import { ref, computed, onMounted, onBeforeUnmount } from 'vue';
import SongListItem from './player/SongListItem.vue';
// import BarAnimationSong from './skeletons/BarAnimationSong.vue'; // No se usa directamente en este template

// Importar los componentes modales
import DownloadModal from './modals/DownloadModal.vue';
import NotificationModal from './modals/NotificationModal.vue';
// import ConfirmModal from './modals/ConfirmModal.vue'; // Si lo necesitas

const songs = ref([
  { id: '1', name: 'Chaachacha', artist: 'JOSEAN LOG', albumArt: 'https://imgs.search.brave.com/o1pQeBVOmGmmueFh02GOjT537xAwcieq1OIesvUGGgo/rs:fit:500:0:1:0/g:ce/aHR0cHM6Ly9pMS5z/bmRjZG4uY29tL2Fy/dHdvcmtzLTAwMDMy/ODE2MzMzMS1oMGJq/dTctdDEwODB4MTA4/MC5qcGc', audioSrc: '/music/Chachacha.mp3'},
  { id: '2', name: 'Dibujame', artist: 'SAMANTHÁ BARRÓN, NANPA BASICO', albumArt: 'https://imgs.search.brave.com/sinRM12UQuQmUsmPwG7NvuRlq8_PhE25jaTkBE2XBW0/rs:fit:500:0:1:0/g:ce/aHR0cHM6Ly93d3cu/YnVlbmFtdXNpY2Eu/Y29tL21lZGlhL2Zv/dG9zL2Rpc2Nvcy9z/L3NhbWFudGhhLWJh/cnJvbi9zYW1hbnRo/YS1iYXJyb25fZGli/dWphbWUuanBn', audioSrc: '/music/Dibujame.mp3'},
  { id: '3', name: 'Pensando en ti', artist: 'LÚA', albumArt: 'https://imgs.search.brave.com/oXEEdPXK8qHfsIG_Glv2BtheyQ2KIzMPAHsBkm33Uvo/rs:fit:500:0:1:0/g:ce/aHR0cHM6Ly9pLnBp/bmltZy5jb20vb3Jp/Z2luYWxzL2UzLzMx/LzM0L2UzMzEzNDcy/NjE0YmQzNzM4NmY2/YWU3NzJkMjY0MjNh/LmpwZw', audioSrc: '/music/Pensando en ti.mp3'},
  { id: '4', name: 'Beso', artist: 'JOSEAN LOG', albumArt: 'https://imgs.search.brave.com/xFmnZrIcZV4hbcBioy5e9Yv7-6vCkdO1YvHVcQipN88/rs:fit:500:0:1:0/g:ce/aHR0cHM6Ly9pMS5z/bmRjZG4uY29tL2Fy/dHdvcmtzLTAwMDgw/OTMwMDQ1NS0yZWI2/bDEtdDEwODB4MTA4/MC5qcGc', audioSrc: '/music/Beso.mp3'},
  { id: '5', name: 'Tu y yo', artist: 'KHEA', albumArt: 'https://imgs.search.brave.com/A4wC6LVgbyiX4DBl61sdm3hPCfeh5hcNd5EisT5wsCw/rs:fit:500:0:1:0/g:ce/aHR0cHM6Ly93d3cu/Y210di5jb20uYXIv/dGFwYXMtY2QvMDYy/MjgwNzAwMTcwODQ1/NjE4OS53ZWJw', audioSrc: '/music/Tu y yo.mp3'},
  { id: '6', name: 'Melon vino', artist: 'WOS', albumArt: 'https://imgs.search.brave.com/6e6Cu2MDKaOyxUYu7wXeN3UVswGth7H9FhWReV-a91w/rs:fit:500:0:1:0/g:ce/aHR0cHM6Ly9hbGJ1/bWdhbGxlcnlzdG9y/ZS5jb20vY2RuL3No/b3AvZmlsZXMvQ2Fw/dHVyYWRlcGFudGFs/bGEyMDI0LTA3LTI0/YWxhczEzLjM0LjU3/LnBuZz92PTE3MjE4/MzI0NjEmd2lkdGg9/MTQ0NQ', audioSrc: '/music/Melon Vino.mp3'},
  { id: '7', name: 'La mujer perfecta', artist: 'KURT', albumArt: 'https://imgs.search.brave.com/gurzhRIhigi6WEJGHLD596ZnNDf2pP72zUWqzNoQGQA/rs:fit:500:0:1:0/g:ce/aHR0cHM6Ly9zb3Vy/Y2UuYm9vbXBsYXlt/dXNpYy5jb20vZ3Jv/dXAxMC9NMDAvQzIv/NUEvYTVmYjJhOWNi/NDU4NDdkNWFkMzM5/ZDY4YzllMzNkM2Ff/NDY0XzQ2NC5qcGc', audioSrc: '/music/Nuevo tema.mp3'},
]);

const audioPlayer = ref(null);
const currentSong = ref(null);
const currentPlayingSongId = ref(null);
const isPaused = ref(true);
const isLoading = ref(false);
let playPromise = null;
let isProcessing = ref(false);

// --- ESTADO Y FUNCIONES PARA MODALES ---
// Download Modal
const isDownloadModalOpen = ref(false);
const songToDownload = ref(null);

const openDownloadModal = (song) => {
  songToDownload.value = song;
  isDownloadModalOpen.value = true;
};
const closeDownloadModal = () => {
  isDownloadModalOpen.value = false;
  songToDownload.value = null; // Limpiar la canción seleccionada
};
const executeDownload = (song) => {
  // Lógica de descarga que estaba en PlaylistItem, ahora centralizada aquí
  const link = document.createElement('a');
  link.href = song.audioSrc;
  const fileName = `${song.artist} - ${song.name}.mp3`.replace(/[^a-z0-9\-\_.]/gi, '_');
  link.download = fileName;
  document.body.appendChild(link);
  link.click();
  document.body.removeChild(link);

  // Opcional: mostrar una notificación de éxito después de la descarga
  openNotificationModal('success', '¡Descarga Iniciada!', `"${song.name}" se está descargando.`);
  closeDownloadModal(); // Cerrar el modal de descarga
};

// Notification Modal
const isNotificationModalOpen = ref(false);
const notificationModalTitle = ref('');
const notificationModalMessage = ref('');
const notificationModalType = ref('info');

const openNotificationModal = (type, title, message) => {
  notificationModalType.value = type;
  notificationModalTitle.value = title;
  notificationModalMessage.value = message;
  isNotificationModalOpen.value = true;
};
const closeNotificationModal = () => {
  isNotificationModalOpen.value = false;
};

// --- FIN ESTADO Y FUNCIONES PARA MODALES ---

const playSong = (songToPlay) => {
  if (isProcessing.value) return;

  isProcessing.value = true;
  if (currentPlayingSongId.value === songToPlay.id && !isPaused.value) return;

  audioPlayer.value.pause();
  audioPlayer.value.currentTime = 0;
  currentSong.value = songToPlay;
  currentPlayingSongId.value = songToPlay.id;
  audioPlayer.value.src = songToPlay.audioSrc;
  isLoading.value = true;

  playPromise = audioPlayer.value.play();
  playPromise?.then(() => {
    isPaused.value = false;
    isLoading.value = false;
    isProcessing.value = false;
  }).catch(err => {
    console.error("Error al iniciar reproducción:", err);
    // Mostrar un modal de error si la reproducción falla
    openNotificationModal('error', 'Error de Reproducción', `No se pudo reproducir "${songToPlay.name}".`);
    isPaused.value = true;
    isLoading.value = false;
    isProcessing.value = false;
  });
};

const pauseSong = (songToPause) => {
  if (isProcessing.value) return;

  isProcessing.value = true;
  if (currentPlayingSongId.value === songToPause.id) {
    audioPlayer.value.pause();
    isPaused.value = true;
  }
  isProcessing.value = false;
};

const toggleGlobalPlayPause = () => {
  if (!currentSong.value || isProcessing.value) return;

  isProcessing.value = true;
  if (isPaused.value) {
    playPromise = audioPlayer.value.play();
    playPromise?.then(() => {
      isPaused.value = false;
      isProcessing.value = false;
    }).catch(error => {
      console.error("Error al reanudar:", error);
      openNotificationModal('error', 'Error de Reproducción', `No se pudo reanudar la reproducción de "${currentSong.value.name}".`);
      isProcessing.value = false;
    });
  } else {
    audioPlayer.value.pause();
    isPaused.value = true;
    isProcessing.value = false;
  }
};

const onSongEnded = () => {
  const idx = songs.value.findIndex(s => s.id === currentPlayingSongId.value);
  if (idx !== -1 && idx < songs.value.length - 1) {
    playSong(songs.value[idx + 1]);
  } else {
    currentSong.value = null;
    currentPlayingSongId.value = null;
    isPaused.value = true;
    audioPlayer.value.src = '';
    openNotificationModal('info', 'Fin de la Lista', 'Has llegado al final de la playlist.');
  }
};

const onCanPlay = () => isLoading.value = false;
const onWaiting = () => isLoading.value = true;

const onAudioError = () => {
  console.error("Error al reproducir la canción. Verifica el archivo o formato.");
  openNotificationModal('error', 'Error de Archivo', 'Hubo un problema al cargar el archivo de música. Intenta con otra canción.');
  audioPlayer.value.pause();
  audioPlayer.value.src = '';
  currentSong.value = null;
  currentPlayingSongId.value = null;
  isPaused.value = true;
};

// Computed para alternar icono de play y bar de animación (mantener si se usa en otro lugar)
// const buttonIcon = computed(() => {
//   return isPaused.value ? ['fas', 'play'] : 'BarAnimationSong';
// });
</script>