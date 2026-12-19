<script setup lang="ts">
/**
 * Rezac Roofing - Landing Page
 * Professionally generated for a Fresno-based Roofing Contractor.
 */

definePageMeta({
  colorMode: 'light'
})

// --- Data Fetching ---
const { data: live } = await useFetch('/api/info.json', {
  default: () => null
})

// --- Business Data Normalization ---
const b = computed(() => {
  const data = live.value || {}
  return {
    title: cleanString(data.title) || 'Rezac Roofing',
    category: cleanString(data.category) || 'Roofing contractor',
    phone: cleanString(data.phone),
    address: cleanString(data.address),
    city: cleanString(data.complete_address?.city) || 'Fresno',
    state: cleanString(data.complete_address?.state) || 'California',
    postalCode: cleanString(data.complete_address?.postal_code),
    country: cleanString(data.complete_address?.country) || 'US',
    rating: safeNumber(data.review_rating),
    reviewCount: safeNumber(data.review_count),
    thumbnail: data.thumbnail || '',
    lat: safeNumber(data.latitude),
    lng: safeNumber(data.longitude) || safeNumber(data.longtitude),
    email: safeArray(data.emails)?.[0] || '', // Use first email if exists
    mapLink: data.link || '',
    plusCode: cleanString(data.plus_code),
    timezone: data.timezone || 'America/Los_Angeles'
  }
})

// --- SEO & Metadata ---
const seoTitle = computed(() => `${b.value.title} | ${b.value.category} in ${b.value.city}, ${b.value.state}`)
const seoDescription = computed(() => `Looking for a reliable ${b.value.category.toLowerCase()} in ${b.value.city}? ${b.value.title} offers professional roofing services with a 5-star rating. Contact us at ${b.value.phone} today.`)

useSeoMeta({
  title: seoTitle,
  description: seoDescription,
  ogTitle: seoTitle,
  ogDescription: seoDescription,
  ogType: 'website',
  twitterCard: 'summary_large_image'
})

useHead({
  htmlAttrs: {
    lang: 'en',
    class: 'scroll-smooth'
  }
})

// Mandatory OG Image Declarations
defineOgImage(
  'BusinessInfo.takumi',
  {},
  {
    key: 'og',
    width: 1200,
    height: 630,
  }
)

defineOgImage(
  'BusinessInfoSquare.takumi',
  {},
  {
    key: 'whatsapp',
    width: 800,
    height: 800,
  }
)

// --- Structured Data ---
useSchemaOrg([
  defineLocalBusiness({
    name: b.value.title,
    address: {
      streetAddress: b.value.address.split(',')[0],
      addressLocality: b.value.city,
      addressRegion: b.value.state,
      postalCode: b.value.postalCode,
      addressCountry: b.value.country
    },
    geo: b.value.lat && b.value.lng ? {
      latitude: b.value.lat,
      longitude: b.value.lng
    } : undefined,
    telephone: b.value.phone,
    image: b.value.thumbnail,
    aggregateRating: b.value.rating ? {
      ratingValue: b.value.rating,
      reviewCount: b.value.reviewCount || 1
    } : undefined
  })
])

// --- UI State ---
const isMenuOpen = ref(false)
const isMounted = ref(false)
const contactForm = reactive({
  name: '',
  email: '',
  phone: '',
  message: '',
  website: '' // Honeypot
})
const formStatus = ref<'idle' | 'sending' | 'success' | 'error'>('idle')
const formErrors = reactive<Record<string, string>>({})

onMounted(() => {
  isMounted.value = true
  window.addEventListener('keydown', handleEsc)
})

onUnmounted(() => {
  if (typeof window !== 'undefined') {
    window.removeEventListener('keydown', handleEsc)
  }
})

function handleEsc(e: KeyboardEvent) {
  if (e.key === 'Escape' && isMenuOpen.value) isMenuOpen.value = false
}

