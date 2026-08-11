<template>
  <section id="projects" class="projects-section">

    <div class="container">

  <!-- Section Header -->
  <div class="projects-header">

    <div>
      <p class="section-eyebrow">
        SELECTED WORK
      </p>

      <h2 class="projects-title">
        Projects I've Built
        <span>& Worked On.</span>
      </h2>
    </div>

    <p class="projects-intro">
      A selection of projects that showcase my experience across
      full-stack development, APIs, databases and software testing.
    </p>

  </div>


  <!-- =========================
       PROJECT 01
  ========================== -->

  <article class="project-feature">

    <!-- Project Screenshot -->
    <div class="project-visual">

      <div class="project-image-frame">

        <div class="project-image-header">

          <div class="window-dots">
            <span></span>
            <span></span>
            <span></span>
          </div>

          <span>DevPaste</span>

        </div>

        <div class="project-image">

          <img
            src="../assets/Devpaste_SS.png"
            alt="DevPaste project screenshot"
          />

        </div>

      </div>

    </div>


    <!-- Project Information -->
    <div class="project-info">

      <span class="project-number">
        01
      </span>

      <p class="project-type">
        FULL-STACK WEB APPLICATION
      </p>

      <h3>
        DevPaste
      </h3>

      <p class="project-description">
        A code snippet sharing platform where users can create,
        manage, search and organize their code snippets.
      </p>

      <div class="project-tech">

        <span>Vue.js</span>
        <span>Node.js</span>
        <span>Express.js</span>
        <span>MongoDB</span>

      </div>

      <div class="project-links">

            <!-- GitHub -->
            <a
              href="https://github.com/Areejchaudhry/DevPaste_CodeSnippeters"
              target="_blank"
              rel="noopener noreferrer"
              class="project-link"
            >
              View on GitHub
              <i class="bi bi-arrow-up-right"></i>
            </a>

            <!-- Live Project -->
            <a
              href="https://dev-paste-code-snippeters.vercel.app/"
              target="_blank"
              rel="noopener noreferrer"
              class="project-link"
            >
              View Live
              <i class="bi bi-arrow-up-right"></i>
            </a>

          </div>

    </div>

  </article>


  <!-- =========================
       PROJECT 02
  ========================== -->

  <article class="project-feature project-reverse">

    <!-- Project Screenshot -->
    <div class="project-visual">

      <div class="project-image-frame">

        <div class="project-image-header">

          <div class="window-dots">
            <span></span>
            <span></span>
            <span></span>
          </div>

          <span>AutoTest Studio</span>

        </div>

        <div class="project-image">

          <img
            src="../assets/Autotest_SS.png"
            alt="AutoTest Studio project screenshot"
          />

        </div>

      </div>

    </div>


    <!-- Project Information -->
    <div class="project-info">

      <span class="project-number">
        02
      </span>

      <p class="project-type">
        SOFTWARE TESTING TOOL
      </p>

      <h3>
        AutoTest Studio
      </h3>

      <p class="project-description">
        A tool that processes Swagger/OpenAPI specifications
        and generates API test cases using a rule-based testing
        approach.
      </p>

      <div class="project-tech">

        <span>Vue.js</span>
        <span>Vite</span>
        <span>OpenAPI</span>
        <span>API Testing</span>

      </div>

          <div class="project-links">

            <!-- GitHub -->
            <a
              href="https://github.com/Areejchaudhry/AutoTest_Studio"
              target="_blank"
              rel="noopener noreferrer"
              class="project-link"
            >
              View on GitHub
              <i class="bi bi-arrow-up-right"></i>
            </a>

            <!-- Live Project -->
            <a
              href="https://auto-test-studio-3hgh.vercel.app/"
              target="_blank"
              rel="noopener noreferrer"
              class="project-link"
            >
              View Live
              <i class="bi bi-arrow-up-right"></i>
            </a>

          </div>

    </div>

  </article>

</div>

  </section>
</template>
<style scoped>
.projects-section {
  background-color: var(--primary-purple);
  padding: 80px 0;
}

.projects-header {
  max-width: 1080px;
  margin: 0 auto 60px;

  display: grid;
  grid-template-columns: 1fr 0.7fr;
  gap: 70px;

  align-items: end;
}


.projects-title {
  color: var(--text-white);

  font-size: clamp(2.2rem, 4vw, 3.2rem);
  font-weight: 700;
  line-height: 1.15;

  margin: 0;
}


.projects-title span {
  display: block;
  color: var(--accent-purple);
}


.projects-intro {
  color: var(--text-secondary);

  font-size: 0.9rem;
  line-height: 1.75;

  max-width: 460px;

  margin: 0;
}

.project-feature {
  max-width: 1080px;

  margin: 0 auto 80px;

  display: grid;
  grid-template-columns: minmax(0, 1.25fr) minmax(300px, 0.75fr);

  gap: 70px;

  align-items: center;
}


.project-feature:last-child {
  margin-bottom: 0;
}


/* =========================
   REVERSE PROJECT
========================= */

.project-reverse {
  grid-template-columns: minmax(300px, 0.75fr) minmax(0, 1.25fr);
}


.project-reverse .project-visual {
  order: 2;
}


.project-reverse .project-info {
  order: 1;
}


/* =========================
   PROJECT VISUAL
========================= */

.project-visual {
  width: 100%;
}


/* =========================
   IMAGE FRAME
========================= */

.project-image-frame {
  width: 100%;

  overflow: hidden;

  background-color: var(--dark-purple);

  border: 1px solid var(--border-light);

  border-radius: 16px;

  box-shadow: 0 20px 50px rgba(0, 0, 0, 0.15);

  transition:
    transform 0.4s ease,
    border-color 0.4s ease;
}


