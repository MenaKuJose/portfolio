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

        <li>
          <a href="#inicio" class="hover:text-cyan-400 transition">
            Inicio
          </a>
        </li>

        <li>
          <a href="#sobre" class="hover:text-cyan-400 transition">
            Sobre mí
          </a>
        </li>

        <li>
          <a href="#skills" class="hover:text-cyan-400 transition">
            Skills
          </a>
        </li>

        <li>
          <a href="#experiencia" class="hover:text-cyan-400 transition">
            Experiencia
          </a>
        </li>

        <li>
          <a href="#proyectos" class="hover:text-cyan-400 transition">
            Proyectos
          </a>
        </li>

        <li>
          <a href="#contacto" class="hover:text-cyan-400 transition">
            Contacto
          </a>
        </li>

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
        class="w-44 h-44 rounded-full mx-auto border-4 border-cyan-400 shadow-2xl hover:scale-105 transition duration-500"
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

          <div class="bg-slate-900 p-8 rounded-3xl text-center hover:scale-105 transition">
            <Code class="mx-auto mb-4 text-cyan-400" :size="40"/>
            <h3 class="font-bold text-xl">Frontend</h3>
          </div>

          <div class="bg-slate-900 p-8 rounded-3xl text-center hover:scale-105 transition">
            <Database class="mx-auto mb-4 text-cyan-400" :size="40"/>
            <h3 class="font-bold text-xl">Backend</h3>
          </div>

          <div class="bg-slate-900 p-8 rounded-3xl text-center hover:scale-105 transition">
            <Globe class="mx-auto mb-4 text-cyan-400" :size="40"/>
            <h3 class="font-bold text-xl">APIs</h3>
          </div>

          <div class="bg-slate-900 p-8 rounded-3xl text-center hover:scale-105 transition">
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
            'CSS',
            'Python',
            'Git',
            'GitHub',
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

  <div class="max-w-6xl mx-auto">

    <h2
      data-aos="fade-right"
      class="text-5xl font-bold text-cyan-400 mb-20"
    >
      Experiencia Profesional
    </h2>

    <div class="space-y-12">

      <!-- EXPERIENCIA 1 -->

      <div
        data-aos="fade-up"
        class="bg-white/5 border border-white/10 p-10 rounded-3xl backdrop-blur-xl hover:scale-[1.02] transition duration-500"
      >

        <h3 class="text-3xl font-bold mb-3">
          Proyecto Inventario Web
        </h3>

        <p class="text-cyan-400 text-lg">
          2026 • Django • SQLite • PostgreSQL
        </p>

        <div class="w-24 h-1 bg-cyan-400 rounded-full mt-5 mb-8"></div>

        <p class="text-slate-300 leading-9 text-lg">

          Desarrollo de aplicación web para gestión de inventario
          de equipos electrónicos en CEDE Maxcanú, Yucatán.

          Implementación de funcionalidades CRUD,
          vistas administrativas, reloj checador
          y módulos de soporte técnico.

          Integración de SQLite en entorno local
          con arquitectura preparada para PostgreSQL
          en la nube.

        </p>

      </div>

      <!-- EXPERIENCIA 2 -->

      <div
        data-aos="fade-up"
        class="bg-white/5 border border-white/10 p-10 rounded-3xl backdrop-blur-xl hover:scale-[1.02] transition duration-500"
      >

        <h3 class="text-3xl font-bold mb-3">
          Aplicación Flutter
        </h3>

        <p class="text-cyan-400 text-lg">
          2025 • Flutter • MySQL
        </p>

        <div class="w-24 h-1 bg-cyan-400 rounded-full mt-5 mb-8"></div>

        <p class="text-slate-300 leading-9 text-lg">

          Desarrollo de aplicación móvil enfocada
          en gestión de rutas y disponibilidad.

          Implementación de notificaciones,
          panel administrativo y conexión
          con base de datos MySQL.

          Diseño moderno y responsivo
          orientado a experiencia de usuario.

        </p>

      </div>

      <!-- EXPERIENCIA 3 -->

      <div
        data-aos="fade-up"
        class="bg-white/5 border border-white/10 p-10 rounded-3xl backdrop-blur-xl hover:scale-[1.02] transition duration-500"
      >

        <h3 class="text-3xl font-bold mb-3">
          Laravel Full Stack
        </h3>

        <p class="text-cyan-400 text-lg">
          2024 - 2025 • Laravel • Vue.js
        </p>

        <div class="w-24 h-1 bg-cyan-400 rounded-full mt-5 mb-8"></div>

        <p class="text-slate-300 leading-9 text-lg">

          Desarrollo de sitios web modernos
          utilizando Laravel, Vue.js,
          HTML, CSS y JavaScript.

          Implementación de formularios dinámicos,
          validación de datos,
          APIs REST y optimización visual.

          Mantenimiento técnico y desarrollo
          de soluciones para clientes locales.

        </p>

      </div>

    </div>

  </div>

