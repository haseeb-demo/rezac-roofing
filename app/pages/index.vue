<script setup lang="ts">
import { ref, computed, onMounted } from 'vue'
import { defineLocalBusiness, useSchemaOrg } from '#imports'

definePageMeta({
  colorMode: 'light'
})

// Data fetching
const { data: rawData } = await useFetch('/api/info.json', {
  default: () => null
})

const b = computed(() => rawData.value || {})

// Normalize data
function cleanString(value: unknown): string {
  if (typeof value !== 'string') return ''
  const result = value.trim().replace(/\s+/g, ' ')
  return result.toLowerCase() === 'n/a' ? '' : result
}

function safeArray<T = unknown>(value: unknown): T[] {
  return Array.isArray(value) ? value as T[] : []
}

// SEO and Meta
const businessName = computed(() => cleanString(b.value?.title) || 'Rezac Roofing')
const category = computed(() => cleanString(b.value?.category) || 'Roofing contractor')
const city = computed(() => cleanString(b.value?.complete_address?.city) || 'Fresno')

useSeoMeta({
  title: `${businessName.value} | ${category.value} in ${city.value}`,
  description: `${businessName.value} is a ${category.value.toLowerCase()} serving the ${city.value} area, providing professional roofing services.`,
  ogTitle: `${businessName.value} | ${category.value} in ${city.value}`,
  ogDescription: `${businessName.value} is a ${category.value.toLowerCase()} serving the ${city.value} area, providing professional roofing services.`,
  ogType: 'website',
  twitterCard: 'summary_large_image',
  twitterTitle: `${businessName.value} | ${category.value} in ${city.value}`,
  twitterDescription: `${businessName.value} is a ${category.value.toLowerCase()} serving the ${city.value} area, providing professional roofing services.`
})

// OG Images (Mandatory)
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

// Schema.org
useSchemaOrg([
  defineLocalBusiness({
    name: businessName.value,
    address: {
      streetAddress: cleanString(b.value?.complete_address?.street),
      addressLocality: city.value,
      addressRegion: cleanString(b.value?.complete_address?.state),
      postalCode: cleanString(b.value?.complete_address?.postal_code),
      addressCountry: cleanString(b.value?.complete_address?.country)
    },
    telephone: cleanString(b.value?.phone),
    geo: {
      latitude: b.value?.latitude,
      longitude: b.value?.longitude || b.value?.longtitude
    }
  })
])

// Mobile Menu
const isMenuOpen = ref(false)
const toggleMenu = () => isMenuOpen.value = !isMenuOpen.value
const closeMenu = () => isMenuOpen.value = false

// Contact Form
const form = ref({ name: '', email: '', phone: '', message: '', website: '' })
const status = ref<'idle' | 'sending' | 'success' | 'error'>('idle')
const feedback = ref('')

function submitForm() {
  if (form.value.website) return // Honeypot
  status.value = 'sending'
  
  const recipient = cleanString(b.value?.emails?.[0]) || 'contact@rezacroofing.com' // Fallback
  const subject = encodeURIComponent(`Enquiry from ${form.value.name} via the website`)
  const body = encodeURIComponent(`Name: ${form.value.name}\nEmail: ${form.value.email}\nPhone: ${form.value.phone}\n\nMessage:\n${form.value.message}`)
  
  const mailtoLink = `mailto:${recipient}?subject=${subject}&body=${body}`
  
  window.location.href = mailtoLink
  
  status.value = 'success'
  feedback.value = `Your email app should have opened. If it did not, contact us directly at ${recipient}.`
}

// Helpers
const reviews = computed(() => safeArray(b.value?.user_reviews))
const hasReviews = computed(() => reviews.value.length > 0)
const rating = computed(() => b.value?.review_rating || 0)
const reviewCount = computed(() => b.value?.review_count || 0)

const currentYear = new Date().getFullYear()
</script>

