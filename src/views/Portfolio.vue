<template>
  <div class="portfolio">
    <section class="page-hero">
      <div class="container">
        <h1>Our Portfolio</h1>
        <hr />
        <p class="subtitle">
          A curated selection of our latest work and featured projects.
        </p>
      </div>
    </section>

    <section class="content-container">
      <div class="container">
        <p class="intro">
          Lorem ipsum dolor sit amet consectetur adipisicing elit. Ea rem
          temporibus nostrum animi vero quisquam dolorum, illo dicta, eveniet
          eum ullam voluptate, tenetur facere expedita illum accusamus laborum
          numquam similique necessitatibus debitis laboriosam totam nisi itaque?
        </p>

        <div class="portfolio-grid">
          <div class="portfolio-item">
            <div class="item-preview">
              <div class="placeholder"></div>
            </div>
            <div class="item-info">
              <h3>E-Commerce Platform</h3>
              <p>
                A full-featured online store built with Vue 3, featuring
                responsive design, product filtering, and secure checkout.
              </p>
              <span class="item-tag">Vue 3</span>
              <span class="item-tag">Pinia</span>
              <span class="item-tag">SCSS</span>
            </div>
          </div>
          <div class="portfolio-item">
            <div class="item-preview">
              <div class="placeholder"></div>
            </div>
            <div class="item-info">
              <h3>Task Management Dashboard</h3>
              <p>
                Collaborative project management tool with real-time updates,
                drag-and-drop task boards, and team analytics.
              </p>
              <span class="item-tag">Vue 3</span>
              <span class="item-tag">Vue Router</span>
              <span class="item-tag">Firebase</span>
            </div>
          </div>
          <div class="portfolio-item">
            <div class="item-preview">
              <div class="placeholder"></div>
            </div>
            <div class="item-info">
              <h3>Travel Blog</h3>
              <p>
                Minimalist travel blogging platform with image galleries,
                category filtering, and SEO-optimized article layouts.
              </p>
              <span class="item-tag">Vue 3</span>
              <span class="item-tag">SCSS</span>
              <span class="item-tag">Vite</span>
            </div>
          </div>
          <div class="portfolio-item">
            <div class="item-preview">
              <div class="placeholder"></div>
            </div>
            <div class="item-info">
              <h3>Finance Tracker</h3>
              <p>
                Personal finance dashboard with expense categorization,
                monthly reports, and data visualization charts.
              </p>
              <span class="item-tag">Vue 3</span>
              <span class="item-tag">Chart.js</span>
              <span class="item-tag">LocalStorage</span>
            </div>
          </div>
          <div class="portfolio-item">
            <div class="item-preview">
              <div class="placeholder"></div>
            </div>
            <div class="item-info">
              <h3>Weather App</h3>
              <p>
                Real-time weather application with location search, 7-day
                forecasts, and dynamic background themes based on conditions.
              </p>
              <span class="item-tag">Vue 3</span>
              <span class="item-tag">API</span>
              <span class="item-tag">SCSS</span>
            </div>
          </div>
          <div class="portfolio-item">
            <div class="item-preview">
              <div class="placeholder"></div>
            </div>
            <div class="item-info">
              <h3>Recipe Finder</h3>
              <p>
                Recipe discovery app with ingredient search, dietary filters,
                and step-by-step cooking instructions.
              </p>
              <span class="item-tag">Vue 3</span>
              <span class="item-tag">Vue Router</span>
              <span class="item-tag">API</span>
            </div>
          </div>
        </div>
      </div>
    </section>
  </div>
</template>

<script>
export default {
  name: "Portfolio",
  components: {},
};
</script>

<style lang="scss" scoped>
.portfolio {
  min-height: 100vh;

  .page-hero {
    padding: 4rem 0 2rem;
    text-align: center;

    h1 {
      font-size: 2.5rem;
      text-transform: uppercase;
      margin-bottom: 0.5rem;
    }

    hr {
      max-width: 85px;
      height: 6px;
      background-color: #00afea;
      border: none;
      margin: 0 auto 1rem;
    }

    .subtitle {
      font-size: 1.1rem;
      opacity: 0.9;
      max-width: 600px;
      margin: 0 auto;
    }
  }

  .content-container {
    padding: 2rem 0;

    .intro {
      font-size: 1rem;
      line-height: 1.8;
      padding-bottom: 2.5rem;
      opacity: 0.9;
      max-width: 800px;
      margin: 0 auto;
      text-align: center;
    }

    .portfolio-grid {
      display: grid;
      grid-template-columns: 1fr;
      gap: 2rem;

      @media (min-width: 600px) {
        grid-template-columns: repeat(2, 1fr);
      }

      @media (min-width: 1024px) {
        grid-template-columns: repeat(3, 1fr);
      }
    }

    .portfolio-item {
      background: rgba(255, 255, 255, 0.08);
      border: 1px solid rgba(255, 255, 255, 0.15);
      border-radius: 8px;
      overflow: hidden;
      transition: all 0.3s ease;
      box-shadow: 0 4px 6px rgba(0, 0, 0, 0.1);

      &:hover {
        transform: translateY(-4px);
        background: rgba(255, 255, 255, 0.12);
        border-color: rgba(0, 175, 234, 0.4);
        box-shadow: 0 8px 12px rgba(0, 0, 0, 0.15);
      }

      .item-preview {
        height: 200px;
        background: linear-gradient(
          135deg,
          rgba(255, 255, 255, 0.15) 0%,
          rgba(255, 255, 255, 0.08) 100%
        );
      }

      .placeholder {
        width: 100%;
        height: 100%;
        background: linear-gradient(
          135deg,
          rgba(255, 255, 255, 0.1) 0%,
          rgba(255, 255, 255, 0.05) 100%
        );
      }

      .item-info {
        padding: 1.5rem;

        h3 {
          font-size: 1.25rem;
          margin-bottom: 0.75rem;
          text-transform: uppercase;
        }

        p {
          font-size: 0.9rem;
          line-height: 1.6;
          margin-bottom: 1rem;
          opacity: 0.9;
        }

        .item-tag {
          display: inline-block;
          font-size: 0.75rem;
          padding: 4px 8px;
          background: rgba(0, 175, 234, 0.2);
          color: #00afea;
          border-radius: 4px;
          margin-right: 6px;
          margin-bottom: 6px;
          text-transform: uppercase;
        }
      }
    }
  }

  @media (min-width: 1140px) {
    .content-container {
      max-width: 1140px;
      margin: 0 auto;
    }
  }
}
</style>