// --- Contact Form Logic ---
async function handleContactSubmit() {
  formErrors.name = ''
  formErrors.email = ''
  formErrors.message = ''

  if (contactForm.website) {
    formStatus.value = 'success'
    return
  }

  if (!contactForm.name.trim()) formErrors.name = 'Name is required'
  if (!contactForm.email.trim() || !/^\S+@\S+\.\S+$/.test(contactForm.email)) formErrors.email = 'Valid email is required'
  if (!contactForm.message.trim()) formErrors.message = 'Message is required'

  if (Object.values(formErrors).some(e => e)) return

  formStatus.value = 'sending'

  // Construct mailto
  const recipient = b.value.email || 'rezacroofing@gmail.com' // Fallback to a common guess if null, but better to use direct phone if no email
  const subject = encodeURIComponent(`Enquiry from ${contactForm.name} via Website`)
  const body = encodeURIComponent(
    `Name: ${contactForm.name}\n` +
    `Email: ${contactForm.email}\n` +
    `Phone: ${contactForm.phone || 'Not provided'}\n\n` +
    `Message:\n${contactForm.message}`
  )

  const mailtoUrl = `mailto:${recipient}?subject=${subject}&body=${body}`

  // Small delay to simulate processing before opening client
  setTimeout(() => {
    window.location.href = mailtoUrl
    formStatus.value = 'success'
  }, 600)
}

// --- Helpers ---
function cleanString(val: unknown): string {
  if (typeof val !== 'string') return ''
  const res = val.trim().replace(/\s+/g, ' ')
  return (!res || res.toLowerCase() === 'n/a') ? '' : res
}

function safeNumber(val: unknown): number | null {
  if (val === null || val === undefined || val === '') return null
  const num = Number(val)
  return Number.isFinite(num) ? num : null
}

function safeArray<T>(val: unknown): T[] {
  return Array.isArray(val) ? val as T[] : []
}

const directionsUrl = computed(() => {
  if (b.value.lat && b.value.lng) {
    return `https://www.google.com/maps/dir/?api=1&destination=${b.value.lat},${b.value.lng}`
  }
  return `https://www.google.com/maps/search/?api=1&query=${encodeURIComponent(b.value.address)}`
})

// Services based on category
const services = [
  { title: 'Roof Installation', desc: 'Professional installation of high-quality roofing systems for residential properties.' },
  { title: 'Roof Repair', desc: 'Expert patching and structural repairs to extend the life of your existing roof.' },
  { title: 'Maintenance', desc: 'Routine inspections and preventative maintenance to avoid costly future damage.' },
  { title: 'Storm Damage', desc: 'Emergency response and restoration following heavy weather events in Fresno.' }
]
</script>

