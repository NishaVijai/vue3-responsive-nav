<template>
  <div class="about">
    <section class="page-hero">
      <div class="container">
        <h1>About Us</h1>
        <hr />
        <p class="subtitle">
          Learn more about our journey, our team, and what drives us.
        </p>
      </div>
    </section>

    <section class="content-container">
      <div class="container">
        <div class="about-section">
          <h2>Our Story</h2>
          <p>
            Lorem ipsum dolor sit amet consectetur adipisicing elit. Ea rem
            temporibus nostrum animi vero quisquam dolorum, illo dicta, eveniet
            eum ullam voluptate, tenetur facere expedita illum accusamus laborum
            numquam similique necessitatibus debitis laboriosam totam nisi
            itaque? Eligendi officiis aliquid quibusdam cumque esse autem,
            distinctio repudiandae, tempora dolores dolorum, quos et porro
            quasi praesentium aliquam temporibus ut sed?
          </p>
          <p>
            Eligendi dolores nulla nihil veniam esse minima possimus quaerat
            velit consequuntur! Nostrum molestiae, esse qui aut accusantium
            distinctio odio necessitatibus repellendus officia hic enim velit
            voluptates ea! Voluptatibus alias ipsam quaerat eveniet soluta totam
            earum deserunt, amet est molestiae quis omnis sunt delectus!
          </p>
        </div>

        <div class="about-section">
          <h2>Our Mission</h2>
          <p>
            Lorem, ipsum dolor sit amet consectetur adipisicing elit.
            Consequatur eligendi ratione quidem expedita. Hic eius illo vero
            esse excepturi doloremque voluptas modi, explicabo ab libero.
            Dolorum sunt nisi nulla obcaecati expedita officiis accusamus
            assumenda dolor dolorem dignissimos unde nesciunt eius qui ut
            repellat animi asperiores nostrum, aliquam, totam maiores?
            Mollitia, deserunt!
          </p>
          <p>
            Dolores, natus fuga voluptatibus fugit animi quam eius optio et
            aspernatur voluptas architecto rem cupiditate distinctio. A ab ea
            adipisci. Dicta perferendis earum sed consequatur. Voluptatum, quo
            veniam expedita fuga tempora dicta commodi, atque accusantium
            tenetur, veritatis facere quisquam! Nesciunt ea ad quo reiciendis
            rerum amet doloremque vel dignissimos voluptate nulla accusantium
            quasi consequuntur assumenda quaerat, inventore, dolor blanditiis.
          </p>
        </div>

        <div class="about-section">
          <h2>Our Values</h2>
          <p>
            Lorem, ipsum dolor sit amet consectetur adipisicing elit. Eveniet
            exercitationem labore eius commodi libero asperiores temporibus,
            quas nemo? Commodi vero beatae aspernatur fuga voluptatum sed cumque
            reprehenderit ipsam tempore nulla soluta magni, mollitia ratione
            deleniti iusto. Cumque sint voluptate error expedita saepe corporis
            exercitationem, sit similique vitae, asperiores cupiditate unde
            consectetur.
          </p>
          <p>
            Accusamus et dicta excepturi, delectus sequi ducimus voluptas atque.
            Repellendus labore quas cupiditate libero temporibus, reprehenderit
            alias ducimus iste dolor adipisci perspiciatis similique ratione
            corporis consectetur laborum ipsa nesciunt ex fugiat commodi iure
            praesentium beatae autem tempore? Culpa quisquam rem non, suscipit
            possimus ex nam eveniet officia et dolorum!
          </p>
        </div>
      </div>
    </section>
  </div>
</template>

<script>
export default {
  name: "About",
  components: {},
};
</script>

<style lang="scss" scoped>
.about {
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

    h2 {
      font-size: 1.75rem;
      padding: 1.5rem 0 1rem;
      text-transform: uppercase;
      border-bottom: 1px solid rgba(255, 255, 255, 0.1);
    }

    p {
      font-size: 1rem;
      line-height: 1.8;
      padding-bottom: 1.5rem;
      opacity: 0.9;
    }

    .about-section {
      margin-bottom: 3rem;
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
