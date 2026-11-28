<script setup>
import { computed } from 'vue'
import { usePage } from '@inertiajs/vue3'
import { money } from '../money.js'

const props = defineProps({
  categories: { type: Array, default: () => [] },
  services: { type: Array, default: () => [] },
})

const page = usePage()
const studio = computed(() => page.props.settings?.studio ?? {})
const socials = computed(() => page.props.settings?.socials ?? [])
const displayServices = computed(() => props.services.slice(0, 3))

const features = [
  {
    title: 'Stories, not just shots',
    text: 'From weddings to matchday, we capture the in-between moments and deliver galleries before the feeling fades.',
  },
  {
    title: 'Simple, private delivery',
    text: 'Every client gets a clean private gallery, clear pricing, and a booking process that keeps your date locked in.',
  },
]

const navLinks = [
  { label: 'About', href: '/about' },
  { label: 'Services', href: '/services' },
  { label: 'Galleries', href: '/galleries' },
  { label: 'Contact', href: '/contact' },
]
</script>

<template>
  <div class="leo-page">
    <header class="topbar">
      <div class="topbar__inner">
        <Link href="/" class="logo" aria-label="Lumen Studio home">
          <span class="logo-mark">L</span>
          <span class="logo-word">Lumen Studio</span>
        </Link>

        <nav class="nav" aria-label="Main">
          <Link v-for="link in navLinks" :key="link.href" :href="link.href" class="nav__link">
            {{ link.label }}
          </Link>
        </nav>

        <div class="actions">
          <Link href="/booking" class="btn btn--primary">Book a date</Link>
          <Link href="/galleries" class="btn btn--ghost">View galleries</Link>
        </div>
      </div>
    </header>

    <main class="content">
      <section class="intro">
        <p class="eyebrow">Accra · Ghana · Booking 2026</p>
        <h1 class="visually-hidden">Lumen Studio</h1>
        <p class="lead">
          Weddings, events &amp; portraits in Accra.
          <Link href="/booking" class="inline-link">Book a date ↗</Link>
        </p>
      </section>

      <div class="illustration-stage">
      <div class="camera-orbit">
      <figure class="illustration">
        <svg viewBox="0 0 1000 680" role="img" aria-label="Illustration of a camera lens studio scene">
          <defs>
            <linearGradient id="disc" x1="0" y1="0" x2="1" y2="1">
              <stop offset="0" stop-color="#ffb810" />
              <stop offset=".55" stop-color="#ff86ad" />
              <stop offset="1" stop-color="#ec3d2a" />
            </linearGradient>
            <linearGradient id="bodyShade" x1="0" y1="0" x2="1" y2="1">
              <stop offset="0" stop-color="#fffaf0" />
              <stop offset="1" stop-color="#e6cfa3" />
            </linearGradient>
            <linearGradient id="bodyEdge" x1="0" y1="0" x2="1" y2="1">
              <stop offset="0" stop-color="#cbb187" />
              <stop offset="1" stop-color="#9c7f55" />
            </linearGradient>
            <linearGradient id="lensGloss" x1="0" y1="0" x2="1" y2="1">
              <stop offset="0" stop-color="#ffffff" stop-opacity=".55" />
              <stop offset=".55" stop-color="#ffffff" stop-opacity="0" />
            </linearGradient>
            <g id="lock">
              <circle r="20" fill="#1d1410" />
              <rect x="-8" y="-3" width="16" height="12" rx="2" fill="none" stroke="#fbf3e4" stroke-width="2.4" />
              <path d="M-5 -3v-4a5 5 0 0 1 10 0v4" fill="none" stroke="#fbf3e4" stroke-width="2.4" />
            </g>
          </defs>

          <ellipse cx="500" cy="618" rx="250" ry="26" fill="#e9d8b4" opacity=".65" />

          <g transform="translate(500 340) scale(1.22) translate(-500 -340)">
          <g class="orbit orbit--mid"><g class="disc">
            <rect x="262" y="166" width="500" height="380" rx="46" fill="url(#bodyEdge)" stroke="#1d1410" stroke-width="4" />
            <rect x="377" y="126" width="180" height="58" rx="18" fill="url(#bodyEdge)" stroke="#1d1410" stroke-width="4" />
            <rect x="250" y="150" width="500" height="380" rx="46" fill="url(#bodyShade)" stroke="#1d1410" stroke-width="4" />
            <rect x="262" y="162" width="476" height="356" rx="36" fill="none" stroke="#f7ead0" stroke-width="2" opacity=".8" />
            <rect x="365" y="110" width="180" height="58" rx="18" fill="url(#bodyShade)" stroke="#1d1410" stroke-width="4" />
            <rect x="398" y="128" width="114" height="20" rx="10" fill="#1d1410" opacity=".85" />
            <circle cx="690" cy="186" r="22" fill="#ffb810" stroke="#1d1410" stroke-width="3" />
            <circle cx="696" cy="180" r="7" fill="#fffaf0" opacity=".75" />
            <rect x="292" y="188" width="86" height="28" rx="8" fill="#f6e8c9" stroke="#1d1410" stroke-width="2" />
            <text x="305" y="207" fill="#1d1410" font-family="monospace" font-size="13" letter-spacing="2">LUMEN</text>
            <path d="M720 260v100 M736 260v100 M752 270v80" fill="none" stroke="#c9ad7d" stroke-width="4" stroke-linecap="round" />

            <circle cx="508" cy="372" r="164" fill="rgba(29,20,16,.22)" />
            <circle cx="500" cy="360" r="170" fill="url(#bodyEdge)" stroke="#1d1410" stroke-width="4" />
            <circle cx="500" cy="360" r="158" fill="#1d1410" />
            <circle cx="500" cy="360" r="150" fill="url(#disc)" stroke="#1d1410" stroke-width="4" />
            <circle cx="500" cy="360" r="150" fill="url(#lensGloss)" />
            <circle class="camera-ring" cx="500" cy="360" r="172" fill="none" stroke="rgba(29,20,16,.5)" stroke-width="3" stroke-dasharray="9 17" />
            <g transform="translate(500 360) scale(.62 .62)">
              <g class="spin">
                <path v-for="a in [0, 60, 120, 180, 240, 300]" :key="a"
                      d="M0 0 L236 0 A236 236 0 0 1 221.8 80.7 Z"
                      :transform="'rotate(' + a + ')'" fill="#fffaf0" opacity=".22" />
              </g>
              <g class="spin-rev" fill="none" stroke="#1d1410" stroke-width="3" opacity=".6">
                <circle r="165" stroke-dasharray="6 18" />
                <circle r="95" stroke-dasharray="4 12" />
              </g>
            </g>
            <circle cx="500" cy="360" r="52" fill="#1d1410" stroke="rgba(251,243,228,.35)" stroke-width="2" />
            <path d="M505 345l5 10 10 5-10 5-5 10-5-10-10-5 10-5z" fill="#fffaf0" />
            <circle cx="330" cy="480" r="12" fill="#0f8a5a" stroke="#1d1410" stroke-width="2" />
            <circle cx="670" cy="480" r="12" fill="#ec3d2a" stroke="#1d1410" stroke-width="2" />
          </g></g>
          </g>

          <g class="orbit orbit--far">
            <g class="float"><g class="twinkle" fill="#fffaf0" stroke="#1d1410" stroke-width="3" stroke-linejoin="round">
              <path d="M545 40l20 40 55 5-55 15-20 40-20-40-55-15 55-5z" transform="translate(0 20)" />
            </g></g>
            <g class="twinkle twinkle-b" fill="#ffb810">
              <path d="M770 85l6 12 13 2-13 4-6 12-6-12-13-4 13-2z" />
            </g>
            <g class="twinkle twinkle-c" fill="#ff86ad">
              <path d="M205 115l5 10 11 2-11 3-5 10-5-10-11-3 11-2z" />
            </g>
          </g>

          <g class="orbit orbit--near">
            <g class="lock" style="animation-delay: 0.0s"><use href="#lock" x="130" y="300" /></g>
            <g class="lock" style="animation-delay: 0.6s"><use href="#lock" x="190" y="540" /></g>
            <g class="lock" style="animation-delay: 1.2s"><use href="#lock" x="850" y="450" /></g>
          </g>

          <g transform="translate(140 150)">
            <g class="spark spark-a">
              <rect x="0" y="0" width="16" height="16" rx="3" fill="#ffb810" />
              <rect x="24" y="-12" width="10" height="10" rx="2" fill="#ff86ad" />
              <rect x="-17" y="18" width="12" height="12" rx="2" fill="#ec3d2a" />
              <rect x="29" y="13" width="7" height="7" rx="2" fill="#fffaf0" stroke="#1d1410" stroke-width="1.5" />
            </g>
          </g>
          <g transform="translate(810 150)">
            <g class="spark spark-b">
              <rect x="0" y="0" width="14" height="14" rx="3" fill="#ff86ad" />
              <rect x="-22" y="-9" width="9" height="9" rx="2" fill="#ffb810" />
              <rect x="-12" y="20" width="13" height="13" rx="2" fill="#fffaf0" stroke="#1d1410" stroke-width="1.5" />
              <rect x="18" y="17" width="8" height="8" rx="2" fill="#ec3d2a" />
            </g>
          </g>
          <g transform="translate(80 430)">
            <g class="spark spark-c">
              <rect x="0" y="0" width="12" height="12" rx="2" fill="#ec3d2a" />
              <rect x="18" y="8" width="16" height="16" rx="3" fill="#ffb810" />
              <rect x="-13" y="16" width="8" height="8" rx="2" fill="#ff86ad" />
            </g>
          </g>
          <g transform="translate(895 430)">
            <g class="spark spark-d">
              <rect x="0" y="0" width="15" height="15" rx="3" fill="#0f8a5a" />
              <rect x="-20" y="10" width="9" height="9" rx="2" fill="#ff86ad" />
              <rect x="10" y="20" width="12" height="12" rx="2" fill="#ffb810" />
            </g>
          </g>
          <g transform="translate(285 600)">
            <g class="spark spark-e">
              <rect x="0" y="0" width="13" height="13" rx="2" fill="#ff86ad" />
              <rect x="20" y="-6" width="8" height="8" rx="2" fill="#ffb810" />
              <rect x="34" y="10" width="11" height="11" rx="2" fill="#ec3d2a" />
            </g>
          </g>
          <g transform="translate(710 600)">
            <g class="spark spark-f">
              <rect x="0" y="0" width="11" height="11" rx="2" fill="#ffb810" />
              <rect x="17" y="-10" width="14" height="14" rx="3" fill="#ff86ad" />
              <rect x="-15" y="14" width="9" height="9" rx="2" fill="#0f8a5a" />
            </g>
          </g>

          <g transform="translate(255 110)">
            <g class="flash flash-a" fill="none" stroke="#ff86ad" stroke-width="4" stroke-linecap="round">
              <path d="M0 -16v11 M0 5v11 M-16 0h11 M5 0h11" />
            </g>
          </g>
          <g transform="translate(755 105)">
            <g class="flash flash-b" fill="none" stroke="#ffb810" stroke-width="4" stroke-linecap="round">
              <path d="M0 -14v10 M0 4v10 M-14 0h10 M4 0h10" />
            </g>
          </g>
          <g transform="translate(500 625)">
            <g class="flash flash-c" fill="none" stroke="#ec3d2a" stroke-width="4" stroke-linecap="round">
              <path d="M0 -12v9 M0 3v9 M-12 0h9 M3 0h9" />
            </g>
          </g>
        </svg>
      </figure>
      <div class="orbit-pills">
        <Link href="/booking" class="orbit-pill book float" style="--tilt:2deg">Book a date <span class="arrow">↗</span></Link>
        <Link href="/galleries" class="orbit-pill p1 float" style="--tilt:-2deg;animation-delay:-1s">View work ↗</Link>
        <Link href="/services" class="orbit-pill p2 float" style="--tilt:1.5deg;animation-delay:-2.2s">Pricing ↗</Link>
        <Link href="/about" class="orbit-pill p3 float" style="--tilt:-1.5deg;animation-delay:-3.1s">About ↗</Link>
        <Link href="/contact" class="orbit-pill p4 float" style="--tilt:2deg;animation-delay:-1.8s">Contact ↗</Link>
      </div>
      </div>
      </div>

      <section class="cards">
        <article v-for="f in features" :key="f.title" class="card">
          <h2 class="card__title">{{ f.title }}</h2>
          <p class="card__text">{{ f.text }}</p>
        </article>
      </section>

      <section class="details">
        <div class="detail-block">
          <p class="kicker">Catalogue</p>
          <h2>Ways to work together</h2>
          <div class="service-list">
            <Link v-for="s in displayServices" :key="s.name || s.id" href="/services" class="service-row">
              <span>{{ s.name }}</span>
              <span class="mono">from {{ money(s.price, s.currency) }}</span>
            </Link>
          </div>
          <div class="detail-links">
            <Link href="/services" class="inline-link">Full pricing</Link>
            <Link href="/booking" class="inline-link">Book a date</Link>
          </div>
        </div>
        <div class="detail-block">
          <p class="kicker">Galleries</p>
          <h2>Find your kind of story</h2>
          <div class="cat-pills">
            <Link v-for="c in categories" :key="c.slug" :href="`/galleries/${c.slug}`" class="cat-pill">{{ c.name }}</Link>
          </div>
          <div class="detail-links">
            <Link href="/galleries" class="inline-link">All galleries</Link>
            <Link href="/contact" class="inline-link">Contact studio</Link>
          </div>
        </div>
      </section>
    </main>

    <footer class="site-footer">
      <div class="footer-inner">
        <div>
          <Link href="/" class="logo footer-logo"><span class="logo-mark">L</span><span class="logo-word">Lumen Studio</span></Link>
          <p class="footer-copy">Weddings, events, football, birthdays and portraits in Accra, Ghana.</p>
        </div>
        <div class="footer-links">
          <Link href="/about">About</Link>
          <Link href="/services">Services</Link>
          <Link href="/galleries">Galleries</Link>
          <Link href="/booking">Book a date</Link>
          <Link href="/contact">Contact</Link>
        </div>
        <div class="footer-contact">
          <a v-if="studio.email" :href="`mailto:${studio.email}`">{{ studio.email }}</a>
          <a v-if="studio.phone" :href="`tel:${studio.phone.replace(/\s/g,'')}`">{{ studio.phone }}</a>
          <span v-if="studio.address">{{ studio.address }}</span>
          <div class="socials">
            <a v-for="s in socials" :key="s.label" :href="s.href" target="_blank" rel="noopener">{{ s.label }}</a>
          </div>
        </div>
      </div>
    </footer>
  </div>
