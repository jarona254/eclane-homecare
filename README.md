<!DOCTYPE html>
<html lang="en" class="scroll-smooth">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Eclane Homecare | Professional Care, in the Comfort of Your Home</title>
  <!-- Tailwind CSS -->
  <script src="https://cdn.tailwindcss.com"></script>
  <!-- Google Fonts: Fraunces (Editorial Serif) & Plus Jakarta Sans (Clean Modern Sans) -->
  <link rel="preconnect" href="https://fonts.googleapis.com" />
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin />
  <link href="https://fonts.googleapis.com/css2?family=Fraunces:opsz,wght@9..144,600;9..144,700&family=Plus+Jakarta+Sans:wght@400;500;600;700&display=swap" rel="stylesheet" />
  <script>
    tailwind.config = {
      theme: {
        extend: {
          colors: {
            brand: {
              teal: '#0F5C58',
              tealDark: '#0A4340',
              green: '#10A36C',
              mint: '#DDF2EC',
              mintLight: '#F2FAF7',
              amber: '#E88A1A',
              amberHover: '#D0770F',
              cream: '#FCFBF8',
            }
          },
          fontFamily: {
            sans: ['"Plus Jakarta Sans"', 'sans-serif'],
            serif: ['"Fraunces"', 'Georgia', 'serif'],
          }
        }
      }
    };
  </script>
