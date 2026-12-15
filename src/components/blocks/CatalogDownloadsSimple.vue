<template>
  <section class="downloads" aria-labelledby="catalog-downloads-title">
    <header class="block-header">
      <h2 id="catalog-downloads-title">{{ $static.title.value }}</h2>
      <p class="mb-0">{{ $static.intro.value }}</p>
    </header>

    <article v-for="catalog in catalogs" :key="catalog.title" class="catalog">
      <a :href="catalog.pdf" download class="text-red">
        <g-image v-if="catalog.title === 'composites'" src="~/assets/img/catalog-composit.png" width="720" alt="" />
        <g-image v-else src="~/assets/img/catalog-rotana-taps.png" width="720" alt="" />
      </a>
      <div class="details">
        <h3>{{ $static[catalog.title].value }}</h3>
        <p>{{ $static[catalog.summary].value }}</p>
        <div>
          <a :href="catalog.pdf" download class="text-red">
            {{ $static.download.value }}
          </a>
          <span class="text-muted"> ({{ catalog.size }} PDF)</span>
        </div>
      </div>
    </article>
  </section>
</template>

<static-query>
query {
  title: t(id: "downloads.title") { value }
  intro: t(id: "downloads.intro") { value }
  composites: t(id: "downloads.composites") { value }
  compositesSummary: t(id: "downloads.composites-summary") { value }
  taps: t(id: "downloads.taps") { value }
  tapsSummary: t(id: "downloads.taps-summary") { value }
  download: t(id: "downloads.download") { value }
  pending: t(id: "downloads.pending") { value }
}
</static-query>

<script>
export default {
  data() {
    return {
      catalogs: [
        {
          title: 'composites',
          summary: 'compositesSummary',
          pdf: '/uploads/arconit_composit_2027.pdf',
          size: '4,7 Mb'
        },
        {
          title: 'taps',
          summary: 'tapsSummary',
          pdf: '/uploads/rotana_taps_2027.pdf',
          size: '18,1 Mb'
        }
      ]
    }
  }
}
</script>

<style lang="scss" scoped>
.downloads {
  display: grid;
  gap: 1rem;
  margin-bottom: 2rem;
  padding: 1rem;
  border-radius: 6px;
}

.catalog {
  display: flex;
  flex-direction: column;
  overflow: hidden;
  background: white;
  border: 1px solid $gray-300;
  border-radius: 6px;

  img {
    display: block;
    width: 100%;
    height: auto;
  }
}

.block-header {
  display: flex;
  flex-direction: column;
  justify-content: flex-end;
}

.details {
  display: flex;
  flex: 1;
  flex-direction: column;
  align-items: flex-start;
  padding: 1rem;

  p {
    flex: 1;
  }
}

@include media-breakpoint-up(md) {
  .downloads {
    grid-template-columns: repeat(2, minmax(0, 1fr));
    padding: 1.5rem;

    header {
      grid-column: 1 / -1;
    }
  }
}

@include media-breakpoint-up(lg) {
  .downloads {
    grid-template-columns: 3fr 4fr 4fr;

    header {
      align-self: start;
      grid-column: auto;
    }
  }
}
</style>
