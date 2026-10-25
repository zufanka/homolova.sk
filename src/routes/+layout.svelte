<script lang="ts">
  import { onMount } from 'svelte';
  import { page } from '$app/state';
  import { afterNavigate } from '$app/navigation';
  import type { LayoutMeta } from '$lib/posts';
  import {
    SITE_URL,
    SITE_TITLE,
    SITE_DESCRIPTION,
    SITE_AUTHOR,
    DEFAULT_OG_IMAGE,
    absoluteUrl
  } from '$lib/site';
  import '@fontsource/bowlby-one/400.css';
  import '@fontsource/roboto/400.css';
  import '@fontsource/roboto/500.css';
  import '@fontsource/roboto/600.css';
  import '@fontsource/roboto-slab/500.css';
  import '@fontsource/roboto-slab/700.css';
  import '$lib/themes';

  let { children } = $props();
  const meta = $derived((page.data as { meta?: LayoutMeta })?.meta);
  const bare = $derived(Boolean(meta?.fullBleed));
  const headerFill = $derived(meta?.headerFill ?? meta?.titleFill ?? 'var(--accent, var(--pink))');

  const ogTitle = $derived(meta?.ogTitle ?? SITE_TITLE);
  const ogDescription = $derived(meta?.ogDescription ?? SITE_DESCRIPTION);
  const ogType = $derived(meta?.ogType ?? 'website');
  const ogImage = $derived(absoluteUrl(meta?.ogImage ?? DEFAULT_OG_IMAGE));
  const canonical = $derived(
    absoluteUrl(meta?.canonical ?? page.url.pathname)
  );

  const websiteJsonLd = $derived(
    JSON.stringify({
      '@context': 'https://schema.org',
      '@type': 'WebSite',
      name: SITE_TITLE,
      description: SITE_DESCRIPTION,
      url: SITE_URL,
      author: {
        '@type': 'Person',
        name: SITE_AUTHOR,
        url: `${SITE_URL}/hello`,
        sameAs: [
          'https://datafrosch.fun',
          'https://www.linkedin.com/in/adahomolova/',
          'https://github.com/adahomolova',
          'https://bsky.app/profile/adahomolova.bsky.social'
        ]
      }
    })
  );
  let menuOpen = $state(false);

  // Native details/summary handles open/close; the only JS assist is closing
  // the menu after an in-app navigation so it never lingers on the next page.
  afterNavigate(() => { menuOpen = false; });

  const footerSiteBg = $derived(meta?.footerBg ?? 'var(--bg)');
  const footerAccent = $derived(meta?.footerAccent ?? 'var(--accent, var(--pink))');

  // Mail address is assembled client-side so the prerendered HTML never
  // contains the literal address — keeps simple scrapers from harvesting it.
  let emailDisplay = $state('hello [at] homolova [dot] sk');
  let emailHref = $state<string | undefined>(undefined);

  onMount(() => {
    const user = 'hello';
    const domain = 'homolova.sk';
    emailDisplay = `${user}@${domain}`;
    emailHref = `mailto:${user}@${domain}`;
  });

  onMount(() => {
    const targets = Array.from(
      document.querySelectorAll<HTMLElement>('[data-parallax]')
    ).map((el) => ({ el, rate: parseFloat(el.dataset.parallax ?? '0') }));
    if (!targets.length) return;
    let ticking = false;
    const onScroll = () => {
      if (ticking) return;
      ticking = true;
      requestAnimationFrame(() => {
        const y = window.scrollY;
        for (const { el, rate } of targets) {
          el.style.transform = `translateY(${y * rate}px)`;
        }
        ticking = false;
      });
    };
    window.addEventListener('scroll', onScroll, { passive: true });
    return () => window.removeEventListener('scroll', onScroll);
  });
</script>

