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
        <h3>Naruto</h3>
        <p>
          I enjoy Naruto because of its characters, friendships and
          long-term character development.
        </p>
      </div>

      <div class="card">
        <h3>Death Note</h3>
        <p>
          Death Note is interesting to me because of its psychological
          storytelling and the conflict between its main characters.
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
  color: #8b5cf6;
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
  border: 1px solid #3b3c45;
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