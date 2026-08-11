<template>
  <section id="contact" class="contact-section">

    <div class="container">

      <div class="contact-wrapper">

        <!-- =========================
             LEFT SIDE
        ========================== -->

        <div class="contact-content">

          <p class="section-eyebrow">
            GET IN TOUCH
          </p>

          <h2 class="contact-title">
            Let's Build
            <span>Something Useful.</span>
          </h2>

          <p class="contact-description">
            Have a project in mind, need a website, or looking for
            help with your digital presence? I'd love to hear about it.
          </p>


          <!-- Direct Email -->

          <div class="contact-direct">

            <span>
              Prefer email?
            </span>

            <a href="mailto:chaudhryareej39@gmail.com">
              chaudhryareej39@gmail.com
              <i class="bi bi-arrow-up-right"></i>
            </a>

          </div>


          <!-- Availability -->

          <div class="availability">

            <span class="availability-dot"></span>

            <span>
              Available for new projects
            </span>

          </div>

        </div>


        <!-- =========================
             RIGHT SIDE
        ========================== -->

        <div class="contact-form-wrapper">

          <p class="form-label">
            START A PROJECT
          </p>


          
          <form
            action="https://formspree.io/f/myegewzz"
            method="POST"
          >

            <!-- Name -->

            <div class="form-group">

              <label for="name">
                Your Name
              </label>

                <input
                  id="name"
                  name="name"
                  type="text"
                  placeholder="Enter your name"
                  required
                />

            </div>


            <!-- Email -->

            <div class="form-group">

              <label for="email">
                Email Address
              </label>

              <input
                id="email"
                name="email"
                type="email"
                placeholder="you@example.com"
                required
              />

            </div>


            <!-- Message -->

            <div class="form-group">

              <label for="message">
                Tell Me About Your Project
              </label>

              <textarea
                id="message"
                name="message"
                rows="5"
                placeholder="What would you like to build?"
                required
              ></textarea>

            </div>


            <!-- Submit -->

            <button
              type="submit"
              class="contact-submit"
            >
              Send Message

              <i class="bi bi-arrow-up-right"></i>
            </button>

          </form>

        </div>

      </div>

    </div>

  </section>
</template>
<style scoped>
/* =========================
   CONTACT SECTION
========================= */

.contact-section {
  background-color: var(--primary-purple);
  padding: 110px 0 120px;
}


/* =========================
   CONTACT WRAPPER
========================= */

.contact-wrapper {
  max-width: 1080px;
  margin: 0 auto;

  display: grid;
  grid-template-columns: minmax(0, 0.9fr) minmax(380px, 0.75fr);

  gap: 90px;

  align-items: start;
}


/* =========================
   LEFT CONTENT
========================= */

.contact-content {
  max-width: 520px;
  padding-top: 10px;
}


.contact-title {
  color: var(--text-white);

  font-size: clamp(2.4rem, 5vw, 3.6rem);
  font-weight: 700;

  line-height: 1.12;

  margin: 0 0 22px;
}


.contact-title span {
  display: block;
  color: var(--accent-purple);
}


.contact-description {
  color: var(--text-secondary);

  font-size: 0.92rem;
  line-height: 1.8;

  max-width: 470px;

  margin: 0 0 38px;
}


/* =========================
   DIRECT EMAIL
========================= */

.contact-direct {
  display: flex;
  flex-direction: column;

  gap: 8px;

  padding-bottom: 25px;

  border-bottom: 1px solid var(--border-light);

  max-width: 470px;
}


.contact-direct > span {
  color: var(--text-muted);

  font-size: 0.68rem;
  font-weight: 600;

  letter-spacing: 1.5px;
  text-transform: uppercase;
}


.contact-direct a {
  display: inline-flex;
  align-items: center;
  gap: 8px;

  width: fit-content;

  color: var(--text-white);

  font-size: 0.88rem;
  font-weight: 500;

  text-decoration: none;

  transition:
    color 0.3s ease,
    gap 0.3s ease;
}


.contact-direct a:hover {
  color: var(--accent-purple);
  gap: 12px;
}


.contact-direct a i {
  font-size: 0.75rem;
}


/* =========================
   AVAILABILITY
========================= */

.availability {
  display: flex;
  align-items: center;
  gap: 10px;

  margin-top: 22px;
}


.availability-dot {
  width: 8px;
  height: 8px;

  flex-shrink: 0;

  border-radius: 50%;

  background-color: var(--accent-purple);

  box-shadow: 0 0 0 4px rgba(179, 49, 241, 0.12);
}


.availability > span:last-child {
  color: var(--text-secondary);

  font-size: 0.75rem;
}


/* =========================
   CONTACT FORM WRAPPER
========================= */

