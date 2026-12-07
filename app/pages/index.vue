
<script setup lang="ts">
import { ref, computed, onMounted } from 'vue'

definePageMeta({
  colorMode: 'light'
})

const { data: live } = await useFetch('/api/info.json', {
  default: () => null
})

const b = computed(() => live.value || {})

// Defensive helpers
function cleanString(value: unknown): string {
  if (typeof value !== 'string') return ''
  const result = value.trim().replace(/\s+/g, ' ')
  if (!result || result.toLowerCase() === 'n/a') return ''
  return result
}

function safeArray<T = unknown>(value: unknown): T[] {
  return Array.isArray(value) ? (value as T[]) : []
}

// Business data computed properties
const title = computed(() => cleanString(b.value?.title) || 'Urooj Dental Clinic')
const category = computed(() => cleanString(b.value?.category) || 'Dentist')
const phone = computed(() => cleanString(b.value?.phone) || '+92 300 2976346')
const address = computed(() => cleanString(b.value?.address) || '13 B PUNJAB, COLONY Delhi Colony, Karachi, 75600, Pakistan')
const city = computed(() => cleanString(b.value?.complete_address?.city) || 'Karachi')
const rating = computed(() => Number(b.value?.review_rating) || 5)
const reviewCount = computed(() => Number(b.value?.review_count) || 1)
const thumbnail = computed(() => cleanString(b.value?.thumbnail) || '')

const rawReviews = computed(() => {
  const reviews = safeArray(b.value?.user_reviews)
  const extended = safeArray(b.value?.user_reviews_extended)
  return [...reviews, ...extended]
})

const reviews = computed(() => {
  const map = new Map()
  for (const r of rawReviews.value) {
    if (r && typeof r === 'object') {
      const id = (r as any).review_id || (r as any).Name || Math.random().toString()
      const text = cleanString((r as any).text_original || (r as any).Description)
      if (text && !map.has(id)) {
        map.set(id, {
          name: cleanString((r as any).Name) || 'Patient',
          rating: Number((r as any).Rating) || 5,
          text,
          date: cleanString((r as any).published_at)?.split('T')[0] || cleanString((r as any).When) || 'Recently',
          picture: cleanString((r as any).ProfilePicture)
        })
      }
    }
  }
  return Array.from(map.values())
})

const hours = computed(() => {
  const oh = b.value?.open_hours
  if (!oh || typeof oh !== 'object') return {}
  return oh as Record<string, string[]>
})

const latitude = computed(() => {
  const lat = Number(b.value?.latitude)
  return Number.isFinite(lat) ? lat : 24.8317097
})

const longitude = computed(() => {
  const lon = Number(b.value?.longitude ?? b.value?.longtitude)
  return Number.isFinite(lon) ? lon : 67.046767
})

const googleMapsEmbedUrl = computed(() => {
  return `https://maps.google.com/maps?q=${latitude.value},${longitude.value}&z=15&output=embed`
})

const directionsUrl = computed(() => {
  return `https://www.google.com/maps/dir/?api=1&destination=${encodeURIComponent(address.value)}`
})

// SEO & Metadata
useSeoMeta({
  title: `${title.value} | ${category.value} in ${city.value}`,
  description: `Professional dental care services at ${title.value} in ${city.value}. Contact us for appointments and dental consultations.`,
  ogTitle: `${title.value} | ${category.value} in ${city.value}`,
  ogDescription: `Professional dental care services at ${title.value} in ${city.value}. Contact us for appointments and dental consultations.`,
  ogType: 'website',
  twitterCard: 'summary_large_image',
  twitterTitle: `${title.value} | ${category.value} in ${city.value}`,
  twitterDescription: `Professional dental care services at ${title.value} in ${city.value}. Contact us for appointments and dental consultations.`
})

useHead({
  htmlAttrs: {
    lang: 'en',
    class: 'scroll-smooth'
  }
})

// Mandatory Open Graph Images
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
    name: title.value,
    image: thumbnail.value,
    telephone: phone.value,
    address: {
      '@type': 'PostalAddress',
      streetAddress: cleanString(b.value?.complete_address?.street) || address.value,
      addressLocality: city.value,
      postalCode: cleanString(b.value?.complete_address?.postal_code) || '75600',
      addressCountry: cleanString(b.value?.complete_address?.country) || 'PK'
    },
    geo: {
      '@type': 'GeoCoordinates',
      latitude: latitude.value,
      longitude: longitude.value
    },
    priceRange: '$$',
    aggregateRating: {
      '@type': 'AggregateRating',
      ratingValue: rating.value,
      reviewCount: reviewCount.value
    }
  })
])

// Mobile Menu State
const mobileMenuOpen = ref(false)
const closeMobileMenu = () => {
  mobileMenuOpen.value = false
}

// Today highlighting
const todayName = ref('')
onMounted(() => {
  const days = ['Sunday', 'Monday', 'Tuesday', 'Wednesday', 'Thursday', 'Friday', 'Saturday']
  const d = new Date()
  todayName.value = days[d.getDay()] || ''
})

// Contact Form State
const form = ref({
  name: '',
  email: '',
  phone: '',
  message: '',
  website: '' // honeypot
})
const formStatus = ref<'idle' | 'sending' | 'success' | 'error'>('idle')
const formMessage = ref('')

