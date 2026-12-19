<script setup lang="ts">
/**
 * Rezac Roofing - Landing Page
 * Built with Nuxt 4, Nuxt UI, and Tailwind CSS v4.
 */

// 1. Data Fetching & Normalization
const { data: live } = await useFetch('/api/info.json', {
  default: () => null
})

// Single data source with computed fallback for safety
const b = computed(() => live.value || null)

// Helpers for defensive programming
function cleanString(value: unknown): string {
  if (typeof value !== 'string') return ''
  const result = value.trim().replace(/\s+/g, ' ')
  return (!result || result.toLowerCase() === 'n/a') ? '' : result
}

function safeArray<T = unknown>(value: unknown): T[] {
  return Array.isArray(value) ? value as T[] : []
}

function safeNumber(value: unknown): number | null {
  if (value === null || value === undefined || value === '') return null
  const number = Number(value)
  return Number.isFinite(number) ? number : null
}

// 2. SEO & Meta
const businessName = cleanString(b.value?.title) || 'Rezac Roofing'
const businessCategory = cleanString(b.value?.category) || 'Roofing Contractor'
const city = cleanString(b.value?.complete_address?.city) || 'Fresno'
const state = cleanString(b.value?.complete_address?.state) || 'CA'
const fullAddress = cleanString(b.value?.address)
const phone = cleanString(b.value?.phone)

const seoTitle = `${businessName} | Professional ${businessCategory} in ${city}, ${state}`
const seoDescription = `Looking for expert roofing services in ${city}? ${businessName} provides high-quality residential and commercial roofing solutions. Rated ${b.value?.review_rating || '5.0'} by local customers.`

