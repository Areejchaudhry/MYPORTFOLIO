<template>
  <section id="case-study" class="case-study-section">

    <div class="container">

      <!-- Header -->
      <div class="case-study-header">

        <div>

          <p class="section-eyebrow">
            CASE STUDY
          </p>

          <h2 class="case-study-title">
            From Strategy
            <span>To Working System.</span>
          </h2>

        </div>

        <div class="case-study-project">

          <span>
            FEATURED PROJECT
          </span>

          <strong>
            Laptop E-commerce Business
          </strong>

        </div>

      </div>


      <!-- Main Case Study -->
      <div class="case-study-content">

        <!-- Challenge -->
        <div class="case-block">

          <div class="case-number">
            01
          </div>

          <div>

            <p class="case-label">
              THE CHALLENGE
            </p>

            <h3>
              Weak online visibility &
              Inconsistent social media presence

            </h3>

            <p>
              
              
              There was a need for better product presentation on social media
              to attract relevant customers
              and to strengthen brand identity.
              There was problem of improving website visibility
              to generate more interest in available laptops.

            </p>

          </div>

        </div>


        <!-- Solution -->
        <div class="case-block">

          <div class="case-number">
            02
          </div>

          <div>

            <p class="case-label">
              THE SOLUTION
            </p>

            <h3>
              Content Strategy, Marketing & E-commerce
            </h3>

            <p>
              I made New Content Strategy with Content Pillars,
              Created Calendar with marketing campaigns
              and developed Shopify Store with Products management.
            </p>

          </div>

        </div>


        <!-- Process -->
        <div class="case-block">

          <div class="case-number">
            03
          </div>

          <div>

            <p class="case-label">
              THE PROCESS
            </p>

            <div class="case-process">

              <div class="process-step">
                <span>01</span>
                <strong>Plan</strong>
                <small>Strategy and Content</small>
              </div>

              <div class="process-line"></div>

              <div class="process-step">
                <span>02</span>
                <strong>Build</strong>
                <small>Social Platforms and Online E-commerce Store</small>
              </div>

              <div class="process-line"></div>

              <div class="process-step">
                <span>03</span>
                <strong>Manage</strong>
                <small>Uplaod & Manage</small>
              </div>

            </div>

          </div>

        </div>


        <!-- Result -->
        <div class="case-block">

          <div class="case-number">
            04
          </div>

          <div>

            <p class="case-label">
              THE RESULT
            </p>

            <h3>
              Popular Socials and High Ranking Website 
            </h3>

            <p>
              The final Result was Social Platforms that are consistently
              managed and handle clients. The shopify store uploads the
              Products and handles the order. The entire system increased Sales.
            </p>

          </div>

        </div>


      </div>


      <!-- Bottom Information -->
      <div class="case-study-footer">

        <div>

          <span class="footer-label">
            Platforms
          </span>

          <div class="case-tech">

            <span>Facebook</span>
            <span>Instagram</span>
            <span>YouTube</span>
            <span>TikTok</span>
            <span>Shopify</span>
            <span>Google</span>

          </div>

        </div>


        <div class="case-takeaway">

          <span class="footer-label">
            KEY TAKEAWAY
          </span>

          <p>
            Building an entire System taught me how social platforms
            and E-commerce Stores together brings clients and convince 
            them to buy products online.
          </p>

        </div>

      </div>


      <!-- CTA -->
      <div class="case-study-cta">

        <a
          href="https://docs.google.com/presentation/d/1QITjCzJr3HQsBqbOWH5PuGpG3rsQV-FWfb3MXJCQIaQ/edit?usp=sharing"
          target="_blank"
          rel="noopener noreferrer"
          class="case-study-link"
        >
          View Full Case Study

          <i class="bi bi-arrow-up-right"></i>
        </a>

      </div>

    </div>

  </section>
</template>
<style scoped>
/* =========================
   CASE STUDY SECTION
========================= */

.case-study-section {
  background-color: var(--primary-purple);
  padding: 115px 0;
}


/* =========================
   HEADER
========================= */

.case-study-header {
  display: flex;
  justify-content: space-between;
  align-items: end;

  gap: 50px;

  margin-bottom: 65px;
}

.case-study-title {
  color: var(--text-white);

  font-size: clamp(2.2rem, 4vw, 3.4rem);

  font-weight: 700;

  line-height: 1.2;

  margin: 0;
}

.case-study-title span {
  display: block;
  color: var(--accent-purple);
}


.case-study-project {
  display: flex;
  flex-direction: column;
  align-items: flex-end;

  gap: 5px;
}

.case-study-project span {
  color: var(--text-muted);

  font-size: 0.62rem;

  letter-spacing: 1.5px;
}

