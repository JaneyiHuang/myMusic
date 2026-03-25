<template>
  <div class="app">
    <aside class="sidebar">
      <div class="logo">Music</div>

      <!-- 左边导航栏 -->
      <nav class="menu">
        <div class="menu-item active">Listen Now</div>
        <div class="menu-item">Browse</div>
        <div class="menu-item">Library</div>
      </nav>
    </aside>

    <div class="right-panel">
      <main class="main-content">
        <header class="header">
          <div>
            <h1>Listen Now</h1>
            <p>Your favorite music, styled like Apple Music.</p>
          </div>
          <input class="search" type="text" placeholder="Search music" />
        </header>

        <section class="banner" :style="{ background: currentSong?.cover }">
          <div class="banner-text">
            <span class="tag">Now Selected</span>
            <h2>{{ currentSong?.title }}</h2>
            <p>{{ currentSong?.artist }}</p>
            <button>Play Now</button>
          </div>
        </section>

        <section class="section">
          <h3>Recently Played</h3>
          <div class="card-list">
            <!-- 四个音乐卡片 -->
            <div class="music-card" v-for="song in songs" :key="song.id" @click="selectSong(song)"
              :class="{ selected: currentSong?.id === song.id }">
              <!-- 如果 currentSong.id === song.id 成立，就给这个元素加上 selected 这个类名 -->
              <div class="cover" :style="{ background: song.cover }"></div>
              <h4>{{ song.title }}</h4>
              <p>{{ song.artist }}</p>
            </div>
          </div>
        </section>
      </main>

      <footer class="player-bar">
        <div class="player-left">
          <div class="player-cover" :style="{ background: currentSong?.cover }"></div>
          <div class="player-info">
            <h4>{{ currentSong?.title }}</h4>
            <p>{{ currentSong?.artist }}</p>
          </div>
        </div>

        <div class="player-middle">
          <div class="player-center">
            <button class="control-btn" @click="playPrevSong">⏮</button>
            <button class="play-btn" @click="togglePlay">
              {{ isPlaying ? '❚❚' : '▶' }}
            </button>
            <button class="control-btn" @click="playNextSong">⏭</button>
          </div>

          <div class="progress-area">
            <span class="time-text">{{ formatTime(currentTime) }}</span>

            <div class="progress-bar" @click="handleProgressClick" @mousedown="handleProgressBarMouseDown">
              <div class="progress-fill" :style="{ width: `${progressPercent}%` }"></div>

              <div class="progress-thumb" :style="{ left: `${progressPercent}%` }"
                @mousedown.stop="handleThumbMouseDown"></div>
                <!-- .stop 的意思是阻止事件继续冒泡。
因为小圆点本身在进度条里面，如果你点小圆点时不阻止冒泡，进度条本身的 mousedown 也会跟着触发，逻辑容易重叠。
所以这里加 .stop 比较稳。 -->
            </div>

            <span class="time-text">{{ formatTime(currentSong?.duration) }}</span>
          </div>
        </div>
      </footer>
    </div>
  </div>
</template>