</head>
<body class="bg-brand-cream text-slate-800 font-sans antialiased selection:bg-brand-mint selection:text-brand-teal">

  <!-- Top Announcement Strip -->
  <div class="bg-brand-tealDark text-white text-xs sm:text-sm py-2 px-4">
    <div class="max-w-7xl mx-auto flex flex-wrap items-center justify-between gap-2">
      <div class="flex items-center gap-2">
        <span class="inline-block w-2 h-2 rounded-full bg-brand-green animate-pulse"></span>
        <span>Serving Nairobi &amp; surrounding areas • Same-day &amp; scheduled home visits</span>
      </div>
      <div class="flex items-center gap-4 font-medium">
        <a href="tel:+254746891427" class="hover:text-brand-mint transition flex items-center gap-1.5">
          <svg class="w-3.5 h-3.5 text-brand-amber" fill="none" stroke="currentColor" stroke-width="2.2" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" d="M2.25 6.75c0 8.284 6.716 15 15 15h2.25a2.25 2.25 0 002.25-2.25v-1.372c0-.516-.351-.966-.852-1.091l-4.423-1.106c-.44-.11-.902.055-1.173.417l-.97 1.293c-.282.376-.769.542-1.21.38a12.035 12.035 0 01-7.143-7.143c-.162-.441.004-.928.38-1.21l1.293-.97c.363-.271.527-.734.417-1.173L6.963 3.102a1.125 1.125 0 00-1.091-.852H4.5A2.25 2.25 0 002.25 4.5v2.25z"/></svg>
          +254 746 891 427
        </a>
        <span class="hidden sm:inline text-white/30">|</span>
        <a href="mailto:eclane.org@gmail.com" class="hidden sm:inline hover:text-brand-mint transition">eclane.org@gmail.com</a>
      </div>
    </div>
  </div>

  <!-- 1. Sticky Navigation Bar -->
  <header class="sticky top-0 z-50 bg-white/95 backdrop-blur-md border-b border-brand-teal/10 shadow-sm">
    <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 h-20 flex items-center justify-between">
      <!-- Custom Inline SVG Eclane Homecare Logo -->
      <a href="#" class="flex items-center gap-3 group focus:outline-none">
        <div class="w-11 h-11 rounded-2xl bg-brand-green flex items-center justify-center shadow-sm group-hover:scale-105 transition-transform">
          <svg class="w-7 h-7 text-white" viewBox="0 0 40 40" fill="none" xmlns="http://www.w3.org/2000/svg" aria-hidden="true">
            <!-- Lowercase 'e' -->
            <path d="M25.8 23.8C24.5 26.2 22.1 27.6 19.2 27.6C15.1 27.6 12.2 24.7 12.2 20.5C12.2 16.2 15.2 13.2 19.4 13.2C23.5 13.2 26.3 16.1 26.3 20.2V21.4H15.6C16.0 23.5 17.4 24.7 19.4 24.7C21.1 24.7 22.3 24.0 23.1 22.6L25.8 23.8ZM15.7 18.8H22.8C22.5 17.0 21.2 15.9 19.3 15.9C17.4 15.9 16.1 17.0 15.7 18.8Z" fill="white"/>
            <!-- Leaf accent top-right -->
            <path d="M26.5 11.8C26.5 8.8 28.9 6.6 32.0 6.8C32.2 9.9 30.0 12.3 27.0 12.3C26.7 12.3 26.5 12.1 26.5 11.8Z" fill="#DDF2EC"/>
          </svg>
        </div>
        <div class="leading-tight">
          <span class="block text-xl font-bold tracking-tight text-brand-teal">Eclane</span>
          <span class="block text-xs font-semibold uppercase tracking-widest text-brand-green">Homecare</span>
        </div>
      </a>

      <!-- Desktop Navigation Links -->
      <nav class="hidden md:flex items-center gap-8 text-sm font-semibold text-slate-700">
        <a href="#services" class="hover:text-brand-teal transition py-2">Services</a>
        <a href="#equipment" class="hover:text-brand-teal transition py-2">Medical Equipment</a>
        <a href="#why-us" class="hover:text-brand-teal transition py-2">Why Us</a>
        <a href="#contact" class="hover:text-brand-teal transition py-2">Contact</a>
      </nav>

      <!-- Desktop & Mobile Actions -->
      <div class="flex items-center gap-3">
        <a href="#booking" class="inline-flex items-center justify-center rounded-full bg-brand-amber hover:bg-brand-amberHover text-white font-semibold text-sm px-5 py-3 shadow-md shadow-brand-amber/20 transition transform active:scale-95">
          Book a Home Visit
        </a>
        <!-- Mobile Menu Button -->
        <button id="mobileMenuBtn" type="button" aria-label="Toggle Menu" class="md:hidden p-2.5 rounded-xl text-brand-teal hover:bg-brand-mint/60 transition">
          <svg id="menuIconOpen" class="w-6 h-6" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" d="M3.75 6.75h16.5M3.75 12h16.5m-16.5 5.25h16.5"/></svg>
          <svg id="menuIconClose" class="w-6 h-6 hidden" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" d="M6 18L18 6M6 6l12 12"/></svg>
        </button>
      </div>
    </div>

    <!-- Mobile Navigation Drawer -->
    <div id="mobileMenu" class="hidden md:hidden bg-white border-t border-slate-100 px-4 pt-3 pb-6 space-y-2 shadow-lg">
      <a href="#services" class="mobile-nav-link block px-4 py-3 rounded-xl font-semibold text-slate-700 hover:bg-brand-mint/60 hover:text-brand-teal">Services</a>
      <a href="#equipment" class="mobile-nav-link block px-4 py-3 rounded-xl font-semibold text-slate-700 hover:bg-brand-mint/60 hover:text-brand-teal">Medical Equipment</a>
      <a href="#why-us" class="mobile-nav-link block px-4 py-3 rounded-xl font-semibold text-slate-700 hover:bg-brand-mint/60 hover:text-brand-teal">Why Choose Us</a>
      <a href="#contact" class="mobile-nav-link block px-4 py-3 rounded-xl font-semibold text-slate-700 hover:bg-brand-mint/60 hover:text-brand-teal">Contact &amp; Location</a>
      <div class="pt-2">
        <a href="tel:+254746891427" class="flex items-center justify-center gap-2 w-full py-3 rounded-xl bg-brand-mint text-brand-teal font-bold text-sm">
          Call +254 746 891 427
        </a>
      </div>
    </div>
  </header>

  <!-- 2. Hero Section -->
  <section class="relative overflow-hidden bg-gradient-to-br from-brand-mintLight via-brand-cream to-white pt-10 pb-20 lg:pt-16 lg:pb-28">
    <!-- Subtle decorative organic shapes -->
    <div class="pointer-events-none absolute -top-24 -right-24 w-96 h-96 rounded-full bg-brand-mint/60 blur-3xl"></div>
    <div class="pointer-events-none absolute bottom-0 left-0 w-80 h-80 rounded-full bg-brand-amber/10 blur-3xl"></div>

    <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 relative z-10">
      <div class="grid lg:grid-cols-12 gap-10 lg:gap-12 items-center">
        <!-- Left Content -->
        <div class="lg:col-span-6 space-y-6 text-center lg:text-left">
          <div class="inline-flex items-center gap-2 px-4 py-2 rounded-full bg-brand-mint text-brand-teal font-semibold text-xs sm:text-sm">
            <span class="w-2 h-2 rounded-full bg-brand-green"></span>
            Professional care, in the comfort of your home.
          </div>

          <h1 class="font-serif text-4xl sm:text-5xl lg:text-6xl font-bold text-brand-teal leading-[1.12] tracking-tight">
            Healing Happens Best at Home<span class="text-brand-amber">.</span>
          </h1>

          <p class="text-base sm:text-lg text-slate-600 leading-relaxed max-w-xl mx-auto lg:mx-0">
            <strong class="text-brand-teal font-semibold">Same compassion. A healthier tomorrow.</strong> Professional physiotherapy, nursing care, and medical equipment supplied directly to your doorstep across Nairobi and surrounding areas.
          </p>

          <!-- Primary & Secondary CTA Buttons -->
          <div class="flex flex-col sm:flex-row items-center justify-center lg:justify-start gap-4 pt-2">
            <a href="#booking" class="w-full sm:w-auto inline-flex items-center justify-center gap-2 rounded-full bg-brand-amber hover:bg-brand-amberHover text-white font-bold text-base px-8 py-4 shadow-lg shadow-brand-amber/25 transition transform hover:-translate-y-0.5">
              Book a Home Visit Today
              <svg class="w-5 h-5" fill="none" stroke="currentColor" stroke-width="2.5" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" d="M8.25 4.5l7.5 7.5-7.5 7.5"/></svg>
            </a>
            <a href="#services" class="w-full sm:w-auto inline-flex items-center justify-center gap-2 rounded-full bg-white hover:bg-brand-mint/50 text-brand-teal border-2 border-brand-teal/20 font-bold text-base px-7 py-3.5 transition">
              Explore Services
            </a>
          </div>

          <!-- Quick Trust Indicators -->
          <div class="pt-4 flex flex-wrap items-center justify-center lg:justify-start gap-x-6 gap-y-2 text-xs sm:text-sm font-medium text-slate-600">
            <span class="flex items-center gap-1.5">
              <svg class="w-4 h-4 text-brand-green" fill="currentColor" viewBox="0 0 20 20"><path fill-rule="evenodd" d="M10 18a8 8 0 100-16 8 8 0 000 16zm3.857-9.809a.75.75 0 00-1.214-.882l-3.483 4.79-1.88-1.88a.75.75 0 10-1.06 1.061l2.5 2.5a.75.75 0 001.137-.089l4-5.5z" clip-rule="evenodd"/></svg>
              Licensed Clinicians
            </span>
            <span class="flex items-center gap-1.5">
              <svg class="w-4 h-4 text-brand-green" fill="currentColor" viewBox="0 0 20 20"><path fill-rule="evenodd" d="M10 18a8 8 0 100-16 8 8 0 000 16zm3.857-9.809a.75.75 0 00-1.214-.882l-3.483 4.79-1.88-1.88a.75.75 0 10-1.06 1.061l2.5 2.5a.75.75 0 001.137-.089l4-5.5z" clip-rule="evenodd"/></svg>
              Doorstep Equipment Delivery
            </span>
            <span class="flex items-center gap-1.5">
              <svg class="w-4 h-4 text-brand-green" fill="currentColor" viewBox="0 0 20 20"><path fill-rule="evenodd" d="M10 18a8 8 0 100-16 8 8 0 000 16zm3.857-9.809a.75.75 0 00-1.214-.882l-3.483 4.79-1.88-1.88a.75.75 0 10-1.06 1.061l2.5 2.5a.75.75 0 001.137-.089l4-5.5z" clip-rule="evenodd"/></svg>
              Nairobi &amp; Environs
            </span>
          </div>
        </div>

        <!-- Right Visual Card (Poster-Inspired Curved Composition) -->
        <div class="lg:col-span-6">
          <div class="relative rounded-3xl overflow-hidden shadow-2xl border-4 border-white bg-brand-teal">
            <img
              src="https://images.unsplash.com/photo-1576765608535-5f04d1e3f289?auto=format&fit=crop&w=1000&q=80"
              onerror="this.src='https://placehold.co/800x650/0F5C58/FFFFFF?text=Eclane+Homecare+Care+at+Home'"
              alt="Compassionate Eclane Homecare specialist assisting a senior patient in a bright living room"
              class="w-full h-[360px] sm:h-[440px] object-cover object-center"
            />
            <!-- Curved Signature Teal Overlay Banner -->
            <div class="relative -mt-12 bg-brand-teal text-white px-6 sm:px-8 pt-8 pb-7 rounded-t-[2.25rem] border-t-4 border-brand-amber">
              <div class="flex flex-col sm:flex-row sm:items-center justify-between gap-4">
                <div>
                  <p class="text-xs uppercase tracking-widest text-brand-mint font-semibold mb-1">All-In-One Home Recovery</p>
                  <p class="font-serif text-xl sm:text-2xl font-bold">Physiotherapy, Nursing &amp; Equipment</p>
                </div>
                <button onclick="selectServiceAndScroll('Combined Care Package')" class="shrink-0 inline-flex items-center justify-center rounded-2xl bg-brand-green hover:bg-emerald-500 text-white font-semibold text-xs sm:text-sm px-4 py-3 transition cursor-pointer">
                  Request Care Plan &rarr;
                </button>
              </div>
            </div>
          </div>
        </div>
      </div>
    </div>
  </section>

  <!-- 3. Three Core Service Columns (Matching the Poster) -->
  <section id="services" class="py-20 bg-white">
    <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
      <!-- Section Header -->
      <div class="text-center max-w-3xl mx-auto mb-14 space-y-3">
        <span class="inline-block px-4 py-1.5 rounded-full bg-brand-mint text-brand-teal font-bold text-xs uppercase tracking-wider">Complete Home Healthcare</span>
        <h2 class="font-serif text-3xl sm:text-4xl font-bold text-brand-teal">Three Pillars of Care Under One Roof</h2>
        <p class="text-slate-600 text-base sm:text-lg">
          Whether you are recovering from surgery, managing a chronic condition, or setting up a safe home recovery space, our integrated team brings hospital-grade care to you.
        </p>
      </div>

      <!-- 3-Column Grid -->
      <div class="grid md:grid-cols-3 gap-8">
        <!-- Column 1: Physiotherapy at Home -->
        <div class="rounded-3xl bg-brand-mintLight/70 border border-brand-teal/15 p-7 sm:p-8 flex flex-col justify-between hover:shadow-xl hover:border-brand-teal/30 transition duration-300">
          <div>
            <div class="flex items-center gap-4 mb-6">
              <div class="w-14 h-14 rounded-2xl bg-brand-mint text-brand-teal flex items-center justify-center shrink-0">
                <!-- Physio SVG Icon -->
                <svg class="w-8 h-8" fill="none" stroke="currentColor" stroke-width="1.8" viewBox="0 0 24 24">
                  <path stroke-linecap="round" stroke-linejoin="round" d="M15.75 6a3.75 3.75 0 11-7.5 0 3.75 3.75 0 017.5 0zM4.501 20.118a7.5 7.5 0 0114.998 0A17.933 17.933 0 0112 21.75c-2.676 0-5.216-.584-7.499-1.632z"/>
                </svg>
              </div>
              <div>
                <h3 class="text-xl font-bold text-brand-teal leading-snug">Physiotherapy<br/>at Home</h3>
              </div>
            </div>

            <ul class="space-y-3.5 text-slate-700 text-sm sm:text-base">
              <li class="flex items-start gap-3">
                <span class="mt-1 w-5 h-5 rounded-full bg-brand-green/15 text-brand-green flex items-center justify-center shrink-0 text-xs font-bold">&#10003;</span>
                <span>Stroke &amp; Neuro Rehab</span>
              </li>
              <li class="flex items-start gap-3">
                <span class="mt-1 w-5 h-5 rounded-full bg-brand-green/15 text-brand-green flex items-center justify-center shrink-0 text-xs font-bold">&#10003;</span>
                <span>Post-Surgery Recovery</span>
              </li>
              <li class="flex items-start gap-3">
                <span class="mt-1 w-5 h-5 rounded-full bg-brand-green/15 text-brand-green flex items-center justify-center shrink-0 text-xs font-bold">&#10003;</span>
                <span>Back &amp; Joint Pain</span>
              </li>
              <li class="flex items-start gap-3">
                <span class="mt-1 w-5 h-5 rounded-full bg-brand-green/15 text-brand-green flex items-center justify-center shrink-0 text-xs font-bold">&#10003;</span>
                <span>Elderly Mobility &amp; Falls Prevention</span>
              </li>
              <li class="flex items-start gap-3">
                <span class="mt-1 w-5 h-5 rounded-full bg-brand-green/15 text-brand-green flex items-center justify-center shrink-0 text-xs font-bold">&#10003;</span>
                <span>Sports Injury Management</span>
              </li>
            </ul>
          </div>

          <div class="pt-8 mt-6 border-t border-brand-teal/10">
            <button onclick="selectServiceAndScroll('Physiotherapy at Home')" class="w-full py-3.5 px-4 rounded-2xl bg-white hover:bg-brand-teal text-brand-teal hover:text-white font-bold text-sm border border-brand-teal/20 transition cursor-pointer">
              Book Physio Session
            </button>
          </div>
        </div>

        <!-- Column 2: Nursing Care at Home -->
        <div class="rounded-3xl bg-brand-mintLight/70 border border-brand-teal/15 p-7 sm:p-8 flex flex-col justify-between hover:shadow-xl hover:border-brand-teal/30 transition duration-300">
          <div>
            <div class="flex items-center gap-4 mb-6">
              <div class="w-14 h-14 rounded-2xl bg-brand-mint text-brand-teal flex items-center justify-center shrink-0">
                <!-- Nursing Care SVG Icon -->
                <svg class="w-8 h-8" fill="none" stroke="currentColor" stroke-width="1.8" viewBox="0 0 24 24">
                  <path stroke-linecap="round" stroke-linejoin="round" d="M21 8.25c0-2.485-2.099-4.5-4.688-4.5-1.935 0-3.597 1.126-4.312 2.733-.715-1.607-2.377-2.733-4.313-2.733C5.1 3.75 3 5.765 3 8.25c0 7.22 9 12 9 12s9-4.78 9-12z"/>
                </svg>
              </div>
              <div>
                <h3 class="text-xl font-bold text-brand-teal leading-snug">Nursing Care<br/>at Home</h3>
              </div>
            </div>

            <ul class="space-y-3.5 text-slate-700 text-sm sm:text-base">
              <li class="flex items-start gap-3">
                <span class="mt-1 w-5 h-5 rounded-full bg-brand-green/15 text-brand-green flex items-center justify-center shrink-0 text-xs font-bold">&#10003;</span>
                <span>Wound Care &amp; Dressing</span>
              </li>
              <li class="flex items-start gap-3">
                <span class="mt-1 w-5 h-5 rounded-full bg-brand-green/15 text-brand-green flex items-center justify-center shrink-0 text-xs font-bold">&#10003;</span>
                <span>Medication Management</span>
              </li>
              <li class="flex items-start gap-3">
                <span class="mt-1 w-5 h-5 rounded-full bg-brand-green/15 text-brand-green flex items-center justify-center shrink-0 text-xs font-bold">&#10003;</span>
                <span>Injections &amp; IV Care</span>
              </li>
              <li class="flex items-start gap-3">
                <span class="mt-1 w-5 h-5 rounded-full bg-brand-green/15 text-brand-green flex items-center justify-center shrink-0 text-xs font-bold">&#10003;</span>
                <span>Chronic Illness Monitoring</span>
              </li>
              <li class="flex items-start gap-3">
                <span class="mt-1 w-5 h-5 rounded-full bg-brand-green/15 text-brand-green flex items-center justify-center shrink-0 text-xs font-bold">&#10003;</span>
                <span>Post-Natal &amp; Elderly Care</span>
              </li>
            </ul>
          </div>

          <div class="pt-8 mt-6 border-t border-brand-teal/10">
            <button onclick="selectServiceAndScroll('Nursing Care at Home')" class="w-full py-3.5 px-4 rounded-2xl bg-white hover:bg-brand-teal text-brand-teal hover:text-white font-bold text-sm border border-brand-teal/20 transition cursor-pointer">
              Schedule Home Nurse
            </button>
          </div>
        </div>

        <!-- Column 3: Medical Equipment at Home -->
        <div class="rounded-3xl bg-brand-mintLight/70 border border-brand-teal/15 p-7 sm:p-8 flex flex-col justify-between hover:shadow-xl hover:border-brand-teal/30 transition duration-300">
          <div>
            <div class="flex items-center gap-4 mb-6">
              <div class="w-14 h-14 rounded-2xl bg-brand-mint text-brand-teal flex items-center justify-center shrink-0">
                <!-- Medical Equipment SVG Icon -->
                <svg class="w-8 h-8" fill="none" stroke="currentColor" stroke-width="1.8" viewBox="0 0 24 24">
                  <path stroke-linecap="round" stroke-linejoin="round" d="M9.75 3.104v5.714a2.25 2.25 0 01-.659 1.591L5 14.5M9.75 3.104c-.251.023-.501.05-.75.082m.75-.082a24.301 24.301 0 014.5 0m0 0v5.714c0 .597.237 1.17.659 1.591L19.8 15.3M14.25 3.104c.251.023.501.05.75.082M19.8 15.3l-1.57.393A9.065 9.065 0 0112 15a9.065 9.065 0 00-6.23-.693L5 14.5m14.8.8l1.402 1.402c1.232 1.232.65 3.318-1.067 3.611A48.309 48.309 0 0112 21c-2.773 0-5.491-.235-8.135-.687-1.718-.293-2.3-2.379-1.067-3.61L5 14.5"/>
                </svg>
              </div>
              <div>
                <h3 class="text-xl font-bold text-brand-teal leading-snug">Medical Equipment<br/>at Home</h3>
              </div>
            </div>

            <ul class="space-y-3.5 text-slate-700 text-sm sm:text-base">
              <li class="flex items-start gap-3">
                <span class="mt-1 w-5 h-5 rounded-full bg-brand-green/15 text-brand-green flex items-center justify-center shrink-0 text-xs font-bold">&#10003;</span>
                <span>BP Monitors</span>
              </li>
              <li class="flex items-start gap-3">
                <span class="mt-1 w-5 h-5 rounded-full bg-brand-green/15 text-brand-green flex items-center justify-center shrink-0 text-xs font-bold">&#10003;</span>
                <span>Pulse Oximeters</span>
              </li>
              <li class="flex items-start gap-3">
                <span class="mt-1 w-5 h-5 rounded-full bg-brand-green/15 text-brand-green flex items-center justify-center shrink-0 text-xs font-bold">&#10003;</span>
                <span>Therapy Bands</span>
              </li>
              <li class="flex items-start gap-3">
                <span class="mt-1 w-5 h-5 rounded-full bg-brand-green/15 text-brand-green flex items-center justify-center shrink-0 text-xs font-bold">&#10003;</span>
                <span>Mobility Aids (Walkers, Canes)</span>
              </li>
              <li class="flex items-start gap-3">
                <span class="mt-1 w-5 h-5 rounded-full bg-brand-green/15 text-brand-green flex items-center justify-center shrink-0 text-xs font-bold">&#10003;</span>
                <span>Daily Living Supports</span>
              </li>
            </ul>
          </div>

          <div class="pt-8 mt-6 border-t border-brand-teal/10">
            <a href="#equipment" class="block text-center w-full py-3.5 px-4 rounded-2xl bg-white hover:bg-brand-teal text-brand-teal hover:text-white font-bold text-sm border border-brand-teal/20 transition">
              Browse &amp; Order Equipment
            </a>
          </div>
        </div>
      </div>
    </div>
  </section>

  <!-- Interactive Medical Equipment Catalog & Filter Section -->
  <section id="equipment" class="py-20 bg-brand-cream border-y border-brand-teal/10">
    <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
      <div class="flex flex-col md:flex-row md:items-end justify-between gap-6 mb-10">
        <div class="space-y-2 max-w-2xl">
          <span class="inline-block px-4 py-1.5 rounded-full bg-brand-amber/15 text-brand-amber font-bold text-xs uppercase tracking-wider">Purchase or Short-Term Rental</span>
          <h2 class="font-serif text-3xl sm:text-4xl font-bold text-brand-teal">Home Medical Equipment Supply</h2>
          <p class="text-slate-600 text-base">
            Delivered straight to your home with full setup and clinician guidance on proper daily use.
          </p>
        </div>

        <!-- Category Filter Pills -->
        <div class="flex flex-wrap gap-2" id="equipmentFilters">
          <button type="button" data-filter="all" class="filter-btn active px-4 py-2.5 rounded-full text-xs sm:text-sm font-bold bg-brand-teal text-white transition cursor-pointer">
            All Equipment
          </button>
          <button type="button" data-filter="monitoring" class="filter-btn px-4 py-2.5 rounded-full text-xs sm:text-sm font-bold bg-white text-brand-teal border border-brand-teal/20 hover:bg-brand-mint/50 transition cursor-pointer">
            Vitals &amp; Monitoring
          </button>
          <button type="button" data-filter="mobility" class="filter-btn px-4 py-2.5 rounded-full text-xs sm:text-sm font-bold bg-white text-brand-teal border border-brand-teal/20 hover:bg-brand-mint/50 transition cursor-pointer">
            Mobility &amp; Rehab
          </button>
          <button type="button" data-filter="daily" class="filter-btn px-4 py-2.5 rounded-full text-xs sm:text-sm font-bold bg-white text-brand-teal border border-brand-teal/20 hover:bg-brand-mint/50 transition cursor-pointer">
            Daily Living
          </button>
        </div>
      </div>

      <!-- Equipment Cards Grid -->
      <div id="equipmentGrid" class="grid sm:grid-cols-2 lg:grid-cols-3 gap-6">
        <!-- Item 1 -->
        <div data-category="monitoring" class="equipment-card rounded-3xl bg-white p-6 border border-slate-200/80 shadow-sm hover:shadow-md transition flex flex-col justify-between">
          <div>
            <div class="flex items-center justify-between mb-4">
              <span class="px-3 py-1 rounded-full bg-brand-mint text-brand-teal text-xs font-bold">Vitals &amp; Monitoring</span>
              <span class="text-xs font-semibold text-brand-green">Buy / Rent</span>
            </div>
            <h3 class="text-lg font-bold text-brand-teal mb-2">Digital BP Monitors</h3>
            <p class="text-sm text-slate-600 leading-relaxed mb-4">
              Clinically validated upper-arm blood pressure monitors with irregular heartbeat detection and memory tracking for hypertension management.
            </p>
          </div>
          <button onclick="inquireEquipment('Digital BP Monitor')" class="w-full py-3 rounded-xl bg-brand-mintLight hover:bg-brand-amber text-brand-teal hover:text-white font-bold text-sm transition cursor-pointer">
            Request Quote / Order &rarr;
          </button>
        </div>

        <!-- Item 2 -->
        <div data-category="monitoring" class="equipment-card rounded-3xl bg-white p-6 border border-slate-200/80 shadow-sm hover:shadow-md transition flex flex-col justify-between">
          <div>
            <div class="flex items-center justify-between mb-4">
              <span class="px-3 py-1 rounded-full bg-brand-mint text-brand-teal text-xs font-bold">Vitals &amp; Monitoring</span>
              <span class="text-xs font-semibold text-brand-green">In Stock</span>
            </div>
            <h3 class="text-lg font-bold text-brand-teal mb-2">Pulse Oximeters</h3>
            <p class="text-sm text-slate-600 leading-relaxed mb-4">
              Fast, accurate fingertip SpO2 oxygen saturation and pulse rate readings—essential for respiratory and post-discharge monitoring.
            </p>
          </div>
          <button onclick="inquireEquipment('Pulse Oximeter')" class="w-full py-3 rounded-xl bg-brand-mintLight hover:bg-brand-amber text-brand-teal hover:text-white font-bold text-sm transition cursor-pointer">
            Request Quote / Order &rarr;
          </button>
        </div>

        <!-- Item 3 -->
        <div data-category="mobility" class="equipment-card rounded-3xl bg-white p-6 border border-slate-200/80 shadow-sm hover:shadow-md transition flex flex-col justify-between">
          <div>
            <div class="flex items-center justify-between mb-4">
              <span class="px-3 py-1 rounded-full bg-brand-mint text-brand-teal text-xs font-bold">Mobility &amp; Rehab</span>
              <span class="text-xs font-semibold text-brand-green">Physio Approved</span>
            </div>
            <h3 class="text-lg font-bold text-brand-teal mb-2">Resistance Therapy Bands</h3>
            <p class="text-sm text-slate-600 leading-relaxed mb-4">
              Progressive resistance rehabilitation bands tailored for upper- and lower-body strength training, stroke recovery, and joint mobility.
            </p>
          </div>
          <button onclick="inquireEquipment('Resistance Therapy Bands')" class="w-full py-3 rounded-xl bg-brand-mintLight hover:bg-brand-amber text-brand-teal hover:text-white font-bold text-sm transition cursor-pointer">
            Request Quote / Order &rarr;
          </button>
        </div>

        <!-- Item 4 -->
        <div data-category="mobility" class="equipment-card rounded-3xl bg-white p-6 border border-slate-200/80 shadow-sm hover:shadow-md transition flex flex-col justify-between">
          <div>
            <div class="flex items-center justify-between mb-4">
              <span class="px-3 py-1 rounded-full bg-brand-mint text-brand-teal text-xs font-bold">Mobility &amp; Rehab</span>
              <span class="text-xs font-semibold text-brand-green">Buy / Rent</span>
            </div>
            <h3 class="text-lg font-bold text-brand-teal mb-2">Mobility Aids (Walkers &amp; Canes)</h3>
            <p class="text-sm text-slate-600 leading-relaxed mb-4">
              Lightweight foldable aluminum walking frames, quad canes, crutches, and ergonomic rollators fitted to the patient's exact height.
            </p>
          </div>
          <button onclick="inquireEquipment('Mobility Aids (Walkers / Canes)')" class="w-full py-3 rounded-xl bg-brand-mintLight hover:bg-brand-amber text-brand-teal hover:text-white font-bold text-sm transition cursor-pointer">
            Request Quote / Order &rarr;
          </button>
        </div>

        <!-- Item 5 -->
        <div data-category="daily" class="equipment-card rounded-3xl bg-white p-6 border border-slate-200/80 shadow-sm hover:shadow-md transition flex flex-col justify-between">
          <div>
            <div class="flex items-center justify-between mb-4">
              <span class="px-3 py-1 rounded-full bg-brand-mint text-brand-teal text-xs font-bold">Daily Living</span>
              <span class="text-xs font-semibold text-brand-green">Home Safety</span>
            </div>
            <h3 class="text-lg font-bold text-brand-teal mb-2">Daily Living Supports</h3>
            <p class="text-sm text-slate-600 leading-relaxed mb-4">
              Bedside commodes, shower chairs, orthopedic back cushions, and pressure-relief mattresses designed for dignified, comfortable home care.
            </p>
          </div>
          <button onclick="inquireEquipment('Daily Living Supports')" class="w-full py-3 rounded-xl bg-brand-mintLight hover:bg-brand-amber text-brand-teal hover:text-white font-bold text-sm transition cursor-pointer">
            Request Quote / Order &rarr;
          </button>
        </div>

        <!-- Item 6 -->
        <div data-category="daily" class="equipment-card rounded-3xl bg-brand-teal text-white p-6 shadow-md flex flex-col justify-between">
          <div>
            <div class="flex items-center justify-between mb-4">
              <span class="px-3 py-1 rounded-full bg-white/15 text-brand-mint text-xs font-bold">Custom Setup</span>
              <span class="text-xs font-semibold text-brand-amber">Nairobi Delivery</span>
            </div>
            <h3 class="text-lg font-bold text-white mb-2">Need a Custom Equipment List?</h3>
            <p class="text-sm text-brand-mint/90 leading-relaxed mb-4">
              Not sure which device fits your loved one's discharge plan? Our nurse or physiotherapist can recommend and deliver the exact kit.
            </p>
          </div>
          <button onclick="inquireEquipment('Custom Medical Equipment Bundle')" class="w-full py-3 rounded-xl bg-brand-amber hover:bg-brand-amberHover text-white font-bold text-sm transition cursor-pointer">
            Ask a Specialist &rarr;
          </button>
        </div>
      </div>
    </div>
  </section>

  <!-- 4. Trust & Why Choose Us Banner (4 Pillars in Soft Mint #DDF2EC) -->
  <section id="why-us" class="py-16 bg-white">
    <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
      <div class="rounded-[2.25rem] bg-brand-mint p-8 sm:p-12 border border-brand-teal/15 shadow-sm">
        <div class="text-center max-w-2xl mx-auto mb-10">
          <h2 class="font-serif text-2xl sm:text-3xl font-bold text-brand-teal">Why Families Trust Eclane Homecare</h2>
          <p class="text-brand-teal/80 text-sm sm:text-base mt-2">Dedicated clinical excellence combined with genuine warmth at every home visit.</p>
        </div>

        <div class="grid sm:grid-cols-2 lg:grid-cols-4 gap-6 lg:gap-8">
          <!-- Pillar 1 -->
          <div class="bg-white/75 backdrop-blur-sm rounded-2xl p-6 text-center flex flex-col items-center">
            <div class="w-12 h-12 rounded-2xl bg-brand-teal text-white flex items-center justify-center mb-4">
              <svg class="w-6 h-6" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" d="M9 12.75L11.25 15 15 9.75m-3-7.036A11.959 11.959 0 013.598 6 11.99 11.99 0 003 9.749c0 5.592 3.824 10.29 9 11.623 5.176-1.332 9-6.03 9-11.622 0-1.31-.21-2.571-.598-3.751h-.152c-3.196 0-6.1-1.248-8.25-3.285z"/></svg>
            </div>
            <h3 class="font-bold text-brand-teal text-base mb-1">Registered Professionals</h3>
            <p class="text-xs sm:text-sm text-slate-600">Vetted, licensed physiotherapists and nurses with clinical experience.</p>
          </div>

          <!-- Pillar 2 -->
          <div class="bg-white/75 backdrop-blur-sm rounded-2xl p-6 text-center flex flex-col items-center">
            <div class="w-12 h-12 rounded-2xl bg-brand-teal text-white flex items-center justify-center mb-4">
              <svg class="w-6 h-6" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" d="M9 12h3.75M9 15h3.75M9 18h3.75m3 .75H18a2.25 2.25 0 002.25-2.25V6.108c0-1.135-.845-2.098-1.976-2.192a48.424 48.424 0 00-1.123-.08m-5.801 0c-.065.21-.1.433-.1.664 0 .414.336.75.75.75h4.5a.75.75 0 00.75-.75 2.25 2.25 0 00-.1-.664m-5.8 0A2.251 2.251 0 0113.5 2.25H15c1.012 0 1.867.668 2.15 1.586m-5.8 0c-.376.023-.75.05-1.124.08C9.095 4.01 8.25 4.973 8.25 6.108V8.25m0 0H4.875c-.621 0-1.125.504-1.125 1.125v11.25c0 .621.504 1.125 1.125 1.125h9.75c.621 0 1.125-.504 1.125-1.125V9.375c0-.621-.504-1.125-1.125-1.125H8.25z"/></svg>
            </div>
            <h3 class="font-bold text-brand-teal text-base mb-1">Personalised Care Plans</h3>
            <p class="text-xs sm:text-sm text-slate-600">Tailored recovery milestones built around each patient's goals.</p>
          </div>

          <!-- Pillar 3 -->
          <div class="bg-white/75 backdrop-blur-sm rounded-2xl p-6 text-center flex flex-col items-center">
            <div class="w-12 h-12 rounded-2xl bg-brand-teal text-white flex items-center justify-center mb-4">
              <svg class="w-6 h-6" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" d="M18 18.72a9.094 9.094 0 003.741-.479 3 3 0 00-4.682-2.72m.94 3.198l.001.031c0 .225-.012.447-.037.666A11.944 11.944 0 0112 21c-2.17 0-4.207-.576-5.963-1.584A6.062 6.062 0 016 18.719m12 0a5.971 5.971 0 00-.941-3.197m0 0A5.995 5.995 0 0012 12.75a5.995 5.995 0 00-5.058 2.772m0 0a3 3 0 00-4.681 2.72 8.986 8.986 0 003.74.477m.94-3.197a5.971 5.971 0 00-.94 3.197M15 6.75a3 3 0 11-6 0 3 3 0 016 0zm6 3a2.25 2.25 0 11-4.5 0 2.25 2.25 0 014.5 0zm-13.5 0a2.25 2.25 0 11-4.5 0 2.25 2.25 0 014.5 0z"/></svg>
            </div>
            <h3 class="font-bold text-brand-teal text-base mb-1">Physio &amp; Nursing in One Team</h3>
            <p class="text-xs sm:text-sm text-slate-600">Coordinated care and equipment support without hospital wait times.</p>
          </div>

          <!-- Pillar 4 -->
          <div class="bg-white/75 backdrop-blur-sm rounded-2xl p-6 text-center flex flex-col items-center">
            <div class="w-12 h-12 rounded-2xl bg-brand-teal text-white flex items-center justify-center mb-4">
              <svg class="w-6 h-6" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" d="M2.25 12l8.954-8.955c.44-.439 1.152-.439 1.591 0L21.75 12M4.5 9.75v10.125c0 .621.504 1.125 1.125 1.125H9.75v-4.875c0-.621.504-1.125 1.125-1.125h2.25c.621 0 1.125.504 1.125 1.125V21h4.125c.621 0 1.125-.504 1.125-1.125V9.75M8.25 21h8.25"/></svg>
            </div>
            <h3 class="font-bold text-brand-teal text-base mb-1">Convenient &amp; Dignified Care</h3>
            <p class="text-xs sm:text-sm text-slate-600">Respectful, compassionate care delivered where patients feel safest.</p>
          </div>
        </div>
      </div>
    </div>
  </section>

  <!-- 5. Interactive Home Visit & Equipment Inquiry Form -->
  <section id="booking" class="py-20 bg-brand-cream">
    <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
      <div class="grid lg:grid-cols-12 gap-10 items-start">
        <!-- Left Info & Instant Direct Contact -->
        <div class="lg:col-span-5 space-y-6">
          <span class="inline-block px-4 py-1.5 rounded-full bg-brand-mint text-brand-teal font-bold text-xs uppercase tracking-wider">Fast Response</span>
          <h2 class="font-serif text-3xl sm:text-4xl font-bold text-brand-teal leading-tight">
            Book a Home Visit or Request Equipment
          </h2>
          <p class="text-slate-600 text-base leading-relaxed">
            Fill out the quick form and our care coordinator will confirm your home visit or equipment delivery across Nairobi and surrounding areas.
          </p>

          <!-- Direct Action Cards -->
          <div class="space-y-4 pt-2">
            <a href="https://wa.me/254746891427?text=Hello%20Eclane%20Homecare%2C%20I%20would%20like%20to%20inquire%20about%20home%20care%20%2F%20medical%20equipment." target="_blank" rel="noopener noreferrer" class="flex items-center gap-4 p-4 rounded-2xl bg-white border border-brand-green/30 hover:border-brand-green shadow-sm transition group">
              <div class="w-12 h-12 rounded-xl bg-brand-green text-white flex items-center justify-center shrink-0 group-hover:scale-105 transition-transform">
                <svg class="w-6 h-6" fill="currentColor" viewBox="0 0 24 24"><path d="M12.031 6.172c-3.181 0-5.767 2.586-5.768 5.766-.001 1.298.38 2.27 1.019 3.287l-.582 2.128 2.182-.573c.978.58 1.911.928 3.145.929 3.178 0 5.767-2.587 5.768-5.766.001-3.187-2.575-5.77-5.764-5.771zm3.392 8.244c-.144.405-.837.774-1.17.824-.299.045-.677.063-1.092-.069-.252-.08-.575-.187-.988-.365-1.739-.751-2.874-2.502-2.961-2.617-.087-.116-.708-.94-.708-1.793s.448-1.273.607-1.446c.159-.173.346-.217.462-.217l.332.006c.106.005.249-.04.39.298.144.347.491 1.2.534 1.287.043.087.072.188.014.304-.058.116-.087.188-.173.289l-.26.304c-.087.086-.177.18-.076.354.101.174.449.741.964 1.201.662.591 1.221.774 1.394.86s.274.072.376-.043c.101-.116.433-.506.549-.68.116-.173.231-.145.39-.087s1.011.477 1.184.564.289.13.332.202c.045.072.045.419-.1.824z"/></svg>
              </div>
              <div>
                <span class="block font-bold text-brand-teal text-sm sm:text-base">Chat on WhatsApp</span>
                <span class="block text-xs sm:text-sm text-slate-600">+254 746 891 427 • Instant care coordination</span>
              </div>
            </a>

            <a href="tel:+254746891427" class="flex items-center gap-4 p-4 rounded-2xl bg-white border border-brand-teal/15 hover:border-brand-teal/40 shadow-sm transition group">
              <div class="w-12 h-12 rounded-xl bg-brand-mint text-brand-teal flex items-center justify-center shrink-0 group-hover:scale-105 transition-transform">
                <svg class="w-6 h-6" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" d="M2.25 6.75c0 8.284 6.716 15 15 15h2.25a2.25 2.25 0 002.25-2.25v-1.372c0-.516-.351-.966-.852-1.091l-4.423-1.106c-.44-.11-.902.055-1.173.417l-.97 1.293c-.282.376-.769.542-1.21.38a12.035 12.035 0 01-7.143-7.143c-.162-.441.004-.928.38-1.21l1.293-.97c.363-.271.527-.734.417-1.173L6.963 3.102a1.125 1.125 0 00-1.091-.852H4.5A2.25 2.25 0 002.25 4.5v2.25z"/></svg>
              </div>
              <div>
                <span class="block font-bold text-brand-teal text-sm sm:text-base">Call Our Care Desk</span>
                <span class="block text-xs sm:text-sm text-slate-600">+254 746 891 427 • Mon – Sun</span>
              </div>
            </a>
          </div>
        </div>

        <!-- Right Interactive Form Card -->
        <div class="lg:col-span-7">
          <div class="rounded-3xl bg-white p-6 sm:p-10 shadow-xl border border-brand-teal/10">
            <!-- Form View -->
            <form id="bookingForm" class="space-y-5" novalidate>
              <div>
                <label for="serviceType" class="block text-sm font-bold text-brand-teal mb-1.5">Select Service Needed *</label>
                <select id="serviceType" name="serviceType" required class="w-full rounded-2xl border border-slate-300 bg-brand-cream/50 px-4 py-3.5 text-sm sm:text-base text-slate-800 focus:border-brand-teal focus:ring-2 focus:ring-brand-teal/20 outline-none transition">
                  <option value="Physiotherapy at Home">Physiotherapy at Home</option>
                  <option value="Nursing Care at Home">Nursing Care at Home</option>
                  <option value="Medical Equipment Supply">Medical Equipment Supply</option>
                  <option value="Combined Care Package">Combined Care Package (Physio + Nursing + Equipment)</option>
                </select>
              </div>

              <div class="grid sm:grid-cols-2 gap-5">
                <div>
                  <label for="fullName" class="block text-sm font-bold text-brand-teal mb-1.5">Your Full Name *</label>
                  <input type="text" id="fullName" name="fullName" required placeholder="e.g. Grace Wanjiku" class="w-full rounded-2xl border border-slate-300 bg-brand-cream/50 px-4 py-3.5 text-sm sm:text-base text-slate-800 focus:border-brand-teal focus:ring-2 focus:ring-brand-teal/20 outline-none transition" />
                </div>

                <div>
                  <label for="phoneNumber" class="block text-sm font-bold text-brand-teal mb-1.5">Phone / WhatsApp Number *</label>
                  <input type="tel" id="phoneNumber" name="phoneNumber" required placeholder="e.g. 0712 345 678" class="w-full rounded-2xl border border-slate-300 bg-brand-cream/50 px-4 py-3.5 text-sm sm:text-base text-slate-800 focus:border-brand-teal focus:ring-2 focus:ring-brand-teal/20 outline-none transition" />
                </div>
              </div>

              <div class="grid sm:grid-cols-2 gap-5">
                <div>
                  <label for="location" class="block text-sm font-bold text-brand-teal mb-1.5">Nairobi Neighborhood / Area *</label>
                  <input type="text" id="location" name="location" required placeholder="e.g. Kilimani, Karen, Westlands, Ruaka..." class="w-full rounded-2xl border border-slate-300 bg-brand-cream/50 px-4 py-3.5 text-sm sm:text-base text-slate-800 focus:border-brand-teal focus:ring-2 focus:ring-brand-teal/20 outline-none transition" />
                </div>

                <div>
                  <label for="preferredDate" class="block text-sm font-bold text-brand-teal mb-1.5">Preferred Date</label>
                  <input type="date" id="preferredDate" name="preferredDate" class="w-full rounded-2xl border border-slate-300 bg-brand-cream/50 px-4 py-3.5 text-sm sm:text-base text-slate-800 focus:border-brand-teal focus:ring-2 focus:ring-brand-teal/20 outline-none transition" />
                </div>
              </div>

              <div>
                <label for="notes" class="block text-sm font-bold text-brand-teal mb-1.5">Care Notes or Equipment Needed</label>
                <textarea id="notes" name="notes" rows="3" placeholder="Tell us briefly about the patient's condition, preferred time, or specific medical equipment needed..." class="w-full rounded-2xl border border-slate-300 bg-brand-cream/50 px-4 py-3 text-sm sm:text-base text-slate-800 focus:border-brand-teal focus:ring-2 focus:ring-brand-teal/20 outline-none transition"></textarea>
              </div>

              <!-- Inline Validation Message Box (No alert()) -->
              <div id="formErrorBox" class="hidden rounded-2xl bg-red-50 border border-red-200 text-red-700 px-4 py-3 text-sm font-medium">
                Please fill in your name, phone number, and location so we can reach you.
              </div>

              <button type="submit" class="w-full rounded-full bg-brand-amber hover:bg-brand-amberHover text-white font-bold text-base py-4 px-8 shadow-lg shadow-brand-amber/25 transition transform active:scale-[0.99] cursor-pointer">
                Book a Home Visit Today &rarr;
              </button>
            </form>

            <!-- Instant Confirmation Feedback Panel -->
            <div id="confirmationPanel" class="hidden text-center py-6 space-y-5">
              <div class="w-16 h-16 rounded-full bg-brand-mint text-brand-green flex items-center justify-center mx-auto">
                <svg class="w-9 h-9" fill="none" stroke="currentColor" stroke-width="2.5" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" d="M4.5 12.75l6 6 9-13.5"/></svg>
              </div>
              <div class="space-y-2">
                <h3 class="font-serif text-2xl sm:text-3xl font-bold text-brand-teal">Booking Request Ready!</h3>
                <p id="confirmationSummary" class="text-sm sm:text-base text-slate-600 max-w-md mx-auto"></p>
              </div>

              <div class="flex flex-col sm:flex-row items-center justify-center gap-3 pt-2">
                <a id="whatsappConfirmLink" href="#" target="_blank" rel="noopener noreferrer" class="w-full sm:w-auto inline-flex items-center justify-center gap-2 rounded-full bg-brand-green hover:bg-emerald-600 text-white font-bold text-sm px-6 py-3.5 shadow-md transition">
                  Send Directly via WhatsApp
                </a>
                <a href="tel:+254746891427" class="w-full sm:w-auto inline-flex items-center justify-center gap-2 rounded-full bg-brand-teal hover:bg-brand-tealDark text-white font-bold text-sm px-6 py-3.5 transition">
                  Call +254 746 891 427
                </a>
              </div>

              <div class="pt-3">
                <button id="resetFormBtn" type="button" class="text-xs font-semibold text-brand-teal underline hover:text-brand-amber cursor-pointer">
                  Submit another request
                </button>
              </div>
            </div>
          </div>
        </div>
      </div>
    </div>
  </section>

  <!-- 6. Footer -->
  <footer id="contact" class="bg-brand-teal text-white pt-16 pb-10">
    <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
      <div class="grid md:grid-cols-12 gap-10 pb-12 border-b border-white/15">
        <!-- Brand Column -->
        <div class="md:col-span-5 space-y-4">
          <div class="flex items-center gap-3">
            <div class="w-11 h-11 rounded-2xl bg-brand-green flex items-center justify-center">
              <svg class="w-7 h-7 text-white" viewBox="0 0 40 40" fill="none" xmlns="http://www.w3.org/2000/svg" aria-hidden="true">
                <path d="M25.8 23.8C24.5 26.2 22.1 27.6 19.2 27.6C15.1 27.6 12.2 24.7 12.2 20.5C12.2 16.2 15.2 13.2 19.4 13.2C23.5 13.2 26.3 16.1 26.3 20.2V21.4H15.6C16.0 23.5 17.4 24.7 19.4 24.7C21.1 24.7 22.3 24.0 23.1 22.6L25.8 23.8ZM15.7 18.8H22.8C22.5 17.0 21.2 15.9 19.3 15.9C17.4 15.9 16.1 17.0 15.7 18.8Z" fill="white"/>
                <path d="M26.5 11.8C26.5 8.8 28.9 6.6 32.0 6.8C32.2 9.9 30.0 12.3 27.0 12.3C26.7 12.3 26.5 12.1 26.5 11.8Z" fill="#DDF2EC"/>
              </svg>
            </div>
            <div>
              <span class="block text-xl font-bold tracking-tight text-white">Eclane</span>
              <span class="block text-xs font-semibold uppercase tracking-widest text-brand-mint">Homecare</span>
            </div>
          </div>
          <p class="text-sm text-brand-mint/90 max-w-sm leading-relaxed">
            Professional care, in the comfort of your home. Bringing licensed physiotherapy, compassionate nursing care, and quality medical equipment to families across Nairobi.
          </p>
          <p class="text-xs font-bold tracking-[0.2em] uppercase text-brand-amber pt-2">
            CARE TODAY. BRIGHTER TOMORROWS.
          </p>
        </div>

        <!-- Quick Links -->
        <div class="md:col-span-3 space-y-3">
          <h4 class="text-sm font-bold uppercase tracking-wider text-brand-mint">Services</h4>
          <ul class="space-y-2.5 text-sm text-white/85">
            <li><a href="#services" class="hover:text-brand-amber transition">Physiotherapy at Home</a></li>
            <li><a href="#services" class="hover:text-brand-amber transition">Nursing Care at Home</a></li>
            <li><a href="#equipment" class="hover:text-brand-amber transition">Medical Equipment Supply</a></li>
            <li><a href="#booking" class="hover:text-brand-amber transition">Book a Home Visit</a></li>
          </ul>
        </div>

        <!-- Contact Details -->
        <div class="md:col-span-4 space-y-3.5">
          <h4 class="text-sm font-bold uppercase tracking-wider text-brand-mint">Get in Touch</h4>
          <ul class="space-y-3 text-sm text-white/90">
            <li class="flex items-center gap-3">
              <svg class="w-4 h-4 text-brand-amber shrink-0" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" d="M2.25 6.75c0 8.284 6.716 15 15 15h2.25a2.25 2.25 0 002.25-2.25v-1.372c0-.516-.351-.966-.852-1.091l-4.423-1.106c-.44-.11-.902.055-1.173.417l-.97 1.293c-.282.376-.769.542-1.21.38a12.035 12.035 0 01-7.143-7.143c-.162-.441.004-.928.38-1.21l1.293-.97c.363-.271.527-.734.417-1.173L6.963 3.102a1.125 1.125 0 00-1.091-.852H4.5A2.25 2.25 0 002.25 4.5v2.25z"/></svg>
              <a href="tel:+254746891427" class="hover:underline font-medium">+254 746 891 427</a>
            </li>
            <li class="flex items-center gap-3">
              <svg class="w-4 h-4 text-brand-amber shrink-0" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" d="M21.75 6.75v10.5a2.25 2.25 0 01-2.25 2.25h-15a2.25 2.25 0 01-2.25-2.25V6.75m19.5 0A2.25 2.25 0 0019.5 4.5h-15a2.25 2.25 0 00-2.25 2.25m19.5 0v.243a2.25 2.25 0 01-1.07 1.916l-7.5 4.615a2.25 2.25 0 01-2.36 0L3.32 8.91a2.25 2.25 0 01-1.07-1.916V6.75"/></svg>
              <a href="mailto:eclane.org@gmail.com" class="hover:underline">eclane.org@gmail.com</a>
            </li>
            <li class="flex items-center gap-3">
              <svg class="w-4 h-4 text-brand-amber shrink-0" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" d="M15 10.5a3 3 0 11-6 0 3 3 0 016 0z"/><path stroke-linecap="round" stroke-linejoin="round" d="M19.5 10.5c0 7.142-7.5 11.25-7.5 11.25S4.5 17.642 4.5 10.5a7.5 7.5 0 1115 0z"/></svg>
              <span>Serving Nairobi and surrounding areas</span>
            </li>
            <li class="flex items-center gap-3 pt-1">
              <span class="inline-flex items-center gap-2 px-3.5 py-1.5 rounded-full bg-white/10 text-xs font-semibold">
                Instagram &amp; Facebook: @eclanehomecare
              </span>
            </li>
          </ul>
        </div>
      </div>

      <div class="pt-8 flex flex-col sm:flex-row items-center justify-between gap-4 text-xs text-brand-mint/75">
        <p>&copy; <span id="currentYear"></span> Eclane Homecare. All rights reserved.</p>
        <p>Nairobi, Kenya • Home Physiotherapy, Nursing &amp; Medical Equipment</p>
      </div>
    </div>
  </footer>

  <!-- Interactive Behavior Script -->
  <script>
    // Set current year in footer
    document.getElementById('currentYear').textContent = new Date().getFullYear();

    // Set minimum date on date picker to today
    const preferredDateInput = document.getElementById('preferredDate');
    if (preferredDateInput) {
      const today = new Date().toISOString().split('T')[0];
      preferredDateInput.setAttribute('min', today);
    }

    // Mobile navigation drawer toggle
    const mobileMenuBtn = document.getElementById('mobileMenuBtn');
    const mobileMenu = document.getElementById('mobileMenu');
    const menuIconOpen = document.getElementById('menuIconOpen');
    const menuIconClose = document.getElementById('menuIconClose');

    mobileMenuBtn.addEventListener('click', () => {
      const isHidden = mobileMenu.classList.toggle('hidden');
      menuIconOpen.classList.toggle('hidden', !isHidden);
      menuIconClose.classList.toggle('hidden', isHidden);
    });

    document.querySelectorAll('.mobile-nav-link').forEach(link => {
      link.addEventListener('click', () => {
        mobileMenu.classList.add('hidden');
        menuIconOpen.classList.remove('hidden');
        menuIconClose.classList.add('hidden');
      });
    });

    // Helper: Select a service in the booking form and scroll smoothly
    function selectServiceAndScroll(serviceName) {
      const serviceSelect = document.getElementById('serviceType');
      const bookingSection = document.getElementById('booking');
      if (serviceSelect) {
        serviceSelect.value = serviceName;
      }
      resetBookingView();
      bookingSection.scrollIntoView({ behavior: 'smooth' });
    }

    // Helper: Pre-fill equipment inquiry in the booking form and scroll
    function inquireEquipment(equipmentName) {
      const serviceSelect = document.getElementById('serviceType');
      const notesField = document.getElementById('notes');
      const bookingSection = document.getElementById('booking');

      if (serviceSelect) {
        serviceSelect.value = 'Medical Equipment Supply';
      }
      if (notesField) {
        notesField.value = `Interested in: ${equipmentName}. Please share availability, pricing (purchase/rental), and delivery details.`;
      }
      resetBookingView();
      bookingSection.scrollIntoView({ behavior: 'smooth' });
    }

    // Equipment Category Filtering
    const filterButtons = document.querySelectorAll('.filter-btn');
    const equipmentCards = document.querySelectorAll('.equipment-card');

    filterButtons.forEach(btn => {
      btn.addEventListener('click', () => {
        const selected = btn.getAttribute('data-filter');

        // Update active button styling
        filterButtons.forEach(b => {
          b.classList.remove('bg-brand-teal', 'text-white');
          b.classList.add('bg-white', 'text-brand-teal', 'border', 'border-brand-teal/20');
        });
        btn.classList.remove('bg-white', 'text-brand-teal', 'border', 'border-brand-teal/20');
        btn.classList.add('bg-brand-teal', 'text-white');

        // Filter cards
        equipmentCards.forEach(card => {
          const category = card.getAttribute('data-category');
          if (selected === 'all' || category === selected) {
            card.classList.remove('hidden');
          } else {
            card.classList.add('hidden');
          }
        });
      });
    });

    // Interactive Booking Form Submission & Instant Confirmation
    const bookingForm = document.getElementById('bookingForm');
    const formErrorBox = document.getElementById('formErrorBox');
    const confirmationPanel = document.getElementById('confirmationPanel');
    const confirmationSummary = document.getElementById('confirmationSummary');
    const whatsappConfirmLink = document.getElementById('whatsappConfirmLink');
    const resetFormBtn = document.getElementById('resetFormBtn');

    function resetBookingView() {
      formErrorBox.classList.add('hidden');
      confirmationPanel.classList.add('hidden');
      bookingForm.classList.remove('hidden');
    }

    bookingForm.addEventListener('submit', (e) => {
      e.preventDefault();

      const service = document.getElementById('serviceType').value.trim();
      const name = document.getElementById('fullName').value.trim();
      const phone = document.getElementById('phoneNumber').value.trim();
      const location = document.getElementById('location').value.trim();
      const date = document.getElementById('preferredDate').value.trim();
      const notes = document.getElementById('notes').value.trim();

      if (!name || !phone || !location) {
        formErrorBox.classList.remove('hidden');
        return;
      }

      formErrorBox.classList.add('hidden');

      const formattedDate = date ? ` on ${date}` : '';
      confirmationSummary.textContent = `Thank you, ${name}. Your inquiry for ${service} in ${location}${formattedDate} is prepared. Tap below to send directly to our Nairobi care coordinator on WhatsApp or call us immediately.`;

      const whatsappMessage = [
        `Hello Eclane Homecare,`,
        `Name: ${name}`,
        `Phone: ${phone}`,
        `Service: ${service}`,
        `Location: ${location}`,
        date ? `Preferred Date: ${date}` : null,
        notes ? `Notes: ${notes}` : null
      ].filter(Boolean).join('\n');

      whatsappConfirmLink.href = `https://wa.me/254746891427?text=${encodeURIComponent(whatsappMessage)}`;

      bookingForm.classList.add('hidden');
      confirmationPanel.classList.remove('hidden');
    });

    resetFormBtn.addEventListener('click', () => {
      bookingForm.reset();
      resetBookingView();
    });
  </script>
</body>
</html>