.case-study-project strong {
  color: var(--text-white);

  font-size: 1rem;

  font-weight: 600;
}


/* =========================
   CASE STUDY CONTENT
========================= */

.case-study-content {
  border-top: 1px solid var(--border-light);
}


/* Individual block */

.case-block {
  display: grid;

  grid-template-columns: 80px 1fr;

  gap: 35px;

  padding: 45px 20px;

  border-bottom: 1px solid var(--border-light);

  transition:
    background-color 0.3s ease,
    padding-left 0.3s ease;
}

.case-block:hover {
  background-color: rgba(255, 255, 255, 0.025);

  padding-left: 30px;
}


/* Number */

.case-number {
  color: var(--accent-purple);

  font-size: 0.75rem;

  font-weight: 600;

  padding-top: 5px;
}


/* Labels */

.case-label {
  color: var(--text-muted);

  font-size: 0.65rem;

  font-weight: 600;

  letter-spacing: 1.6px;

  margin-bottom: 12px;
}


/* Heading */

.case-block h3 {
  color: var(--text-white);

  font-size: 1.35rem;

  font-weight: 600;

  line-height: 1.4;

  max-width: 650px;

  margin-bottom: 14px;
}


/* Description */

.case-block p:not(.case-label) {
  color: var(--text-secondary);

  font-size: 0.82rem;

  line-height: 1.8;

  max-width: 720px;

  margin: 0;
}


/* =========================
   PROCESS
========================= */

.case-process {
  display: flex;

  align-items: center;

  gap: 18px;

  margin-top: 25px;
}


.process-step {
  display: flex;

  flex-direction: column;

  gap: 4px;

  min-width: 130px;
}


.process-step span {
  color: var(--accent-purple);

  font-size: 0.65rem;

  font-weight: 600;
}


.process-step strong {
  color: var(--text-white);

  font-size: 0.85rem;

  font-weight: 600;
}


.process-step small {
  color: var(--text-muted);

  font-size: 0.65rem;
}


.process-line {
  width: 45px;

  height: 1px;

  background-color: var(--border-light);
}


/* =========================
   FOOTER
========================= */

.case-study-footer {
  display: grid;

  grid-template-columns: 1fr 1fr;

  gap: 70px;

  padding: 45px 20px;

  border-bottom: 1px solid var(--border-light);
}


.footer-label {
  display: block;

  color: var(--text-muted);

  font-size: 0.65rem;

  font-weight: 600;

  letter-spacing: 1.5px;

  margin-bottom: 15px;
}


/* Technologies */

.case-tech {
  display: flex;

  flex-wrap: wrap;

  gap: 7px;
}

.case-tech span {
  color: var(--text-secondary);

  border: 1px solid var(--border-light);

  border-radius: 20px;

  padding: 6px 11px;

  font-size: 0.65rem;
}


/* Takeaway */

.case-takeaway p {
  color: var(--text-secondary);

  font-size: 0.8rem;

  line-height: 1.7;

  max-width: 500px;

  margin: 0;
}


/* =========================
   CTA
========================= */

.case-study-cta {
  display: flex;

  justify-content: flex-end;

  padding: 35px 20px 0;
}


.case-study-link {
  display: inline-flex;

  align-items: center;

  gap: 8px;

  color: var(--accent-purple);

  text-decoration: none;

  font-size: 0.8rem;

  font-weight: 600;

  transition: all 0.3s ease;
}

.case-study-link:hover {
  color: var(--text-white);

  gap: 12px;
}


/* =========================
   RESPONSIVE
========================= */

@media (max-width: 991.98px) {

  .case-study-section {
    padding: 90px 0;
  }

  .case-study-header {
    align-items: flex-start;

    flex-direction: column;

    gap: 20px;
  }

  .case-study-project {
    align-items: flex-start;
  }

  .case-study-footer {
    gap: 40px;
  }

}


@media (max-width: 767.98px) {

  .case-study-section {
    padding: 80px 0;
  }

  .case-block {
    grid-template-columns: 45px 1fr;

    gap: 15px;

    padding: 35px 10px;
  }

  .case-block:hover {
    padding-left: 15px;
  }

  .case-block h3 {
    font-size: 1.1rem;
  }

  .case-block p:not(.case-label) {
    font-size: 0.76rem;
  }

  .case-process {
    align-items: flex-start;

    flex-direction: column;

    gap: 15px;
  }

  .process-line {
    width: 1px;

    height: 20px;

    margin-left: 5px;
  }

  .case-study-footer {
    grid-template-columns: 1fr;

    gap: 35px;

    padding: 35px 10px;
  }

  .case-study-cta {
    justify-content: flex-start;

    padding-left: 10px;
  }

}
</style>