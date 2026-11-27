<template>
  <main class="page">
    <p class="eyebrow">02 — PHOTOGRAPHY</p>

    <h1>Photography</h1>

    <p class="intro">
      Photography is something I enjoy because it allows me to capture
      moments, explore composition and experiment with light.
    </p>

    <h2>What I Enjoy</h2>

    <div class="cards">
      <div class="card">
        <h3>Composition</h3>
        <p>
          I enjoy experimenting with composition and finding interesting
          ways to frame a subject.
        </p>
      </div>

      <div class="card">
        <h3>Lighting</h3>
        <p>
          Exploring natural and artificial lighting helps me create different
          moods in my photographs.
        </p>
      </div>

      <div class="card">
        <h3>Visual Stories</h3>
        <p>
          I like using photography to capture moments and communicate ideas
          visually.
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