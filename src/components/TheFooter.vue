<script setup lang="ts">
</script>

<style scoped>
footer {
  background: var(--secondary-background-color);
  display: flex;
  gap: 1em;
  justify-content: space-between;
  color: white;
}

.links,
.social-media-icons {
  display: flex;
  flex-direction: column;
  color: white;
}

a,
a:visited {
  color: white;
}

.social-media-icons {
  text-align: center;
  gap: 1em;
  /*
  background-color: var(--secondary-background-color);
  */
}

#leftFooter {
  width: 150px;
  font-size: 12px;
  align-self: center;
}

#centerFooter {
  /*
  width: 400px;
  */
  display: flex;
  flex-direction: row;
  font-size: 16px;
}

#rightFooter {
  width: 150px;
  display: flex;
  flex-direction: row;
}
</style>

<template>
  <footer class="container">
    <section id="leftFooter" class="copyright-info">
      <p>© 2023 Book Hub</p>
    </section>
    <section id="centerFooter" class="links">
      <p>
        <router-link to="/">About us</router-link>
        |
        <router-link to="/">Contact us</router-link>
        |
        <router-link to="/">Directions</router-link>
      </p>
    </section>
    <section id="rightFooter" class="social-media-icons">
      <router-link to="/" class="social-media-icon-items">
        <img
            src="/social-media-icons/fb-icon.png"
            alt="facebook link"
            width="30"
            height="auto"
        />

      </router-link>
      <router-link to="/" class="social-media-icon-items">
        <img
            src="/social-media-icons/twitter-icon.png"
            alt="Twitter link"
            width="30"
            height="auto"
        />
      </router-link>
    </section>
  </footer>
</template>
