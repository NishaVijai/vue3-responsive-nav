<template>
  <div class="contact">
    <section class="page-hero">
      <div class="container">
        <h1>Contact Us</h1>
        <hr />
        <p class="subtitle">
          Got a question or want to collaborate? We'd love to hear from you.
        </p>
      </div>
    </section>

    <section class="content-container">
      <div class="container">
        <div class="contact-wrapper">
          <div class="contact-info">
            <h2>Get in Touch</h2>
            <p>
              Lorem ipsum dolor sit amet consectetur adipisicing elit. Ea rem
              temporibus nostrum animi vero quisquam dolorum, illo dicta,
              eveniet eum ullam voluptate, tenetur facere expedita illum
              accusamus laborum numquam similique necessitatibus debitis
              laboriosam totam nisi itaque?
            </p>

            <div class="info-item">
              <span class="label">Email</span>
              <span class="value">hello@example.com</span>
            </div>

            <div class="info-item">
              <span class="label">Phone</span>
              <span class="value">+1 (555) 123-4567</span>
            </div>

            <div class="info-item">
              <span class="label">Location</span>
              <span class="value">123 Vue Street, San Francisco, CA</span>
            </div>

            <div class="social-links">
              <span class="label">Follow us</span>
              <div class="social-icons">
                <a href="#" class="social-icon">GitHub</a>
                <a href="#" class="social-icon">Twitter</a>
                <a href="#" class="social-icon">LinkedIn</a>
                <a href="#" class="social-icon">Dribbble</a>
              </div>
            </div>
          </div>

          <div class="contact-form">
            <h2>Send a Message</h2>
            <form @submit.prevent="submitForm">
              <div class="form-group">
                <label for="name">Name</label>
                <input type="text" id="name" v-model="form.name" required />
              </div>

              <div class="form-group">
                <label for="email">Email</label>
                <input type="email" id="email" v-model="form.email" required />
              </div>

              <div class="form-group">
                <label for="subject">Subject</label>
                <input type="text" id="subject" v-model="form.subject" />
              </div>

              <div class="form-group">
                <label for="message">Message</label>
                <textarea id="message" v-model="form.message" rows="5" required></textarea>
              </div>

              <button type="submit" class="btn-submit">Send Message</button>
            </form>
          </div>
        </div>
      </div>
    </section>
  </div>
</template>

<script>
export default {
  name: "Contact",
  data() {
    return {
      form: {
        name: "",
        email: "",
        subject: "",
        message: "",
      },
    };
  },
  methods: {
    submitForm() {
      alert("Thank you for your message! This is a demo form.");
      this.form.name = "";
      this.form.email = "";
      this.form.subject = "";
      this.form.message = "";
    },
  },
};
</script>

<style lang="scss" scoped>
.contact {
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
  }

  .contact-wrapper {
    display: flex;
    flex-direction: column;
    gap: 2rem;

    @media (min-width: 768px) {
      flex-direction: row;
    }
  }

  .contact-info {
    flex: 1;

    h2 {
      font-size: 1.75rem;
      padding-bottom: 1rem;
      text-transform: uppercase;
      border-bottom: 1px solid rgba(255, 255, 255, 0.1);
    }

    p {
      font-size: 1rem;
      line-height: 1.8;
      padding-bottom: 1.5rem;
      opacity: 0.9;
      max-width: 500px;
    }

    .info-item {
      display: flex;
      justify-content: space-between;
      padding: 0.75rem 0;
      border-bottom: 1px solid rgba(255, 255, 255, 0.05);

      .label {
        font-weight: 500;
        color: #00afea;
      }

      .value {
        opacity: 0.9;
      }
    }

    .social-links {
      margin-top: 2rem;

      .label {
        display: block;
        font-weight: 500;
        margin-bottom: 0.75rem;
        color: #00afea;
      }

      .social-icons {
        display: flex;
        gap: 1rem;

        .social-icon {
          font-size: 0.9rem;
          padding: 6px 12px;
          border: 1px solid rgba(255, 255, 255, 0.3);
          border-radius: 4px;
          color: #fff;
          text-decoration: none;
          transition: all 0.3s ease;

          &:hover {
            background: #00afea;
            border-color: #00afea;
          }
        }
      }
    }
  }

  .contact-form {
    flex: 1;

    h2 {
      font-size: 1.75rem;
      padding-bottom: 1rem;
      text-transform: uppercase;
      border-bottom: 1px solid rgba(255, 255, 255, 0.1);
    }

    .form-group {
      margin-bottom: 1.25rem;

      label {
        display: block;
        margin-bottom: 0.5rem;
        font-weight: 500;
        opacity: 0.9;
      }

      input,
      textarea {
        width: 100%;
        padding: 0.75rem;
        background: rgba(255, 255, 255, 0.1);
        border: 1px solid rgba(255, 255, 255, 0.25);
        border-radius: 4px;
        color: #fff;
        font-family: inherit;
        font-size: 1rem;
        box-shadow: 0 2px 4px rgba(0, 0, 0, 0.1);

        &:focus {
          outline: none;
          border-color: #00afea;
          background: rgba(255, 255, 255, 0.15);
          box-shadow: 0 0 0 3px rgba(0, 175, 234, 0.2);
        }

        &::placeholder {
          color: rgba(255, 255, 255, 0.5);
        }
      }

      textarea {
        resize: vertical;
        min-height: 120px;
      }
    }

    .btn-submit {
      background: #00afea;
      color: #fff;
      border: none;
      padding: 0.875rem 1.75rem;
      border-radius: 4px;
      font-size: 1rem;
      font-weight: 500;
      text-transform: uppercase;
      cursor: pointer;
      transition: all 0.3s ease;
      width: 100%;

      &:hover {
        background: #0098d4;
        transform: translateY(-1px);
      }

      &:active {
        transform: translateY(0);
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