.contact-form-wrapper {
  width: 100%;
  max-width: 480px;

  justify-self: end;

  padding: 30px;

  background-color: var(--dark-purple);

  border: 1px solid var(--border-light);

  border-radius: 16px;
}


/* =========================
   FORM LABEL
========================= */

.form-label {
  color: var(--text-muted);

  font-size: 0.68rem;
  font-weight: 600;

  letter-spacing: 1.7px;

  margin: 0 0 26px;
}


/* =========================
   FORM GROUP
========================= */

.form-group {
  margin-bottom: 20px;
}


.form-group label {
  display: block;

  color: var(--text-white);

  font-size: 0.75rem;
  font-weight: 500;

  margin-bottom: 8px;
}


/* =========================
   INPUTS
========================= */

.form-group input,
.form-group textarea {
  display: block;

  width: 100%;

  box-sizing: border-box;

  color: var(--text-white);

  background-color: transparent;

  border: 1px solid var(--border-light);

  border-radius: 9px;

  outline: none;

  font-family: inherit;

  font-size: 0.78rem;

  transition:
    border-color 0.3s ease,
    background-color 0.3s ease,
    box-shadow 0.3s ease;
}


.form-group input {
  height: 48px;

  padding: 0 14px;
}


.form-group textarea {
  min-height: 130px;

  padding: 13px 14px;

  resize: vertical;
}


.form-group input::placeholder,
.form-group textarea::placeholder {
  color: var(--text-muted);
}


/* =========================
   INPUT FOCUS
========================= */

.form-group input:focus,
.form-group textarea:focus {
  border-color: var(--accent-purple);

  background-color: rgba(255, 255, 255, 0.02);

  box-shadow: 0 0 0 3px rgba(179, 49, 241, 0.08);
}


/* =========================
   SUBMIT BUTTON
========================= */

.contact-submit {
  width: 100%;

  min-height: 48px;

  display: flex;
  align-items: center;
  justify-content: center;

  gap: 10px;

  margin-top: 8px;

  padding: 12px 18px;

  color: var(--text-white);

  background-color: var(--accent-purple);

  border: 1px solid var(--accent-purple);

  border-radius: 9px;

  font-family: inherit;

  font-size: 0.78rem;
  font-weight: 600;

  cursor: pointer;

  transition:
    transform 0.3s ease,
    background-color 0.3s ease,
    box-shadow 0.3s ease;
}


.contact-submit i {
  font-size: 0.75rem;

  transition: transform 0.3s ease;
}


.contact-submit:hover {
  transform: translateY(-2px);

  box-shadow: 0 10px 25px rgba(179, 49, 241, 0.2);
}


.contact-submit:hover i {
  transform: translate(3px, -3px);
}


/* =========================
   TABLET
========================= */

@media (max-width: 991.98px) {

  .contact-section {
    padding: 90px 0 100px;
  }


  .contact-wrapper {
    max-width: 720px;

    grid-template-columns: 1fr;

    gap: 55px;
  }


  .contact-content {
    max-width: 620px;
  }


  .contact-description {
    max-width: 560px;
  }


  .contact-direct {
    max-width: 560px;
  }


  .contact-form-wrapper {
    max-width: 620px;

    justify-self: start;
  }

}


/* =========================
   MOBILE
========================= */

@media (max-width: 767.98px) {

  .contact-section {
    padding: 75px 0 80px;
  }


  .contact-wrapper {
    gap: 40px;
  }


  .contact-content {
    padding-top: 0;
  }


  .contact-title {
    font-size: clamp(2.1rem, 9vw, 2.7rem);

    margin-bottom: 18px;
  }


  .contact-description {
    font-size: 0.85rem;

    line-height: 1.7;

    margin-bottom: 30px;
  }


  .contact-direct {
    padding-bottom: 22px;
  }


  .contact-direct a {
    font-size: 0.8rem;
  }


  .contact-form-wrapper {
    padding: 24px 20px;

    border-radius: 14px;
  }


  .form-label {
    margin-bottom: 22px;
  }


  .form-group {
    margin-bottom: 17px;
  }


  .form-group input {
    height: 46px;
  }


  .form-group textarea {
    min-height: 120px;
  }

}


/* =========================
   SMALL MOBILE
========================= */

@media (max-width: 480px) {

  .contact-section {
    padding: 65px 0 70px;
  }


  .contact-wrapper {
    gap: 35px;
  }


  .contact-title {
    font-size: 2rem;
  }


  .contact-description {
    font-size: 0.8rem;
  }


  .contact-form-wrapper {
    padding: 22px 17px;
  }


  .form-group input {
    height: 44px;

    font-size: 0.75rem;
  }


  .form-group textarea {
    font-size: 0.75rem;
  }


  .contact-submit {
    min-height: 46px;
  }

}
</style>