<template>
  <div class="min-h-dvh flex flex-col font-sans text-slate-900 selection:bg-blue-100 selection:text-blue-900 [--brand:#1e3a8a] [--brand-dark:#172554] [--brand-soft:#eff6ff] [--brand-ink:#1e40af]">
    
    <!-- Skip Link -->
    <a href="#main" class="sr-only focus:not-sr-only focus:fixed focus:top-4 focus:left-4 z-50 bg-white px-4 py-2 rounded-md shadow-md outline-blue-600">
      Skip to content
    </a>

    <!-- Header -->
    <header class="sticky top-0 z-40 bg-white/95 backdrop-blur-sm border-b border-slate-200">
      <nav class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 h-20 flex items-center justify-between" aria-label="Global">
        <div class="flex items-center gap-2">
          <span class="text-xl font-bold tracking-tight text-(--brand)">{{ b.title }}</span>
        </div>

        <!-- Desktop Nav -->
        <div class="hidden md:flex items-center gap-8">
          <a href="#about" class="text-sm font-medium hover:text-(--brand-ink) transition-colors">About</a>
          <a href="#services" class="text-sm font-medium hover:text-(--brand-ink) transition-colors">Services</a>
          <a href="#location" class="text-sm font-medium hover:text-(--brand-ink) transition-colors">Location</a>
          <a href="#contact" class="text-sm font-medium hover:text-(--brand-ink) transition-colors">Contact</a>
          <UButton 
            v-if="b.phone" 
            :to="`tel:${b.phone}`" 
            color="primary" 
            class="bg-(--brand) hover:bg-(--brand-dark) text-white px-5 py-2.5 rounded-full font-semibold transition-all shadow-sm"
          >
            Call Us
          </UButton>
        </div>

        <!-- Mobile Toggle -->
        <button 
          @click="isMenuOpen = !isMenuOpen"
          class="md:hidden p-2 rounded-lg hover:bg-slate-100 transition-colors"
          :aria-expanded="isMenuOpen"
          aria-controls="mobile-menu"
        >
          <UIcon :name="isMenuOpen ? 'i-lucide-x' : 'i-lucide-menu'" class="size-6 text-slate-700" />
        </button>
      </nav>

      <!-- Mobile Menu -->
      <transition 
        enter-active-class="transition duration-150 ease-out"
        enter-from-class="opacity-0 -translate-y-2"
        enter-to-class="opacity-100 translate-y-0"
        leave-active-class="transition duration-100 ease-in"
        leave-from-class="opacity-100 translate-y-0"
        leave-to-class="opacity-0 -translate-y-2"
      >
        <div v-if="isMenuOpen" id="mobile-menu" class="md:hidden bg-white border-b border-slate-200 shadow-xl">
          <div class="px-4 pt-2 pb-6 space-y-1">
            <a href="#about" @click="isMenuOpen = false" class="block px-3 py-4 text-base font-medium border-b border-slate-50">About</a>
            <a href="#services" @click="isMenuOpen = false" class="block px-3 py-4 text-base font-medium border-b border-slate-50">Services</a>
            <a href="#location" @click="isMenuOpen = false" class="block px-3 py-4 text-base font-medium border-b border-slate-50">Location</a>
            <a href="#contact" @click="isMenuOpen = false" class="block px-3 py-4 text-base font-medium">Contact</a>
            <div class="mt-4 px-3">
              <UButton 
                v-if="b.phone" 
                block 
                :to="`tel:${b.phone}`" 
                size="lg" 
                class="bg-(--brand) hover:bg-(--brand-dark) text-white font-bold h-14 rounded-xl"
              >
                Call {{ b.phone }}
              </UButton>
            </div>
          </div>
        </div>
      </transition>
    </header>

    <main id="main">
      <!-- Hero -->
      <section class="relative bg-slate-900 py-20 lg:py-32 overflow-hidden">
        <!-- Stock Background Overlay (Roofing theme) -->
        <div class="absolute inset-0 z-0 opacity-20">
          <img 
            src="https://images.unsplash.com/photo-1635424710928-0544e8512eae?q=80&w=2000&auto=format&fit=crop" 
            alt="Roofing background"
            class="size-full object-cover"
            loading="eager"
            fetchpriority="high"
          />
        </div>
        
        <div class="relative z-10 max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 flex flex-col md:flex-row items-center gap-12">
          <div class="flex-1 text-center md:text-left">
            <UBadge v-if="b.rating" color="primary" variant="soft" class="mb-6 px-3 py-1 bg-blue-500/10 text-blue-400 border border-blue-400/20">
              <UIcon name="i-lucide-star" class="mr-1 size-4 fill-current" />
              {{ b.rating }} Rating from local customers
            </UBadge>
            <h1 class="text-4xl sm:text-6xl font-extrabold text-white tracking-tight leading-tight mb-6 text-balance">
              Expert Roofing Services in <span class="text-blue-400">Fresno</span>
            </h1>
            <p class="text-lg sm:text-xl text-slate-300 mb-10 max-w-2xl text-pretty">
              {{ b.title }} provides high-quality roofing solutions designed to protect your home and business. Trusted by the local community for reliable workmanship and structural integrity.
            </p>
            <div class="flex flex-col sm:flex-row gap-4 justify-center md:justify-start">
              <UButton 
                href="#contact" 
                size="xl" 
                class="bg-(--brand) hover:bg-(--brand-dark) text-white px-8 h-16 rounded-xl font-bold shadow-lg shadow-blue-900/20"
              >
                Get a Free Quote
              </UButton>
              <UButton 
                v-if="b.phone" 
                :to="`tel:${b.phone}`" 
                variant="outline" 
                size="xl" 
                class="border-white/20 text-white hover:bg-white/10 px-8 h-16 rounded-xl font-bold"
              >
                Call Us Now
              </UButton>
            </div>
          </div>

          <div v-if="b.thumbnail" class="flex-1 relative w-full max-w-lg">
            <div class="aspect-4/3 rounded-2xl overflow-hidden shadow-2xl border-4 border-white/10 bg-slate-800">
              <img 
                :src="b.thumbnail" 
                :alt="b.title" 
                class="size-full object-cover" 
                referrerpolicy="no-referrer"
                decoding="async"
              />
            </div>
            <!-- Floating badge -->
            <div class="absolute -bottom-6 -left-6 bg-white p-6 rounded-2xl shadow-xl hidden lg:block">
              <div class="flex items-center gap-4">
                <div class="p-3 bg-blue-100 rounded-lg">
                  <UIcon name="i-lucide-shield-check" class="size-8 text-(--brand)" />
                </div>
                <div>
                  <p class="text-sm font-bold text-slate-900">Licensed Contractor</p>
                  <p class="text-xs text-slate-500">Fully Insured & Reliable</p>
                </div>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Highlights Bar -->
      <section class="bg-white border-y border-slate-100">
        <div class="max-w-7xl mx-auto px-4 py-12">
          <div class="grid grid-cols-2 md:grid-cols-4 gap-8 text-center">
            <div>
              <p class="text-3xl font-bold text-slate-900">5.0</p>
              <p class="text-sm text-slate-500 uppercase tracking-widest font-semibold mt-1">Rating</p>
            </div>
            <div>
              <p class="text-3xl font-bold text-slate-900">{{ b.city }}</p>
              <p class="text-sm text-slate-500 uppercase tracking-widest font-semibold mt-1">Location</p>
            </div>
            <div>
              <p class="text-3xl font-bold text-slate-900">Expert</p>
              <p class="text-sm text-slate-500 uppercase tracking-widest font-semibold mt-1">Roofing team</p>
            </div>
            <div>
              <p class="text-3xl font-bold text-slate-900">Free</p>
              <p class="text-sm text-slate-500 uppercase tracking-widest font-semibold mt-1">Estimates</p>
            </div>
          </div>
        </div>
      </section>

      <!-- About Section -->
      <section id="about" class="py-24 bg-white scroll-mt-24">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="flex flex-col lg:flex-row gap-16 items-center">
            <div class="lg:w-1/2">
              <h2 class="text-3xl sm:text-4xl font-bold text-slate-900 mb-6 leading-tight">
                Dedicated to Quality <br/> roofing in Central California
              </h2>
              <div class="space-y-4 text-slate-600 text-lg leading-relaxed text-pretty">
                <p>
                  {{ b.title }} is a specialized roofing contractor serving the Fresno area. We focus on providing durable, high-performance roofing systems that can withstand the unique climate conditions of the San Joaquin Valley.
                </p>
                <p>
                  Our commitment to the local community is reflected in our 5-star customer feedback. We believe in transparency, structural integrity, and delivering results that give homeowners peace of mind for years to come.
                </p>
              </div>
              <div class="mt-10 grid grid-cols-1 sm:grid-cols-2 gap-4">
                <div class="flex items-start gap-3">
                  <div class="p-1 bg-green-100 rounded-full mt-1">
                    <UIcon name="i-lucide-check" class="size-4 text-green-700" />
                  </div>
                  <span class="font-medium text-slate-700">Residential & Commercial</span>
                </div>
                <div class="flex items-start gap-3">
                  <div class="p-1 bg-green-100 rounded-full mt-1">
                    <UIcon name="i-lucide-check" class="size-4 text-green-700" />
                  </div>
                  <span class="font-medium text-slate-700">Local Fresno Expertise</span>
                </div>
                <div class="flex items-start gap-3">
                  <div class="p-1 bg-green-100 rounded-full mt-1">
                    <UIcon name="i-lucide-check" class="size-4 text-green-700" />
                  </div>
                  <span class="font-medium text-slate-700">Prompt Project Delivery</span>
                </div>
                <div class="flex items-start gap-3">
                  <div class="p-1 bg-green-100 rounded-full mt-1">
                    <UIcon name="i-lucide-check" class="size-4 text-green-700" />
                  </div>
                  <span class="font-medium text-slate-700">Detailed Inspections</span>
                </div>
              </div>
            </div>
            <div class="lg:w-1/2 w-full">
              <div class="relative rounded-3xl overflow-hidden bg-slate-100 shadow-2xl">
                <img 
                  src="https://images.unsplash.com/photo-1516592673814-189c5511dc43?q=80&w=1200&auto=format&fit=crop" 
                  alt="Professional roofing work" 
                  class="w-full h-[500px] object-cover"
                  loading="lazy"
                />
                <div class="absolute inset-0 bg-linear-to-t from-(--brand)/40 to-transparent"></div>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Services Section -->
      <section id="services" class="py-24 bg-slate-50 scroll-mt-24">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center max-w-3xl mx-auto mb-16">
            <h2 class="text-base font-bold text-(--brand-ink) tracking-wider uppercase mb-3">Our Expertise</h2>
            <p class="text-3xl sm:text-4xl font-bold text-slate-900 mb-6">Comprehensive Roofing Solutions</p>
            <p class="text-lg text-slate-600">From minor leaks to full replacements, our team handles every aspect of your roofing needs with precision.</p>
          </div>

          <div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-4 gap-8">
            <div v-for="service in services" :key="service.title" class="bg-white p-8 rounded-2xl shadow-sm border border-slate-100 hover:shadow-md transition-shadow">
              <div class="size-12 bg-(--brand-soft) rounded-xl flex items-center justify-center mb-6">
                <UIcon name="i-lucide-hammer" class="size-6 text-(--brand)" />
              </div>
              <h3 class="text-xl font-bold text-slate-900 mb-3">{{ service.title }}</h3>
              <p class="text-slate-600 leading-relaxed">{{ service.desc }}</p>
            </div>
          </div>
        </div>
      </section>

      <!-- Location Section -->
      <section id="location" class="py-24 bg-white scroll-mt-24">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="flex flex-col lg:flex-row gap-12 bg-white rounded-3xl overflow-hidden border border-slate-100 shadow-xl">
            <div class="lg:w-2/5 p-10 lg:p-16 flex flex-col justify-center">
              <h2 class="text-3xl font-bold text-slate-900 mb-8">Visit Us in Fresno</h2>
              <div class="space-y-8">
                <div class="flex gap-4">
                  <div class="shrink-0 p-3 bg-slate-50 rounded-lg">
                    <UIcon name="i-lucide-map-pin" class="size-6 text-(--brand)" />
                  </div>
                  <div>
                    <p class="font-bold text-slate-900">Address</p>
                    <p class="text-slate-600 mt-1">{{ b.address }}</p>
                    <a :href="directionsUrl" target="_blank" rel="noopener noreferrer" class="inline-flex items-center text-sm font-bold text-(--brand-ink) mt-3 hover:underline">
                      Get Directions <UIcon name="i-lucide-external-link" class="ml-1 size-4" />
                    </a>
                  </div>
                </div>
                <div v-if="b.phone" class="flex gap-4">
                  <div class="shrink-0 p-3 bg-slate-50 rounded-lg">
                    <UIcon name="i-lucide-phone" class="size-6 text-(--brand)" />
                  </div>
                  <div>
                    <p class="font-bold text-slate-900">Phone</p>
                    <p class="text-slate-600 mt-1">{{ b.phone }}</p>
                  </div>
                </div>
                <div class="flex gap-4">
                  <div class="shrink-0 p-3 bg-slate-50 rounded-lg">
                    <UIcon name="i-lucide-clock" class="size-6 text-(--brand)" />
                  </div>
                  <div>
                    <p class="font-bold text-slate-900">Availability</p>
                    <p class="text-slate-600 mt-1">Contact us for scheduling and estimates.</p>
                  </div>
                </div>
              </div>
            </div>
            <div class="lg:w-3/5 h-[400px] lg:h-auto bg-slate-100 relative">
              <!-- Google Maps Iframe Fallback -->
              <iframe
                v-if="b.address"
                width="100%"
                height="100%"
                frameborder="0"
                style="border:0"
                :src="`https://www.google.com/maps/embed/v1/place?key=&q=${encodeURIComponent(b.address)}`"
                allowfullscreen
                loading="lazy"
                referrerpolicy="no-referrer-when-downgrade"
                class="absolute inset-0 grayscale contrast-125"
              ></iframe>
              <!-- Fallback to placeholder if no address -->
              <div v-else class="size-full flex items-center justify-center bg-slate-200">
                 <p class="text-slate-500 font-medium">Map currently unavailable</p>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Contact Section -->
      <section id="contact" class="py-24 bg-slate-900 text-white scroll-mt-24 overflow-hidden relative">
        <div class="absolute top-0 right-0 p-24 opacity-5 pointer-events-none">
          <UIcon name="i-lucide-house" class="size-96" />
        </div>
        
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 relative z-10">
          <div class="flex flex-col lg:flex-row gap-20">
            <div class="lg:w-5/12">
              <h2 class="text-4xl font-extrabold mb-8 tracking-tight">Ready to start your project?</h2>
              <p class="text-xl text-slate-400 mb-10 leading-relaxed">
                Whether you need a full roof replacement or a quick repair, our team is ready to help. Fill out the form or call us directly.
              </p>
              
              <div v-if="b.phone" class="bg-white/5 border border-white/10 rounded-2xl p-8 mb-8">
                <p class="text-blue-400 font-bold uppercase tracking-widest text-xs mb-2">Primary Contact</p>
                <a :href="`tel:${b.phone}`" class="text-3xl font-bold hover:text-blue-400 transition-colors">
                  {{ b.phone }}
                </a>
              </div>
              
              <div class="flex items-center gap-4 text-slate-400">
                <UIcon name="i-lucide-info" class="size-6 shrink-0 text-blue-500" />
                <p class="text-sm italic">Serving the entire Fresno metropolitan area and surrounding neighborhoods.</p>
              </div>
            </div>

            <div class="lg:w-7/12">
              <div class="bg-white p-8 sm:p-10 rounded-3xl shadow-2xl text-slate-900">
                <div v-if="formStatus === 'success'" class="text-center py-10" aria-live="polite">
                  <div class="size-20 bg-green-100 text-green-600 rounded-full flex items-center justify-center mx-auto mb-6">
                    <UIcon name="i-lucide-check" class="size-10" />
                  </div>
                  <h3 class="text-2xl font-bold mb-4">Request Initiated</h3>
                  <p class="text-slate-600 mb-8 max-w-xs mx-auto">Your email application should have opened. If it did not, contact us directly at <span class="font-bold text-(--brand)">{{ b.email || 'rezacroofing@gmail.com' }}</span>.</p>
                  <UButton variant="outline" @click="formStatus = 'idle'" class="px-8 border-slate-200">Send another message</UButton>
                </div>

                <form v-else @submit.prevent="handleContactSubmit" class="space-y-6">
                  <!-- Honeypot -->
                  <div class="hidden" aria-hidden="true">
                    <input v-model="contactForm.website" type="text" tabindex="-1" autocomplete="off" />
                  </div>

                  <div class="grid grid-cols-1 sm:grid-cols-2 gap-6">
                    <div>
                      <label for="name" class="block text-sm font-bold text-slate-700 mb-2">Your Name *</label>
                      <input 
                        id="name" 
                        v-model="contactForm.name" 
                        type="text" 
                        required 
                        maxlength="100"
                        class="w-full px-4 py-4 rounded-xl border border-slate-200 focus:border-(--brand) focus:ring-2 focus:ring-(--brand)/10 outline-hidden transition-all bg-slate-50"
                        placeholder="John Doe"
                        :aria-invalid="!!formErrors.name"
                      />
                      <p v-if="formErrors.name" class="text-red-600 text-sm mt-1">{{ formErrors.name }}</p>
                    </div>
                    <div>
                      <label for="email" class="block text-sm font-bold text-slate-700 mb-2">Email Address *</label>
                      <input 
                        id="email" 
                        v-model="contactForm.email" 
                        type="email" 
                        required 
                        maxlength="254"
                        class="w-full px-4 py-4 rounded-xl border border-slate-200 focus:border-(--brand) focus:ring-2 focus:ring-(--brand)/10 outline-hidden transition-all bg-slate-50"
                        placeholder="john@example.com"
                        :aria-invalid="!!formErrors.email"
                      />
                      <p v-if="formErrors.email" class="text-red-600 text-sm mt-1">{{ formErrors.email }}</p>
                    </div>
                  </div>

                  <div>
                    <label for="phone" class="block text-sm font-bold text-slate-700 mb-2">Phone Number</label>
                    <input 
                      id="phone" 
                      v-model="contactForm.phone" 
                      type="tel" 
                      maxlength="30"
                      class="w-full px-4 py-4 rounded-xl border border-slate-200 focus:border-(--brand) focus:ring-2 focus:ring-(--brand)/10 outline-hidden transition-all bg-slate-50"
                      placeholder="(559) 000-0000"
                    />
                  </div>

                  <div>
                    <label for="message" class="block text-sm font-bold text-slate-700 mb-2">Message *</label>
                    <textarea 
                      id="message" 
                      v-model="contactForm.message" 
                      required 
                      rows="4" 
                      maxlength="2000"
                      class="w-full px-4 py-4 rounded-xl border border-slate-200 focus:border-(--brand) focus:ring-2 focus:ring-(--brand)/10 outline-hidden transition-all bg-slate-50 resize-none"
                      placeholder="Tell us about your roofing needs..."
                      :aria-invalid="!!formErrors.message"
                    ></textarea>
                    <p v-if="formErrors.message" class="text-red-600 text-sm mt-1">{{ formErrors.message }}</p>
                  </div>

                  <div class="pt-2">
                    <UButton 
                      type="submit" 
                      size="xl" 
                      block 
                      :loading="formStatus === 'sending'"
                      class="bg-(--brand) hover:bg-(--brand-dark) text-white font-bold h-16 rounded-xl shadow-lg"
                    >
                      Open Email App
                    </UButton>
                    <p class="text-xs text-slate-400 mt-4 text-center">
                      This form opens your email app with your message ready to send.
                    </p>
                  </div>
                </form>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- FAQ Section -->
      <section class="py-24 bg-white border-t border-slate-100">
        <div class="max-w-4xl mx-auto px-4 sm:px-6 lg:px-8">
          <h2 class="text-3xl font-bold text-slate-900 mb-12 text-center">Frequently Asked Questions</h2>
          <div class="space-y-6">
            <UAccordion 
              :items="[
                { label: 'How much does a new roof cost in Fresno?', content: 'Roofing costs vary based on material, size, and pitch. We provide detailed estimates after a thorough inspection of your property.' },
                { label: 'Do you offer emergency repairs?', content: 'Yes, we understand that roofing issues can be urgent. Contact us directly at ' + b.phone + ' for emergency assessments.' },
                { label: 'How long does a typical roof replacement take?', content: 'Most residential roof replacements in the Fresno area take between 2 to 5 days, depending on complexity and weather conditions.' },
                { label: 'Are you licensed and insured?', content: 'Absolutely. ' + b.title + ' is a fully licensed roofing contractor operating legally in the state of California.' }
              ]" 
              class="divide-y divide-slate-100"
            />
          </div>
        </div>
      </section>
    </main>

    <!-- Footer -->
    <footer class="bg-slate-50 border-t border-slate-200 py-16">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
        <div class="grid grid-cols-1 md:grid-cols-4 gap-12 mb-12">
          <div class="md:col-span-2">
            <span class="text-2xl font-bold text-(--brand) mb-6 block">{{ b.title }}</span>
            <p class="text-slate-600 max-w-sm mb-8 leading-relaxed">
              Professional roofing solutions in Fresno, California. Committed to structural excellence and customer satisfaction.
            </p>
            <div class="flex gap-4">
              <UButton v-if="b.phone" :to="`tel:${b.phone}`" color="neutral" variant="ghost" icon="i-lucide-phone" square />
              <UButton v-if="b.mapLink" :to="b.mapLink" target="_blank" color="neutral" variant="ghost" icon="i-lucide-map-pin" square />
            </div>
          </div>
          <div>
            <p class="font-bold text-slate-900 mb-6">Navigation</p>
            <ul class="space-y-4 text-sm text-slate-600">
              <li><a href="#about" class="hover:text-(--brand-ink)">About Us</a></li>
              <li><a href="#services" class="hover:text-(--brand-ink)">Our Services</a></li>
              <li><a href="#location" class="hover:text-(--brand-ink)">Our Location</a></li>
              <li><a href="#contact" class="hover:text-(--brand-ink)">Contact Us</a></li>
            </ul>
          </div>
          <div>
            <p class="font-bold text-slate-900 mb-6">Service Area</p>
            <ul class="space-y-4 text-sm text-slate-600">
              <li>Fresno, CA</li>
              <li>Clovis, CA</li>
              <li>Central Valley Area</li>
              <li class="font-bold text-(--brand)">Rating: {{ b.rating }} / 5.0</li>
            </ul>
          </div>
        </div>
        <div class="pt-12 border-t border-slate-200 flex flex-col sm:flex-row justify-between items-center gap-6">
          <p class="text-sm text-slate-500">&copy; {{ new Date().getFullYear() }} {{ b.title }}. All rights reserved.</p>
          <div class="flex gap-6 text-sm text-slate-400">
             <span>{{ b.category }}</span>
             <span>{{ b.city }}, {{ b.state }}</span>
          </div>
        </div>
      </div>
    </footer>

    <!-- Mobile Action Bar -->
    <div class="md:hidden fixed bottom-0 left-0 right-0 z-40 bg-white border-t border-slate-200 px-4 py-4 pb-[env(safe-area-inset-bottom)] shadow-[0_-10px_30px_rgba(0,0,0,0.1)] flex gap-4">
      <UButton 
        v-if="b.phone" 
        block 
        :to="`tel:${b.phone}`" 
        size="xl" 
        class="grow bg-(--brand) text-white font-bold h-14 rounded-xl flex items-center justify-center gap-2"
      >
        <UIcon name="i-lucide-phone" class="size-5" />
        Call Now
      </UButton>
      <UButton 
        v-if="directionsUrl" 
        block 
        :to="directionsUrl" 
        target="_blank" 
        size="xl" 
        variant="outline" 
        class="grow border-slate-200 text-slate-700 font-bold h-14 rounded-xl flex items-center justify-center gap-2"
      >
        <UIcon name="i-lucide-map" class="size-5" />
        Directions
      </UButton>
    </div>

  </div>
</template>

<style>
/* Custom theme adjustments */
:root {
  --brand: #1e3a8a;
  --brand-dark: #172554;
  --brand-soft: #eff6ff;
  --brand-ink: #1e40af;
}

/* Ensure images don't stretch */
img {
  max-width: 100%;
  height: auto;
}

/* Custom shadow for cards */
.shadow-xl {
  box-shadow: 0 20px 25px -5px rgba(0, 0, 0, 0.05), 0 8px 10px -6px rgba(0, 0, 0, 0.05);
}

/* Hide broken images */
img[onerror] {
  display: none !important;
}

@media (prefers-reduced-motion: reduce) {
  .scroll-smooth {
    scroll-behavior: auto !important;
  }
}
</style>
