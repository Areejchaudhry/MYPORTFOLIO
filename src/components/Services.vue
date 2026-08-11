<template>
<section class="services-section">
  <div class="container">

  <!-- Services Header -->
  <div class="services-top">

    <!-- Left -->
    <div class="services-header">

      <p class="section-eyebrow">
        WHAT I CAN DO
      </p>

      <h2 class="services-title">
        Digital Solutions Built
        <span>Around Your Business.</span>
      </h2>

      <p class="services-intro">
        From websites and web applications to e-commerce and digital
        marketing, I help turn ideas into practical digital solutions.
      </p>

    </div>


    <!-- Right Interactive Panel -->
    <div class="process-panel">

      <p class="process-label">
        HOW I APPROACH PROJECTS
      </p>

      <div class="process-list">

        <div class="process-item">
          <span class="process-number">01</span>

          <div>
            <h3>Discover</h3>
            <p>Understand your goals and requirements.</p>
          </div>

          <i class="bi bi-arrow-up-right"></i>
        </div>


        <div class="process-item">
          <span class="process-number">02</span>

          <div>
            <h3>Build</h3>
            <p>Develop a practical and reliable solution.</p>
          </div>

          <i class="bi bi-arrow-up-right"></i>
        </div>


        <div class="process-item">
          <span class="process-number">03</span>

          <div>
            <h3>Grow</h3>
            <p>Improve, optimize and support your digital presence.</p>
          </div>

          <i class="bi bi-arrow-up-right"></i>
        </div>

      </div>

    </div>

  </div>


  <!-- Services List -->
  <div class="services-list">


    <!-- Service 01 -->
    <div class="service-item">

      <div class="service-number">
        01
      </div>

      <div class="service-content">

        <h3>
          Web Development
        </h3>

        <p class="service-subtitle">
          Websites • Web Applications • APIs
        </p>

        <p class="service-description">
          Responsive websites and web applications built around
          your business requirements, from frontend interfaces
          to backend APIs and database integration.
        </p>

      </div>

      <div class="service-arrow">
        <i class="bi bi-arrow-up-right"></i>
      </div>

    </div>


    <!-- Service 02 -->
    <div class="service-item">

      <div class="service-number">
        02
      </div>

      <div class="service-content">

        <h3>
          E-Commerce & Shopify
        </h3>

        <p class="service-subtitle">
          Shopify • Store Setup • Optimization
        </p>

        <p class="service-description">
          Helping businesses establish and improve their online
          stores through Shopify setup, customization and
          digital presence optimization.
        </p>

      </div>

      <div class="service-arrow">
        <i class="bi bi-arrow-up-right"></i>
      </div>

    </div>


    <!-- Service 03 -->
    <div class="service-item">

      <div class="service-number">
        03
      </div>

      <div class="service-content">

        <h3>
          Digital Marketing
        </h3>

        <p class="service-subtitle">
          Social Media • SEO • Content
        </p>

        <p class="service-description">
          Helping businesses strengthen their online presence
          through social media management, content planning,
          SEO basics and practical digital marketing.
        </p>

      </div>

      <div class="service-arrow">
        <i class="bi bi-arrow-up-right"></i>
      </div>

    </div>

  </div>

</div>
</section>

</template>
<style scoped>

.services-section {
  background-color: var(--primary-purple);
  padding: 80px 0;
  overflow: hidden;
}


.services-top {
  display: grid;
  grid-template-columns: minmax(0, 0.9fr) minmax(360px, 0.7fr);
  gap: 70px;
  align-items: start;

  max-width: 1080px;
  margin: 0 auto 55px;
}


/* =========================
   SERVICES HEADER
========================= */

.services-header {
  max-width: 560px;
  margin-bottom: 0;
}


.section-eyebrow {
  margin-bottom: 16px;
}


.services-title {
  color: var(--text-white);
  font-size: clamp(2.1rem, 4vw, 3.2rem);
  font-weight: 700;
  line-height: 1.15;
  margin-bottom: 20px;
}


.services-title span {
  color: var(--accent-purple);
  display: block;
}


.services-intro {
  color: var(--text-secondary);
  font-size: 0.92rem;
  line-height: 1.75;
  max-width: 500px;
  margin: 0;
}


/* =========================
   PROCESS PANEL
========================= */

.process-panel {
  width: 100%;
  max-width: 460px;

  background-color: var(--dark-purple);
  border: 1px solid var(--border-light);
  border-radius: 16px;

  padding: 24px 26px;

  justify-self: end;
}


.process-label {
  color: var(--text-muted);
  font-size: 0.68rem;
  font-weight: 600;
  letter-spacing: 1.7px;
  margin-bottom: 14px;
}


/* =========================
   PROCESS ITEMS
========================= */

.process-item {
  display: grid;
  grid-template-columns: 35px 1fr 25px;
  align-items: center;
  gap: 13px;

  padding: 15px 0;

  border-bottom: 1px solid var(--border-light);

  transition: all 0.3s ease;
}


.process-item:last-child {
  border-bottom: none;
}


.process-number {
  color: var(--accent-purple);
  font-size: 0.72rem;
  font-weight: 600;
}


.process-item h3 {
  color: var(--text-white);
  font-size: 0.9rem;
  font-weight: 600;
  margin-bottom: 3px;

  transition: color 0.3s ease;
}