function handleContactSubmit() {
  if (form.value.website) {
    // Honeypot triggered
    formStatus.value = 'success'
    formMessage.value = 'Your message has been prepared.'
    return
  }

  const name = cleanString(form.value.name)
  const email = cleanString(form.value.email)
  const phoneVal = cleanString(form.value.phone)
  const message = cleanString(form.value.message)

  if (!name || !email || !message) {
    formStatus.value = 'error'
    formMessage.value = 'Please fill in all required fields.'
    return
  }

  if (name.length > 100 || email.length > 254 || message.length > 2000) {
    formStatus.value = 'error'
    formMessage.value = 'Input exceeds maximum allowed length.'
    return
  }

  const emailRegex = /^[^\s@]+@[^\s@]+\.[^\s@]+$/
  if (!emailRegex.test(email)) {
    formStatus.value = 'error'
    formMessage.value = 'Please provide a valid email address.'
    return
  }

  formStatus.value = 'sending'

  const recipient = 'info@uroojdental.example' // Fallback / placeholder contact email if none supplied
  const subject = encodeURIComponent(`Enquiry from ${name} via website`)
  const body = encodeURIComponent(`Name: ${name}\nEmail: ${email}\nPhone: ${phoneVal || 'Not provided'}\n\nMessage:\n${message}`)

  const mailtoUrl = `mailto:${recipient}?subject=${subject}&body=${body}`

  try {
    window.location.href = mailtoUrl
    formStatus.value = 'success'
    formMessage.value = `Your email app should have opened. If it did not, please contact us directly at ${phone.value}.`
  } catch {
    formStatus.value = 'error'
    formMessage.value = 'Could not open your email application. Please call us directly.'
  }
}
</script>