<template>
  <div class="min-h-screen bg-white text-gray-900 font-sans" style="--brand: #1e40af; --brand-dark: #1e3a8a; --brand-soft: #dbeafe; --brand-ink: #1e3a8a;">
    <a href="#main" class="sr-only focus:not-sr-only focus:fixed focus:top-4 focus:left-4 z-50 p-4 bg-(--brand) text-white">Skip to content</a>
    
    <!-- Header -->
    <header class="sticky top-0 z-40 bg-white border-b border-gray-100">
      <nav class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 h-16 flex items-center justify-between">
        <a href="#" class="text-xl font-bold text-(--brand-ink)">{{ businessName }}</a>
        
        <!-- Desktop Nav -->
        <div class="hidden md:flex items-center gap-6">
          <a href="#about" class="text-sm hover:text-(--brand-ink)">About</a>
          <a href="#services" class="text-sm hover:text-(--brand-ink)">Services</a>
          <a href="#reviews" class="text-sm hover:text-(--brand-ink)">Reviews</a>
          <a href="#contact" class="text-sm hover:text-(--brand-ink)">Contact</a>
          <UButton :to="`tel:${cleanString(b.value?.phone)}`" label="Call Now" size="sm" variant="solid" />
        </div>
        
        <!-- Mobile Toggle -->
        <button class="md:hidden p-2" @click="toggleMenu" aria-label="Menu" :aria-expanded="isMenuOpen" aria-controls="mobile-menu">
          <UIcon name="i-lucide-menu" class="size-6" />
        </button>
      </nav>
      
      <!-- Mobile Menu -->
      <div v-if="isMenuOpen" id="mobile-menu" class="md:hidden border-t border-gray-100 p-4 bg-white flex flex-col gap-4" @click="closeMenu">
        <a href="#about" class="text-lg">About</a>
        <a href="#services" class="text-lg">Services</a>
        <a href="#reviews" class="text-lg">Reviews</a>
        <a href="#contact" class="text-lg">Contact</a>
      </div>
    </header>

    <main id="main">
      <!-- Hero -->
      <section class="py-16 md:py-24 bg-(--brand-soft)">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 grid md:grid-cols-2 gap-12 items-center">
          <div>
            <h1 class="text-4xl md:text-5xl font-extrabold text-gray-900 mb-6 leading-tight">{{ businessName }}</h1>
            <p class="text-xl text-gray-600 mb-8">Professional roofing services in {{ city }}. Quality craftsmanship for your peace of mind.</p>
            <div class="flex flex-wrap gap-4">
              <UButton label="Contact Us" to="#contact" size="lg" variant="solid" />
              <UButton label="Get Directions" :to="`https://www.google.com/maps/dir/?api=1&destination=${b.value?.latitude},${b.value?.longitude || b.value?.longtitude}`" target="_blank" size="lg" variant="outline" />
            </div>
            <div v-if="hasReviews" class="mt-8 flex items-center gap-2">
              <div class="flex text-yellow-400">
                <UIcon v-for="i in 5" :key="i" name="i-lucide-star" :class="i <= rating ? 'fill-current' : 'text-gray-300'" />
              </div>
              <span class="text-sm font-medium">{{ rating }} ({{ reviewCount }} reviews)</span>
            </div>
          </div>
          <div class="aspect-video bg-gray-200 rounded-2xl overflow-hidden shadow-md">
            <img v-if="b.value?.thumbnail" :src="b.value?.thumbnail" :alt="businessName" class="w-full h-full object-cover" referrerpolicy="no-referrer" decoding="async" fetchpriority="high" @error="$event.target.style.display='none'" />
            <div v-else class="w-full h-full flex items-center justify-center text-gray-400">Image unavailable</div>
          </div>
        </div>
      </section>

      <!-- Highlights -->
      <section class="py-8 border-b border-gray-100">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 flex flex-wrap gap-x-8 gap-y-4">
          <div class="flex items-center gap-2 text-sm"><UIcon name="i-lucide-map-pin" class="text-(--brand-ink)" /> {{ cleanString(b.value?.complete_address?.street) }}, {{ city }}</div>
          <div class="flex items-center gap-2 text-sm"><UIcon name="i-lucide-phone" class="text-(--brand-ink)" /> {{ cleanString(b.value?.phone) }}</div>
          <div class="flex items-center gap-2 text-sm"><UIcon name="i-lucide-tag" class="text-(--brand-ink)" /> {{ category }}</div>
        </div>
      </section>

      <!-- About -->
      <section id="about" class="py-16">
        <div class="max-w-3xl mx-auto px-4 sm:px-6 lg:px-8">
          <h2 class="text-3xl font-bold mb-6">About Us</h2>
          <p class="text-gray-600 leading-relaxed text-lg">
            {{ businessName }} is dedicated to providing high-quality roofing solutions for residential and commercial properties in {{ city }} and the surrounding areas. We pride ourselves on our commitment to craftsmanship, reliability, and customer satisfaction.
          </p>
        </div>
      </section>

      <!-- Services -->
      <section id="services" class="py-16 bg-gray-50">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <h2 class="text-3xl font-bold mb-12 text-center">Our Services</h2>
          <div class="grid md:grid-cols-3 gap-8">
            <div class="p-6 bg-white rounded-xl shadow-sm border border-gray-100">
              <UIcon name="i-lucide-home" class="size-8 text-(--brand-ink) mb-4" />
              <h3 class="font-bold text-lg mb-2">Roof Inspection</h3>
              <p class="text-sm text-gray-600">Comprehensive checks to ensure your roof is in top condition and identify potential issues early.</p>
            </div>
            <div class="p-6 bg-white rounded-xl shadow-sm border border-gray-100">
              <UIcon name="i-lucide-wrench" class="size-8 text-(--brand-ink) mb-4" />
              <h3 class="font-bold text-lg mb-2">Roof Repair</h3>
              <p class="text-sm text-gray-600">Expert repairs for all types of roofing problems, from leaks to damaged shingles and flashing.</p>
            </div>
            <div class="p-6 bg-white rounded-xl shadow-sm border border-gray-100">
              <UIcon name="i-lucide-plus-circle" class="size-8 text-(--brand-ink) mb-4" />
              <h3 class="font-bold text-lg mb-2">Roof Replacement</h3>
              <p class="text-sm text-gray-600">High-quality materials and professional installation for complete roof replacements.</p>
            </div>
          </div>
        </div>
      </section>

      <!-- Reviews -->
      <section v-if="hasReviews" id="reviews" class="py-16">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <h2 class="text-3xl font-bold mb-12 text-center">Selected Reviews</h2>
          <div class="grid md:grid-cols-2 gap-8">
            <div v-for="review in reviews.slice(0, 6)" :key="review.review_id" class="p-6 bg-white rounded-xl border border-gray-100 shadow-sm">
              <div class="flex items-center gap-4 mb-4">
                <UAvatar :src="review.ProfilePicture" :alt="review.Name" size="md" />
                <div>
                  <p class="font-bold">{{ review.Name }}</p>
                  <div class="flex text-yellow-400 text-xs">
                    <UIcon v-for="i in 5" :key="i" name="i-lucide-star" :class="i <= review.Rating ? 'fill-current' : 'text-gray-300'" />
                  </div>
                </div>
              </div>
              <p class="text-gray-600 text-sm italic">{{ review.text_original || review.Description || 'Great service!' }}</p>
            </div>
          </div>
        </div>
      </section>

      <!-- Contact -->
      <section id="contact" class="py-16 bg-gray-50">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 grid md:grid-cols-2 gap-12">
          <div>
            <h2 class="text-3xl font-bold mb-6">Get In Touch</h2>
            <p class="mb-8 text-gray-600">Ready to discuss your roofing needs? Contact us today.</p>
            <div class="space-y-4">
              <div class="flex items-center gap-3"><UIcon name="i-lucide-phone" class="text-(--brand-ink)" /> {{ cleanString(b.value?.phone) }}</div>
              <div class="flex items-center gap-3"><UIcon name="i-lucide-map-pin" class="text-(--brand-ink)" /> {{ cleanString(b.value?.complete_address?.street) }}, {{ city }}, {{ cleanString(b.value?.complete_address?.state) }}</div>
            </div>
          </div>
          
          <form @submit.prevent="submitForm" class="p-8 bg-white rounded-xl shadow-sm border border-gray-100">
            <input type="hidden" name="website" v-model="form.website" tabindex="-1" autocomplete="off" aria-hidden="true" />
            <div class="grid gap-4">
              <div>
                <label for="name" class="block text-sm font-medium mb-1">Name</label>
                <input id="name" v-model="form.name" required maxlength="100" class="w-full p-2 border rounded-md" />
              </div>
              <div>
                <label for="email" class="block text-sm font-medium mb-1">Email</label>
                <input id="email" type="email" v-model="form.email" required maxlength="254" class="w-full p-2 border rounded-md" />
              </div>
              <div>
                <label for="message" class="block text-sm font-medium mb-1">Message</label>
                <textarea id="message" v-model="form.message" required maxlength="2000" class="w-full p-2 border rounded-md h-32" />
              </div>
              <p class="text-xs text-gray-500">This form opens your email app with your message ready to send.</p>
              <UButton type="submit" label="Send Message" :disabled="status === 'sending'" />
              <p v-if="status === 'success'" class="text-sm text-(--brand-ink)" aria-live="polite">{{ feedback }}</p>
            </div>
          </form>
        </div>
      </section>
    </main>

    <!-- Footer -->
    <footer class="py-8 border-t border-gray-100 text-center text-sm text-gray-500">
      <p>&copy; {{ currentYear }} {{ businessName }}. All rights reserved.</p>
    </footer>

    <!-- Mobile Sticky Action Bar -->
    <div class="md:hidden fixed bottom-0 left-0 right-0 p-4 bg-white border-t border-gray-100 flex gap-4 pb-[env(safe-area-inset-bottom)] z-30">
      <UButton :to="`tel:${cleanString(b.value?.phone)}`" label="Call" icon="i-lucide-phone" variant="solid" class="flex-1" />
      <UButton :to="`https://www.google.com/maps/dir/?api=1&destination=${b.value?.latitude},${b.value?.longitude || b.value?.longtitude}`" target="_blank" label="Directions" icon="i-lucide-map-pin" variant="outline" class="flex-1" />
    </div>
  </div>
</template>

<style>
.scroll-smooth {
  scroll-behavior: smooth;
}
</style>