.project-image-frame:hover {
  transform: translateY(-6px);
  border-color: var(--accent-purple);
}


/* =========================
   IMAGE HEADER
========================= */

.project-image-header {
  height: 42px;

  display: flex;
  align-items: center;

  padding: 0 16px;

  border-bottom: 1px solid var(--border-light);

  color: var(--text-muted);

  font-size: 0.7rem;
}


.window-dots {
  display: flex;
  gap: 6px;

  margin-right: 12px;
}


.window-dots span {
  width: 7px;
  height: 7px;

  border-radius: 50%;

  background-color: var(--border-light);
}


/* =========================
   PROJECT IMAGE
========================= */

.project-image {
  width: 100%;

  background-color: var(--dark-purple);

  overflow: hidden;
}


.project-image img {
  display: block;

  width: 100%;
  height: auto;

  object-fit: cover;

  transition: transform 0.5s ease;
}


.project-image-frame:hover .project-image img {
  transform: scale(1.02);
}


/* =========================
   PROJECT INFO
========================= */

.project-info {
  max-width: 420px;
}


.project-number {
  display: block;

  color: var(--accent-purple);

  font-size: 0.8rem;
  font-weight: 600;

  letter-spacing: 1px;

  margin-bottom: 18px;
}

/* =========================
   PROJECT LINKS
========================= */

.project-links {
  display: flex;
  align-items: center;
  gap: 22px;
  flex-wrap: wrap;
}


.project-link {
  display: inline-flex;

  align-items: center;
  gap: 9px;

  color: var(--text-white);

  font-size: 0.8rem;
  font-weight: 600;

  text-decoration: none;

  padding-bottom: 6px;

  border-bottom: 1px solid var(--accent-purple);

  transition:
    color 0.3s ease,
    gap 0.3s ease;
}


.project-link:hover {
  color: var(--accent-purple);
  gap: 13px;
}


.project-link i {
  font-size: 0.75rem;
}
.project-type {
  color: var(--text-muted);

  font-size: 0.68rem;
  font-weight: 600;

  letter-spacing: 1.7px;

  margin-bottom: 12px;
}


.project-info h3 {
  color: var(--text-white);

  font-size: 2rem;
  font-weight: 650;

  margin-bottom: 16px;

  transition: color 0.3s ease;
}


.project-info:hover h3 {
  color: var(--accent-purple);
}


.project-description {
  color: var(--text-secondary);

  font-size: 0.85rem;
  line-height: 1.75;

  margin-bottom: 24px;
}


/* =========================
   PROJECT TECHNOLOGIES
========================= */

.project-tech {
  display: flex;
  flex-wrap: wrap;

  gap: 8px;

  margin-bottom: 28px;
}


.project-tech span {
  color: var(--text-secondary);

  font-size: 0.68rem;

  padding: 7px 11px;

  border: 1px solid var(--border-light);

  border-radius: 50px;

  transition:
    color 0.3s ease,
    border-color 0.3s ease,
    background-color 0.3s ease;
}


.project-tech span:hover {
  color: var(--text-white);

  border-color: var(--accent-purple);

  background-color: var(--dark-purple);
}


/* =========================
   PROJECT LINK
========================= */

.project-link {
  display: inline-flex;

  align-items: center;
  gap: 9px;

  color: var(--text-white);

  font-size: 0.8rem;
  font-weight: 600;

  text-decoration: none;

  padding-bottom: 6px;

  border-bottom: 1px solid var(--accent-purple);

  transition:
    color 0.3s ease,
    gap 0.3s ease;
}


.project-link:hover {
  color: var(--accent-purple);

  gap: 13px;
}


.project-link i {
  font-size: 0.75rem;
}


/* =========================
   TABLET
========================= */

@media (max-width: 991.98px) {

  .projects-section {
    padding: 70px 0;
  }

  .projects-header {
    grid-template-columns: 1fr;

    gap: 25px;

    max-width: 720px;

    margin-bottom: 50px;
  }

  .projects-intro {
    max-width: 600px;
  }

  .project-feature,
  .project-reverse {
    grid-template-columns: 1fr;

    max-width: 720px;

    gap: 35px;

    margin-bottom: 65px;
  }

  .project-reverse .project-visual,
  .project-reverse .project-info {
    order: initial;
  }

  .project-info {
    max-width: 600px;
  }

}


/* =========================
   MOBILE
========================= */

@media (max-width: 767.98px) {

  .projects-section {
    padding: 60px 0;
  }


  .projects-header {
    margin-bottom: 40px;
  }


  .projects-title {
    font-size: 2rem;
  }


  .projects-intro {
    font-size: 0.84rem;
  }


  .project-feature,
  .project-reverse {
    gap: 28px;

    margin-bottom: 55px;
  }


  .project-image-frame {
    border-radius: 12px;
  }


  .project-image-header {
    height: 38px;

    padding: 0 12px;
  }


  .project-info h3 {
    font-size: 1.6rem;
  }


  .project-description {
    font-size: 0.8rem;
  }

}


/* =========================
   SMALL MOBILE
========================= */

@media (max-width: 480px) {

  .projects-section {
    padding: 55px 0;
  }


  .projects-title {
    font-size: 1.8rem;
  }


  .project-feature,
  .project-reverse {
    gap: 22px;

    margin-bottom: 45px;
  }


  .project-info h3 {
    font-size: 1.45rem;
  }


  .project-tech span {
    font-size: 0.63rem;

    padding: 6px 9px;
  }

}
</style>