</template>

<style>
@import url('https://fonts.googleapis.com/css2?family=Playfair+Display:wght@500;600&family=Poppins:wght@500;600&display=swap');
</style>

<style scoped>
.leo-page {
  --bg: #fbf3e4;
  --ink: #1d1410;
  --brand: #1d1410;
  --pink: #ff86ad;
  --pink-2: #ec3d2a;
  --paper: #fffaf0;
  --sans: 'Poppins', system-ui, -apple-system, 'Segoe UI', sans-serif;
  --serif: 'Playfair Display', 'Times New Roman', Georgia, serif;
  min-height: 100vh;
  background: var(--bg);
  color: var(--ink);
  font-family: var(--sans);
}
.visually-hidden { position: absolute; width: 1px; height: 1px; overflow: hidden; clip: rect(0 0 0 0); white-space: nowrap; }
.topbar { position: sticky; top: 0; z-index: 10; background: rgba(251,243,228,.94); backdrop-filter: blur(8px); border-bottom: 1px solid rgba(29,20,16,.15); }
.topbar__inner { max-width: 1280px; margin: 0 auto; height: 80px; padding: 0 24px; display: flex; align-items: center; gap: 32px; }
.logo { display: inline-flex; align-items: center; gap: .55rem; color: var(--ink); text-decoration: none; font-weight: 600; }
.logo-mark { width: 34px; height: 34px; border-radius: 50%; background: var(--ink); color: var(--bg); display: grid; place-items: center; font-family: var(--serif); font-size: 1.1rem; }
.logo-word { font-size: 1rem; letter-spacing: -.02em; }
.nav { display: flex; gap: 24px; flex: 1; }
.nav__link { color: var(--ink); text-decoration: none; font-weight: 600; font-size: 14px; }
.nav__link:hover { opacity: .7; }
.actions { display: flex; gap: 12px; }
.btn { display: inline-flex; align-items: center; gap: 8px; padding: 10px 16px; border-radius: 999px; font-size: 13px; font-weight: 600; text-decoration: none; border: 1px solid transparent; }
.btn--primary { background: var(--brand); color: #fbf3e4; }
.btn--ghost { color: var(--ink); border-color: var(--ink); background: transparent; }
.btn--ghost:hover, .btn--primary:hover { opacity: .88; }
.content { max-width: 1280px; margin: 0 auto; padding: 56px 24px 72px; }
.intro { max-width: 680px; }
.eyebrow { font-size: 12px; letter-spacing: .12em; text-transform: uppercase; margin: 0 0 16px; color: rgba(29,20,16,.7); }
.lead { margin: 0 0 24px; font-size: clamp(20px, 2.1vw, 28px); line-height: 1.25; font-weight: 600; letter-spacing: -0.03em; }
.inline-link { color: inherit; text-decoration: underline; text-decoration-thickness: 2px; text-underline-offset: 3px; }
.illustration-stage { position: relative; z-index: 1; width: 100%; max-width: 1100px; margin: 24px auto 0; perspective: 1400px; }
.camera-orbit { position: relative; width: 100%; aspect-ratio: 1000 / 680; }
.illustration { margin: 0; position: relative; z-index: 0; pointer-events: none; opacity: .96; mix-blend-mode: multiply; -webkit-mask-image: linear-gradient(to bottom, #000 0%, #000 92%, transparent 100%); mask-image: linear-gradient(to bottom, #000 0%, #000 92%, transparent 100%); filter: drop-shadow(0 12px 18px rgba(29,20,16,.12)); }
.orbit-pills { position: absolute; inset: 0; z-index: 3; pointer-events: none; }
.illustration-stage .orbit-pill { position: absolute; pointer-events: auto; display: inline-flex; align-items: center; gap: 5px; padding: 8px 12px; border: 2px solid var(--ink); border-radius: 999px; background: var(--paper); color: var(--ink); box-shadow: 2px 2px 0 var(--ink); font-size: 11px; font-weight: 700; text-decoration: none; white-space: nowrap; }
.illustration-stage .orbit-pill.book { top: 38%; right: 0; background: var(--brand); color: var(--bg); box-shadow: 3px 3px 0 var(--ink); font-size: 12px; padding: 10px 14px; }
.illustration-stage .orbit-pill.p1 { top: 7%; left: 4%; background: var(--pink); }
.illustration-stage .orbit-pill.p2 { top: 30%; left: 0; background: #ffb810; }
.illustration-stage .orbit-pill.p3 { bottom: 13%; left: 5%; background: #0f8a5a; color: #fffaf0; }
.illustration-stage .orbit-pill.p4 { bottom: 5%; right: 4%; background: var(--pink-2); color: #fffaf0; }
.illustration-stage .orbit-pill:hover { filter: brightness(.94); }
.illustration-stage .orbit-pill.float { animation: pill-float 5.4s ease-in-out infinite; }
.cards { position: relative; z-index: 1; display: grid; grid-template-columns: repeat(2, 1fr); gap: 40px; margin-top: 32px; }
.card { position: relative; background: var(--paper); border: 2px solid var(--ink); border-radius: 20px; padding: 36px 36px 40px; }
.card::after { content: ''; position: absolute; inset: 24px -14px -4px auto; width: 14px; z-index: -1; border-radius: 0 16px 16px 0; background: linear-gradient(180deg, var(--pink), var(--pink-2)); }
.card__title { margin: 0 0 20px; font-family: var(--serif); font-weight: 500; font-size: clamp(36px, 4.4vw, 56px); line-height: 1.05; letter-spacing: -0.04em; }
.card__text { margin: 0; font-size: clamp(17px, 1.6vw, 22px); line-height: 1.25; font-weight: 600; letter-spacing: -0.03em; }
.details { display: grid; grid-template-columns: repeat(2,1fr); gap: 32px; margin-top: 72px; }
.detail-block { padding: 32px 0 0; border-top: 2px solid rgba(29,20,16,.2); }
.kicker { font-size: 12px; letter-spacing: .12em; text-transform: uppercase; margin: 0 0 10px; color: rgba(29,20,16,.7); }
.detail-block h2 { font-family: var(--serif); font-size: clamp(32px,4vw,52px); font-weight: 500; line-height: 1.05; margin: 0 0 24px; letter-spacing: -.04em; }
.service-list { display: flex; flex-direction: column; }
.service-row { display: flex; justify-content: space-between; gap: 16px; padding: 14px 0; border-bottom: 1px solid rgba(29,20,16,.15); text-decoration: none; color: inherit; font-size: 15px; font-weight: 600; }
.service-row:hover { opacity: .75; }
.mono { font-size: 12px; letter-spacing: .04em; text-transform: uppercase; color: rgba(29,20,16,.72); white-space: nowrap; }
.cat-pills { display: flex; flex-wrap: wrap; gap: 10px; }
.cat-pill { padding: 10px 14px; border: 1px solid rgba(29,20,16,.25); border-radius: 999px; text-decoration: none; color: inherit; font-size: 13px; font-weight: 600; background: var(--paper); }
.cat-pill:hover { background: var(--ink); color: var(--bg); }
.detail-links { display: flex; gap: 20px; margin-top: 24px; font-size: 14px; font-weight: 600; }
.site-footer { border-top: 1px solid rgba(29,20,16,.15); padding: 40px 24px 56px; }
.footer-inner { max-width: 1280px; margin: 0 auto; display: grid; grid-template-columns: 1.2fr 1fr 1fr; gap: 32px; }
.footer-copy { margin: 16px 0 0; max-width: 28ch; font-size: 14px; line-height: 1.5; color: rgba(29,20,16,.75); }
.footer-links, .footer-contact { display: flex; flex-direction: column; gap: 10px; font-size: 14px; font-weight: 600; }
.footer-links a, .footer-contact a, .footer-contact span { color: inherit; text-decoration: none; }
.footer-links a:hover, .footer-contact a:hover { opacity: .7; }
.socials { display: flex; flex-wrap: wrap; gap: 12px; margin-top: 8px; font-size: 12px; text-transform: uppercase; letter-spacing: .06em; }
.orbit { animation: shift 9s ease-in-out infinite alternate; }
.orbit--near { --dx: 8px; } .orbit--mid { --dx: 18px; } .orbit--far { --dx: 34px; }
.disc { animation: bob 5s ease-in-out infinite; }
.spin { animation: spin 8s linear infinite; transform-origin: 0 0; }
.spin-rev { animation: spin 18s linear infinite reverse; transform-origin: 0 0; }
.camera-ring { transform-box: view-box; transform-origin: 500px 360px; animation: ring-dash 6s linear infinite; }
.float { animation: float 6s ease-in-out infinite; }
.twinkle { transform-box: fill-box; transform-origin: center; animation: twinkle 3.2s ease-in-out infinite; }
.twinkle-b { animation-duration: 2.4s; animation-delay: -1.1s; }
.twinkle-c { animation-duration: 2.8s; animation-delay: -1.8s; }
.lock { transform-box: fill-box; transform-origin: center; animation: pulse 3s ease-in-out infinite; }
.spark { transform-box: fill-box; transform-origin: center; animation: spark-blink 2.8s ease-in-out infinite; }
.spark-b { animation-delay: -.5s; } .spark-c { animation-delay: -1.1s; }
.spark-d { animation-delay: -1.7s; } .spark-e { animation-delay: -2.2s; } .spark-f { animation-delay: -.9s; }
.flash { transform-box: fill-box; transform-origin: center; animation: flash-pop 1.9s ease-in-out infinite; }
.flash-b { animation-delay: -.7s; } .flash-c { animation-delay: -1.3s; }
@keyframes orbit { from { transform: rotateY(-16deg) rotateX(8deg) rotateZ(-1deg); } to { transform: rotateY(16deg) rotateX(-2deg) rotateZ(1deg); } }
@keyframes shift { from { transform: translateX(calc(var(--dx) * -1)); } to { transform: translateX(var(--dx)); } }
@keyframes spin { to { transform: rotate(360deg); } }
@keyframes bob { 0%, 100% { transform: translateY(-28px); } 50% { transform: translateY(-38px); } }
@keyframes float { 0%, 100% { transform: translateY(0); } 50% { transform: translateY(-12px); } }
@keyframes pill-float { 0%, 100% { transform: rotate(var(--tilt, 0deg)) translateY(0); } 50% { transform: rotate(calc(var(--tilt, 0deg) + 2deg)) translateY(-10px); } }
@keyframes float-soft { 0%, 100% { transform: translateY(0); } 50% { transform: translateY(-3px); } }
@keyframes ring-dash { to { stroke-dashoffset: -52; } }
@keyframes spark-blink { 0%, 100% { opacity: .3; transform: scale(.78); } 50% { opacity: 1; transform: scale(1.14); } }
@keyframes flash-pop { 0%, 100% { opacity: .15; transform: scale(.55) rotate(-10deg); } 50% { opacity: 1; transform: scale(1.2) rotate(10deg); } }
@keyframes twinkle { 0%, 100% { opacity: .25; transform: scale(.7) rotate(0deg); } 40% { opacity: 1; transform: scale(1.3) rotate(12deg); } 55% { opacity: .5; transform: scale(.95) rotate(4deg); } 70% { opacity: 1; transform: scale(1.18) rotate(-8deg); } }
@keyframes pulse { 0%, 100% { transform: scale(1); } 50% { transform: scale(1.18); } }
@media (prefers-reduced-motion: reduce) { .illustration-stage, .illustration-stage * { animation: none !important; } }
@media (max-width: 860px) {
  .nav, .btn--ghost { display: none; }
  .topbar__inner { justify-content: space-between; height: 64px; }
  .illustration-stage { margin: 16px auto 0; }
  .camera-orbit { width: 100%; }
  .orbit-pills { position: static; inset: auto; display: flex; flex-wrap: wrap; justify-content: center; gap: 10px; padding-top: 16px; }
  .illustration-stage .orbit-pill, .illustration-stage .orbit-pill.book { position: static; top: auto; right: auto; bottom: auto; left: auto; }
  .illustration-stage .orbit-pill.float { animation-name: float-soft; }
  .cards, .details, .footer-inner { grid-template-columns: 1fr; }
  .cards { gap: 32px; margin-top: 24px; }
  .card { padding: 28px 24px; margin-right: 14px; }
}
</style>
