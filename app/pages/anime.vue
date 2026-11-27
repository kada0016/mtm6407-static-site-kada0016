<script setup>
definePageMeta({
  layout: 'interest'
})
</script>

<template>
  <main class="page">
    <p class="eyebrow">01 — ANIME</p>

    <h1>Anime</h1>

    <p class="intro">
      Anime is one of the things I enjoy watching in my free time.
      I like the combination of storytelling, characters, world-building
      and visual style.
    </p>

    <h2>Shows I Enjoy</h2>

    <div class="cards">
      <div class="card">
        <h3>One piece</h3>
        <p>
          One Piece is my favourite anime. I’ve caught up with the series
          and I’m currently waiting for new episodes. I enjoy its huge world,
          memorable characters, adventures, and the way the story continues
          to build over time.
        </p>
      </div>

      <div class="card">
        <h3>Black Clover</h3>
        <p>
          Black Clover is another one of my favourites. I enjoy its action,
          character development, and the journey of Asta as he works toward
          becoming the Wizard King despite having no magic.
        </p>
      </div>
    </div>
  </main>
</template>

<style scoped>
.page {
  max-width: 800px;
  margin: 0 auto;
  padding: 100px 20px;
}

.eyebrow {
  color: #8B5CF6;
  font-weight: 700;
  letter-spacing: 3px;
}

h1 {
  font-size: 5rem;
  margin: 20px 0;
}

.intro {
  font-size: 1.2rem;
  line-height: 1.7;
  margin-bottom: 70px;
}

h2 {
  margin-bottom: 25px;
}

.cards {
  display: grid;
  gap: 20px;
}

.card {
  background: #303139;
  border: 1px solid #3B3C45;
  border-radius: 16px;
  padding: 30px;
}

.card h3 {
  font-size: 1.5rem;
  margin-bottom: 15px;
}

.card p {
  line-height: 1.6;
}

@media (max-width: 768px) {
  .page {
    padding: 60px 5%;
  }

  h1 {
    font-size: 3.5rem;
  }
}
</style>