</section>

<!-- PROYECTOS -->

<section
  id="proyectos"
  class="py-32 px-8 bg-slate-900"
>

  <div class="max-w-6xl mx-auto">

    <h2
      data-aos="fade-right"
      class="text-5xl font-bold text-cyan-400 mb-20"
    >
      Proyectos Destacados
    </h2>

    <!-- GRID -->

    <div class="grid md:grid-cols-2 gap-10">

      <!-- PROYECTO 1 -->

      <div
        data-aos="zoom-in"
        class="bg-white/5 border border-white/10 rounded-3xl p-10 backdrop-blur-xl hover:scale-[1.03] transition duration-500 shadow-2xl"
      >

        <div class="flex items-center justify-between mb-6">

          <h3 class="text-3xl font-bold">
            Estadías Enero - Abril 2026
          </h3>

          <span class="bg-cyan-500/20 text-cyan-400 px-4 py-2 rounded-xl text-sm">
            Profesional
          </span>

        </div>

        <p class="text-cyan-400 text-lg">
          Laravel • Python • HTML • CSS • JavaScript
        </p>

        <div class="w-24 h-1 bg-cyan-400 rounded-full mt-5 mb-8"></div>

        <p class="text-slate-300 leading-9 text-lg">

          Desarrollo e implementación
          de un sistema web moderno enfocado
          en soluciones empresariales y administrativas.

          Incluye arquitectura backend,
          bases de datos relacionales,
          documentación técnica
          y pruebas funcionales completas.

        </p>

        <div class="flex flex-wrap gap-5 mt-10">

          <a
            href="/reporte-estadias.pdf"
            target="_blank"
            class="bg-cyan-500 hover:bg-cyan-600 px-8 py-4 rounded-2xl font-bold transition hover:scale-105"
          >
            Ver PDF
          </a>

          <a
            href="/reporte-estadias.pdf"
            download
            class="border border-cyan-400 px-8 py-4 rounded-2xl hover:bg-cyan-400 hover:text-black transition"
          >
            Descargar
          </a>

        </div>

      </div>

      <!-- PROYECTO 2 -->

      <div
        data-aos="zoom-in"
        class="bg-white/5 border border-white/10 rounded-3xl p-10 backdrop-blur-xl hover:scale-[1.03] transition duration-500 shadow-2xl"
      >

        <div class="flex items-center justify-between mb-6">

          <h3 class="text-3xl font-bold">
            Estadías TSU Agosto 2024
          </h3>

          <span class="bg-purple-500/20 text-purple-400 px-4 py-2 rounded-xl text-sm">
            Académico
          </span>

        </div>

        <p class="text-purple-400 text-lg">
          HTML • CSS • JavaScript
        </p>

        <div class="w-24 h-1 bg-purple-400 rounded-full mt-5 mb-8"></div>

        <p class="text-slate-300 leading-9 text-lg">

          Desarrollo y documentación
          de un formulario web para registro
          de ingresantes de la Universidad Tecnológica del Poniente.

          Proyecto orientado al diseño responsivo,
          experiencia de usuario
          y validación de formularios web.

        </p>

        <div class="flex flex-wrap gap-5 mt-10">

          <a
            href="/estadias-tsu.pdf"
            target="_blank"
            class="bg-purple-500 hover:bg-purple-600 px-8 py-4 rounded-2xl font-bold transition hover:scale-105"
          >
            Ver PDF
          </a>

          <a
            href="/estadias-tsu.pdf"
            download
            class="border border-purple-400 px-8 py-4 rounded-2xl hover:bg-purple-400 hover:text-black transition"
          >
            Descargar
          </a>

        </div>

      </div>

    </div>

  </div>

</section>


  <!-- CONTACTO -->

  <section
    id="contacto"
    class="py-32 px-8"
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

          josemenaku03@gmail.com

        </a>

        <a
          href="https://github.com/MenaKuJose"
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
          href="https://wa.me/529999999999"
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