<svelte:head>
  <link rel="icon" href="/favicon.svg" type="image/svg+xml" />
  <link rel="alternate" type="application/rss+xml" title={SITE_TITLE} href="/rss.xml" />
  <link rel="canonical" href={canonical} />
  <meta name="description" content={ogDescription} />
  <meta property="og:title" content={ogTitle} />
  <meta property="og:description" content={ogDescription} />
  <meta property="og:type" content={ogType} />
  <meta property="og:url" content={canonical} />
  <meta property="og:image" content={ogImage} />
  <meta property="og:site_name" content={SITE_TITLE} />
  <meta property="og:locale" content="en" />
  <meta property="og:image:width" content="1200" />
  <meta property="og:image:height" content="630" />
  <meta name="twitter:card" content="summary_large_image" />
  <meta name="twitter:title" content={ogTitle} />
  <meta name="twitter:description" content={ogDescription} />
  <meta name="twitter:image" content={ogImage} />
  <!-- The JSON-LD below already names the author, but link scrapers (LinkedIn's
       post inspector among them) read these two flat tags and report "no author
       found" without them. `article:author` is only meaningful on an article, so
       it is emitted with the type that claims to be one. -->
  <meta name="author" content={SITE_AUTHOR} />
  {#if ogType === 'article'}
    <meta property="article:author" content={SITE_AUTHOR} />
  {/if}
  {@html `<script type="application/ld+json">${websiteJsonLd}</script>`}
  <script
    async
    defer
    src="https://cloud.umami.is/script.js"
    data-website-id="e926cc39-ba91-4db2-a2f2-57cf2289b43a"
    data-auto-track="true"
    data-do-not-track="true"
    data-cache="false"
  ></script>
</svelte:head>

<div class="site-root" data-theme={meta?.theme}>
<header class="nav" class:nav--bare={bare}>
  <div class="nav__inner">
    <details class="site-menu" bind:open={menuOpen}>
      <summary aria-label="Site navigation">
        <svg width="22" height="22" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.5" stroke-linecap="round" aria-hidden="true">
          <path d="M3 6h18M3 12h18M3 18h18" />
        </svg>
      </summary>
      <nav class="site-menu__panel" aria-label="Site">
        <ul>
          <li><a href="/" aria-current={page.url.pathname === '/' ? 'page' : undefined}>Home</a></li>
          <li><a href="/hello" aria-current={page.url.pathname === '/hello' ? 'page' : undefined}>About</a></li>
          <li><a href="/newsletter" aria-current={page.url.pathname === '/newsletter' ? 'page' : undefined}>Subscribe</a></li>
          <li><a href="/rss.xml">RSS</a></li>
        </ul>
        <ul class="site-menu__elsewhere">
          <li><a href={emailHref}>{emailDisplay}</a></li>
          <li><a href="https://bsky.app/profile/adahomolova.bsky.social" rel="me">Bluesky</a></li>
          <li><a href="https://datasci.social/@adahomolova" rel="me">Mastodon</a></li>
        </ul>
      </nav>
    </details>
    <a href="/" class="nav__mark" style:--mark-fill={headerFill}>Hey it's Ada</a>
  </div>
</header>

<main class:bare>
  {@render children()}
</main>

<footer
  class="site-footer"
  style:background={footerSiteBg}
  style:--footer-accent={footerAccent}
>
  <div class="footer__inner">
    <span class="footer__cc">
      <img src="/icons/cc.svg" alt="" class="footer__cc-icon" />
      {new Date().getFullYear()} Ada Homolova
      &nbsp;·&nbsp;
      <a
        href="https://creativecommons.org/licenses/by-sa/4.0/?ref=chooser-v1"
        target="_blank"
        rel="license noopener"
      >CC BY-SA 4.0</a>
    </span>
    <nav class="footer__links" aria-label="Footer">
      <div class="footer__link-row">
        <a href="/">home</a>
        <a href="/hello">about</a>
        <a href="/rss.xml">rss</a>
        {#if page.url.pathname !== '/newsletter'}
          <a href="/newsletter">subscribe →</a>
        {/if}
      </div>
      <div class="footer__link-row">
        <a href={emailHref}>{emailDisplay}</a>
        <a href="https://bsky.app/profile/adahomolova.bsky.social" rel="me">Bluesky</a>
        <a href="https://datasci.social/@adahomolova" rel="me">Mastodon</a>
      </div>
    </nav>
  </div>
</footer>
</div>

<style>
  .site-root {
    min-height: 100svh;
    background: var(--bg);
  }
  :global(:root) {
    --bg: #ffffff;
    --card: #fdf5f0;
    --ink: #020202;
    --pink: #ff8bb8;
    --mint: #02f585;
    --blue: #5b8bee;
    --yellow: #ffec00;
    --orange: #ff8a1f;
    --muted: #666;
    --body: #222;
    --body-soft: #444;
    --border: 1.5px solid var(--ink);
    --container: 60rem;
    /* Single source of truth for the content column so the nav, homepage
       feed, and article/about prose all line up vertically. */
    --measure: 42rem;
    --gutter: 1.25rem;
    --display: 'Bowlby One', system-ui, sans-serif;
    --slab: 'Roboto Slab', Georgia, serif;
    --sans: 'Roboto', system-ui, sans-serif;
  }
  :global(*) { box-sizing: border-box; }
  :global(html), :global(body) { margin: 0; padding: 0; }
  :global(body) {
    background: var(--bg);
    color: var(--ink);
    font-family: var(--sans);
    font-weight: 400;
    line-height: 1.5;
    -webkit-font-smoothing: antialiased;
  }
  /* Clip stray horizontal overflow (e.g. decorative negative insets)
     without turning the page into a scroll container — iOS Safari
     ignores `hidden` on body alone (WebKit bug 153852). The `hidden`
     line is the fallback for Safari < 16, which lacks `clip`. */
  :global(html),
  :global(body) {
    overflow-x: hidden;
    overflow-x: clip;
  }
  :global(a) { color: inherit; text-decoration: none; }
  :global(img) { max-width: 100%; height: auto; }
  :global(a:focus-visible),
  :global(button:focus-visible),
  :global(summary:focus-visible),
  :global(input:focus-visible),
  :global(textarea:focus-visible),
  :global([tabindex]:focus-visible) {
    outline: 3px solid var(--ink);
    outline-offset: 2px;
  }

  .nav {
    position: relative;
    z-index: 50;
    background: var(--bg);
  }
  .nav--bare {
    background: transparent;
    position: absolute;
    top: 0;
    left: 0;
    right: 0;
    z-index: 50;
    pointer-events: none;
  }
  .nav--bare .nav__mark,
  .nav--bare .site-menu {
    pointer-events: auto;
  }
  .nav__inner {
    position: relative;
    max-width: var(--measure);
    width: calc(100% - 48px);
    margin: 0 auto;
    padding: 20px var(--gutter);
    display: flex;
    justify-content: center;
    align-items: center;
  }

  .nav__mark {
    font-family: var(--site-display);
    text-transform: uppercase;
    color: var(--mark-fill, var(--pink));
    -webkit-text-stroke: 1.5px var(--ink);
    paint-order: stroke fill;
    font-size: clamp(22px, 3.4vw, 30px);
    letter-spacing: -0.01em;
    line-height: 1;
  }

  .site-menu {
    position: absolute;
    /* Align the 22px icon with the content edge; its 44px hit area extends left. */
    left: calc(var(--gutter) - 11px);
    top: 50%;
    transform: translateY(-50%);
  }
  .site-menu summary {
    display: flex;
    align-items: center;
    justify-content: center;
    width: 44px;
    height: 44px;
    list-style: none;
    cursor: pointer;
    color: var(--ink);
    background: var(--bg);
    border-radius: 50%;
  }
  .site-menu summary::-webkit-details-marker { display: none; }
  .site-menu summary:hover { background: var(--card); }
  .site-menu__panel {
    position: absolute;
    top: calc(100% + 8px);
    left: 11px;
    width: min(18rem, calc(100vw - 48px));
    max-height: calc(100svh - 88px);
    overflow-y: auto;
    padding: 12px 20px;
    background: var(--bg);
    color: var(--ink);
    border: var(--border);
    box-shadow: 3px 3px 0 var(--ink);
    font-family: var(--sans);
    font-size: 16px;
    line-height: 1.5;
  }
  .site-menu__panel ul {
    list-style: none;
    margin: 0;
    padding: 0;
  }
  .site-menu__panel .site-menu__elsewhere {
    border-top: 1px solid var(--body-soft);
    margin-top: 8px;
    padding-top: 8px;
  }
  .site-menu__panel a {
    display: block;
    padding: 10px 0;
    text-underline-offset: 4px;
    text-decoration-color: var(--accent);
  }
  .site-menu__panel a:hover,
  .site-menu__panel a[aria-current='page'] {
    text-decoration-line: underline;
    text-decoration-thickness: 2px;
  }

  main {
    max-width: var(--container);
    margin: 0 auto;
    padding: 0 24px;
  }

  .site-footer {
    border-top: var(--border);
  }
  .footer__inner {
    max-width: var(--container);
    margin: 0 auto;
    padding: 28px 24px 64px;
    display: flex;
    flex-wrap: wrap;
    gap: 18px;
    justify-content: space-between;
    font-size: 14px;
    color: var(--body-soft);
  }
  .footer__links {
    display: grid;
    gap: 8px;
  }
  .footer__link-row {
    display: flex;
    flex-wrap: wrap;
    gap: 8px 16px;
  }
  .footer__cc {
    display: inline-flex;
    align-items: center;
    gap: 6px;
  }
  .footer__cc-icon {
    width: 16px;
    height: 16px;
    display: inline-block;
  }
  .footer__inner a {
    border-bottom: 2px solid var(--footer-accent, var(--pink));
    padding-bottom: 1px;
  }
  .footer__inner a:hover { background: var(--footer-accent, var(--pink)); color: var(--ink); }

  @media (max-width: 540px) {
    .footer__inner {
      flex-direction: column-reverse;
      align-items: center;
      text-align: center;
      gap: 12px;
    }
    .footer__link-row { justify-content: center; }
  }

  main.bare {
    max-width: none;
    margin: 0;
    padding: 0;
  }
</style>
