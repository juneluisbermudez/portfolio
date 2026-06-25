<script setup>
const navLinks = [
  { label: 'About', href: '#about' },
  { label: 'Skills', href: '#skills' },
  { label: 'Projects', href: '#projects' },
  { label: 'Contact', href: '#contact' }
]

const skills = [
  {
    title: 'Vue & Vite',
    description: 'Fast, component-driven interfaces with a clean developer experience.'
  },
  {
    title: 'Responsive UI',
    description: 'Layouts that adapt smoothly from mobile to wide screens.'
  },
  {
    title: 'Design Systems',
    description: 'Thoughtful styling and reusable patterns for scalable products.'
  }
]

const projects = [
  {
    title: 'Studio Landing',
    description: 'A refined product launch page with calm visuals and strong focus areas.',
    link: '#contact'
  },
  {
    title: 'Portfolio Redesign',
    description: 'A minimal personal site designed for clarity, storytelling, and first impressions.',
    link: '#home'
  },
  {
    title: 'Brand Refresh',
    description: 'A scalable visual system tailored for modern digital experiences.',
    link: '#contact'
  }
]
</script>

<template>
  <div class="min-h-screen px-4 py-6 sm:px-6 lg:px-10">
    <header class="mx-auto mb-6 flex max-w-6xl items-center justify-between px-1 py-3">
      <a class="text-sm font-semibold uppercase tracking-[0.25em] text-slate-50" href="#home">Luis Bermudez</a>
      <nav class="flex flex-wrap items-center gap-4 text-sm text-slate-300" aria-label="Primary navigation">
        <a v-for="link in navLinks" :key="link.label" :href="link.href" class="transition hover:text-white">{{ link.label }}</a>
      </nav>
    </header>

    <main id="home" class="mx-auto grid max-w-6xl gap-6">
      <section class="grid gap-6 rounded-[28px] border border-white/10 bg-slate-900/70 p-6 shadow-[0_20px_50px_rgba(2,6,23,0.25)] backdrop-blur-xl md:grid-cols-[1.2fr_0.8fr] md:p-10">
        <div>
          <p class="mb-2 text-xs font-semibold uppercase tracking-[0.3em] text-violet-400">Frontend developer • UI designer</p>
          <h1 class="max-w-3xl text-4xl font-semibold leading-tight text-white sm:text-5xl lg:text-6xl">
            Designing thoughtful web experiences that feel effortless.
          </h1>
          <p class="mt-4 max-w-2xl text-base leading-7 text-slate-300 sm:text-lg">
            I build polished, high-performing interfaces with Vue and modern web standards,
            focusing on clarity, speed, and long-term scalability.
          </p>
          <div class="mt-6 flex flex-wrap gap-3">
            <a class="rounded-full bg-gradient-to-r from-violet-500 to-indigo-500 px-4 py-2.5 font-semibold text-white transition hover:-translate-y-0.5" href="#projects">See projects</a>
            <a class="rounded-full border border-white/15 bg-white/10 px-4 py-2.5 font-semibold text-slate-100 transition hover:-translate-y-0.5" href="#contact">Get in touch</a>
          </div>
          <ul class="mt-6 flex flex-wrap gap-2">
            <li class="rounded-full border border-white/15 px-3 py-2 text-sm text-slate-200">Vue 3</li>
            <li class="rounded-full border border-white/15 px-3 py-2 text-sm text-slate-200">Responsive UI</li>
            <li class="rounded-full border border-white/15 px-3 py-2 text-sm text-slate-200">Accessible design</li>
          </ul>
        </div>

        <aside class="flex flex-col justify-between gap-5 rounded-[24px] border border-indigo-400/20 bg-gradient-to-br from-indigo-500/20 to-slate-900/80 p-6">
          <p class="text-xs font-semibold uppercase tracking-[0.24em] text-violet-300">Currently available</p>
          <h2 class="text-xl font-semibold leading-8 text-white">
            Launching thoughtful digital products with clarity and precision.
          </h2>
          <div class="grid gap-3 sm:grid-cols-2">
            <div class="rounded-2xl bg-white/10 p-4">
              <strong class="block text-2xl text-white">8+</strong>
              <span class="text-sm text-slate-300">launch-ready builds</span>
            </div>
            <div class="rounded-2xl bg-white/10 p-4">
              <strong class="block text-2xl text-white">100%</strong>
              <span class="text-sm text-slate-300">mobile-first focus</span>
            </div>
          </div>
        </aside>
      </section>

      <section id="about" class="rounded-[28px] border border-white/10 bg-slate-900/70 p-6 shadow-[0_20px_50px_rgba(2,6,23,0.25)] backdrop-blur-xl sm:p-8">
        <p class="text-xs font-semibold uppercase tracking-[0.3em] text-violet-400">About</p>
        <h2 class="mt-2 text-2xl font-semibold text-white sm:text-3xl">Minimal by design, detailed by execution.</h2>
        <p class="mt-4 max-w-3xl text-base leading-7 text-slate-300">
          I blend strategy, visual clarity, and development discipline to create websites that feel simple to use and pleasant to explore.
          My focus is on calm interfaces with strong structure, subtle motion, and purposeful content.
        </p>
      </section>

      <section id="skills" class="rounded-[28px] border border-white/10 bg-slate-900/70 p-6 shadow-[0_20px_50px_rgba(2,6,23,0.25)] backdrop-blur-xl sm:p-8">
        <p class="text-xs font-semibold uppercase tracking-[0.3em] text-violet-400">Skills</p>
        <h2 class="mt-2 text-2xl font-semibold text-white sm:text-3xl">Core tools for modern product work.</h2>
        <div class="mt-6 grid gap-4 md:grid-cols-3">
          <article v-for="skill in skills" :key="skill.title" class="rounded-2xl border border-white/10 bg-white/5 p-5">
            <h3 class="text-lg font-semibold text-white">{{ skill.title }}</h3>
            <p class="mt-2 text-sm leading-7 text-slate-300">{{ skill.description }}</p>
          </article>
        </div>
      </section>

      <section id="projects" class="rounded-[28px] border border-white/10 bg-slate-900/70 p-6 shadow-[0_20px_50px_rgba(2,6,23,0.25)] backdrop-blur-xl sm:p-8">
        <p class="text-xs font-semibold uppercase tracking-[0.3em] text-violet-400">Selected work</p>
        <h2 class="mt-2 text-2xl font-semibold text-white sm:text-3xl">Practical projects with polished results.</h2>
        <div class="mt-6 grid gap-4 md:grid-cols-3">
          <article v-for="project in projects" :key="project.title" class="rounded-2xl border border-white/10 bg-white/5 p-5">
            <h3 class="text-lg font-semibold text-white">{{ project.title }}</h3>
            <p class="mt-2 text-sm leading-7 text-slate-300">{{ project.description }}</p>
            <a :href="project.link" target="_blank" rel="noopener" class="mt-4 inline-flex text-sm font-semibold text-violet-300 transition hover:text-violet-200">Explore</a>
          </article>
        </div>
      </section>

      <section id="contact" class="rounded-[28px] border border-white/10 bg-slate-900/70 p-6 text-center shadow-[0_20px_50px_rgba(2,6,23,0.25)] backdrop-blur-xl sm:p-8">
        <p class="text-xs font-semibold uppercase tracking-[0.3em] text-violet-400">Contact</p>
        <h2 class="mt-2 text-2xl font-semibold text-white sm:text-3xl">Let’s build something memorable.</h2>
        <p class="mt-4 text-base leading-7 text-slate-300">I’m open to freelance projects, collaborations, and new ideas.</p>
        <a class="mt-6 inline-flex rounded-full bg-gradient-to-r from-violet-500 to-indigo-500 px-4 py-2.5 font-semibold text-white transition hover:-translate-y-0.5" href="mailto:hello@luisbermudez.dev">Say hello</a>
      </section>
    </main>
  </div>
</template>
