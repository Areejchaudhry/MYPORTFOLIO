<template>
  <section id="home" class="hero-section">
    <div class="container">
      <div class="row align-items-center">

        <!-- Hero Content -->
        <div class="col-lg-6 hero-content">

          <p class="hero-eyebrow">
            FULL-STACK DEVELOPER
            <span>•</span>
            DIGITAL GROWTH
          </p>

          <h1 class="hero-title">
            Building Digital Solutions
            <br />
            That Help Businesses
            <span>Grow.</span>
          </h1>

          <p class="hero-description">
            I build responsive websites, web applications, e-commerce
            solutions and digital experiences that help businesses
            establish and grow their online presence.
          </p>

          <div class="hero-buttons">
            <a href="#projects" class="btn hero-primary-btn">
              View My Work
              <i class="bi bi-arrow-right"></i>
            </a>

            <a href="#contact" class="btn hero-secondary-btn">
              Let's Work Together
            </a>
          </div>

        </div>


        <!-- Developer Card -->
        <div class="col-lg-6 hero-visual">

          <div class="code-card">

            <!-- Code window header -->
            <div class="code-card-header">

              <div class="window-dots">
                <span></span>
                <span></span>
                <span></span>
              </div>

              <span class="file-name">
                developer.js
              </span>

            </div>


            <!-- Code -->
            <div class="code-content">

              <p>
                <span class="code-keyword">const</span>
                developer =
              </p>

              <p class="indent">
                {
              </p>

              <p class="indent-2">
                name:
                <span class="code-string">
                  "Areej"
                </span>,
              </p>

              <p class="indent-2">
                frontend:
                <span class="code-string">
                  "Vue.js"
                </span>,
              </p>

              <p class="indent-2">
                backend:
                <span class="code-string">
                  "Node.js"
                </span>,
              </p>

              <p class="indent-2">
                database:
                <span class="code-string">
                  "MongoDB"
                </span>,
              </p>

              <p class="indent-2">
                focus:
                <span class="code-string">
                  "Business Solutions"
                </span>
              </p>

              <p class="indent">
                };
              </p>

            </div>


            <!-- Status -->
            <div class="developer-status">
              <span class="status-dot"></span>
              Available for new projects
            </div>

          </div>


          <!-- Floating badges -->
          <div class="tech-badge badge-vue">
            <i class="bi bi-code-slash"></i>
            Vue.js
          </div>

          <div class="tech-badge badge-node">
            <i class="bi bi-server"></i>
            Node.js
          </div>

          <div class="tech-badge badge-api">
            <i class="bi bi-database"></i>
            MongoDB
          </div>

        </div>

      </div>


      <!-- Scroll Indicator -->
      <div class="scroll-indicator">
        <span>SCROLL TO EXPLORE</span>
        <i class="bi bi-arrow-down"></i>
      </div>

    </div>
  </section>
</template>
<style scoped>
/* =========================
   HERO SECTION
========================= */

.hero-section {
  position: relative;
  min-height: 88vh;
  display: flex;
  align-items: center;
  overflow: hidden;
  padding: 70px 0 100px;
}


/* Hero content */

.hero-content {
  position: relative;
  z-index: 2;
}

.hero-eyebrow {
  color: var(--accent-purple);
  font-size: 0.85rem;
  font-weight: 600;
  letter-spacing: 1.5px;
  margin-bottom: 20px;
}

.hero-eyebrow span {
  margin: 0 7px;
  color: var(--text-muted);
}


.hero-title {
  color: var(--text-white);
  font-size: clamp(2.7rem, 5vw, 4.5rem);
  font-weight: 700;
  line-height: 1.15;
  letter-spacing: -1.5px;
  margin-bottom: 25px;
}

.hero-title span {
  color: var(--accent-purple);
}


.hero-description {
  color: var(--text-secondary);
  font-size: 1.05rem;
  line-height: 1.8;
  max-width: 600px;
  margin-bottom: 35px;
}


/* Buttons */

.hero-buttons {
  display: flex;
  align-items: center;
  gap: 15px;
  flex-wrap: wrap;
}

.hero-primary-btn {
  background-color: var(--text-white);
  color: var(--primary-purple);
  padding: 13px 24px;
  border-radius: 10px;
  font-weight: 600;
  transition: all 0.3s ease;
}

.hero-primary-btn i {
  margin-left: 7px;
}

.hero-primary-btn:hover {
  background-color: var(--accent-purple);
  color: var(--primary-purple);
  transform: translateY(-3px);
}


.hero-secondary-btn {
  color: var(--text-white);
  border: 1px solid rgba(255, 255, 255, 0.35);
  padding: 13px 24px;
  border-radius: 10px;
  font-weight: 500;
  transition: all 0.3s ease;
}

