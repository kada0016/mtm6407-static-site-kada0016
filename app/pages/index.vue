<template>
  <div class="home">
    <section class="hero">
      <p class="eyebrow">WELCOME TO MY DIGITAL WORLD</p>

      <h1>
        Design, creativity,
        <span>and the things I enjoy.</span>
      </h1>

      <p class="intro">
        I'm Jishnu, an Interactive Media Design student who enjoys
        exploring design, photography, anime, gaming, and web development.
      </p>

      <div class="buttons">
        <NuxtLink to="/projects" class="primary">
          View My Projects
        </NuxtLink>

        <NuxtLink to="/about" class="secondary">
          About Me
        </NuxtLink>
      </div>
    </section>

    <section class="interests">
      <p class="section-label">WHAT I ENJOY</p>
      <h2>My Interests</h2>

      <div class="cards">
        <NuxtLink to="/anime" class="card">
          <span>01</span>
          <h3>Anime</h3>
          <p>
            Stories, characters and worlds that keep me interested.
          </p>
        </NuxtLink>

        <NuxtLink to="/photography" class="card">
          <span>02</span>
          <h3>Photography</h3>
          <p>
            Exploring composition, lighting and visual storytelling.
          </p>
        </NuxtLink>

        <NuxtLink to="/gaming" class="card">
          <span>03</span>
          <h3>Gaming</h3>
          <p>
            Multiplayer games and spending time playing with friends.
          </p>
        </NuxtLink>
      </div>
    </section>
  </div>
</template>

<style scoped>
.home {
  max-width: 1200px;
  margin: 0 auto;
  padding: 80px 6%;
}

.hero {
  max-width: 850px;
  padding: 60px 0 100px;
}

.eyebrow,
.section-label {
  color: #8B5CF6;
  font-weight: 700;
  letter-spacing: 2px;
  font-size: 0.8rem;
}

h1 {
  font-size: clamp(3rem, 7vw, 6rem);
  line-height: 0.98;
  margin: 20px 0;
}

h1 span {
  color: #8B5CF6;
}

.intro {
  max-width: 650px;
  color: #A7ADB8;
  font-size: 1.15rem;
  line-height: 1.7;
}

.buttons {
  display: flex;
  gap: 15px;
  margin-top: 35px;
}

.buttons a {
  padding: 14px 22px;
  border-radius: 8px;
  text-decoration: none;
}

.primary {
  background: #8B5CF6;
  color: #E3E0D1;
}

.secondary {
  border: 1px solid #444;
  color: #E3E0D1;
}

.interests {
  padding-bottom: 80px;
}

.interests h2 {
  font-size: 2rem;
  margin-top: 10px;
}

.cards {
  display: grid;
  grid-template-columns: repeat(3, 1fr);
  gap: 20px;
  margin-top: 25px;
}

.card {
  background: #303139;
  border: 1px solid #3B3C45;
  border-radius: 14px;
  padding: 30px;
  text-decoration: none;
  color: #E3E0D1;
  transition: transform 0.2s;
}

.card:hover {
  transform: translateY(-5px);
}

.card span {
  color: #8B5CF6;
  font-weight: 700;
}

.card h3 {
  font-size: 1.5rem;
}

.card p {
  color: #A7ADB8;
  line-height: 1.6;
}

@media (max-width: 768px) {
  .home {
    padding: 40px 5%;
  }

  .hero {
    padding: 40px 0 70px;
  }

  .cards {
    grid-template-columns: 1fr;
  }

  .buttons {
    flex-direction: column;
  }

  .buttons a {
    text-align: center;
  }
}
</style>