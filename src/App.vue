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

    <main class="main-content">
      <header class="header">
        <div>
          <h1>Listen Now</h1>
          <p>Your favorite music, styled like Apple Music.</p>
        </div>
        <input class="search" type="text" placeholder="Search music" />
      </header>

      <section class="banner">
        <div class="banner-text">
          <span class="tag">Featured Playlist</span>
          <h2>Summer Nights</h2>
          <p>A soft and modern playlist for coding, reading, and relaxing.</p>
          <button>Play Now</button>
        </div>
      </section>

      <section class="section">
        <h3>Recently Played</h3>
        <div class="card-list">
          <!-- 四个音乐卡片 -->
          <div class="music-card" v-for="song in songs" :key="song.id">
            <div class="cover"></div>
            <h4>{{ song.title }}</h4>
            <p>{{ song.artist }}</p>
          </div>
        </div>
      </section>
    </main>
  </div>
</template>

<script setup lang="ts">
  const songs = [
    {
      id: 1,
      title: 'Midnight City',
      artist: 'M83',
    },
    {
      id: 2,
      title: 'Blinding Lights',
      artist: 'The Weeknd',
    },
    {
      id: 3,
      title: 'Sunset Lover',
      artist: 'Petit Biscuit',
    },
    {
      id: 4,
      title: 'As It Was',
      artist: 'Harry Styles',
    },
    {
      id: 5,
      title: 'Numb',
      artist: 'Linkin Park',
    }
  ]
</script>