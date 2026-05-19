<script setup>

import { onMounted } from 'vue'
import AOS from 'aos'
import 'aos/dist/aos.css'

import Typed from 'typed.js'

import {
  Github,
  Linkedin,
  Mail,
  Phone,
  Code,
  Database,
  Globe,
  Smartphone
} from 'lucide-vue-next'

onMounted(() => {

  AOS.init({
    duration: 1200,
    once: true
  })

  new Typed('#typed', {
    strings: [
      'Desarrollador Full Stack',
      'Especialista en Laravel',
      'Desarrollador Vue.js',
      'Desarrollador Flutter'
    ],
    typeSpeed: 50,
    backSpeed: 30,
    loop: true
  })

})

</script>

<template>

<div class="bg-slate-950 text-white overflow-hidden">

  <!-- BACKGROUND -->
  <div class="fixed inset-0 -z-10">

    <div class="absolute w-[500px] h-[500px] bg-cyan-500/20 blur-3xl rounded-full top-0 left-0"></div>

    <div class="absolute w-[500px] h-[500px] bg-purple-500/20 blur-3xl rounded-full bottom-0 right-0"></div>

  </div>

  <!-- NAVBAR -->

  <nav class="fixed w-full top-0 z-50 backdrop-blur-xl bg-slate-900/50 border-b border-slate-800">

    <div class="max-w-7xl mx-auto flex justify-between items-center px-8 py-5">

      <h1 class="text-2xl font-bold text-cyan-400">
        Jose Mena
      </h1>

      <ul class="hidden md:flex gap-8 text-sm">

        <li><a href="#inicio" class="hover:text-cyan-400 transition">Inicio</a></li>
        <li><a href="#sobre" class="hover:text-cyan-400 transition">Sobre mí</a></li>
        <li><a href="#skills" class="hover:text-cyan-400 transition">Skills</a></li>
        <li><a href="#experiencia" class="hover:text-cyan-400 transition">Experiencia</a></li>
        <li><a href="#contacto" class="hover:text-cyan-400 transition">Contacto</a></li>

      </ul>

    </div>

  </nav>

  <!-- HERO -->

  <section
    id="inicio"
    class="min-h-screen flex flex-col justify-center items-center text-center px-6"
  >

    <div
      data-aos="zoom-in"
      class="backdrop-blur-xl bg-white/5 border border-white/10 p-10 rounded-3xl shadow-2xl max-w-4xl"
    >

      <img
        src="/jose.jpg"
        class="w-44 h-44 rounded-full mx-auto border-4 border-cyan-400 shadow-2xl"
      />

      <h1 class="text-6xl font-extrabold mt-8">
        JOSE MENA
      </h1>

      <div
        id="typed"
        class="text-cyan-400 text-2xl mt-4 font-semibold"
      ></div>

      <p class="text-slate-300 mt-8 text-lg leading-8 max-w-3xl">

        Ingeniero en Gestión y Desarrollo de Software especializado
        en aplicaciones web modernas, APIs REST, Laravel, Vue.js,
        Flutter y bases de datos escalables.

      </p>

      <div class="flex flex-wrap justify-center gap-5 mt-10">

        <a
          href="#contacto"
          class="bg-cyan-500 hover:bg-cyan-600 px-8 py-4 rounded-2xl font-bold transition hover:scale-105"
        >
          Contactarme
        </a>

        <a
          href="/cv.pdf"
          target="_blank"
          class="border border-cyan-400 px-8 py-4 rounded-2xl hover:bg-cyan-400 hover:text-black transition"
        >
          Descargar CV
        </a>

      </div>

    </div>

  </section>

  <!-- SOBRE MI -->

  <section
    id="sobre"
    class="py-32 px-8"
  >

    <div class="max-w-6xl mx-auto">

      <h2
        data-aos="fade-right"
        class="text-5xl font-bold text-cyan-400 mb-16"
      >
        Sobre mí
      </h2>

      <div class="grid md:grid-cols-2 gap-16">

        <div
          data-aos="fade-up"
          class="bg-white/5 backdrop-blur-xl border border-white/10 p-10 rounded-3xl"
        >

          <p class="text-slate-300 text-lg leading-9">

            Soy desarrollador Full Stack enfocado en crear soluciones
            modernas, escalables y visualmente atractivas.

            Tengo experiencia desarrollando aplicaciones con Laravel,
            Vue.js, Flutter, Django y MySQL.

            Me especializo en el desarrollo modular, interfaces modernas,
            APIs REST y arquitectura backend.

          </p>

        </div>

        <div
          data-aos="fade-left"
          class="grid grid-cols-2 gap-6"
        >

          <div class="bg-slate-900 p-8 rounded-3xl text-center">
            <Code class="mx-auto mb-4 text-cyan-400" :size="40"/>
            <h3 class="font-bold text-xl">Frontend</h3>
          </div>

          <div class="bg-slate-900 p-8 rounded-3xl text-center">
            <Database class="mx-auto mb-4 text-cyan-400" :size="40"/>
            <h3 class="font-bold text-xl">Backend</h3>
          </div>

          <div class="bg-slate-900 p-8 rounded-3xl text-center">
            <Globe class="mx-auto mb-4 text-cyan-400" :size="40"/>
            <h3 class="font-bold text-xl">APIs</h3>
          </div>

          <div class="bg-slate-900 p-8 rounded-3xl text-center">
            <Smartphone class="mx-auto mb-4 text-cyan-400" :size="40"/>
            <h3 class="font-bold text-xl">Mobile</h3>
          </div>

        </div>

      </div>

    </div>

  </section>

  <!-- SKILLS -->

  <section
    id="skills"
    class="py-32 px-8 bg-slate-900"
  >

    <div class="max-w-6xl mx-auto">

      <h2
        data-aos="fade-right"
        class="text-5xl font-bold text-cyan-400 mb-20"
      >
        Tecnologías
      </h2>

      <div class="grid md:grid-cols-4 gap-8">

        <div
          v-for="skill in [
            'Laravel',
            'Vue.js',
            'PHP',
            'Flutter',
            'JavaScript',
            'MySQL',
            'Django',
            'REST APIs'
          ]"
          :key="skill"
          class="bg-white/5 border border-white/10 p-8 rounded-3xl text-center hover:scale-105 transition duration-300"
        >

          <h3 class="text-2xl font-bold">
            {{ skill }}
          </h3>

        </div>

      </div>

    </div>

  </section>

  <!-- EXPERIENCIA -->

  <section
    id="experiencia"
    class="py-32 px-8"
  >

    <div class="max-w-5xl mx-auto">

      <h2
        data-aos="fade-right"
        class="text-5xl font-bold text-cyan-400 mb-20"
      >
        Experiencia
      </h2>

      <div class="space-y-10">

        <div
          data-aos="fade-up"
          class="bg-white/5 border border-white/10 p-10 rounded-3xl"
        >

          <h3 class="text-3xl font-bold">
            Proyecto Inventario Web
          </h3>

          <p class="text-cyan-400 mt-2">
            2026 • Django • SQLite • PostgreSQL
          </p>

          <p class="text-slate-300 mt-6 leading-8">
            Desarrollo de sistema de inventario con CRUD,
            recursos humanos, soporte técnico y reloj checador.
          </p>

        </div>

        <div
          data-aos="fade-up"
          class="bg-white/5 border border-white/10 p-10 rounded-3xl"
        >

          <h3 class="text-3xl font-bold">
            Aplicación Flutter
          </h3>

          <p class="text-cyan-400 mt-2">
            2025 • Flutter • MySQL
          </p>

          <p class="text-slate-300 mt-6 leading-8">
            Aplicación móvil para gestión de rutas y disponibilidad.
          </p>

        </div>

        <div
          data-aos="fade-up"
          class="bg-white/5 border border-white/10 p-10 rounded-3xl"
        >

          <h3 class="text-3xl font-bold">
            Laravel Full Stack
          </h3>

          <p class="text-cyan-400 mt-2">
            2024 - 2025 • Laravel • Vue.js
          </p>

          <p class="text-slate-300 mt-6 leading-8">
            Desarrollo de sitios web personalizados, APIs REST
            y sistemas administrativos modernos.
          </p>

        </div>

      </div>

    </div>

  </section>

  <!-- CONTACTO -->

  <section
    id="contacto"
    class="py-32 px-8 bg-slate-900"
  >

    <div class="max-w-4xl mx-auto text-center">

      <h2
        class="text-5xl font-bold text-cyan-400 mb-10"
      >
        Contacto
      </h2>

      <p class="text-slate-300 text-lg mb-12">
        Disponible para oportunidades laborales y proyectos.
      </p>

      <div class="flex flex-wrap justify-center gap-6">

        <a
          href="mailto:josemenaku03@gmail.com"
          class="bg-white/5 border border-white/10 px-8 py-5 rounded-2xl flex items-center gap-3 hover:scale-105 transition"
        >

          <Mail />

          Correo

        </a>

        <a
          href="https://github.com/"
          target="_blank"
          class="bg-white/5 border border-white/10 px-8 py-5 rounded-2xl flex items-center gap-3 hover:scale-105 transition"
        >

          <Github />

          GitHub

        </a>

        <a
          href="https://linkedin.com/"
          target="_blank"
          class="bg-white/5 border border-white/10 px-8 py-5 rounded-2xl flex items-center gap-3 hover:scale-105 transition"
        >

          <Linkedin />

          LinkedIn

        </a>

        <a
          href="https://wa.me/529991577905"
          target="_blank"
          class="bg-green-500 px-8 py-5 rounded-2xl flex items-center gap-3 hover:scale-105 transition"
        >

          <Phone />

          WhatsApp

        </a>

      </div>

    </div>

  </section>

</div>

</template>