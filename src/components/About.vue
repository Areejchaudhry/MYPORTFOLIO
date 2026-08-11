<template>
  <section id="about" class="about-section">

    <div class="container">

      <div class="row align-items-center g-4">

        <!-- About Content -->
        <div class="col-lg-6">

          <p class="section-eyebrow">
            ABOUT ME
          </p>

          <h2 class="section-title">
            Building With Purpose,
            <span>Growing With Every Project.</span>
          </h2>

          <p class="about-text">
            I'm a Software Engineering student and Full-Stack Developer
            focused on building practical, user-friendly digital solutions.
          </p>

          <p class="about-text">
            My experience includes frontend and backend development,
            REST APIs, databases, e-commerce, software testing, SEO
            and digital marketing.
          </p>

          <p class="about-text">
            I enjoy turning ideas and business requirements into
            functional digital products that are simple to use and
            built with purpose.
          </p>

          <a href="#contact" class="about-link">
            Let's work together
            <i class="bi bi-arrow-right"></i>
          </a>

        </div>


        <!-- Technical Toolbox -->
        <div class="col-lg-6">

          <div class="toolbox">

            <p class="toolbox-title">
              MY TECHNICAL TOOLBOX
            </p>


            <!-- Frontend -->
            <div class="skill-card">

              <div class="skill-icon">
                <i class="bi bi-window"></i>
              </div>

              <div>
                <h3>Frontend</h3>
                <p>
                  Vue.js • HTML • CSS • JavaScript • Bootstrap
                </p>
              </div>

            </div>


            <!-- Backend -->
            <div class="skill-card">

              <div class="skill-icon">
                <i class="bi bi-server"></i>
              </div>

              <div>
                <h3>Backend & APIs</h3>
                <p>
                  Node.js • Express.js • .NET • REST APIs
                </p>
              </div>

            </div>


            <!-- Database -->
            <div class="skill-card">

              <div class="skill-icon">
                <i class="bi bi-database"></i>
              </div>

              <div>
                <h3>Databases</h3>
                <p>
                  MongoDB • Mongoose • SQL Server
                </p>
              </div>

            </div>


            <!-- Other -->
            <div class="skill-card">

              <div class="skill-icon">
                <i class="bi bi-tools"></i>
              </div>

              <div>
                <h3>Other Skills</h3>
                <p>
                  Git • GitHub • API Testing • Shopify • SEO
                </p>
              </div>

            </div>

          </div>

        </div>

      </div>

    </div>

  </section>
</template>
<style scoped>
/* =========================
   ABOUT SECTION
========================= */

.about-section {
  background-color: var(--dark-purple);
  padding: 80px 0;
}


/* Section heading */

.section-eyebrow {
  color: var(--accent-purple);
  font-size: 0.8rem;
  font-weight: 600;
  letter-spacing: 2px;
  margin-bottom: 15px;
}


.section-title {
  color: var(--text-white);
  font-size: clamp(2rem, 4vw, 3rem);
  font-weight: 700;
  line-height: 1.2;
  margin-bottom: 25px;
}

.section-title span {
  color: var(--accent-purple);
  display: block;
}


.about-text {
  color: var(--text-secondary);
  font-size: 0.95rem;
  line-height: 1.9;
  margin-bottom: 18px;
  max-width: 600px;
}


/* About link */

.about-link {
  display: inline-flex;
  align-items: center;
  gap: 8px;
  margin-top: 10px;
  color: var(--accent-purple);
  text-decoration: none;
  font-size: 0.9rem;
  font-weight: 600;
  transition: all 0.3s ease;
}

.about-link:hover {
  color: var(--text-white);
  gap: 12px;
}


/* =========================
   TECHNICAL TOOLBOX
========================= */

.toolbox {
  padding-left: 30px;
}

.toolbox-title {
  color: var(--text-muted);
  font-size: 0.75rem;
  font-weight: 600;
  letter-spacing: 2px;
  margin-bottom: 20px;
}


.skill-card {
  display: flex;
  align-items: center;
  gap: 18px;

  background-color: var(--card-purple);
  border: 1px solid var(--border-light);
  border-radius: 14px;

  padding: 20px;
  margin-bottom: 14px;

  transition: all 0.3s ease;
}


.skill-card:hover {
  transform: translateX(6px);
  border-color: rgba(217, 167, 255, 0.4);
}


.skill-icon {
  min-width: 48px;
  height: 48px;

  display: flex;
  align-items: center;
  justify-content: center;

  background-color: rgba(255, 255, 255, 0.08);
  border-radius: 10px;

  color: var(--accent-purple);
  font-size: 1.2rem;
}


.skill-card h3 {
  color: var(--text-white);
  font-size: 0.95rem;
  font-weight: 600;
  margin-bottom: 5px;
}


.skill-card p {
  color: var(--text-muted);
  font-size: 0.78rem;
  margin: 0;
  line-height: 1.6;
}


/* =========================
   ABOUT RESPONSIVE
========================= */

@media (max-width: 991.98px) {

  .about-section {
    padding: 75px 0;
  }

  .toolbox {
    padding-left: 0;
    margin-top: 20px;
  }

}


@media (max-width: 575.98px) {

  .about-section {
    padding: 60px 0;
}

}
</style>