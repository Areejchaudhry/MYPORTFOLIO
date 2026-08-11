<script setup>
import { ref } from 'vue'

const activeDemo = ref(0)

const demos = [
  {
    category: "WEB",
    title: "DevPaste",
    description: "A code snippet sharing platform where users can create, manage, search and organize their code snippets.",
    technologies: ["Vue.js", "Node.js", "Express.js", "MongoDB"],
    icon: "bi-code-slash",
    action: "View Project",
    video: "src/assets/Devpaste_demo.mp4",
    liveUrl: "https://dev-paste-code-snippeters.vercel.app/"
  },

  {
    category: "TESTING",
    title: "AutoTest Studio",
    description: "A tool that processes Swagger/OpenAPI specifications and generates API test cases using a rule-based testing approach.",
    technologies: ["Vue.js", "Vite", "OpenAPI", "API Testing"],
    icon: "bi-shield-check",
    action: "View Project",
    video: "src/assets/Autotest_demo.mp4",
    liveUrl: "https://auto-test-studio-3hgh.vercel.app/"
  }
]


const selectDemo = (index) => {
  activeDemo.value = index
}
</script>


<template>
  <section id="demos" class="demos-section">

    <div class="container">

      <!-- Header -->
      <div class="demos-header">

        <div>
          <p class="section-eyebrow">
            LIVE DEMOS
          </p>

          <h2 class="demos-title">
            See Ideas
            <span>In Action.</span>
          </h2>
        </div>

        <p class="demos-intro">
          Explore interactive examples that demonstrate the type of
          digital solutions I can build for businesses.
        </p>

      </div>


      <!-- Demo Interface -->
      <div class="demo-interface">

        <!-- Demo Navigation -->
        <div class="demo-tabs">

          <button
            v-for="(demo, index) in demos"
            :key="demo.category"
            class="demo-tab"
            :class="{ active: activeDemo === index }"
            @click="selectDemo(index)"
          >
            <span>{{ demo.category }}</span>
            {{ demo.title }}
          </button>

        </div>


        <!-- Demo Preview -->
        <div class="demo-preview">

          <div class="demo-preview-header">

            <div class="demo-window-dots">
              <span></span>
              <span></span>
              <span></span>
            </div>

            <span>
              live-preview
            </span>

          </div>


          <!-- Preview content -->
          <!-- Preview content -->
          <div class="demo-screen">

            <video
              :key="demos[activeDemo].video"
              class="demo-video"
              :src="demos[activeDemo].video"
              controls
              muted
              playsinline
              preload="metadata"
            >
              Your browser does not support the video element.
            </video>

          </div>

        </div>


        <!-- Demo Information -->
        <div class="demo-info">

          <div>

            <h3>
              {{ demos[activeDemo].title }}
            </h3>

            <p>
              {{ demos[activeDemo].description }}
            </p>

            <div class="demo-technologies">

              <span
                v-for="technology in demos[activeDemo].technologies"
                :key="technology"
              >
                {{ technology }}
              </span>

            </div>

          </div>


          <a
            :href="demos[activeDemo].liveUrl"
            target="_blank"
            rel="noopener noreferrer"
            class="demo-action"
          >
            {{ demos[activeDemo].action }}

            <i class="bi bi-arrow-up-right"></i>
          </a>

        </div>

      </div>

    </div>

  </section>
</template>
<style scoped>
/* =========================
   DEMOS SECTION
========================= */

.demos-section {
  background-color: var(--primary-purple);
  padding: 110px 0;
}


/* =========================
   HEADER
========================= */

.demos-header {
  display: flex;
  justify-content: space-between;
  align-items: end;
  gap: 60px;

  margin-bottom: 55px;
}

.demos-title {
  color: var(--text-white);
  font-size: clamp(2.2rem, 4vw, 3.3rem);
  font-weight: 700;
  line-height: 1.2;
  margin: 0;
}

.demos-title span {
  color: var(--accent-purple);
}

.demos-intro {
  max-width: 420px;
  color: var(--text-secondary);
  font-size: 0.85rem;
  line-height: 1.8;
  margin: 0;
}


/* =========================
   DEMO INTERFACE
========================= */


  .demo-video {
    width: 100%;
    height: auto;
    display: block;
    object-fit: contain;
}


.demo-interface {
  background-color: var(--dark-purple);
  border: 1px solid var(--border-light);
  border-radius: 18px;
  overflow: hidden;
}


/* =========================
   TABS
========================= */

.demo-tabs {
  display: flex;
  border-bottom: 1px solid var(--border-light);
}

