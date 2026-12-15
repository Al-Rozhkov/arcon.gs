<template>
  <section class="downloads" aria-labelledby="catalog-downloads-title">
    <article class="catalog">
      <a href="/uploads/arconit_composit_2027.pdf" download class="cover">
        <g-image
          src="~/assets/img/catalog-composit.jpg"
          width="900"
          :alt="$static.composites.value"
        />
      </a>

      <div class="details">
        <div class="edition">ARCONIT · 2027</div>
        <h3>{{ $static.compositeTitle.value }}</h3>
        <p>{{ $static.compositeIntro.value }}</p>
        <ol>
          <li>
            <div v-html="$static.kit1.value"></div>
          </li>
          <li>
            <div v-html="$static.kit2.value"></div>
          </li>
        </ol>
        <p v-html="$static.compositeCoating.value"></p>

        <div class="actions">
          <a href="/uploads/arconit_composit_2027.pdf" download class="download">
            <svg width="20" height="20" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" aria-hidden="true">
              <path d="M12 3v12m-5-5 5 5 5-5M4 15v5h16v-5" />
            </svg>
            {{ $static.download.value }}
          </a>
          <span>PDF · 4,7 MB</span>
        </div>
      </div>
    </article>

    <article class="catalog">
      <a href="/uploads/rotana_taps_2027.pdf" download class="cover">
        <g-image
          src="~/assets/img/catalog-rotana-taps.jpg"
          width="900"
          :alt="$static.taps.value"
        />
      </a>

      <div class="details">
        <div class="edition">ROTANA · 2027</div>
        <h3>{{ $static.tapTitle.value }}</h3>
        <p v-html="$static.tapIntro.value" />

        <h4>{{ $static.geometry.value }}</h4>
        <ol>
          <li>
            <strong>{{ $static.blind.value }}</strong>
            <div>{{ $static.blindText.value }}</div>
          </li>
          <li>
            <strong>{{ $static.through.value }}</strong>
            <div>{{ $static.throughText.value }}</div>
          </li>
          <li>
            <strong>{{ $static.straight.value }}</strong>
            <div>{{ $static.straightText.value }}</div>
          </li>
        </ol>

        <div class="actions">
          <a href="/uploads/rotana_taps_2027.pdf" download class="download">
            <svg width="20" height="20" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" aria-hidden="true">
              <path d="M12 3v12m-5-5 5 5 5-5M4 15v5h16v-5" />
            </svg>
            {{ $static.download.value }}
          </a>
          <span>PDF · 18,1 MB</span>
        </div>
      </div>
    </article>
  </section>
</template>

<static-query>
query {
  composites: t(id: "downloads.composites") { value }
  compositeTitle: t(id: "downloads.composite-title") { value }
  compositeIntro: t(id: "downloads.composite-intro") { value }
  compositeCoating: t(id: "downloads.composite-coating") { value }
  kit1: t(id: "downloads.kit-1") { value }
  kit2: t(id: "downloads.kit-2") { value }
  taps: t(id: "downloads.taps") { value }
  tapTitle: t(id: "downloads.tap-title") { value }
  tapIntro: t(id: "downloads.tap-intro") { value }
  geometry: t(id: "downloads.geometry") { value }
  blind: t(id: "downloads.blind") { value }
  blindText: t(id: "downloads.blind-text") { value }
  through: t(id: "downloads.through") { value }
  throughText: t(id: "downloads.through-text") { value }
  straight: t(id: "downloads.straight") { value }
  straightText: t(id: "downloads.straight-text") { value }
  download: t(id: "downloads.download") { value }
}
</static-query>

<style lang="scss" scoped>
.catalog {
  grid-template-columns: minmax(0, 1fr);
  display: grid;
  align-items: center;
  gap: 1rem;
  padding: 1.5rem 0;
  line-height: 1.4;

  & + & {
    border-top: 1px solid $gray-300;
  }
}

.cover {
  width: 100%;
  max-width: 40rem;
  justify-self: center;

  img {
    display: block;
    width: 100%;
    height: auto;
  }
}

// $accent: darken($cyan, 9%);
$accent: $gray-700;

.edition {
  display: flex;
  align-items: center;
  gap: .75rem;
  color: $accent;
  font-weight: bold;
  letter-spacing: .08em;

  &::before {
    content: '';
    width: 2rem;
    height: 3px;
    background: $red;
  }
}

h3 {
  margin: .5rem 0 1rem;
  font-size: clamp(1.25rem, 6.25vw, 1.5rem);
  line-height: 1.1;
  text-wrap: balance;
  overflow-wrap: anywhere;
}

h4 {
  margin: 1.5rem 0 .5rem;
  font-size: 1.125rem;
}

ol {
  list-style: none;
  counter-reset: step;
  padding: 0;
}

li {
  counter-increment: step;
  display: grid;
  grid-template-columns: 2.25rem 1fr;
  padding: .65rem 0;
  border-top: 1px solid $gray-300;
  color: $gray-700;

  &::before {
    content: counter(step, decimal-leading-zero);
    grid-row: 1 / 4;
    color: $accent;
    font-weight: bold;
  }

  strong {
    color: $body-color;
  }
}

.actions {
  display: flex;
  align-items: center;
  flex-wrap: wrap;
  gap: .75rem 1rem;
  color: $gray-700;
  font-size: .875rem;
}

.download {
  display: inline-flex;
  align-items: center;
  gap: .5rem;
  padding: .8rem 1.25rem;
  background: darken($cyan, 9%);
  border-radius: 4px;
  color: white;
  font-size: 1rem;
  font-weight: bold;

  &:hover,
  &:active {
    background: darken($accent, 8%);
    color: white;
  }
}

a:focus-visible {
  outline: 3px solid $red;
  outline-offset: 4px;
}

@include media-breakpoint-up(lg) {
  h3 {
    font-size: clamp(1.5rem, 2.5vw, 2.25rem);
  }

  .catalog {
    grid-template-columns: repeat(2, minmax(0, 1fr));
    gap: 4%;
    padding: 2.5rem 0;
  }
}
</style>
