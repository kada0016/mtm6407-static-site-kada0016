<template>
  <main class="page">
    <p class="eyebrow">03 — GAMING</p>

    <h1>Gaming</h1>

    <p class="intro">
      Gaming is one of the ways I like to relax and spend time with friends.
      I enjoy multiplayer games, competition and working together as a team.
    </p>

    <h2>What I Enjoy</h2>

    <div class="cards">
      <div class="card">
        <h3>Multiplayer</h3>
        <p>
          I enjoy playing multiplayer games and spending time with friends.
        </p>
      </div>

      <div class="card">
        <h3>Competition</h3>
        <p>
          Competitive games keep things interesting and give me something
          to improve at.
        </p>
      </div>

      <div class="card">
        <h3>Playing With Friends</h3>
        <p>
          Gaming is more enjoyable when I can play and communicate with
          friends.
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