.demo-tab {
  flex: 1;

  background: transparent;
  border: none;

  color: var(--text-muted);

  padding: 18px 15px;

  font-family: inherit;
  font-size: 0.78rem;
  font-weight: 500;

  cursor: pointer;

  transition: all 0.3s ease;
}

.demo-tab span {
  color: var(--accent-purple);
  font-size: 0.65rem;
  margin-right: 7px;
}

.demo-tab:hover {
  color: var(--text-white);
  background-color: rgba(255, 255, 255, 0.03);
}

.demo-tab.active {
  color: var(--text-white);
  background-color: var(--card-purple);
}


/* =========================
   DEMO PREVIEW
========================= */

.demo-preview {
  margin: 30px;

  background-color: #29133A;
  border: 1px solid var(--border-light);
  border-radius: 12px;

  overflow: hidden;
}


/* Preview header */

.demo-preview-header {
  height: 40px;

  display: flex;
  align-items: center;
  gap: 12px;

  padding: 0 15px;

  color: var(--text-muted);
  font-size: 0.65rem;

  border-bottom: 1px solid var(--border-light);
}

.demo-window-dots {
  display: flex;
  gap: 5px;
}

.demo-window-dots span {
  width: 7px;
  height: 7px;
  border-radius: 50%;
  background-color: var(--text-muted);
}


/* Demo screen */

.demo-screen {
  position: relative;

  width: 100%;

  background-color: var(--dark-purple);

  overflow: hidden;
}

.demo-icon {
  width: 58px;
  height: 58px;

  display: flex;
  align-items: center;
  justify-content: center;

  background-color: rgba(217, 167, 255, 0.1);
  border: 1px solid rgba(217, 167, 255, 0.2);

  border-radius: 14px;

  color: var(--accent-purple);

  font-size: 1.5rem;

  margin-bottom: 18px;
}

.demo-screen h3 {
  color: var(--text-white);
  font-size: 1.2rem;
  margin-bottom: 5px;
}

.demo-screen p {
  color: var(--text-muted);
  font-size: 0.72rem;
  margin-bottom: 25px;
}


/* Fake interface */

.demo-placeholder {
  width: min(450px, 90%);

  display: grid;
  grid-template-columns: repeat(4, 1fr);

  gap: 8px;
}

.demo-placeholder div {
  height: 6px;

  background-color: rgba(217, 167, 255, 0.12);

  border-radius: 4px;
}

.demo-placeholder div:nth-child(2) {
  grid-column: span 2;
}

.demo-placeholder div:nth-child(3) {
  grid-column: span 3;
}

.demo-placeholder div:nth-child(4) {
  grid-column: span 2;
}


/* =========================
   DEMO INFO
========================= */

.demo-info {
  display: flex;
  justify-content: space-between;
  align-items: center;

  gap: 40px;

  padding: 0 30px 30px;
}

.demo-info h3 {
  color: var(--text-white);
  font-size: 1.2rem;
  margin-bottom: 8px;
}

.demo-info p {
  max-width: 650px;

  color: var(--text-secondary);

  font-size: 0.8rem;
  line-height: 1.7;

  margin-bottom: 15px;
}


/* Technologies */

.demo-technologies {
  display: flex;
  flex-wrap: wrap;
  gap: 7px;
}

.demo-technologies span {
  color: var(--text-muted);

  border: 1px solid var(--border-light);

  border-radius: 20px;

  padding: 5px 10px;

  font-size: 0.62rem;
}


/* Action */

.demo-action {
  flex-shrink: 0;

  display: inline-flex;
  align-items: center;
  gap: 8px;

  color: var(--accent-purple);

  text-decoration: none;

  font-size: 0.78rem;
  font-weight: 600;

  transition: all 0.3s ease;
}

.demo-action:hover {
  color: var(--text-white);
  gap: 12px;
}


/* =========================
   DEMOS RESPONSIVE
========================= */

@media (max-width: 991.98px) {

  .demos-section {
    padding: 90px 0;
  }

  .demos-header {
    flex-direction: column;
    align-items: start;
    gap: 20px;
  }

  .demo-info {
    flex-direction: column;
    align-items: start;
  }

}


@media (max-width: 767.98px) {

  .demos-section {
    padding: 80px 0;
  }

  .demo-tabs {
    flex-direction: column;
  }

  .demo-tab {
    text-align: left;
    border-bottom: 1px solid var(--border-light);
  }

  .demo-tab:last-child {
    border-bottom: none;
  }

  .demo-preview {
    margin: 20px;
  }

  .demo-screen {
    min-height: 230px;
    padding: 25px;
  }

  .demo-info {
    padding: 0 20px 25px;
  }

}
</style>