<script setup lang="ts">
  import { ref, onBeforeUnmount, computed, onMounted } from 'vue';
  import { type SongInter, type Songs } from './types/song';
  const songs: Songs = [
    {
      id: 1,
      title: 'Midnight City',
      artist: 'M83',
      cover: 'linear-gradient(135deg, #ff9966, #ff5e62)',
      duration: 88
    },
    {
      id: 2,
      title: 'Blinding Lights',
      artist: 'The Weeknd',
      cover: 'linear-gradient(135deg, #f7971e, #ffd200)',
      duration: 300
    },
    {
      id: 3,
      title: 'Sunset Lover',
      artist: 'Petit Biscuit',
      cover: 'linear-gradient(135deg, #56ccf2, #2f80ed)',
      duration: 208
    },
    {
      id: 4,
      title: 'As It Was',
      artist: 'Harry Styles',
      cover: 'linear-gradient(135deg, #c471f5, #fa71cd)',
      duration: 400
    }
  ]

  let currentSong = ref(songs[0]!)
  let isPlaying = ref(false)
  let currentTime = ref(72)
  let timer: number | null = null

  const isDragging = ref(false)//是否正在拖动的标志

  let progressPercent = computed(() => {
    return (currentTime.value / currentSong.value.duration) * 100
  })

  // 只要我知道鼠标的横坐标，再知道进度条这个元素，我就能算出现在应该跳到哪一秒
  function updateProgressByClientX(clientX: number, progressBar: HTMLDivElement) {
    const rect = progressBar.getBoundingClientRect()
    const clickX = clientX - rect.left
    const progress = clickX / rect.width
    const safeProgress = Math.min(Math.max(progress, 0), 1)

    currentTime.value = Math.floor(safeProgress * currentSong.value.duration)
  }

  // function handleProgressClick(event: MouseEvent) {//点击修改进度条，MouseEvent鼠标事件对象
  //   const progressBar = event.currentTarget as HTMLDivElement
  //   // 拿到“当前绑定了点击事件的那个元素”，也就是进度条本身，as HTMLDivElement 是类型断言，明确知道这个元素是div
  //   const rect = progressBar.getBoundingClientRect()//获取这个进度条在页面里的位置和大小
  //   const clickX = event.clientX - rect.left//鼠标点击的位置，距离进度条左边有多远
  //   const progressPercent = clickX / rect.width//你点击的位置，占整个进度条宽度的比例是多少

  //   const safePercent = Math.min(Math.max(progressPercent, 0), 1)
  //   //安全保护，强行把结果强行限制在 0 ~ 1 之间。

  //   currentTime.value = Math.floor(progressPercent * currentSong.value.duration)//点击比例 × 歌曲总时长 = 目标播放时间
  // }
  function handleProgressClick(event: MouseEvent) {
    const progressBar = event.currentTarget as HTMLDivElement
    updateProgressByClientX(event.clientX, progressBar)
  }


  // 实现拖动
  function handleThumbMouseDown() {
    isDragging.value = true
  }

  function handleProgressBarMouseDown(event: MouseEvent) {
    const progressBar = event.currentTarget as HTMLDivElement
    isDragging.value = true
    updateProgressByClientX(event.clientX, progressBar)
  }


  // 监听整个窗口的鼠标移动和松开
  function handleMouseMove(event: MouseEvent) {
    if (!isDragging.value) return

    const progressBar = document.querySelector('.progress-bar') as HTMLDivElement | null
    if (!progressBar) return

    updateProgressByClientX(event.clientX, progressBar)
  }

  function handleMouseUp() {
    isDragging.value = false
  }



  function startProgress() {
    if (timer !== null) return
    /*因为如果你连续点很多次播放，可能会重复开启多个定时器。
    那时间就会涨得飞快。
    所以这里先判断：
    如果已经有定时器在跑了，就别再开新的*/

    timer = window.setInterval(() => {
      if (currentTime.value < currentSong.value.duration) {
        currentTime.value++
      } else {
        playNextSong()
      }
    }, 1000)
  }

  function stopProgress() {
    if (timer !== null) {
      clearInterval(timer)
      timer = null
    }
  }

  function selectSong(song: SongInter) {
    currentSong.value = song
    currentTime.value = 0
    isPlaying.value = true//这一步主要是为了切歌后自动进入播放状态

    stopProgress()//先停掉旧的定时器
    startProgress()//再开始新的计时
  }

  function togglePlay() {
    isPlaying.value = !isPlaying.value

    if (isPlaying.value) {
      startProgress()
    } else {
      stopProgress()
    }
  }

  function formatTime(time: number) {
    const minutes = Math.floor(time / 60)
    const seconds = time % 60
    return `${String(minutes).padStart(2, '0')}:${String(seconds).padStart(2, '0')}`
  }

  function playPrevSong() {
    const currentIndex = songs.findIndex(song => song.id === currentSong.value.id)
    // function (song) {
    //   return song.id === currentSong.value.id
    // }
    if (currentIndex === 0) {
      currentSong.value = songs[songs.length - 1]!
    } else {
      currentSong.value = songs[currentIndex - 1]!
    }

    currentTime.value = 0
    isPlaying.value = true

    stopProgress()
    startProgress()
  }

  function playNextSong() {
    const currentIndex = songs.findIndex(song => song.id === currentSong.value.id)

    if (currentIndex === songs.length - 1) {
      currentSong.value = songs[0]!
    } else {
      currentSong.value = songs[currentIndex + 1]!
    }

    currentTime.value = 0
    isPlaying.value = true

    stopProgress()
    startProgress()
  }

  onMounted(() => {
    window.addEventListener('mousemove', handleMouseMove)
    window.addEventListener('mouseup', handleMouseUp)
  })

  onBeforeUnmount(() => {//万一组件没了，就把定时器关掉，别让它还在后台跑
    stopProgress()
    window.removeEventListener('mousemove', handleMouseMove)
    window.removeEventListener('mouseup', handleMouseUp)
  })
</script>