.process-item p {
  color: var(--text-muted);
  font-size: 0.68rem;
  margin: 0;
  line-height: 1.5;
}


.process-item > i {
  color: var(--text-muted);
  font-size: 0.8rem;

  transition: all 0.3s ease;
}


/* =========================
   PROCESS HOVER
========================= */

.process-item:hover {
  padding-left: 7px;
}


.process-item:hover h3 {
  color: var(--accent-purple);
}


.process-item:hover > i {
  color: var(--accent-purple);
  transform: translate(3px, -3px);
}


/* =========================
   SERVICES LIST
========================= */

.services-list {
  max-width: 1080px;
  margin: 0 auto;

  border-top: 1px solid var(--border-light);
}


/* =========================
   SERVICE ITEM
========================= */

.service-item {
  position: relative;

  display: grid;
  grid-template-columns: 65px minmax(0, 1fr) 50px;
  align-items: center;
  gap: 25px;

  padding: 32px 20px;

  border-bottom: 1px solid var(--border-light);

  transition:
    background-color 0.35s ease,
    padding 0.35s ease;
}


/* =========================
   SERVICE HOVER
========================= */

.service-item:hover {
  background-color: var(--dark-purple);

  padding-left: 28px;
  padding-right: 28px;
}


/* =========================
   SERVICE NUMBER
========================= */

.service-number {
  color: var(--accent-purple);

  font-size: 0.78rem;
  font-weight: 600;
  letter-spacing: 1px;
}


/* =========================
   SERVICE CONTENT
========================= */

.service-content {
  min-width: 0;
}


.service-content h3 {
  color: var(--text-white);

  font-size: 1.3rem;
  font-weight: 600;

  margin-bottom: 6px;

  transition: color 0.3s ease;
}


.service-item:hover .service-content h3 {
  color: var(--accent-purple);
}


.service-subtitle {
  color: var(--text-secondary);

  font-size: 0.75rem;
  font-weight: 500;

  margin-bottom: 0;

  transition: margin-bottom 0.35s ease;
}


/* =========================
   SERVICE DESCRIPTION
========================= */

.service-description {
  color: var(--text-muted);

  font-size: 0.78rem;
  line-height: 1.65;

  max-width: 570px;

  margin: 0;

  opacity: 0;
  max-height: 0;
  overflow: hidden;

  transition:
    opacity 0.35s ease,
    max-height 0.35s ease,
    margin-top 0.35s ease;
}


.service-item:hover .service-subtitle {
  margin-bottom: 10px;
}


.service-item:hover .service-description {
  opacity: 1;
  max-height: 100px;
  margin-top: 0;
}


/* =========================
   SERVICE ARROW
========================= */

.service-arrow {
  width: 42px;
  height: 42px;

  display: flex;
  align-items: center;
  justify-content: center;

  border: 1px solid var(--border-light);
  border-radius: 50%;

  color: var(--text-white);

  transition:
    background-color 0.3s ease,
    color 0.3s ease,
    transform 0.3s ease;
}


.service-item:hover .service-arrow {
  background-color: var(--accent-purple);
  color: var(--primary-purple);

  transform: rotate(45deg);
}


/* =========================
   TABLET
========================= */

@media (max-width: 991.98px) {

  .services-section {
    padding: 70px 0;
  }

  .services-top {
    grid-template-columns: 1fr;
    gap: 45px;

    max-width: 720px;

    margin-bottom: 50px;
  }

  .services-header {
    max-width: 620px;
  }

  .process-panel {
    max-width: 620px;
    justify-self: start;
  }

  .services-list {
    max-width: 720px;
  }

  .service-item {
    grid-template-columns: 60px minmax(0, 1fr) 48px;
    gap: 20px;
  }

}


/* =========================
   MOBILE
========================= */

@media (max-width: 767.98px) {

  .services-section {
    padding: 60px 0;
  }


  .services-top {
    gap: 30px;
    margin-bottom: 40px;
  }


  .services-title {
    font-size: clamp(2rem, 9vw, 2.6rem);
  }


  .services-intro {
    font-size: 0.88rem;
    line-height: 1.7;
  }


  .process-panel {
    padding: 21px 20px;
    border-radius: 14px;
  }


  .process-item {
    grid-template-columns: 32px 1fr 22px;
    gap: 11px;
    padding: 14px 0;
  }


  .process-item p {
    font-size: 0.66rem;
  }


  .service-item {
    grid-template-columns: 40px minmax(0, 1fr) 42px;

    gap: 14px;

    padding: 27px 8px;
  }


  .service-item:hover {
    padding-left: 13px;
    padding-right: 13px;
  }


  .service-number {
    font-size: 0.72rem;
  }


  .service-content h3 {
    font-size: 1.08rem;
  }


  .service-subtitle {
    font-size: 0.68rem;
    line-height: 1.5;
  }


  /*
     Descriptions remain visible on mobile
     because hover interaction is unavailable.
  */

  .service-description {
    opacity: 1;
    max-height: none;

    font-size: 0.73rem;
    line-height: 1.65;

    margin-top: 10px;
  }


  .service-arrow {
    width: 36px;
    height: 36px;

    font-size: 0.75rem;
  }

}


/* =========================
   SMALL MOBILE
========================= */
@media (max-width: 480px) {

  .services-section {
    padding: 55px 0;
  }

  .services-top {
    margin-bottom: 35px;
  }

}  

</style>