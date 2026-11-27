<template>
  <section class="page">
    <p class="eyebrow">ABOUT ME</p>

    <h1>Hi, I'm Jishnu.</h1>

    <p class="intro">
      I'm an Interactive Media Design student at Algonquin College.
      I enjoy combining design, technology and creativity to create
      digital experiences.
    </p>

    <div class="content">
      <h2>What I Do</h2>
      <p>
        I'm interested in web design, user experience, photography,
        visual design and experimenting with new digital tools.
      </p>

      <h2>My Approach</h2>
      <p>
        I like keeping my designs simple, visually interesting and
        easy for people to understand and use.
      </p>
    </div>
  </section>
</template>

<style scoped>
.page {
  max-width: 900px;
  margin: 0 auto;
  padding: 100px 5%;
}

.eyebrow {
  color: #8B5CF6;
  font-weight: 700;
  letter-spacing: 3px;
}

h1 {
  font-size: clamp(3rem, 8vw, 6rem);
  margin: 20px 0;
}

.intro {
  font-size: 1.3rem;
  line-height: 1.7;
  color: #C5C5C5;
}

.content {
  margin-top: 70px;
}

h2 {
  margin-top: 40px;
}

p {
  line-height: 1.7;
  color: #B8B8B8;
}
</style>