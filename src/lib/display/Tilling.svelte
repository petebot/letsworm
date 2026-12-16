<svelte:head>
  <title>Let’s Worm</title>
  <meta name="description" content="We’re tilling the earth. 2027 is bringing all new worms." />
</svelte:head>

<main>
  <img class="logo" src="/branding/letsworm-logo.svg" alt="Let’s Worm" />
  <img class="worm" src="/branding/oneworm.svg" alt="" />
  <h1>We’re tilling the earth.</h1>
  <p>2027 is bringing all new worms.</p>
</main>

<style>
  main {
    min-height: 100vh;
    min-height: 100svh;
    padding: 2rem 1rem;
    display: flex;
    flex-direction: column;
    justify-content: center;
    align-items: center;
    text-align: center;
  }

  .logo {
    width: clamp(8rem, 21vmin, 13rem);
  }

  .worm {
    width: min(65vw, 38svh, 21rem);
    margin: 2vh 0;
  }

  h1, p {
    margin: 0;
    font-family: var(--font-body);
    font-weight: 400;
    text-transform: none;
    line-height: 1.2;
    text-wrap: balance;
  }

  h1 {
    font-size: clamp(1.75rem, 8.6vw, 4rem);
    letter-spacing: -0.035em;
  }

  p {
    margin-top: 0.45rem;
    font-size: clamp(1.1rem, 5.4vw, 2rem);
    font-style: italic;
  }
</style>
