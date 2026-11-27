<template>
  <main class="page">
    <p class="eyebrow">04 — PROJECTS</p>

    <h1>Projects</h1>

    <p class="intro">
      Here are some of the projects I have worked on while studying
      Interactive Media Design.
    </p>

    <h2>Selected Projects</h2>

    <div class="cards">
      <div class="card">
        <span>01</span>
        <h3>Campus Lost & Found</h3>
        <p>
          A web app concept designed to help students report and find
          lost items around campus.
        </p>
      </div>

      <div class="card">
        <span>02</span>
        <h3>APOD Search</h3>
        <p>
          A web project that uses the NASA Astronomy Picture of the Day
          API to explore space photography.
        </p>
      </div>

      <div class="card">
        <span>03</span>
        <h3>Web Design Projects</h3>
        <p>
          Various web design and development projects created using
          HTML, CSS, JavaScript, Bootstrap and Nuxt.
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

.card span {
  color: #8b5cf6;
  font-weight: 700;
}

.card h3 {
  font-size: 1.5rem;
  margin: 15px 0;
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