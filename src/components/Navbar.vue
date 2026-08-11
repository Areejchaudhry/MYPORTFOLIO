<template>
  <nav class="navbar navbar-expand-lg portfolio-navbar">
    <div class="container">

      <!-- Logo -->
      <a class="navbar-brand portfolio-logo" href="#home">
        AREEJ<span>.</span>
      </a>

      <!-- Mobile menu button -->
      <button
        class="navbar-toggler"
        type="button"
        data-bs-toggle="collapse"
        data-bs-target="#portfolioNavbar"
        aria-controls="portfolioNavbar"
        aria-expanded="false"
        aria-label="Toggle navigation"
      >
        <i class="bi bi-list"></i>
      </button>

      <!-- Navigation links -->
      <div class="collapse navbar-collapse" id="portfolioNavbar">

        <ul class="navbar-nav mx-auto mb-3 mb-lg-0">

          <li class="nav-item">
            <a class="nav-link" href="#about">About</a>
          </li>

          <li class="nav-item">
            <a class="nav-link" href="#services">Services</a>
          </li>

          <li class="nav-item">
            <a class="nav-link" href="#projects">Projects</a>
          </li>

          <li class="nav-item">
            <a class="nav-link" href="#demos">Demos</a>
          </li>

          <li class="nav-item">
            <a class="nav-link" href="#contact">Contact</a>
          </li>

        </ul>

        <!-- CTA -->
        <a href="https://wa.me/923260988037" class="btn navbar-cta">
          Let's Talk
        </a>

      </div>
    </div>
  </nav>
</template>
<style scoped>
/* =========================
   NAVBAR
========================= */

.portfolio-navbar {
  background-color: var(--primary-purple);
  padding: 20px 0;
  position: relative;
  z-index: 1000;
}

/* Logo */

.portfolio-logo {
  color: var(--text-white) !important;
  font-size: 1.5rem;
  font-weight: 700;
  letter-spacing: 1px;
}

.portfolio-logo span {
  color: var(--accent-purple);
}

/* Navigation links */

.portfolio-navbar .nav-link {
  color: var(--text-secondary);
  font-size: 0.95rem;
  font-weight: 500;
  margin: 0 12px;
  transition: color 0.3s ease;
}

.portfolio-navbar .nav-link:hover {
  color: var(--accent-purple);
}

/* CTA button */

.navbar-cta {
  background-color: var(--text-white);
  color: var(--primary-purple);
  font-weight: 600;
  padding: 10px 20px;
  border-radius: 10px;
  transition: all 0.3s ease;
}

.navbar-cta:hover {
  background-color: var(--accent-purple);
  color: var(--primary-purple);
  transform: translateY(-2px);
}

/* Mobile menu button */

.navbar-toggler {
  border: 1px solid var(--border-light);
  padding: 7px 10px;
}

.navbar-toggler:focus {
  box-shadow: none;
}

.navbar-toggler i {
  color: var(--text-white);
  font-size: 1.5rem;
}

/* Mobile */

@media (max-width: 991.98px) {

  .portfolio-navbar {
    padding: 16px 0;
  }

  .navbar-collapse {
    padding-top: 20px;
  }

  .portfolio-navbar .nav-link {
    margin: 8px 0;
  }

  .navbar-cta {
    display: inline-block;
    margin-top: 10px;
  }
}
</style>