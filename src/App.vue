<script setup>
import api from "./config.js"
import { ref } from 'vue'

const posts = ref([])
const selected = ref(null)

api.get("/posts").then(res => {
  posts.value = res.data.posts
})

function openPost(post) {
  selected.value = post
  document.body.style.overflow = 'hidden'
}

function closePost() {
  selected.value = null
  document.body.style.overflow = ''
}
</script>

<template>
  <div class="page">

    <!-- Header -->
    <header class="header">
      <h1 class="site-title">POSTBOARD</h1>
      <p class="site-sub">{{ posts.length }} stories</p>
    </header>

    <!-- Grid -->
    <div class="grid">
      <div
        class="card"
        v-for="post in posts"
        :key="post.id"
        @click="openPost(post)"
      >
        <span class="badge">#{{ post.id }}</span>
        <h2 class="title">{{ post.title }}</h2>
        <p class="body">{{ post.body }}</p>
        <div class="tags">
          <span class="tag" v-for="tag in post.tags" :key="tag">{{ tag }}</span>
        </div>
        <div class="stats">
          <span class="stat">👁 {{ post.views.toLocaleString() }}</span>
          <span class="stat likes">👍 {{ post.reactions.likes }}</span>
          <span class="stat dislikes">👎 {{ post.reactions.dislikes }}</span>
          <span class="stat user">👤 User {{ post.userId }}</span>
        </div>
      </div>
    </div>

    <!-- Full Screen Detail Overlay -->
    <Transition name="fade">
      <div class="overlay" v-if="selected" @click.self="closePost">
        <div class="detail-card">

          <button class="close-btn" @click="closePost">✕</button>

          <div class="detail-top">
            <span class="detail-badge">#{{ selected.id }}</span>
            <span class="detail-user">👤 User {{ selected.userId }}</span>
          </div>

          <h2 class="detail-title">{{ selected.title }}</h2>

          <p class="detail-body">{{ selected.body }}</p>

          <div class="detail-tags">
            <span class="tag" v-for="tag in selected.tags" :key="tag">{{ tag }}</span>
          </div>

          <div class="detail-stats">
            <div class="detail-stat">
              <span class="stat-num">{{ selected.views.toLocaleString() }}</span>
              <span class="stat-label">Views</span>
            </div>
            <div class="detail-stat likes">
              <span class="stat-num">{{ selected.reactions.likes.toLocaleString() }}</span>
              <span class="stat-label">Likes</span>
            </div>
            <div class="detail-stat dislikes">
              <span class="stat-num">{{ selected.reactions.dislikes.toLocaleString() }}</span>
              <span class="stat-label">Dislikes</span>
            </div>
          </div>

        </div>
      </div>
    </Transition>

  </div>
</template>

<style scoped>
@import url('https://fonts.googleapis.com/css2?family=Playfair+Display:wght@700;900&family=DM+Sans:wght@300;400;500&display=swap');

* { box-sizing: border-box; margin: 0; padding: 0; }

.page {
  background: #0d0d0d;
  min-height: 100vh;
  padding: 48px 24px;
  font-family: 'DM Sans', sans-serif;
  color: #f0ebe0;
}

/* ── Header ── */
.header { text-align: center; margin-bottom: 48px; }