<template>
  <div class="min-h-dvh bg-neutral-50 text-neutral-900 font-sans selection:bg-cyan-100 selection:text-cyan-900 [--brand:#0891b2] [--brand-dark:#0e7490] [--brand-soft:#ecfeff] [--brand-ink:#164e63]">
    <!-- Skip to content link -->
    <a href="#main-content" class="sr-only focus:not-sr-only focus:absolute focus:z-50 focus:p-4 focus:bg-white focus:text-neutral-900 shadow-md">
      Skip to content
    </a>

    <!-- Header -->
    <header class="sticky top-0 z-40 bg-white/95 backdrop-blur-md border-b border-neutral-200">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 h-20 flex items-center justify-between">
        <a href="#" class="flex items-center gap-3 group">
          <div class="size-10 rounded-xl bg-(--brand-soft) text-(--brand) flex items-center justify-center font-bold text-xl transition-transform group-hover:scale-105">
            UD
          </div>
          <div>
            <span class="font-semibold text-lg tracking-tight block text-neutral-900">{{ title }}</span>
            <span class="text-xs text-neutral-500 uppercase tracking-wider block">{{ category }}</span>
          </div>
        </a>

        <!-- Desktop Navigation -->
        <nav class="hidden md:flex items-center gap-8 text-sm font-medium text-neutral-600">
          <a href="#about" class="hover:text-(--brand) transition-colors">About</a>
          <a href="#services" class="hover:text-(--brand) transition-colors">Services</a>
          <a href="#reviews" class="hover:text-(--brand) transition-colors">Reviews</a>
          <a href="#hours" class="hover:text-(--brand) transition-colors">Hours</a>
          <a href="#location" class="hover:text-(--brand) transition-colors">Location</a>
          <a href="#faq" class="hover:text-(--brand) transition-colors">FAQ</a>
        </nav>

        <div class="hidden md:flex items-center gap-4">
          <a :href="`tel:${phone}`" class="inline-flex items-center gap-2 text-sm font-semibold text-neutral-700 hover:text-(--brand) transition-colors">
            <UIcon name="i-lucide-phone" class="size-4 text-(--brand)" />
            <span>{{ phone }}</span>
          </a>
          <UButton as="a" href="#contact" class="bg-(--brand) hover:bg-(--brand-dark) text-white font-medium px-5 py-2.5 rounded-xl shadow-xs transition-all">
            Book Appointment
          </UButton>
        </div>

        <!-- Mobile Menu Button -->
        <button
          type="button"
          class="md:hidden p-2 rounded-xl text-neutral-700 hover:bg-neutral-100 focus:outline-hidden focus:ring-2 focus:ring-(--brand)"
          :aria-expanded="mobileMenuOpen"
          aria-controls="mobile-menu"
          aria-label="Toggle navigation menu"
          @click="mobileMenuOpen = !mobileMenuOpen"
        >
          <UIcon :name="mobileMenuOpen ? 'i-lucide-x' : 'i-lucide-menu'" class="size-6" />
        </button>
      </div>

      <!-- Mobile Menu Dropdown -->
      <div v-if="mobileMenuOpen" id="mobile-menu" class="md:hidden border-b border-neutral-200 bg-white px-4 py-6 space-y-4">
        <nav class="flex flex-col space-y-3 font-medium text-neutral-700">
          <a href="#about" class="px-3 py-2 rounded-lg hover:bg-neutral-50" @click="closeMobileMenu">About</a>
          <a href="#services" class="px-3 py-2 rounded-lg hover:bg-neutral-50" @click="closeMobileMenu">Services</a>
          <a href="#reviews" class="px-3 py-2 rounded-lg hover:bg-neutral-50" @click="closeMobileMenu">Reviews</a>
          <a href="#hours" class="px-3 py-2 rounded-lg hover:bg-neutral-50" @click="closeMobileMenu">Hours</a>
          <a href="#location" class="px-3 py-2 rounded-lg hover:bg-neutral-50" @click="closeMobileMenu">Location</a>
          <a href="#faq" class="px-3 py-2 rounded-lg hover:bg-neutral-50" @click="closeMobileMenu">FAQ</a>
        </nav>
        <div class="pt-4 border-t border-neutral-100 flex flex-col gap-3">
          <a :href="`tel:${phone}`" class="flex items-center gap-2 text-sm font-semibold text-neutral-800 px-3 py-2">
            <UIcon name="i-lucide-phone" class="size-4 text-(--brand)" />
            <span>{{ phone }}</span>
          </a>
          <UButton as="a" href="#contact" class="w-full justify-center bg-(--brand) hover:bg-(--brand-dark) text-white font-medium py-3 rounded-xl shadow-xs" @click="closeMobileMenu">
            Book Appointment
          </UButton>
        </div>
      </div>
    </header>

    <main id="main-content">
      <!-- Hero Section -->
      <section class="relative overflow-hidden bg-white pt-16 pb-24 lg:pt-24 lg:pb-32 border-b border-neutral-200">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-1 lg:grid-cols-12 gap-12 lg:gap-8 items-center">
            <div class="lg:col-span-7 space-y-8">
              <div class="inline-flex items-center gap-2 px-3.5 py-1.5 rounded-full bg-(--brand-soft) text-(--brand-ink) text-xs font-semibold tracking-wide uppercase">
                <UIcon name="i-lucide-award" class="size-4" />
                <span>Trusted Dental Care in {{ city }}</span>
              </div>
              <h1 class="text-4xl sm:text-5xl lg:text-6xl font-bold tracking-tight text-neutral-900 text-balance leading-[1.1]">
                Your Smile, Our Priority at {{ title }}
              </h1>
              <p class="text-lg text-neutral-600 text-pretty max-w-2xl leading-relaxed">
                Professional and gentle dental care services tailored to your needs. Visit our clinic in {{ city }} for reliable treatments, expert consultations, and a comfortable experience.
              </p>
              
              <!-- Review badge -->
              <div v-if="rating" class="flex items-center gap-4 py-2">
                <div class="flex items-center text-amber-400">
                  <UIcon v-for="i in 5" :key="i" name="i-lucide-star" class="size-5 fill-current" />
                </div>
                <div class="text-sm font-medium text-neutral-700">
                  <span class="font-bold text-neutral-900">{{ rating.toFixed(1) }}</span> rating based on <span class="font-bold text-neutral-900">{{ reviewCount }}</span> Google review{{ reviewCount === 1 ? '' : 's' }}
                </div>
              </div>

              <div class="flex flex-col sm:flex-row items-stretch sm:items-center gap-4 pt-2">
                <UButton as="a" href="#contact" class="bg-(--brand) hover:bg-(--brand-dark) text-white font-medium px-8 py-4 rounded-xl shadow-md text-center justify-center transition-transform hover:-translate-y-0.5">
                  Book an Appointment
                </UButton>
                <UButton as="a" :href="`tel:${phone}`" variant="outline" class="border-neutral-300 hover:bg-neutral-50 text-neutral-800 font-medium px-8 py-4 rounded-xl text-center justify-center">
                  Call {{ phone }}
                </UButton>
              </div>
            </div>

            <!-- Hero Image / Visual -->
            <div class="lg:col-span-5 relative">
              <div class="relative mx-auto max-w-md lg:max-w-none">
                <div class="aspect-4/5 rounded-3xl overflow-hidden shadow-2xl bg-neutral-100 border border-neutral-200">
                  <img
                    v-if="thumbnail"
                    :src="thumbnail"
                    :alt="title"
                    class="w-full h-full object-cover"
                    loading="eager"
                    fetchpriority="high"
                  />
                  <div v-else class="w-full h-full flex flex-col items-center justify-center p-8 text-neutral-400 bg-(--brand-soft)">
                    <UIcon name="i-lucide-stethoscope" class="size-20 text-(--brand) mb-4 opacity-80" />
                    <span class="text-sm font-medium text-(--brand-ink)">Professional Dental Clinic</span>
                  </div>
                </div>
                <!-- Floating Card -->
                <div class="absolute -bottom-6 -left-6 bg-white p-4 rounded-2xl shadow-xl border border-neutral-100 max-w-xs hidden sm:flex items-center gap-4">
                  <div class="size-12 rounded-xl bg-(--brand-soft) text-(--brand) flex items-center justify-center shrink-0">
                    <UIcon name="i-lucide-clock" class="size-6" />
                  </div>
                  <div>
                    <span class="text-xs font-semibold text-neutral-400 uppercase tracking-wider block">Open Daily</span>
                    <span class="text-sm font-bold text-neutral-900">Flexible Evening Hours</span>
                  </div>
                </div>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Highlights Section -->
      <section class="py-12 bg-white border-b border-neutral-200">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-2 md:grid-cols-4 gap-6 text-center">
            <div class="p-6 rounded-2xl bg-neutral-50 border border-neutral-100">
              <div class="text-(--brand) font-bold text-3xl mb-1">{{ rating.toFixed(1) }} / 5</div>
              <div class="text-sm font-medium text-neutral-600">Patient Rating</div>
            </div>
            <div class="p-6 rounded-2xl bg-neutral-50 border border-neutral-100">
              <div class="text-(--brand) font-bold text-3xl mb-1">{{ reviewCount }}</div>
              <div class="text-sm font-medium text-neutral-600">Verified Review{{ reviewCount === 1 ? '' : 's' }}</div>
            </div>
            <div class="p-6 rounded-2xl bg-neutral-50 border border-neutral-100">
              <div class="text-(--brand) font-bold text-3xl mb-1">{{ category }}</div>
              <div class="text-sm font-medium text-neutral-600">Specialized Care</div>
            </div>
            <div class="p-6 rounded-2xl bg-neutral-50 border border-neutral-100">
              <div class="text-(--brand) font-bold text-3xl mb-1">{{ city }}</div>
              <div class="text-sm font-medium text-neutral-600">Convenient Location</div>
            </div>
          </div>
        </div>
      </section>

      <!-- About Section -->
      <section id="about" class="py-24 bg-neutral-50 scroll-mt-20">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-1 lg:grid-cols-12 gap-12 items-center">
            <div class="lg:col-span-6 space-y-6">
              <div class="inline-flex items-center gap-2 px-3 py-1 rounded-full bg-(--brand-soft) text-(--brand-ink) text-xs font-semibold uppercase tracking-wider">
                About Our Practice
              </div>
              <h2 class="text-3xl sm:text-4xl font-bold tracking-tight text-neutral-900">
                Committed to Your Oral Health and Comfort
              </h2>
              <p class="text-lg text-neutral-600 leading-relaxed">
                Located in {{ address }}, <strong class="text-neutral-900 font-semibold">{{ title }}</strong> provides professional dental services designed to keep your smile healthy and bright. Our dedicated approach focuses on patient comfort, thorough examinations, and reliable treatments.
              </p>
              <div class="space-y-4 pt-2">
                <div class="flex items-start gap-3">
                  <div class="size-6 rounded-full bg-(--brand-soft) text-(--brand) flex items-center justify-center shrink-0 mt-1">
                    <UIcon name="i-lucide-check" class="size-4" />
                  </div>
                  <div>
                    <h3 class="font-semibold text-neutral-900">Professional Consultations</h3>
                    <p class="text-sm text-neutral-600">Thorough assessments for all your dental needs.</p>
                  </div>
                </div>
                <div class="flex items-start gap-3">
                  <div class="size-6 rounded-full bg-(--brand-soft) text-(--brand) flex items-center justify-center shrink-0 mt-1">
                    <UIcon name="i-lucide-check" class="size-4" />
                  </div>
                  <div>
                    <h3 class="font-semibold text-neutral-900">Patient-Centric Approach</h3>
                    <p class="text-sm text-neutral-600">Focused on ensuring a comfortable and stress-free clinic experience.</p>
                  </div>
                </div>
                <div class="flex items-start gap-3">
                  <div class="size-6 rounded-full bg-(--brand-soft) text-(--brand) flex items-center justify-center shrink-0 mt-1">
                    <UIcon name="i-lucide-check" class="size-4" />
                  </div>
                  <div>
                    <h3 class="font-semibold text-neutral-900">Accessible Location</h3>
                    <p class="text-sm text-neutral-600">Conveniently situated in {{ city }} with flexible evening hours.</p>
                  </div>
                </div>
              </div>
            </div>
            <div class="lg:col-span-6">
              <div class="bg-white p-8 rounded-3xl shadow-xl border border-neutral-200 space-y-6">
                <h3 class="text-xl font-bold text-neutral-900 border-b border-neutral-100 pb-4">Practice Overview</h3>
                <div class="space-y-4 text-sm text-neutral-600">
                  <div class="flex justify-between py-2 border-b border-neutral-100">
                    <span class="font-medium text-neutral-700">Primary Specialty</span>
                    <span class="text-neutral-900 font-semibold">{{ category }}</span>
                  </div>
                  <div class="flex justify-between py-2 border-b border-neutral-100">
                    <span class="font-medium text-neutral-700">Phone Contact</span>
                    <a :href="`tel:${phone}`" class="text-(--brand) font-semibold hover:underline">{{ phone }}</a>
                  </div>
                  <div class="flex justify-between py-2 border-b border-neutral-100">
                    <span class="font-medium text-neutral-700">Location</span>
                    <span class="text-neutral-900 text-right max-w-xs">{{ address }}</span>
                  </div>
                  <div class="flex justify-between py-2">
                    <span class="font-medium text-neutral-700">Review Rating</span>
                    <span class="text-amber-500 font-bold flex items-center gap-1">
                      <UIcon name="i-lucide-star" class="size-4 fill-current" />
                      {{ rating.toFixed(1) }} / 5.0
                    </span>
                  </div>
                </div>
                <UButton as="a" href="#contact" class="w-full justify-center bg-(--brand) hover:bg-(--brand-dark) text-white font-medium py-3 rounded-xl">
                  Schedule Your Visit
                </UButton>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Services Section -->
      <section id="services" class="py-24 bg-white scroll-mt-20 border-b border-neutral-200">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center max-w-3xl mx-auto space-y-4 mb-16">
            <div class="inline-flex items-center gap-2 px-3 py-1 rounded-full bg-(--brand-soft) text-(--brand-ink) text-xs font-semibold uppercase tracking-wider">
              Our Services
            </div>
            <h2 class="text-3xl sm:text-4xl font-bold tracking-tight text-neutral-900">
              Professional Dental Care Services
            </h2>
            <p class="text-neutral-600 text-lg">
              Dedicated dental solutions tailored to maintain your oral health and well-being.
            </p>
          </div>

          <div class="grid grid-cols-1 md:grid-cols-3 gap-8">
            <div class="p-8 rounded-3xl bg-neutral-50 border border-neutral-200/80 hover:border-(--brand) transition-all space-y-4">
              <div class="size-14 rounded-2xl bg-(--brand-soft) text-(--brand) flex items-center justify-center font-bold">
                <UIcon name="i-lucide-smile" class="size-7" />
              </div>
              <h3 class="text-xl font-bold text-neutral-900">Dental Examinations</h3>
              <p class="text-neutral-600 text-sm leading-relaxed">
                Comprehensive assessments of your dental and oral health to identify potential issues early and keep your smile shining.
              </p>
            </div>

            <div class="p-8 rounded-3xl bg-neutral-50 border border-neutral-200/80 hover:border-(--brand) transition-all space-y-4">
              <div class="size-14 rounded-2xl bg-(--brand-soft) text-(--brand) flex items-center justify-center font-bold">
                <UIcon name="i-lucide-shield-check" class="size-7" />
              </div>
              <h3 class="text-xl font-bold text-neutral-900">Preventive Care</h3>
              <p class="text-neutral-600 text-sm leading-relaxed">
                Professional cleaning, check-ups, and guidance on maintaining optimal daily oral hygiene practices.
              </p>
            </div>

            <div class="p-8 rounded-3xl bg-neutral-50 border border-neutral-200/80 hover:border-(--brand) transition-all space-y-4">
              <div class="size-14 rounded-2xl bg-(--brand-soft) text-(--brand) flex items-center justify-center font-bold">
                <UIcon name="i-lucide-heart-pulse" class="size-7" />
              </div>
              <h3 class="text-xl font-bold text-neutral-900">Restorative Treatments</h3>
              <p class="text-neutral-600 text-sm leading-relaxed">
                Reliable treatments to restore dental function, relieve discomfort, and enhance your natural smile.
              </p>
            </div>
          </div>
        </div>
      </section>

      <!-- Reviews Section -->
      <section v-if="reviews.length > 0" id="reviews" class="py-24 bg-neutral-50 scroll-mt-20 border-b border-neutral-200">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center max-w-3xl mx-auto space-y-4 mb-16">
            <div class="inline-flex items-center gap-2 px-3 py-1 rounded-full bg-(--brand-soft) text-(--brand-ink) text-xs font-semibold uppercase tracking-wider">
              Patient Feedback
            </div>
            <h2 class="text-3xl sm:text-4xl font-bold tracking-tight text-neutral-900">
              Selected Reviews
            </h2>
            <p class="text-neutral-600 text-lg">
              Read what our patients have to say about their experience at {{ title }}.
            </p>
          </div>

          <div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-8">
            <div v-for="(review, index) in reviews" :key="index" class="bg-white p-8 rounded-3xl shadow-md border border-neutral-200/80 flex flex-col justify-between space-y-6">
              <div class="space-y-4">
                <div class="flex items-center justify-between">
                  <div class="flex items-center text-amber-400">
                    <UIcon v-for="i in review.rating" :key="i" name="i-lucide-star" class="size-4 fill-current" />
                  </div>
                  <span class="text-xs text-neutral-400 font-medium">{{ review.date }}</span>
                </div>
                <p class="text-neutral-700 italic text-sm leading-relaxed">
                  "{{ review.text }}"
                </p>
              </div>
              <div class="flex items-center gap-3 pt-4 border-t border-neutral-100">
                <div v-if="review.picture" class="size-10 rounded-full overflow-hidden bg-neutral-100 shrink-0">
                  <img :src="review.picture" :alt="review.name" class="w-full h-full object-cover" referrerpolicy="no-referrer" loading="lazy" />
                </div>
                <div v-else class="size-10 rounded-full bg-(--brand-soft) text-(--brand) font-bold flex items-center justify-center shrink-0">
                  {{ review.name.charAt(0) }}
                </div>
                <div>
                  <h3 class="font-semibold text-neutral-900 text-sm">{{ review.name }}</h3>
                  <span class="text-xs text-neutral-500">Verified Patient</span>
                </div>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Hours Section -->
      <section id="hours" class="py-24 bg-white scroll-mt-20 border-b border-neutral-200">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-1 lg:grid-cols-12 gap-12 items-center">
            <div class="lg:col-span-5 space-y-6">
              <div class="inline-flex items-center gap-2 px-3 py-1 rounded-full bg-(--brand-soft) text-(--brand-ink) text-xs font-semibold uppercase tracking-wider">
                Clinic Hours
              </div>
              <h2 class="text-3xl sm:text-4xl font-bold tracking-tight text-neutral-900">
                When We Are Open
              </h2>
              <p class="text-neutral-600 text-lg leading-relaxed">
                We offer convenient evening and weekend hours to accommodate your schedule. Please reach out to confirm availability or book an appointment.
              </p>
              <div class="pt-2">
                <UButton as="a" href="#contact" class="bg-(--brand) hover:bg-(--brand-dark) text-white font-medium px-6 py-3 rounded-xl shadow-xs">
                  Book an Appointment
                </UButton>
              </div>
            </div>
            <div class="lg:col-span-7">
              <div class="bg-neutral-50 p-8 rounded-3xl border border-neutral-200 shadow-md">
                <h3 class="text-xl font-bold text-neutral-900 mb-6 pb-4 border-b border-neutral-200">Weekly Schedule</h3>
                <div class="space-y-4">
                  <div
                    v-for="(times, day) in hours"
                    :key="day"
                    class="flex items-center justify-between py-3 border-b border-neutral-200/60 text-sm"
                    :class="{ 'font-bold text-(--brand)': day === todayName }"
                  >
                    <span class="text-neutral-700 flex items-center gap-2">
                      <span v-if="day === todayName" class="size-2 rounded-full bg-(--brand)"></span>
                      {{ day }} <span v-if="day === todayName" class="text-xs font-normal text-neutral-500">(Today)</span>
                    </span>
                    <span class="text-neutral-900 font-medium">
                      {{ Array.isArray(times) && times.length ? times.join(', ') : 'Closed' }}
                    </span>
                  </div>
                </div>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Location Section -->
      <section id="location" class="py-24 bg-neutral-50 scroll-mt-20 border-b border-neutral-200">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center max-w-3xl mx-auto space-y-4 mb-16">
            <div class="inline-flex items-center gap-2 px-3 py-1 rounded-full bg-(--brand-soft) text-(--brand-ink) text-xs font-semibold uppercase tracking-wider">
              Find Us
            </div>
            <h2 class="text-3xl sm:text-4xl font-bold tracking-tight text-neutral-900">
              Our Clinic Location
            </h2>
            <p class="text-neutral-600 text-lg">
              Visit our dental clinic conveniently located in {{ city }}.
            </p>
          </div>

          <div class="grid grid-cols-1 lg:grid-cols-12 gap-8 items-center">
            <div class="lg:col-span-5 space-y-6 bg-white p-8 rounded-3xl shadow-md border border-neutral-200">
              <h3 class="text-xl font-bold text-neutral-900">Contact Information</h3>
              <div class="space-y-4 text-sm text-neutral-600">
                <div class="flex items-start gap-3">
                  <UIcon name="i-lucide-map-pin" class="size-5 text-(--brand) shrink-0 mt-0.5" />
                  <span>{{ address }}</span>
                </div>
                <div class="flex items-center gap-3">
                  <UIcon name="i-lucide-phone" class="size-5 text-(--brand) shrink-0" />
                  <a :href="`tel:${phone}`" class="font-medium text-neutral-900 hover:text-(--brand)">{{ phone }}</a>
                </div>
              </div>
              <div class="pt-4">
                <UButton
                  as="a"
                  :href="directionsUrl"
                  target="_blank"
                  rel="noopener noreferrer"
                  class="w-full justify-center bg-(--brand) hover:bg-(--brand-dark) text-white font-medium py-3 rounded-xl shadow-xs"
                >
                  Get Directions on Google Maps
                </UButton>
              </div>
            </div>

            <div class="lg:col-span-7 h-[400px] rounded-3xl overflow-hidden shadow-md border border-neutral-200 bg-white">
              <iframe
                :src="googleMapsEmbedUrl"
                width="100%"
                height="100%"
                style="border:0;"
                allowfullscreen=""
                loading="lazy"
                referrerpolicy="no-referrer-when-downgrade"
                title="Clinic Location Map"
              ></iframe>
            </div>
          </div>
        </div>
      </section>

      <!-- FAQ Section -->
      <section id="faq" class="py-24 bg-white scroll-mt-20 border-b border-neutral-200">
        <div class="max-w-4xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center space-y-4 mb-16">
            <div class="inline-flex items-center gap-2 px-3 py-1 rounded-full bg-(--brand-soft) text-(--brand-ink) text-xs font-semibold uppercase tracking-wider">
              FAQ
            </div>
            <h2 class="text-3xl sm:text-4xl font-bold tracking-tight text-neutral-900">
              Frequently Asked Questions
            </h2>
            <p class="text-neutral-600 text-lg">
              Find answers to common questions about our clinic, hours, and appointments.
            </p>
          </div>

          <div class="space-y-4">
            <details class="group bg-neutral-50 p-6 rounded-2xl border border-neutral-200 transition-all">
              <summary class="flex justify-between items-center font-semibold text-neutral-900 cursor-pointer list-none">
                <span>How can I book an appointment?</span>
                <UIcon name="i-lucide-chevron-down" class="size-5 text-neutral-500 transition-transform group-open:rotate-180" />
              </summary>
              <p class="mt-4 text-neutral-600 text-sm leading-relaxed">
                You can easily book an appointment by calling us directly at {{ phone }} or by using our contact form on this page to send an enquiry.
              </p>
            </details>

            <details class="group bg-neutral-50 p-6 rounded-2xl border border-neutral-200 transition-all">
              <summary class="flex justify-between items-center font-semibold text-neutral-900 cursor-pointer list-none">
                <span>Where is the clinic located?</span>
                <UIcon name="i-lucide-chevron-down" class="size-5 text-neutral-500 transition-transform group-open:rotate-180" />
              </summary>
              <p class="mt-4 text-neutral-600 text-sm leading-relaxed">
                Our clinic is located at {{ address }}. You can check the location section above for map directions.
              </p>
            </details>

            <details class="group bg-neutral-50 p-6 rounded-2xl border border-neutral-200 transition-all">
              <summary class="flex justify-between items-center font-semibold text-neutral-900 cursor-pointer list-none">
                <span>What are your operating hours?</span>
                <UIcon name="i-lucide-chevron-down" class="size-5 text-neutral-500 transition-transform group-open:rotate-180" />
              </summary>
              <p class="mt-4 text-neutral-600 text-sm leading-relaxed">
                We are open across the week with convenient evening hours. Please check our detailed schedule in the hours section for daily timings.
              </p>
            </details>

            <details class="group bg-neutral-50 p-6 rounded-2xl border border-neutral-200 transition-all">
              <summary class="flex justify-between items-center font-semibold text-neutral-900 cursor-pointer list-none">
                <span>What services do you provide?</span>
                <UIcon name="i-lucide-chevron-down" class="size-5 text-neutral-500 transition-transform group-open:rotate-180" />
              </summary>
              <p class="mt-4 text-neutral-600 text-sm leading-relaxed">
                We specialize in professional dental examinations, preventive care, and restorative treatments tailored to your oral health needs.
              </p>
            </details>
          </div>
        </div>
      </section>

      <!-- Contact Section -->
      <section id="contact" class="py-24 bg-neutral-50 scroll-mt-20">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center max-w-3xl mx-auto space-y-4 mb-16">
            <div class="inline-flex items-center gap-2 px-3 py-1 rounded-full bg-(--brand-soft) text-(--brand-ink) text-xs font-semibold uppercase tracking-wider">
              Get in Touch
            </div>
            <h2 class="text-3xl sm:text-4xl font-bold tracking-tight text-neutral-900">
              Contact Our Clinic
            </h2>
            <p class="text-neutral-600 text-lg">
              Reach out to schedule an appointment or ask any questions.
            </p>
          </div>

          <div class="grid grid-cols-1 lg:grid-cols-12 gap-12">
            <!-- Contact Details Column -->
            <div class="lg:col-span-5 space-y-8">
              <div class="bg-white p-8 rounded-3xl shadow-md border border-neutral-200 space-y-6">
                <h3 class="text-xl font-bold text-neutral-900">Direct Contact</h3>
                <div class="space-y-4 text-sm text-neutral-600">
                  <div class="flex items-start gap-4">
                    <div class="size-10 rounded-xl bg-(--brand-soft) text-(--brand) flex items-center justify-center shrink-0">
                      <UIcon name="i-lucide-phone" class="size-5" />
                    </div>
                    <div>
                      <span class="font-semibold text-neutral-900 block">Phone</span>
                      <a :href="`tel:${phone}`" class="text-(--brand) hover:underline font-medium">{{ phone }}</a>
                    </div>
                  </div>

                  <div class="flex items-start gap-4">
                    <div class="size-10 rounded-xl bg-(--brand-soft) text-(--brand) flex items-center justify-center shrink-0">
                      <UIcon name="i-lucide-map-pin" class="size-5" />
                    </div>
                    <div>
                      <span class="font-semibold text-neutral-900 block">Address</span>
                      <span>{{ address }}</span>
                    </div>
                  </div>
                </div>
              </div>
            </div>

            <!-- Contact Form Column -->
            <div class="lg:col-span-7">
              <div class="bg-white p-8 sm:p-10 rounded-3xl shadow-xl border border-neutral-200">
                <form class="space-y-6" @submit.prevent="handleContactSubmit">
                  <!-- Honeypot -->
                  <div class="hidden" aria-hidden="true">
                    <label for="website">Website</label>
                    <input id="website" v-model="form.website" type="text" tabindex="-1" autocomplete="off" />
                  </div>

                  <div class="grid grid-cols-1 sm:grid-cols-2 gap-6">
                    <div class="space-y-2">
                      <label for="name" class="block text-sm font-semibold text-neutral-700">Your Name <span class="text-red-500">*</span></label>
                      <input
                        id="name"
                        v-model="form.name"
                        type="text"
                        required
                        maxlength="100"
                        autocomplete="name"
                        class="w-full px-4 py-3 rounded-xl border border-neutral-300 focus:outline-hidden focus:ring-2 focus:ring-(--brand) focus:border-transparent text-neutral-900 text-sm"
                        placeholder="John Doe"
                      />
                    </div>

                    <div class="space-y-2">
                      <label for="email" class="block text-sm font-semibold text-neutral-700">Email Address <span class="text-red-500">*</span></label>
                      <input
                        id="email"
                        v-model="form.email"
                        type="email"
                        required
                        maxlength="254"
                        autocomplete="email"
                        class="w-full px-4 py-3 rounded-xl border border-neutral-300 focus:outline-hidden focus:ring-2 focus:ring-(--brand) focus:border-transparent text-neutral-900 text-sm"
                        placeholder="john@example.com"
                      />
                    </div>
                  </div>

                  <div class="space-y-2">
                    <label for="phone-input" class="block text-sm font-semibold text-neutral-700">Phone Number (Optional)</label>
                    <input
                      id="phone-input"
                      v-model="form.phone"
                      type="tel"
                      maxlength="30"
                      autocomplete="tel"
                      class="w-full px-4 py-3 rounded-xl border border-neutral-300 focus:outline-hidden focus:ring-2 focus:ring-(--brand) focus:border-transparent text-neutral-900 text-sm"
                      placeholder="+92 300 0000000"
                    />
                  </div>

                  <div class="space-y-2">
                    <label for="message" class="block text-sm font-semibold text-neutral-700">Message <span class="text-red-500">*</span></label>
                    <textarea
                      id="message"
                      v-model="form.message"
                      required
                      rows="4"
                      maxlength="2000"
                      class="w-full px-4 py-3 rounded-xl border border-neutral-300 focus:outline-hidden focus:ring-2 focus:ring-(--brand) focus:border-transparent text-neutral-900 text-sm"
                      placeholder="Please let us know how we can help you..."
                    ></textarea>
                  </div>

                  <div v-if="formMessage" aria-live="polite" class="p-4 rounded-xl text-sm font-medium" :class="formStatus === 'error' ? 'bg-red-50 text-red-700' : 'bg-(--brand-soft) text-(--brand-ink)'">
                    {{ formMessage }}
                  </div>

                  <div class="space-y-3">
                    <UButton
                      type="submit"
                      :disabled="formStatus === 'sending'"
                      class="w-full justify-center bg-(--brand) hover:bg-(--brand-dark) text-white font-medium py-4 rounded-xl shadow-md text-base"
                    >
                      {{ formStatus === 'sending' ? 'Preparing Email...' : 'Send Enquiry' }}
                    </UButton>
                    <p class="text-xs text-neutral-500 text-center">
                      This form opens your email app with your message ready to send.
                    </p>
                  </div>
                </form>
              </div>
            </div>
          </div>
        </div>
      </section>
    </main>

    <!-- Footer -->
    <footer class="bg-neutral-900 text-neutral-400 py-16 border-t border-neutral-800">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
        <div class="grid grid-cols-1 md:grid-cols-4 gap-12 mb-12">
          <div class="space-y-4 md:col-span-2">
            <div class="flex items-center gap-3">
              <div class="size-10 rounded-xl bg-(--brand) text-white flex items-center justify-center font-bold text-xl">
                UD
              </div>
              <span class="font-bold text-lg text-white">{{ title }}</span>
            </div>
            <p class="text-sm text-neutral-400 max-w-sm leading-relaxed">
              Professional dental care services dedicated to your oral health and comfortable treatments in {{ city }}.
            </p>
          </div>

          <div class="space-y-4">
            <h4 class="font-semibold text-white text-sm">Quick Links</h4>
            <ul class="space-y-2 text-sm">
              <li><a href="#about" class="hover:text-white transition-colors">About</a></li>
              <li><a href="#services" class="hover:text-white transition-colors">Services</a></li>
              <li><a href="#reviews" class="hover:text-white transition-colors">Reviews</a></li>
              <li><a href="#hours" class="hover:text-white transition-colors">Hours</a></li>
              <li><a href="#location" class="hover:text-white transition-colors">Location</a></li>
            </ul>
          </div>

          <div class="space-y-4">
            <h4 class="font-semibold text-white text-sm">Contact</h4>
            <ul class="space-y-2 text-sm">
              <li><a :href="`tel:${phone}`" class="hover:text-white transition-colors">{{ phone }}</a></li>
              <li class="text-neutral-400">{{ address }}</li>
            </ul>
          </div>
        </div>

        <div class="pt-8 border-t border-neutral-800 flex flex-col sm:flex-row items-center justify-between text-xs text-neutral-500 gap-4">
          <p>&copy; {{ new Date().getFullYear() }} {{ title }}. All rights reserved.</p>
          <p>{{ category }} in {{ city }}</p>
        </div>
      </div>
    </footer>

    <!-- Mobile Sticky Action Bar -->
    <div class="md:hidden fixed bottom-0 left-0 right-0 z-30 bg-white/95 backdrop-blur-md border-t border-neutral-200 p-4 pb-[calc(1rem+env(safe-area-inset-bottom))] flex items-center gap-4 shadow-lg">
      <UButton as="a" :href="`tel:${phone}`" variant="outline" class="flex-1 justify-center border-neutral-300 text-neutral-800 font-medium py-3 rounded-xl">
        <UIcon name="i-lucide-phone" class="size-4 mr-2 text-(--brand)" />
        Call Us
      </UButton>
      <UButton as="a" href="#contact" class="flex-1 justify-center bg-(--brand) hover:bg-(--brand-dark) text-white font-medium py-3 rounded-xl shadow-xs">
        Book Visit
      </UButton>
    </div>
  </div>
</template>