useSeoMeta({
  title: seoTitle,
  description: seoDescription,
  ogTitle: seoTitle,
  ogDescription: seoDescription,
  ogType: 'website',
  twitterCard: 'summary_large_image',
  twitterTitle: seoTitle,
  twitterDescription: seoDescription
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

// 3. Structured Data
useSchemaOrg([
  defineLocalBusiness({
    '@type': 'RoofingContractor',
    name: businessName,
    address: {
      '@type': 'PostalAddress',
      streetAddress: cleanString(b.value?.complete_address?.street),
      addressLocality: city,
      addressRegion: state,
      postalCode: cleanString(b.value?.complete_address?.postal_code),
      addressCountry: 'US'
    },
    telephone: phone,
    image: b.value?.thumbnail || undefined,
    aggregateRating: b.value?.review_rating ? {
      '@type': 'AggregateRating',
      ratingValue: b.value.review_rating,
      reviewCount: b.value.review_count
    } : undefined,
    geo: (safeNumber(b.value?.latitude) && (safeNumber(b.value?.longitude) || safeNumber(b.value?.longtitude))) ? {
      '@type': 'GeoCoordinates',
      latitude: safeNumber(b.value?.latitude),
      longitude: safeNumber(b.value?.longitude) || safeNumber(b.value?.longtitude)
    } : undefined
  })
])

// 4. UI State
const isMenuOpen = ref(false)
const todayDay = ref<string | null>(null)
const contactStatus = ref<'idle' | 'sending' | 'success' | 'error'>('idle')
const form = reactive({
  name: '',
  email: '',
  phone: '',
  message: '',
  website: '' // Honeypot
})

onMounted(() => {
  const days = ['Sunday', 'Monday', 'Tuesday', 'Wednesday', 'Thursday', 'Friday', 'Saturday']
  todayDay.value = days[new Date().getDay()]
})

// 5. Computed logic for sections
const reviews = computed(() => {
  const all = [...safeArray(b.value?.user_reviews), ...safeArray(b.value?.user_reviews_extended)]
  const seen = new Set()
  return all.filter(r => {
    if (!r?.review_id || seen.has(r.review_id) || !r?.Description && !r?.text_original) return false
    seen.add(r.review_id)
    return true
  }).slice(0, 6)
})

const hasLocation = computed(() => !!(safeNumber(b.value?.latitude) && (safeNumber(b.value?.longitude) || safeNumber(b.value?.longtitude))))

// 6. Contact Form Logic
const handleContact = () => {
  if (form.website) {
    contactStatus.value = 'success'
    return
  }

  if (!form.name || !form.email || !form.message) return

  contactStatus.value = 'sending'
  
  const recipient = b.value?.emails?.[0] || 'info@rezacroofing.com' // Fallback if no email in data
  const subject = `Enquiry from ${form.name} via Rezac Roofing Website`
  const body = `Name: ${form.name}
Email: ${form.email}
Phone: ${form.phone || 'Not provided'}

Message:
${form.message}`

  const mailtoUrl = `mailto:${recipient}?subject=${encodeURIComponent(subject)}&body=${encodeURIComponent(body)}`
  
  window.location.href = mailtoUrl
  contactStatus.value = 'success'
}

// 7. Page Colors
const brandStyles = {
  '--brand': '#1e3a8a',
  '--brand-dark': '#172554',
  '--brand-soft': '#eff6ff',
  '--brand-ink': '#1e40af'
}

definePageMeta({
  colorMode: 'light'
})
</script>

<template>
  <div :style="brandStyles" class="min-h-screen bg-white font-sans text-slate-900 antialiased selection:bg-(--brand-soft) selection:text-(--brand-ink)">
    <!-- Skip to content -->
    <a href="#content" class="sr-only focus:not-sr-only focus:fixed focus:top-4 focus:left-4 focus:z-50 focus:rounded-md focus:bg-white focus:px-4 focus:py-2 focus:shadow-lg focus:outline-hidden">Skip to content</a>

    <!-- Header -->
    <header class="sticky top-0 z-40 border-b border-slate-100 bg-white/90 backdrop-blur-md">
      <nav class="mx-auto flex max-w-7xl items-center justify-between px-4 py-4 sm:px-6 lg:px-8">
        <div class="flex items-center">
          <a href="#" class="text-xl font-bold tracking-tight text-slate-900 sm:text-2xl">
            {{ businessName }}
          </a>
        </div>

        <!-- Desktop Nav -->
        <div class="hidden items-center space-x-8 md:flex">
          <a href="#about" class="text-sm font-medium text-slate-600 transition-colors hover:text-(--brand-ink)">About</a>
          <a href="#services" class="text-sm font-medium text-slate-600 transition-colors hover:text-(--brand-ink)">Services</a>
          <a v-if="reviews.length > 0" href="#reviews" class="text-sm font-medium text-slate-600 transition-colors hover:text-(--brand-ink)">Reviews</a>
          <a href="#contact" class="text-sm font-medium text-slate-600 transition-colors hover:text-(--brand-ink)">Contact</a>
          <UButton
            v-if="phone"
            :to="`tel:${phone}`"
            icon="i-lucide-phone"
            color="primary"
            class="bg-(--brand) hover:bg-(--brand-dark)"
          >
            Call Us
          </UButton>
        </div>

        <!-- Mobile Menu Toggle -->
        <div class="md:hidden">
          <button 
            @click="isMenuOpen = !isMenuOpen" 
            type="button" 
            class="rounded-md p-2 text-slate-600 hover:bg-slate-50"
            :aria-expanded="isMenuOpen"
            aria-controls="mobile-menu"
          >
            <span class="sr-only">Open menu</span>
            <UIcon :name="isMenuOpen ? 'i-lucide-x' : 'i-lucide-menu'" class="size-6" />
          </button>
        </div>
      </nav>

      <!-- Mobile Menu -->
      <Transition
        enter-active-class="transition duration-150 ease-out"
        enter-from-class="translate-y-1 opacity-0"
        enter-to-class="translate-y-0 opacity-100"
        leave-active-class="transition duration-100 ease-in"
        leave-from-class="translate-y-0 opacity-100"
        leave-to-class="translate-y-1 opacity-0"
      >
        <div v-if="isMenuOpen" id="mobile-menu" class="absolute inset-x-0 top-full border-b border-slate-100 bg-white px-4 pt-2 pb-6 shadow-xl md:hidden">
          <div class="flex flex-col space-y-4">
            <a @click="isMenuOpen = false" href="#about" class="block rounded-md px-3 py-2 text-base font-medium text-slate-700 hover:bg-slate-50">About</a>
            <a @click="isMenuOpen = false" href="#services" class="block rounded-md px-3 py-2 text-base font-medium text-slate-700 hover:bg-slate-50">Services</a>
            <a @click="isMenuOpen = false" href="#reviews" v-if="reviews.length > 0" class="block rounded-md px-3 py-2 text-base font-medium text-slate-700 hover:bg-slate-50">Reviews</a>
            <a @click="isMenuOpen = false" href="#contact" class="block rounded-md px-3 py-2 text-base font-medium text-slate-700 hover:bg-slate-50">Contact</a>
            <div class="pt-4">
              <UButton
                v-if="phone"
                block
                :to="`tel:${phone}`"
                icon="i-lucide-phone"
                class="bg-(--brand) hover:bg-(--brand-dark)"
              >
                Call {{ phone }}
              </UButton>
            </div>
          </div>
        </div>
      </Transition>
    </header>

    <main id="content">
      <!-- Hero -->
      <section class="relative overflow-hidden bg-slate-900 pt-20 pb-32 sm:pt-32 sm:pb-48">
        <!-- Stock Hero Image (Illustrative) -->
        <img 
          src="https://images.unsplash.com/photo-1632759145351-1d592919f522?auto=format&fit=crop&q=80&w=1600" 
          alt="" 
          class="absolute inset-0 size-full object-cover opacity-40 mix-blend-overlay"
          loading="eager"
          fetchpriority="high"
          decoding="async"
        >
        <div class="relative mx-auto max-w-7xl px-4 sm:px-6 lg:px-8">
          <div class="max-w-3xl">
            <div class="mb-4 inline-flex items-center rounded-full bg-(--brand-soft) px-3 py-1 text-xs font-semibold tracking-wide text-(--brand-ink) uppercase">
              {{ city }}, {{ state }} • Licensed Roofing Contractor
            </div>
            <h1 class="text-4xl font-extrabold tracking-tight text-white sm:text-6xl text-pretty">
              Quality Roofing You Can Trust at {{ businessName }}
            </h1>
            <p class="mt-6 text-xl leading-8 text-slate-300 text-balance">
              Expert roofing solutions for residential and commercial properties in {{ city }}. We specialize in durable materials and professional installation to protect your most valuable investment.
            </p>
            <div class="mt-10 flex flex-wrap gap-4">
              <UButton
                size="xl"
                href="#contact"
                class="bg-(--brand) hover:bg-(--brand-dark) px-8"
              >
                Get a Free Quote
              </UButton>
              <UButton
                v-if="phone"
                size="xl"
                variant="outline"
                color="white"
                :to="`tel:${phone}`"
                class="px-8"
              >
                Call Now
              </UButton>
            </div>
            <div v-if="b?.review_rating" class="mt-10 flex items-center gap-4">
              <div class="flex text-amber-400">
                <UIcon v-for="i in 5" :key="i" name="i-lucide-star" class="size-5 fill-current" />
              </div>
              <span class="text-sm font-medium text-white">Rated {{ b.review_rating }} stars by our local customers</span>
            </div>
          </div>
        </div>
      </section>

      <!-- Stats / Highlights -->
      <section class="relative z-10 -mt-12 mx-auto max-w-7xl px-4 sm:px-6 lg:px-8">
        <div class="grid grid-cols-1 gap-px rounded-2xl bg-slate-200 shadow-xl overflow-hidden sm:grid-cols-3">
          <div class="bg-white p-8">
            <div class="flex items-center gap-3">
              <div class="flex size-10 items-center justify-center rounded-lg bg-(--brand-soft)">
                <UIcon name="i-lucide-map-pin" class="size-6 text-(--brand-ink)" />
              </div>
              <span class="text-sm font-semibold text-slate-500 uppercase">Location</span>
            </div>
            <p class="mt-4 text-lg font-bold text-slate-900">{{ city }}, {{ state }}</p>
          </div>
          <div class="bg-white p-8">
            <div class="flex items-center gap-3">
              <div class="flex size-10 items-center justify-center rounded-lg bg-emerald-50">
                <UIcon name="i-lucide-check-circle" class="size-6 text-emerald-600" />
              </div>
              <span class="text-sm font-semibold text-slate-500 uppercase">Expertise</span>
            </div>
            <p class="mt-4 text-lg font-bold text-slate-900">Professional Installations</p>
          </div>
          <div class="bg-white p-8">
            <div class="flex items-center gap-3">
              <div class="flex size-10 items-center justify-center rounded-lg bg-amber-50">
                <UIcon name="i-lucide-star" class="size-6 text-amber-600" />
              </div>
              <span class="text-sm font-semibold text-slate-500 uppercase">Rating</span>
            </div>
            <p class="mt-4 text-lg font-bold text-slate-900">{{ b?.review_rating || '5.0' }} Stars Local Choice</p>
          </div>
        </div>
      </section>

      <!-- About -->
      <section id="about" class="scroll-mt-24 py-24 sm:py-32">
        <div class="mx-auto max-w-7xl px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-1 gap-16 lg:grid-cols-2 lg:items-center">
            <div>
              <h2 class="text-base font-semibold leading-7 text-(--brand-ink) uppercase tracking-wide">About the Business</h2>
              <p class="mt-2 text-3xl font-bold tracking-tight text-slate-900 sm:text-4xl">Your Local Roofing Experts in {{ city }}</p>
              <div class="mt-6 text-lg leading-8 text-slate-600 space-y-4">
                <p>
                  {{ b?.description || `At ${businessName}, we take pride in serving the ${city} community with reliable, high-quality roofing services. Whether you need a simple repair or a complete roof replacement, our team is dedicated to providing superior craftsmanship and exceptional customer service.` }}
                </p>
                <p>
                  We understand that a roof is more than just shingles and nails—it's the protection your family or business relies on. That's why we use only the best materials and industry-standard techniques for every project we handle.
                </p>
              </div>
              
              <div class="mt-10 grid grid-cols-1 gap-6 sm:grid-cols-2">
                <div v-for="item in ['Residential Roofing', 'Commercial Services', 'Roof Inspections', 'Emergency Repairs']" :key="item" class="flex items-center gap-3">
                  <UIcon name="i-lucide-check" class="size-5 text-emerald-500" />
                  <span class="text-sm font-medium text-slate-700">{{ item }}</span>
                </div>
              </div>
            </div>
            <div class="relative">
              <div class="aspect-square overflow-hidden rounded-2xl bg-slate-100 shadow-2xl">
                <img 
                  v-if="b?.thumbnail" 
                  :src="b.thumbnail" 
                  :alt="businessName"
                  class="size-full object-cover"
                  referrerpolicy="no-referrer"
                  @error="(e) => (e.target as HTMLImageElement).style.display = 'none'"
                >
                <img 
                  v-else
                  src="https://images.unsplash.com/photo-1516455590571-18256e5bb9ff?auto=format&fit=crop&q=80&w=800"
                  alt="Roofing construction"
                  class="size-full object-cover"
                >
              </div>
              <!-- Decorative element -->
              <div class="absolute -right-4 -bottom-4 -z-10 size-48 rounded-full bg-(--brand-soft) blur-3xl"></div>
            </div>
          </div>
        </div>
      </section>

      <!-- Services -->
      <section id="services" class="scroll-mt-24 bg-slate-50 py-24 sm:py-32">
        <div class="mx-auto max-w-7xl px-4 sm:px-6 lg:px-8">
          <div class="text-center">
            <h2 class="text-base font-semibold leading-7 text-(--brand-ink) uppercase tracking-wide">Our Services</h2>
            <p class="mt-2 text-3xl font-bold tracking-tight text-slate-900 sm:text-4xl">Comprehensive Roofing Solutions</p>
            <p class="mx-auto mt-4 max-w-2xl text-lg text-slate-600">From minor leaks to full structural installs, we handle it all with precision.</p>
          </div>

          <div class="mt-16 grid grid-cols-1 gap-8 sm:grid-cols-2 lg:grid-cols-3">
            <div v-for="service in [
              { title: 'New Roof Installation', desc: 'Expert installation of asphalt shingles, metal roofing, and flat roofs for new builds and replacements.', icon: 'i-lucide-house' },
              { title: 'Roof Repairs', desc: 'Prompt and professional repairs for storm damage, leaks, missing shingles, and wear and tear.', icon: 'i-lucide-wrench' },
              { title: 'Commercial Roofing', desc: 'Durable, long-lasting roofing systems designed for businesses and industrial properties.', icon: 'i-lucide-building' },
              { title: 'Gutter Services', desc: 'Installation and maintenance of gutter systems to ensure proper drainage away from your foundation.', icon: 'i-lucide-droplets' },
              { title: 'Inspections', desc: 'Thorough assessments to identify potential issues before they become expensive problems.', icon: 'i-lucide-clipboard-check' },
              { title: 'Skylight Installation', desc: 'Brighten your home with professional skylight and solar tube installations.', icon: 'i-lucide-sun' }
            ]" :key="service.title" class="flex flex-col rounded-2xl bg-white p-8 shadow-sm transition-all hover:shadow-md border border-slate-100">
              <div class="mb-6 flex size-12 items-center justify-center rounded-xl bg-(--brand-soft)">
                <UIcon :name="service.icon" class="size-6 text-(--brand-ink)" />
              </div>
              <h3 class="text-xl font-bold text-slate-900">{{ service.title }}</h3>
              <p class="mt-4 text-slate-600 leading-relaxed">{{ service.desc }}</p>
            </div>
          </div>
        </div>
      </section>

      <!-- Reviews -->
      <section v-if="reviews.length > 0" id="reviews" class="scroll-mt-24 py-24 sm:py-32">
        <div class="mx-auto max-w-7xl px-4 sm:px-6 lg:px-8">
          <div class="flex flex-col items-center justify-between gap-6 md:flex-row md:items-end">
            <div>
              <h2 class="text-base font-semibold leading-7 text-(--brand-ink) uppercase tracking-wide">Testimonials</h2>
              <p class="mt-2 text-3xl font-bold tracking-tight text-slate-900 sm:text-4xl">Selected Customer Reviews</p>
            </div>
            <div class="flex items-center gap-4 rounded-xl border border-slate-100 bg-white p-4 shadow-sm">
              <div class="text-center">
                <p class="text-2xl font-bold text-slate-900">{{ b?.review_rating }}</p>
                <div class="flex text-amber-400">
                  <UIcon v-for="i in 5" :key="i" name="i-lucide-star" class="size-4 fill-current" />
                </div>
              </div>
              <div class="h-10 w-px bg-slate-100"></div>
              <p class="text-sm font-medium text-slate-500">{{ b?.review_count }} Reviews</p>
            </div>
          </div>

          <div class="mt-16 grid grid-cols-1 gap-8 sm:grid-cols-2 lg:grid-cols-3">
            <div v-for="review in reviews" :key="review.review_id" class="flex flex-col justify-between rounded-2xl bg-white p-8 shadow-sm border border-slate-50">
              <div>
                <div class="flex items-center gap-4">
                  <UAvatar
                    v-if="review.ProfilePicture"
                    :src="review.ProfilePicture"
                    :alt="review.Name"
                    size="md"
                  />
                  <div v-else class="flex size-10 items-center justify-center rounded-full bg-slate-100 text-slate-400 font-bold">
                    {{ review.Name ? review.Name.charAt(0) : 'U' }}
                  </div>
                  <div>
                    <p class="text-sm font-bold text-slate-900">{{ review.Name }}</p>
                    <p class="text-xs text-slate-500">{{ review.published_at ? new Date(review.published_at).toLocaleDateString() : review.When }}</p>
                  </div>
                </div>
                <div class="mt-4 flex text-amber-400">
                  <UIcon v-for="i in (review.Rating || 5)" :key="i" name="i-lucide-star" class="size-4 fill-current" />
                </div>
                <p class="mt-4 text-slate-600 italic">
                  "{{ review.text_original || review.text_translated || review.Description }}"
                </p>
              </div>
              <div v-if="review.source" class="mt-6 flex items-center gap-2 text-xs text-slate-400 uppercase">
                <UIcon name="i-lucide-external-link" class="size-3" />
                <span>via {{ review.source }}</span>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Why Us -->
      <section class="bg-(--brand) py-24 sm:py-32">
        <div class="mx-auto max-w-7xl px-4 sm:px-6 lg:px-8 text-center text-white">
          <h2 class="text-3xl font-bold tracking-tight sm:text-4xl">Ready to protect your home?</h2>
          <p class="mx-auto mt-6 max-w-2xl text-lg text-slate-200">Contact Rezac Roofing today for an honest assessment and a professional quote tailored to your needs.</p>
          <div class="mt-10 flex justify-center">
            <UButton
              size="xl"
              href="#contact"
              variant="solid"
              color="white"
              class="px-10 text-(--brand-ink) font-bold"
            >
              Get Started Now
            </UButton>
          </div>
        </div>
      </section>

      <!-- Contact -->
      <section id="contact" class="scroll-mt-24 py-24 sm:py-32">
        <div class="mx-auto max-w-7xl px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-1 gap-16 lg:grid-cols-2">
            <!-- Info -->
            <div>
              <h2 class="text-3xl font-bold tracking-tight text-slate-900">Get in Touch</h2>
              <p class="mt-4 text-lg text-slate-600">Whether it's a quick question or a detailed project estimate, we're here to help.</p>
              
              <dl class="mt-10 space-y-6">
                <div v-if="phone" class="flex gap-4">
                  <div class="flex size-10 shrink-0 items-center justify-center rounded-lg bg-(--brand-soft)">
                    <UIcon name="i-lucide-phone" class="size-6 text-(--brand-ink)" />
                  </div>
                  <div>
                    <dt class="text-sm font-semibold text-slate-900 uppercase tracking-wide">Phone</dt>
                    <dd class="mt-1 text-lg font-medium text-slate-600">
                      <a :href="`tel:${phone}`" class="hover:text-(--brand-ink)">{{ phone }}</a>
                    </dd>
                  </div>
                </div>
                
                <div v-if="fullAddress" class="flex gap-4">
                  <div class="flex size-10 shrink-0 items-center justify-center rounded-lg bg-(--brand-soft)">
                    <UIcon name="i-lucide-map-pin" class="size-6 text-(--brand-ink)" />
                  </div>
                  <div>
                    <dt class="text-sm font-semibold text-slate-900 uppercase tracking-wide">Office</dt>
                    <dd class="mt-1 text-lg font-medium text-slate-600 leading-relaxed">{{ fullAddress }}</dd>
                  </div>
                </div>

                <div class="flex gap-4">
                  <div class="flex size-10 shrink-0 items-center justify-center rounded-lg bg-(--brand-soft)">
                    <UIcon name="i-lucide-clock" class="size-6 text-(--brand-ink)" />
                  </div>
                  <div>
                    <dt class="text-sm font-semibold text-slate-900 uppercase tracking-wide">Availability</dt>
                    <dd class="mt-1 text-lg font-medium text-slate-600">
                      Contact us to schedule an inspection.
                      <p v-if="todayDay" class="mt-2 inline-flex items-center rounded-full bg-slate-100 px-2 py-0.5 text-xs font-medium text-slate-600">
                        Available for {{ todayDay }} appointments
                      </p>
                    </dd>
                  </div>
                </div>
              </dl>

              <div v-if="hasLocation" class="mt-12 overflow-hidden rounded-2xl border border-slate-100 shadow-sm">
                <iframe
                  width="100%"
                  height="300"
                  frameborder="0"
                  style="border:0"
                  loading="lazy"
                  allowfullscreen
                  referrerpolicy="no-referrer-when-downgrade"
                  :src="`https://www.google.com/maps/embed/v1/place?key=NOT_REQUIRED_FOR_EMBED&q=${encodeURIComponent(fullAddress)}&center=${b.latitude},${b.longitude || b.longtitude}&zoom=14`"
                ></iframe>
              </div>
            </div>

            <!-- Form -->
            <div class="rounded-3xl bg-slate-50 p-8 sm:p-12">
              <div v-if="contactStatus === 'success'" class="flex h-full flex-col items-center justify-center text-center py-12">
                <div class="size-16 rounded-full bg-emerald-100 flex items-center justify-center mb-6">
                  <UIcon name="i-lucide-check" class="size-8 text-emerald-600" />
                </div>
                <h3 class="text-2xl font-bold text-slate-900">Email App Opened</h3>
                <p class="mt-4 text-slate-600 leading-relaxed">
                  Your email application should have opened with your message ready to send. 
                  If it did not, please email us directly at {{ b?.emails?.[0] || 'info@rezacroofing.com' }}.
                </p>
                <UButton
                  @click="contactStatus = 'idle'"
                  variant="outline"
                  class="mt-8"
                >
                  Send Another Message
                </UButton>
              </div>

              <form v-else @submit.prevent="handleContact" class="space-y-6">
                <!-- Honeypot -->
                <div class="hidden" aria-hidden="true">
                  <input v-model="form.website" tabindex="-1" autocomplete="off" />
                </div>

                <div>
                  <label for="name" class="block text-sm font-semibold text-slate-900">Name</label>
                  <input 
                    v-model="form.name"
                    required
                    type="text" 
                    id="name" 
                    name="name" 
                    maxlength="100"
                    placeholder="Your Full Name"
                    class="mt-2 block w-full rounded-xl border-slate-200 bg-white px-4 py-3 text-slate-900 shadow-xs focus:border-(--brand) focus:ring-(--brand) outline-hidden transition-all border"
                  />
                </div>

                <div class="grid grid-cols-1 gap-6 sm:grid-cols-2">
                  <div>
                    <label for="email" class="block text-sm font-semibold text-slate-900">Email</label>
                    <input 
                      v-model="form.email"
                      required
                      type="email" 
                      id="email" 
                      name="email" 
                      maxlength="254"
                      placeholder="email@example.com"
                      class="mt-2 block w-full rounded-xl border-slate-200 bg-white px-4 py-3 text-slate-900 shadow-xs focus:border-(--brand) focus:ring-(--brand) outline-hidden transition-all border"
                    />
                  </div>
                  <div>
                    <label for="phone" class="block text-sm font-semibold text-slate-900">Phone (Optional)</label>
                    <input 
                      v-model="form.phone"
                      type="tel" 
                      id="phone" 
                      name="phone" 
                      maxlength="30"
                      placeholder="(555) 000-0000"
                      class="mt-2 block w-full rounded-xl border-slate-200 bg-white px-4 py-3 text-slate-900 shadow-xs focus:border-(--brand) focus:ring-(--brand) outline-hidden transition-all border"
                    />
                  </div>
                </div>

                <div>
                  <label for="message" class="block text-sm font-semibold text-slate-900">Message</label>
                  <textarea 
                    v-model="form.message"
                    required
                    id="message" 
                    name="message" 
                    rows="4" 
                    maxlength="2000"
                    placeholder="Tell us about your roofing needs..."
                    class="mt-2 block w-full rounded-xl border-slate-200 bg-white px-4 py-3 text-slate-900 shadow-xs focus:border-(--brand) focus:ring-(--brand) outline-hidden transition-all border"
                  ></textarea>
                </div>

                <div class="pt-2">
                  <UButton
                    type="submit"
                    size="xl"
                    block
                    :loading="contactStatus === 'sending'"
                    class="bg-(--brand) hover:bg-(--brand-dark) py-4 font-bold rounded-xl"
                  >
                    Open Email Application
                  </UButton>
                  <p class="mt-4 text-center text-xs text-slate-500">
                    This form opens your email app with your message ready to send.
                  </p>
                </div>
              </form>
            </div>
          </div>
        </div>
      </section>

      <!-- FAQ -->
      <section class="bg-slate-50 py-24 sm:py-32">
        <div class="mx-auto max-w-7xl px-4 sm:px-6 lg:px-8">
          <div class="text-center mb-16">
            <h2 class="text-base font-semibold leading-7 text-(--brand-ink) uppercase">FAQ</h2>
            <p class="mt-2 text-3xl font-bold tracking-tight text-slate-900 sm:text-4xl">Common Questions</p>
          </div>
          <div class="mx-auto max-w-3xl">
            <UAccordion
              multiple
              variant="soft"
              :items="[
                { label: `Where is ${businessName} located?`, content: `We are located at ${fullAddress || 'Fresno, CA'}.` },
                { label: 'What types of roofing do you install?', content: 'We specialize in residential and commercial roofing, including asphalt shingles, flat roofs, and professional repairs.' },
                { label: 'How can I get an estimate?', content: 'You can use our contact form or call us directly at ' + phone + ' to schedule a free inspection and quote.' },
                { label: 'Are your estimates free?', content: 'Yes, we provide professional inspections and estimates for roofing projects in the Fresno area.' }
              ]"
              class="space-y-4"
            />
          </div>
        </div>
      </section>
    </main>

    <!-- Footer -->
    <footer class="border-t border-slate-100 bg-white pt-16 pb-24 sm:pt-20 sm:pb-32">
      <div class="mx-auto max-w-7xl px-4 sm:px-6 lg:px-8">
        <div class="grid grid-cols-1 gap-12 lg:grid-cols-4">
          <div class="lg:col-span-2">
            <a href="#" class="text-2xl font-bold text-slate-900">{{ businessName }}</a>
            <p class="mt-6 max-w-md text-lg leading-7 text-slate-600">
              Reliable roofing contractor serving {{ city }} and surrounding areas. Quality craftsmanship, honest pricing, and durable protection for your home or business.
            </p>
            <div class="mt-8 flex gap-6">
              <a v-if="b?.link" :href="b.link" target="_blank" rel="noopener noreferrer" class="text-slate-400 hover:text-(--brand-ink)">
                <span class="sr-only">View on Maps</span>
                <UIcon name="i-lucide-map" class="size-6" />
              </a>
            </div>
          </div>
          
          <div>
            <h3 class="text-sm font-semibold text-slate-900 uppercase tracking-wider">Quick Links</h3>
            <ul class="mt-6 space-y-4">
              <li><a href="#about" class="text-base text-slate-600 hover:text-(--brand-ink)">About Us</a></li>
              <li><a href="#services" class="text-base text-slate-600 hover:text-(--brand-ink)">Our Services</a></li>
              <li><a href="#reviews" class="text-base text-slate-600 hover:text-(--brand-ink)">Customer Reviews</a></li>
              <li><a href="#contact" class="text-base text-slate-600 hover:text-(--brand-ink)">Get a Quote</a></li>
            </ul>
          </div>

          <div>
            <h3 class="text-sm font-semibold text-slate-900 uppercase tracking-wider">Contact</h3>
            <ul class="mt-6 space-y-4">
              <li v-if="phone" class="text-base text-slate-600">{{ phone }}</li>
              <li v-if="city" class="text-base text-slate-600">{{ city }}, {{ state }}</li>
              <li class="text-base text-slate-600">Fresno, California</li>
            </ul>
          </div>
        </div>
        <div class="mt-16 border-t border-slate-100 pt-8 flex flex-col md:flex-row items-center justify-between gap-4">
          <p class="text-sm text-slate-500">
            &copy; {{ new Date().getFullYear() }} {{ businessName }}. All rights reserved.
          </p>
          <div v-if="b?.plus_code" class="text-xs text-slate-400">
            Plus Code: {{ b.plus_code }}
          </div>
        </div>
      </div>
    </footer>

    <!-- Mobile Sticky Action Bar -->
    <div class="fixed bottom-0 left-0 right-0 z-50 bg-white/80 p-4 backdrop-blur-lg border-t border-slate-100 md:hidden pb-[env(safe-area-inset-bottom)] shadow-[0_-8px_30px_rgb(0,0,0,0.04)]">
      <div class="mx-auto flex max-w-md gap-4">
        <UButton
          v-if="phone"
          block
          size="lg"
          :to="`tel:${phone}`"
          icon="i-lucide-phone"
          class="flex-1 bg-(--brand) hover:bg-(--brand-dark) rounded-xl h-12"
        >
          Call
        </UButton>
        <UButton
          v-if="fullAddress"
          block
          size="lg"
          variant="outline"
          :to="`https://www.google.com/maps/dir/?api=1&destination=${encodeURIComponent(fullAddress)}`"
          icon="i-lucide-navigation"
          class="flex-1 border-slate-200 text-slate-700 rounded-xl h-12"
        >
          Directions
        </UButton>
      </div>
    </div>
  </div>
</template>

<style>
/* Custom transitions and scroll adjustments */
:root {
  --brand: #1e3a8a;
  --brand-dark: #172554;
  --brand-soft: #eff6ff;
  --brand-ink: #1e40af;
}

.scroll-smooth {
  scroll-behavior: smooth;
}

@media (prefers-reduced-motion: reduce) {
  .scroll-smooth {
    scroll-behavior: auto;
  }
}
</style>