.site-title {
  font-family: 'Playfair Display', serif;
  font-size: clamp(3rem, 8vw, 6rem);
  font-weight: 900;
  letter-spacing: -2px;
  background: linear-gradient(135deg, #f0ebe0 30%, #c9a84c);
  -webkit-background-clip: text;
  -webkit-text-fill-color: transparent;
  background-clip: text;
}

.site-sub {
  color: #555;
  font-size: 0.8rem;
  letter-spacing: 3px;
  text-transform: uppercase;
  margin-top: 6px;
}

/* ── Grid ── */
.grid {
  display: grid;
  grid-template-columns: repeat(auto-fill, minmax(320px, 1fr));
  gap: 20px;
  max-width: 1400px;
  margin: 0 auto;
}

/* ── Card ── */
.card {
  background: #161616;
  border: 1px solid #2a2a2a;
  border-radius: 14px;
  padding: 24px;
  display: flex;
  flex-direction: column;
  gap: 12px;
  position: relative;
  cursor: pointer;
  transition: transform 0.2s, border-color 0.2s, box-shadow 0.2s;
}

.card:hover {
  transform: translateY(-4px);
  border-color: #c9a84c55;
  box-shadow: 0 12px 40px #c9a84c12;
}

.badge {
  position: absolute;
  top: 16px; right: 16px;
  background: #1e1e1e;
  border: 1px solid #333;
  color: #555;
  font-size: 0.68rem;
  padding: 2px 8px;
  border-radius: 20px;
  letter-spacing: 1px;
}

.title {
  font-family: 'Playfair Display', serif;
  font-size: 1.05rem;
  font-weight: 700;
  line-height: 1.4;
  padding-right: 32px;
}

.body {
  font-size: 0.85rem;
  line-height: 1.7;
  color: #777;
  font-weight: 300;
  flex: 1;
  /* clamp to 3 lines on cards */
  display: -webkit-box;
  -webkit-line-clamp: 3;
  -webkit-box-orient: vertical;
  overflow: hidden;
}

.tags { display: flex; flex-wrap: wrap; gap: 5px; }

.tag {
  font-size: 0.65rem;
  letter-spacing: 1.5px;
  text-transform: uppercase;
  font-weight: 500;
  color: #c9a84c;
  background: #c9a84c12;
  border: 1px solid #c9a84c33;
  padding: 2px 9px;
  border-radius: 20px;
}

.stats {
  display: flex;
  gap: 12px;
  padding-top: 10px;
  border-top: 1px solid #222;
  flex-wrap: wrap;
  font-size: 0.75rem;
}

.stat       { color: #555; }
.stat.likes { color: #5a9e6f; }
.stat.dislikes { color: #9e5a5a; }
.stat.user  { color: #5a7a9e; margin-left: auto; }

/* ── Overlay ── */
.overlay {
  position: fixed;
  inset: 0;
  background: #000000cc;
  backdrop-filter: blur(6px);
  display: flex;
  align-items: center;
  justify-content: center;
  z-index: 100;
  padding: 24px;
}

/* ── Detail Card ── */
.detail-card {
  background: #161616;
  border: 1px solid #333;
  border-radius: 20px;
  padding: 40px;
  width: 100%;
  max-width: 720px;
  max-height: 90vh;
  overflow-y: auto;
  position: relative;
  display: flex;
  flex-direction: column;
  gap: 20px;
  box-shadow: 0 32px 80px #000a;
}

.close-btn {
  position: absolute;
  top: 20px; right: 20px;
  background: #222;
  border: 1px solid #333;
  color: #888;
  width: 32px; height: 32px;
  border-radius: 50%;
  cursor: pointer;
  font-size: 0.85rem;
  display: flex; align-items: center; justify-content: center;
  transition: background 0.15s, color 0.15s;
}
.close-btn:hover { background: #c9a84c22; color: #c9a84c; border-color: #c9a84c55; }

.detail-top {
  display: flex;
  align-items: center;
  justify-content: space-between;
}

.detail-badge {
  background: #1e1e1e;
  border: 1px solid #333;
  color: #555;
  font-size: 0.7rem;
  padding: 3px 10px;
  border-radius: 20px;
  letter-spacing: 1px;
}

.detail-user { font-size: 0.82rem; color: #5a7a9e; }

.detail-title {
  font-family: 'Playfair Display', serif;
  font-size: clamp(1.4rem, 3vw, 2rem);
  font-weight: 700;
  line-height: 1.3;
  padding-right: 24px;
  color: #f0ebe0;
}

.detail-body {
  font-size: 0.95rem;
  line-height: 1.8;
  color: #999;
  font-weight: 300;
}

.detail-tags { display: flex; flex-wrap: wrap; gap: 7px; }

.detail-stats {
  display: flex;
  gap: 24px;
  padding-top: 20px;
  border-top: 1px solid #222;
  flex-wrap: wrap;
}

.detail-stat {
  display: flex;
  flex-direction: column;
  gap: 2px;
}

.stat-num {
  font-size: 1.4rem;
  font-weight: 700;
  font-family: 'Playfair Display', serif;
  color: #f0ebe0;
}

.stat-label {
  font-size: 0.7rem;
  letter-spacing: 2px;
  text-transform: uppercase;
  color: #444;
}

.detail-stat.likes .stat-num   { color: #5a9e6f; }
.detail-stat.dislikes .stat-num { color: #9e5a5a; }

/* ── Transition ── */
.fade-enter-active, .fade-leave-active { transition: opacity 0.2s ease; }
.fade-enter-from, .fade-leave-to { opacity: 0; }
</style>