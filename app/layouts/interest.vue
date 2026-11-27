```vue
<template>
  <div class="site">
    <header class="navbar">
      <NuxtLink to="/" class="logo">JISHNU.</NuxtLink>

      <nav>
        <NuxtLink to="/">Home</NuxtLink>
        <NuxtLink to="/about">About</NuxtLink>
        <NuxtLink to="/anime">Anime</NuxtLink>
        <NuxtLink to="/photography">Photography</NuxtLink>
        <NuxtLink to="/gaming">Gaming</NuxtLink>
        <NuxtLink to="/projects">Projects</NuxtLink>
      </nav>
    </header>

    <main>
      <slot />
    </main>

    <footer>
      <p>© 2026 Jishnu. Built with Nuxt.</p>
    </footer>
  </div>
</template>

<style scoped>
.site {
  min-height: 100vh;
  background: #0f1115;
  color: white;
}

.navbar {
  display: flex;
  justify-content: space-between;
  align-items: center;
  padding: 24px 6%;
  border-bottom: 1px solid #292d35;
}

.logo {
  color: white;
  text-decoration: none;
  font-size: 1.4rem;
  font-weight: 800;
}

nav {
  display: flex;
  gap: 24px;
  flex-wrap: wrap;
}

nav a {
  color: #a7adb8;
  text-decoration: none;
}

nav a:hover {
  color: white;
}

main {
  min-height: calc(100vh - 140px);
}

footer {
  text-align: center;
  padding: 30px;
  color: #777;
  border-top: 1px solid #292d35;
}

@media (max-width: 768px) {
  .navbar {
    flex-direction: column;
    gap: 20px;
  }

  nav {
    justify-content: center;
    gap: 14px;
  }
}
</style>
```