.hero-secondary-btn:hover {
  background-color: var(--text-white);
  color: var(--primary-purple);
  transform: translateY(-3px);
}


/* =========================
   CODE CARD
========================= */

.hero-visual {
  position: relative;
  display: flex;
  justify-content: center;
  align-items: center;
  min-height: 500px;
}


/* Background glow */

.hero-visual::before {
  content: '';
  position: absolute;
  width: 420px;
  height: 420px;
  background: var(--accent-purple);
  opacity: 0.12;
  border-radius: 50%;
  filter: blur(100px);
}


/* Main card */

.code-card {
  position: relative;
  width: min(470px, 90%);
  background-color: var(--dark-purple);
  border: 1px solid var(--border-light);
  border-radius: 18px;
  padding: 0 0 22px;
  box-shadow: 0 25px 60px rgba(0, 0, 0, 0.25);
  z-index: 2;
}


/* Code header */

.code-card-header {
  display: flex;
  align-items: center;
  gap: 15px;
  padding: 16px 20px;
  border-bottom: 1px solid var(--border-light);
}


.window-dots {
  display: flex;
  gap: 6px;
}

.window-dots span {
  width: 9px;
  height: 9px;
  border-radius: 50%;
  background-color: var(--text-muted);
}


.file-name {
  color: var(--text-secondary);
  font-size: 0.8rem;
}


/* Code */

.code-content {
  padding: 25px 28px 15px;
  font-family: monospace;
  font-size: 0.9rem;
  line-height: 1.9;
}

.code-content p {
  margin: 0;
  color: var(--text-secondary);
}

.code-keyword {
  color: var(--accent-purple);
}

.code-string {
  color: #F2D8FF;
}

.indent {
  padding-left: 20px;
}

.indent-2 {
  padding-left: 40px;
}


/* Developer status */

.developer-status {
  margin: 5px 28px 0;
  padding: 10px 14px;
  background-color: rgba(255, 255, 255, 0.06);
  border-radius: 8px;
  color: var(--text-secondary);
  font-size: 0.75rem;
}

.status-dot {
  display: inline-block;
  width: 7px;
  height: 7px;
  background-color: #8FE388;
  border-radius: 50%;
  margin-right: 8px;
}


/* =========================
   FLOATING BADGES
========================= */

.tech-badge {
  position: absolute;
  z-index: 3;
  background-color: var(--card-purple);
  border: 1px solid var(--border-light);
  color: var(--text-white);
  padding: 10px 15px;
  border-radius: 10px;
  font-size: 0.8rem;
  font-weight: 500;
  box-shadow: 0 10px 25px rgba(0, 0, 0, 0.2);
}

.tech-badge i {
  color: var(--accent-purple);
  margin-right: 6px;
}

.badge-vue {
  top: 60px;
  left: 0;
}

.badge-node {
  right: 0;
  top: 180px;
}

.badge-api {
  bottom: 65px;
  left: 30px;
}


/* =========================
   SCROLL INDICATOR
========================= */

.scroll-indicator {
  position: absolute;
  bottom: 25px;
  left: 50%;
  transform: translateX(-50%);
  display: flex;
  flex-direction: column;
  align-items: center;
  gap: 7px;
  color: var(--text-muted);
  font-size: 0.65rem;
  letter-spacing: 1.5px;
}

.scroll-indicator i {
  color: var(--accent-purple);
  font-size: 1rem;
}


/* =========================
   HERO RESPONSIVE
========================= */

@media (max-width: 991.98px) {

  .hero-section {
    padding: 70px 0 120px;
  }

  .hero-content {
    text-align: center;
  }

  .hero-description {
    margin-left: auto;
    margin-right: auto;
  }

  .hero-buttons {
    justify-content: center;
  }

  .hero-visual {
    margin-top: 70px;
    min-height: 450px;
  }

}


@media (max-width: 575.98px) {

  .hero-section {
    padding: 50px 0 100px;
  }

  .hero-title {
    font-size: 2.4rem;
  }

  .hero-description {
    font-size: 0.95rem;
  }

  .hero-buttons {
    flex-direction: column;
    width: 100%;
  }

  .hero-buttons .btn {
    width: 100%;
  }

  .hero-visual {
    min-height: 390px;
  }

  .code-card {
    width: 100%;
  }

  .code-content {
    padding: 20px 18px 15px;
    font-size: 0.72rem;
  }

  .indent {
    padding-left: 12px;
  }

  .indent-2 {
    padding-left: 24px;
  }

  .tech-badge {
    font-size: 0.7rem;
    padding: 8px 10px;
  }

  .badge-vue {
    top: 30px;
    left: -5px;
  }

  .badge-node {
    right: -5px;
    top: 160px;
  }

  .badge-api {
    bottom: 35px;
    left: 5px;
  }

  .scroll-indicator {
    display: none;
  }

}
</style>