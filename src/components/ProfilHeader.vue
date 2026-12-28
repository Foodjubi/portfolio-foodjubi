<script setup>
const cvUrl = `${import.meta.env.BASE_URL}CV_Julien_Gaubert.pdf`

</script>

<template>
  	<header id="accueil" class="profile-header">
    <p class="eyebrow">PORTFOLIO · JULIEN GAUBERT</p>
    <h1>Julien Gaubert</h1>
    <h2 class="profile-subtitle">Développeur en apprentissage</h2>
    <p class="profile-description">Passionné par l'informatique et la programmation depuis l'âge de 12 ans, je suis animé par une grande curiosité et une véritable soif de connaissances. Ce qui me fascine dans le développement, c'est son évolution permanente et les possibilités infinies d'apprendre, de créer et de découvrir.

      Au fil des années, j'ai exploré plusieurs technologies, notamment Python avec la création de bots Discord (discord.py), ainsi que Java à travers le développement de plugins et de mods Minecraft.

      J'effectue un stage au sein du service développement de Plutonium du 8 décembre 2026 au 8 janvier 2027. Je suis également intéressé par les formations permettant d'approfondir mes compétences.</p>
      <div class="hero-actions">
        <a class="button button-secondary" :href="cvUrl" download="CV_Julien_Gaubert.pdf">
          Télécharger mon CV
        </a>
        <a 	href="#projets" class="button button-primary">
          Découvrir mes projets
        </a>
        <a class="button button-secondary" href="#contact">
          Me contacter
        </a>
        <a class="button button-secondary" href="https://github.com/Foodjubi" target="_blank" rel="noopener noreferrer">
          Voir mon GitHub
        </a>

      </div>
  </header>
</template>

<style scoped>
h1, h2, h3{
  color: var(--color-text);
}
</style>
