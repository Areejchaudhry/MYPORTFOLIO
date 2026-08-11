<template>
  <footer class="footer-section">

    <div class="container">

      <!-- Main Footer -->
      <div class="footer-main">

        <!-- Brand -->
        <div class="footer-brand">

          <a href="#" class="footer-logo">
            Areej<span>.</span>
          </a>

          <p>
            Full-Stack Developer and Social Media Manager
            building practical digital solutions.
          </p>

        </div>


        <!-- Navigation -->
        <div class="footer-navigation">

          <span class="footer-label">
            NAVIGATION
          </span>

          <div class="footer-links">

            <a href="#home">Home</a>

            <a href="#about">About</a>

            <a href="#services">Services</a>

            <a href="#projects">Projects</a>

            <a href="#contact">Contact</a>

          </div>

        </div>


        <!-- Connect -->
        <div class="footer-connect">

          <span class="footer-label">
            CONNECT
          </span>

          <div class="footer-socials">

            <a
              href="https://github.com/Areejchaudhry/"
              target="_blank"
              rel="noopener noreferrer"
              aria-label="GitHub"
            >
              <i class="bi bi-github"></i>
            </a>

            <a
              href="https://www.linkedin.com/in/areej-chaudhry-59530a2b0/"
              target="_blank"
              rel="noopener noreferrer"
              aria-label="LinkedIn"
            >
              <i class="bi bi-linkedin"></i>
            </a>

            <a
              href="mailto:volacestore@gmail.com"
              aria-label="Email"
            >
              <i class="bi bi-envelope"></i>
            </a>

          </div>

        </div>

      </div>


      <!-- Bottom -->
      <div class="footer-bottom">

        <p>
          © {{ new Date().getFullYear() }} Areej. All rights reserved.
        </p>

        <a href="#home" class="back-to-top">

          Back to top

          <i class="bi bi-arrow-up"></i>

        </a>

      </div>

    </div>

  </footer>
</template>
<style scoped>
/* =========================
   FOOTER
========================= */

.footer-section {
  background-color: #29133A;
  padding: 65px 0 25px;
}


/* =========================
   MAIN FOOTER
========================= */

.footer-main {
  display: grid;

  grid-template-columns: 1.5fr 1fr 0.5fr;

  gap: 70px;

  padding-bottom: 55px;
}


/* =========================
   BRAND
========================= */

.footer-logo {
  display: inline-block;

  color: var(--text-white);

  font-size: 1.5rem;

  font-weight: 700;

  text-decoration: none;

  margin-bottom: 12px;
}

.footer-logo span {
  color: var(--accent-purple);
}


.footer-brand p {
  color: var(--text-muted);

  font-size: 0.75rem;

  line-height: 1.7;

  max-width: 280px;

  margin: 0;
}


/* =========================
   LABEL
========================= */

.footer-label {
  display: block;

  color: var(--text-muted);

  font-size: 0.62rem;

  font-weight: 600;

  letter-spacing: 1.5px;

  margin-bottom: 18px;
}


/* =========================
   NAVIGATION
========================= */

.footer-links {
  display: flex;

  flex-wrap: wrap;

  gap: 10px 20px;

  max-width: 350px;
}

.footer-links a {
  color: var(--text-secondary);

  text-decoration: none;

  font-size: 0.72rem;

  transition: color 0.3s ease;
}

.footer-links a:hover {
  color: var(--accent-purple);
}


/* =========================
   SOCIALS
========================= */

.footer-socials {
  display: flex;

  gap: 9px;
}

.footer-socials a {
  width: 36px;
  height: 36px;

  display: flex;

  align-items: center;
  justify-content: center;

  color: var(--text-secondary);

  border: 1px solid var(--border-light);

  border-radius: 50%;

  text-decoration: none;

  font-size: 0.85rem;

  transition:
    color 0.3s ease,
    border-color 0.3s ease,
    transform 0.3s ease;
}

.footer-socials a:hover {
  color: var(--accent-purple);

  border-color: var(--accent-purple);

  transform: translateY(-3px);
}


/* =========================
   FOOTER BOTTOM
========================= */

.footer-bottom {
  display: flex;

  justify-content: space-between;

  align-items: center;

  gap: 20px;

  padding-top: 22px;

  border-top: 1px solid var(--border-light);
}


.footer-bottom p {
  color: var(--text-muted);

  font-size: 0.65rem;

  margin: 0;
}


.back-to-top {
  display: inline-flex;

  align-items: center;

  gap: 7px;

  color: var(--text-muted);

  text-decoration: none;

  font-size: 0.65rem;

  transition:
    color 0.3s ease,
    gap 0.3s ease;
}

.back-to-top:hover {
  color: var(--accent-purple);

  gap: 10px;
}


/* =========================
   RESPONSIVE
========================= */

@media (max-width: 991.98px) {

  .footer-main {
    grid-template-columns: 1fr 1fr;

    gap: 45px;
  }

  .footer-brand {
    grid-column: span 2;
  }

}


@media (max-width: 575.98px) {

  .footer-section {
    padding: 50px 0 20px;
  }

  .footer-main {
    grid-template-columns: 1fr;

    gap: 35px;

    padding-bottom: 40px;
  }

  .footer-brand {
    grid-column: auto;
  }

  .footer-bottom {
    align-items: flex-start;

    flex-direction: column;

    gap: 15px;
  }

}
</style>