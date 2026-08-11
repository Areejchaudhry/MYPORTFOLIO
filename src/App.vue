<script setup>
import Navbar from './components/Navbar.vue'
import Hero from './components/Hero.vue'
import About from './components/About.vue'
import Services from './components/Services.vue'
import Projects from './components/Projects.vue'
import Demos from './components/Demos.vue'
import CaseStudy from './components/CaseStudy.vue'
import Contact from './components/Contact.vue'
import Footer from './components/Footer.vue'
</script>

<template>
  <Navbar />

  <main>
    <Hero />
    <About />
    <Services />
    <Projects />
    <Demos />
    <CaseStudy />
    <Contact />
  </main>

  <Footer />
</template>