<script setup lang="ts">
import { ref, computed, onMounted, onUnmounted } from 'vue'

definePageMeta({
  colorMode: 'light'
})

// --- Embedded Business Data Fallback ---
const embeddedData = {
  longitude: 67.046767,
  latitude: 24.8317097,
  title: "Urooj Dental clinic",
  category: "Dentist",
  categories: ["Dentist"],
  address: "13 B PUNJAB, COLONY Delhi Colony, Karachi, 75600, Pakistan",
  phone: "+92 300 2976346",
  plus_code: "R2JW+MP Delhi Colony, Karachi, Pakistan",
  review_count: 1,
  review_rating: 5,
  reviews_per_rating: { "1": 0, "2": 0, "3": 0, "4": 0, "5": 1 },
  thumbnail: "https://lh3.googleusercontent.com/grass-cs/AABkmLfU706F6AHQtgHbD7CW1rgSz3vP0K7eAiZJIuhMq8FqE_wUyOejwR6DPupjdWMicXGIjV1BN0y2X4qU23q1n9jmeUEOwfCSJr986W5Cj03lXHg9_uQgF_9Rmlkts2AdoXrOiNAf=w408-h725-k-no",
  timezone: "Asia/Karachi",
  complete_address: {
    borough: "COLONY Delhi Colony",
    street: "13 B PUNJAB",
    city: "Karachi",
    postal_code: "75600",
    state: "",
    country: "PK"
  },
  open_hours: {
    Friday: ["12 AM–11 PM"],
    Monday: ["5–11 PM"],
    Saturday: ["9 AM–11 PM"],
    Sunday: ["1 AM–11 PM"],
    Thursday: ["5:30–10:30 PM"],
    Tuesday: ["5:30–11 PM"],
    Wednesday: ["5:30–11 PM"]
  },
  user_reviews: [
    {
      Name: "M Farooq",
      ProfilePicture: "https://lh3.googleusercontent.com/a/ACg8ocIhlmcAkpGZbzeKDWivrU8Jpz_gnjLh6ADluAvBZ0E1BAx2eQ=s120-c-rp-mo-br100",
      Rating: 5,
      Description: "Good",
      When: "a year ago",
      review_id: "ChZDSUhNMG9nS0VJQ0FnSUNfenEtaWR3EAE",
      source: "Google",
      published_at: "2025-01-16T08:12:27.034258Z",
      text_original: "Good"
    }
  ],
  link: "https://www.google.com/maps/place/Urooj+Dental+clinic/data=!4m7!3m6!1s0x3eb33d8a0757a1dd:0x7f36a1f98db0e11f!8m2!3d24.8317097!4d67.046767"
}

// --- Dynamic Data Source ---
const { data: liveData } = await useFetch('/api/info.json', {
  default: () => null
})

const b = computed(() => {
  return (liveData.value && typeof liveData.value === 'object' && Object.keys(liveData.value).length > 0)
    ? liveData.value
    : embeddedData
})

// --- Utility Helpers ---
function cleanString(val: unknown): string {
  if (typeof val !== 'string') return ''
  const trimmed = val.trim().replace(/\s+/g, ' ')
  return trimmed.toLowerCase() === 'n/a' ? '' : trimmed
}

function safeArray<T = unknown>(val: unknown): T[] {
  return Array.isArray(val) ? (val as T[]) : []
}

// --- Derived State & Metadata ---
const businessTitle = computed(() => cleanString(b.value?.title) || 'Urooj Dental Clinic')
const businessCategory = computed(() => cleanString(b.value?.category) || 'Dentist')
const cityBorough = computed(() => {
  const city = cleanString(b.value?.complete_address?.city)
  const borough = cleanString(b.value?.complete_address?.borough)
  if (borough && city) return `${borough}, ${city}`
  return city || borough || 'Karachi'
})

const fullAddress = computed(() => {
  return cleanString(b.value?.address) || '13 B PUNJAB, Delhi Colony, Karachi, Pakistan'
})

const rawPhone = computed(() => cleanString(b.value?.phone))
const formattedPhone = computed(() => rawPhone.value || '+92 300 2976346')
const telLink = computed(() => rawPhone.value ? `tel:${rawPhone.value.replace(/\s+/g, '')}` : 'tel:+923002976346')

const mapQuery = computed(() => {
  const lat = b.value?.latitude || b.value?.lat
  const lng = b.value?.longitude || b.value?.longtitude || b.value?.lng
  if (typeof lat === 'number' && typeof lng === 'number' && !isNaN(lat) && !isNaN(lng)) {
    return `${lat},${lng}`
  }
  return encodeURIComponent(fullAddress.value)
})

const googleMapsDirUrl = computed(() => {
  const explicitLink = cleanString(b.value?.link)
  if (explicitLink && explicitLink.startsWith('http')) return explicitLink
  return `https://www.google.com/maps/dir/?api=1&destination=${mapQuery.value}`
})

const mapEmbedUrl = computed(() => {
  return `https://maps.google.com/maps?q=${mapQuery.value}&t=&z=16&ie=UTF8&iwloc=&output=embed`
})

// --- SEO Setup ---
const seoTitle = `${businessTitle.value} | Professional ${businessCategory.value} in ${cityBorough.value}`
const seoDescription = `Visit ${businessTitle.value} in ${cityBorough.value} for professional dental care. Rated ${b.value?.review_rating || 5} stars. Call ${formattedPhone.value} to book your appointment.`

useHead({
  htmlAttrs: {
    lang: 'en',
    class: 'scroll-smooth'
  }
})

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

// --- Mandatory Open Graph Declarations ---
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

// --- Schema.org Structured Data ---
useSchemaOrg([
  defineLocalBusiness({
    '@type': 'Dentist',
    name: businessTitle.value,
    address: {
      streetAddress: cleanString(b.value?.complete_address?.street) || '13 B PUNJAB, Delhi Colony',
      addressLocality: cleanString(b.value?.complete_address?.city) || 'Karachi',
      postalCode: cleanString(b.value?.complete_address?.postal_code) || '75600',
      addressCountry: cleanString(b.value?.complete_address?.country) || 'PK'
    },
    telephone: formattedPhone.value,
    geo: {
      latitude: b.value?.latitude || 24.8317097,
      longitude: b.value?.longitude || 67.046767
    },
    aggregateRating: {
      ratingValue: b.value?.review_rating || 5,
      reviewCount: b.value?.review_count || 1
    }
  })
])

// --- Client-Side Date & Time Logic ---
const todayName = ref<string | null>(null)
const currentYear = computed(() => new Date().getFullYear())

onMounted(() => {
  const days = ['Sunday', 'Monday', 'Tuesday', 'Wednesday', 'Thursday', 'Friday', 'Saturday']
  const now = new Date()
  todayName.value = days[now.getDay()]
})

// --- Opening Hours Normalization ---
const daysOrder = ['Monday', 'Tuesday', 'Wednesday', 'Thursday', 'Friday', 'Saturday', 'Sunday']
const normalizedHours = computed(() => {
  const rawHours = b.value?.open_hours || {}
  return daysOrder.map(day => {
    const timeRanges = safeArray(rawHours[day])
    const formattedTimes = timeRanges.map(t => cleanString(t)).filter(Boolean)
    return {
      day,
      times: formattedTimes.length > 0 ? formattedTimes : ['Closed'],
      isToday: todayName.value === day
    }
  })
})

// --- Mobile Navigation Menu ---
const isMobileMenuOpen = ref(false)
function toggleMobileMenu() {
  isMobileMenuOpen.value = !isMobileMenuOpen.value
}
function closeMobileMenu() {
  isMobileMenuOpen.value = false
}

function handleKeydown(e: KeyboardEvent) {
  if (e.key === 'Escape' && isMobileMenuOpen.value) {
    closeMobileMenu()
  }
}

onMounted(() => {
  window.addEventListener('keydown', handleKeydown)
})

onUnmounted(() => {
  window.removeEventListener('keydown', handleKeydown)
})

// --- Contact Form Logic ---
const formState = ref({
  name: '',
  email: '',
  phone: '',
  message: '',
  website: '' // Honeypot field
})

const formStatus = ref<'idle' | 'sending' | 'success' | 'error'>('idle')
const formErrorMessage = ref('')
const formSuccessNotice = ref('')

function validateForm() {
  formErrorMessage.value = ''
  
  const name = formState.value.name.trim()
  const email = formState.value.email.trim()
  const message = formState.value.message.trim()

  if (!name) {
    formErrorMessage.value = 'Please enter your full name.'
    return false
  }
  if (name.length > 100) {
    formErrorMessage.value = 'Name must be 100 characters or fewer.'
    return false
  }

  if (!email || !/^[^\s@]+@[^\s@]+\.[^\s@]+$/.test(email)) {
    formErrorMessage.value = 'Please enter a valid email address.'
    return false
  }
  if (email.length > 254) {
    formErrorMessage.value = 'Email address is too long.'
    return false
  }

  if (formState.value.phone && formState.value.phone.length > 30) {
    formErrorMessage.value = 'Phone number is too long.'
    return false
  }

  if (!message) {
    formErrorMessage.value = 'Please enter a brief message regarding your enquiry.'
    return false
  }
  if (message.length > 2000) {
    formErrorMessage.value = 'Message must be under 2000 characters.'
    return false
  }

  return true
}

function handleFormSubmit() {
  // Silent Honeypot Trap
  if (formState.value.website) {
    formStatus.value = 'success'
    formSuccessNotice.value = 'Thank you for your message. Your email client should open shortly.'
    return
  }

  if (!validateForm()) {
    formStatus.value = 'error'
    return
  }

  formStatus.value = 'sending'

  const recipientEmail = safeArray(b.value?.emails)[0] || 'info@uroojdental.pk'
  const subject = encodeURIComponent(`Appointment Enquiry from ${formState.value.name.trim()} via Website`)
  
  const bodyText = [
    `Name: ${formState.value.name.trim()}`,
    `Email: ${formState.value.email.trim()}`,
    formState.value.phone.trim() ? `Phone: ${formState.value.phone.trim()}` : null,
    `\nMessage:\n${formState.value.message.trim()}`
  ].filter(Boolean).join('\n')

  const mailtoUrl = `mailto:${recipientEmail}?subject=${subject}&body=${encodeURIComponent(bodyText)}`

  try {
    window.location.href = mailtoUrl
    formStatus.value = 'success'
    formSuccessNotice.value = `Your email app should have opened. If it did not open automatically, please call us directly at ${formattedPhone.value}.`
  } catch {
    formStatus.value = 'error'
    formErrorMessage.value = `Unable to launch your email app. Please call us directly at ${formattedPhone.value}.`
  }
}

// --- Image Fallback Handler ---
function handleImageError(event: Event) {
  const target = event.target as HTMLImageElement
  if (target) {
    target.style.display = 'none'
  }
}

// --- Reviews Collection ---
const reviewsList = computed(() => {
  const rawReviews = safeArray(b.value?.user_reviews)
  return rawReviews.slice(0, 6).map((rev: any) => ({
    id: rev?.review_id || Math.random().toString(),
    name: cleanString(rev?.Name) || 'Patient',
    rating: rev?.Rating || 5,
    text: cleanString(rev?.text_original) || cleanString(rev?.Description) || 'Great dental service.',
    date: rev?.published_at ? new Date(rev.published_at).toLocaleDateString('en-US', { month: 'short', year: 'numeric' }) : (cleanString(rev?.When) || 'Recently'),
    picture: cleanString(rev?.ProfilePicture)
  }))
})

// --- FAQ Items ---
const faqItems = computed(() => [
  {
    q: 'What are the opening hours at Urooj Dental Clinic?',
    a: `Our clinic is open daily with evening and weekend appointments available. Monday: 5–11 PM, Tuesday & Wednesday: 5:30–11 PM, Thursday: 5:30–10:30 PM, Friday: 12 AM–11 PM, Saturday: 9 AM–11 PM, and Sunday: 1 AM–11 PM.`
  },
  {
    q: 'Where is the clinic located in Karachi?',
    a: `We are conveniently situated at 13 B PUNJAB, COLONY Delhi Colony, Karachi, 75600, Pakistan.`
  },
  {
    q: 'How can I schedule a dental consultation or appointment?',
    a: `You can reach us by phone at ${formattedPhone.value} or send us a message using the contact form on this page to request an appointment.`
  },
  {
    q: 'What general dental services do you offer?',
    a: 'Urooj Dental Clinic provides comprehensive dental care including routine oral examinations, professional teeth cleaning, restorative treatments, and patient consultations.'
  }
])
</script>

<template>
  <div 
    class="min-h-dvh bg-slate-50 text-slate-800 antialiased selection:bg-teal-100 selection:text-teal-900 font-sans"
    :style="{
      '--brand': '#0d9488',
      '--brand-dark': '#0f766e',
      '--brand-soft': '#ccfbf1',
      '--brand-ink': '#115e59'
    }"
  >
    <!-- Skip to Content Link -->
    <a 
      href="#main-content" 
      class="sr-only focus:not-sr-only focus:fixed focus:top-4 focus:left-4 z-50 px-4 py-2 bg-teal-700 text-white font-medium rounded-lg shadow-lg outline-hidden"
    >
      Skip to main content
    </a>

    <!-- Sticky Header Navigation -->
    <header class="sticky top-0 z-40 bg-white/95 backdrop-blur-md border-b border-slate-200/80 shadow-xs">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
        <div class="flex items-center justify-between h-20">
          
          <!-- Clinic Logo / Name -->
          <a href="#" class="flex items-center gap-3 group focus:outline-hidden">
            <div class="size-11 rounded-xl bg-(--brand-soft) text-(--brand-ink) flex items-center justify-center font-bold text-xl shadow-xs group-hover:bg-teal-200 transition-colors">
              <UIcon name="i-lucide-activity" class="size-6 text-teal-700" aria-hidden="true" />
            </div>
            <div class="flex flex-col">
              <span class="font-bold text-lg sm:text-xl text-slate-900 tracking-tight leading-tight group-hover:text-teal-700 transition-colors">
                {{ businessTitle }}
              </span>
              <span class="text-xs font-medium text-slate-500 uppercase tracking-wider">
                {{ businessCategory }} • {{ cityBorough }}
              </span>
            </div>
          </a>

          <!-- Desktop Navigation Anchors -->
          <nav class="hidden md:flex items-center gap-8 text-sm font-medium text-slate-600" aria-label="Main Navigation">
            <a href="#about" class="hover:text-teal-700 transition-colors py-1">About Us</a>
            <a href="#services" class="hover:text-teal-700 transition-colors py-1">Services</a>
            <a href="#reviews" class="hover:text-teal-700 transition-colors py-1">Reviews</a>
            <a href="#hours" class="hover:text-teal-700 transition-colors py-1">Hours</a>
            <a href="#location" class="hover:text-teal-700 transition-colors py-1">Location</a>
            <a href="#faq" class="hover:text-teal-700 transition-colors py-1">FAQ</a>
          </nav>

          <!-- Desktop Header CTA -->
          <div class="hidden md:flex items-center gap-4">
            <a 
              :href="telLink"
              class="inline-flex items-center gap-2 px-5 py-2.5 rounded-xl font-medium text-sm text-white bg-(--brand) hover:bg-(--brand-dark) shadow-xs hover:shadow-md transition-all active:scale-[0.98]"
            >
              <UIcon name="i-lucide-phone" class="size-4" aria-hidden="true" />
              <span>Call Clinic</span>
            </a>
          </div>

          <!-- Mobile Menu Toggle Button -->
          <button 
            type="button"
            class="md:hidden p-2.5 rounded-xl text-slate-600 hover:bg-slate-100 transition-colors"
            :aria-expanded="isMobileMenuOpen"
            aria-controls="mobile-menu"
            aria-label="Toggle Navigation Menu"
            @click="toggleMobileMenu"
          >
            <UIcon :name="isMobileMenuOpen ? 'i-lucide-x' : 'i-lucide-menu'" class="size-6" aria-hidden="true" />
          </button>
        </div>
      </div>

      <!-- Mobile Dropdown Navigation -->
      <div 
        id="mobile-menu" 
        v-show="isMobileMenuOpen"
        class="md:hidden bg-white border-b border-slate-200 px-4 pt-3 pb-6 space-y-3 shadow-lg"
      >
        <a 
          href="#about" 
          class="block px-3 py-2.5 rounded-lg text-base font-medium text-slate-700 hover:bg-teal-50 hover:text-teal-800 transition-colors"
          @click="closeMobileMenu"
        >
          About Us
        </a>
        <a 
          href="#services" 
          class="block px-3 py-2.5 rounded-lg text-base font-medium text-slate-700 hover:bg-teal-50 hover:text-teal-800 transition-colors"
          @click="closeMobileMenu"
        >
          Services
        </a>
        <a 
          href="#reviews" 
          class="block px-3 py-2.5 rounded-lg text-base font-medium text-slate-700 hover:bg-teal-50 hover:text-teal-800 transition-colors"
          @click="closeMobileMenu"
        >
          Patient Reviews
        </a>
        <a 
          href="#hours" 
          class="block px-3 py-2.5 rounded-lg text-base font-medium text-slate-700 hover:bg-teal-50 hover:text-teal-800 transition-colors"
          @click="closeMobileMenu"
        >
          Opening Hours
        </a>
        <a 
          href="#location" 
          class="block px-3 py-2.5 rounded-lg text-base font-medium text-slate-700 hover:bg-teal-50 hover:text-teal-800 transition-colors"
          @click="closeMobileMenu"
        >
          Location & Directions
        </a>
        <a 
          href="#contact" 
          class="block px-3 py-2.5 rounded-lg text-base font-medium text-slate-700 hover:bg-teal-50 hover:text-teal-800 transition-colors"
          @click="closeMobileMenu"
        >
          Book Consultation
        </a>

        <div class="pt-2">
          <a 
            :href="telLink"
            class="w-full inline-flex items-center justify-center gap-2 px-4 py-3 rounded-xl font-medium text-white bg-(--brand) hover:bg-(--brand-dark) transition-colors"
            @click="closeMobileMenu"
          >
            <UIcon name="i-lucide-phone" class="size-5" aria-hidden="true" />
            <span>Call {{ formattedPhone }}</span>
          </a>
        </div>
      </div>
    </header>

    <!-- Main Content Area -->
    <main id="main-content">
      
      <!-- HERO SECTION -->
      <section class="relative overflow-hidden bg-linear-to-b from-teal-50/70 via-white to-slate-50 pt-12 pb-16 sm:pt-20 sm:pb-24 lg:pt-24 lg:pb-32">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid lg:grid-cols-12 gap-12 lg:gap-8 items-center">
            
            <!-- Left Hero Content Column -->
            <div class="lg:col-span-7 space-y-8 text-left">
              
              <!-- Location & Rating Badge -->
              <div class="inline-flex flex-wrap items-center gap-3 bg-white border border-teal-100 rounded-full px-4 py-1.5 shadow-xs text-xs sm:text-sm font-medium text-slate-700">
                <span class="inline-flex items-center gap-1.5 text-amber-500 font-bold">
                  <UIcon name="i-lucide-star" class="size-4 fill-amber-400 text-amber-400" aria-hidden="true" />
                  <span>5.0</span>
                </span>
                <span class="text-slate-300">|</span>
                <span class="text-slate-600 font-medium">Verified Dental Clinic in Karachi</span>
                <span class="text-slate-300">|</span>
                <span class="text-teal-700 font-medium flex items-center gap-1">
                  <UIcon name="i-lucide-map-pin" class="size-3.5" aria-hidden="true" />
                  {{ cityBorough }}
                </span>
              </div>

              <!-- Main Hero Heading -->
              <h1 class="text-4xl sm:text-5xl lg:text-6xl font-extrabold text-slate-900 tracking-tight leading-tight text-balance">
                Gentle, Professional Dental Care for Your Family
              </h1>

              <!-- Hero Supporting Copy -->
              <p class="text-lg sm:text-xl text-slate-600 leading-relaxed text-pretty max-w-2xl">
                Welcome to <strong class="font-semibold text-slate-900">{{ businessTitle }}</strong>. Located in Delhi Colony, Karachi, we provide dedicated dental care focused on hygiene, patient comfort, and reliable oral healthcare solutions.
              </p>

              <!-- Hero CTA Buttons -->
              <div class="flex flex-col sm:flex-row items-stretch sm:items-center gap-4 pt-2">
                <a 
                  :href="telLink"
                  class="inline-flex items-center justify-center gap-2.5 px-7 py-3.5 rounded-xl text-base font-semibold text-white bg-(--brand) hover:bg-(--brand-dark) shadow-sm hover:shadow-md transition-all active:scale-[0.98]"
                >
                  <UIcon name="i-lucide-phone-call" class="size-5" aria-hidden="true" />
                  <span>Call {{ formattedPhone }}</span>
                </a>
                
                <a 
                  href="#contact"
                  class="inline-flex items-center justify-center gap-2 px-7 py-3.5 rounded-xl text-base font-semibold text-slate-700 bg-white border border-slate-300 hover:bg-slate-50 hover:border-slate-400 shadow-xs transition-all active:scale-[0.98]"
                >
                  <UIcon name="i-lucide-calendar" class="size-5 text-teal-600" aria-hidden="true" />
                  <span>Book Consultation</span>
                </a>
              </div>

              <!-- Quick Highlights Summary -->
              <div class="pt-6 border-t border-slate-200/80 grid grid-cols-2 sm:grid-cols-3 gap-6 text-slate-600 text-sm">
                <div class="flex items-center gap-2.5">
                  <div class="size-9 rounded-lg bg-teal-50 text-teal-700 flex items-center justify-center shrink-0">
                    <UIcon name="i-lucide-shield-check" class="size-5" aria-hidden="true" />
                  </div>
                  <span class="font-medium text-slate-800">Sterile Environment</span>
                </div>
                <div class="flex items-center gap-2.5">
                  <div class="size-9 rounded-lg bg-teal-50 text-teal-700 flex items-center justify-center shrink-0">
                    <UIcon name="i-lucide-clock" class="size-5" aria-hidden="true" />
                  </div>
                  <span class="font-medium text-slate-800">Daily Evening Hours</span>
                </div>
                <div class="flex items-center gap-2.5 col-span-2 sm:col-span-1">
                  <div class="size-9 rounded-lg bg-teal-50 text-teal-700 flex items-center justify-center shrink-0">
                    <UIcon name="i-lucide-heart-pulse" class="size-5" aria-hidden="true" />
                  </div>
                  <span class="font-medium text-slate-800">Patient Centered Care</span>
                </div>
              </div>

            </div>

            <!-- Right Hero Visual Card Column -->
            <div class="lg:col-span-5 relative">
              <div class="relative mx-auto max-w-md lg:max-w-none">
                
                <!-- Background Accent Glow -->
                <div class="absolute -inset-2 bg-gradient-to-r from-teal-400 to-sky-400 rounded-3xl blur-xl opacity-25"></div>

                <!-- Main Card Wrapper -->
                <div class="relative bg-white rounded-2xl shadow-xl border border-slate-100 overflow-hidden">
                  
                  <!-- Display Provided Thumbnail / Fallback Image -->
                  <div class="relative h-64 sm:h-72 bg-slate-100 overflow-hidden">
                    <img 
                      v-if="b?.thumbnail" 
                      :src="b.thumbnail" 
                      :alt="`${businessTitle} storefront thumbnail`"
                      class="w-full h-full object-cover object-center"
                      decoding="async"
                      loading="eager"
                      fetchpriority="high"
                      @error="handleImageError"
                    />
                    <div v-else class="w-full h-full bg-linear-to-br from-teal-600 to-teal-800 flex items-center justify-center text-white p-8 text-center">
                      <div class="space-y-3">
                        <UIcon name="i-lucide-stethoscope" class="size-16 mx-auto opacity-90" aria-hidden="true" />
                        <h2 class="font-bold text-2xl tracking-wide">{{ businessTitle }}</h2>
                        <p class="text-sm text-teal-100">Quality Oral Healthcare in Delhi Colony</p>
                      </div>
                    </div>

                    <!-- Overlay Badge -->
                    <div class="absolute bottom-4 left-4 bg-slate-900/80 backdrop-blur-md text-white text-xs font-semibold px-3 py-1.5 rounded-lg flex items-center gap-1.5">
                      <UIcon name="i-lucide-check-circle-2" class="size-4 text-emerald-400" aria-hidden="true" />
                      <span>Open for Appointments</span>
                    </div>
                  </div>

                  <!-- Quick Info Box -->
                  <div class="p-6 space-y-4">
                    <div class="flex items-start gap-3">
                      <UIcon name="i-lucide-map-pin" class="size-5 text-teal-600 shrink-0 mt-0.5" aria-hidden="true" />
                      <div>
                        <h3 class="font-semibold text-slate-900 text-sm">Clinic Location</h3>
                        <p class="text-slate-600 text-xs mt-0.5 leading-relaxed">{{ fullAddress }}</p>
                      </div>
                    </div>

                    <div class="flex items-start gap-3 pt-3 border-t border-slate-100">
                      <UIcon name="i-lucide-phone" class="size-5 text-teal-600 shrink-0 mt-0.5" aria-hidden="true" />
                      <div>
                        <h3 class="font-semibold text-slate-900 text-sm">Direct Phone Line</h3>
                        <a :href="telLink" class="text-teal-700 hover:text-teal-800 text-xs font-bold mt-0.5 inline-block">
                          {{ formattedPhone }}
                        </a>
                      </div>
                    </div>
                  </div>

                </div>

              </div>
            </div>

          </div>
        </div>
      </section>

      <!-- HIGHLIGHTS BAR -->
      <section class="bg-teal-900 text-white py-8 shadow-inner" aria-label="Key Clinic Highlights">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-2 md:grid-cols-4 gap-6 text-center divide-y md:divide-y-0 md:divide-x divide-teal-800/80">
            
            <div class="p-2 space-y-1">
              <div class="text-3xl font-extrabold text-teal-200">5.0 ★</div>
              <p class="text-xs sm:text-sm text-teal-100 font-medium">Patient Satisfaction Rating</p>
            </div>

            <div class="p-2 space-y-1 pt-4 md:pt-2">
              <div class="text-3xl font-extrabold text-teal-200">Karachi</div>
              <p class="text-xs sm:text-sm text-teal-100 font-medium">Delhi Colony Location</p>
            </div>

            <div class="p-2 space-y-1 pt-4 md:pt-2">
              <div class="text-3xl font-extrabold text-teal-200">7 Days</div>
              <p class="text-xs sm:text-sm text-teal-100 font-medium">Weekly Evening Schedule</p>
            </div>

            <div class="p-2 space-y-1 pt-4 md:pt-2">
              <div class="text-3xl font-extrabold text-teal-200">Direct</div>
              <p class="text-xs sm:text-sm text-teal-100 font-medium">Phone & Walk-in Access</p>
            </div>

          </div>
        </div>
      </section>

      <!-- ABOUT SECTION -->
      <section id="about" class="py-16 sm:py-24 bg-white scroll-mt-20">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid lg:grid-cols-12 gap-12 items-center">
            
            <div class="lg:col-span-6 space-y-6">
              <div class="inline-flex items-center gap-2 text-teal-700 bg-teal-50 px-3.5 py-1.5 rounded-full text-xs font-semibold uppercase tracking-wider">
                <UIcon name="i-lucide-info" class="size-4" aria-hidden="true" />
                <span>About Urooj Dental Clinic</span>
              </div>

              <h2 class="text-3xl sm:text-4xl font-bold text-slate-900 tracking-tight leading-tight">
                Dedicated Dental Healthcare You Can Trust
              </h2>

              <p class="text-slate-600 leading-relaxed text-base sm:text-lg">
                At <strong class="text-slate-900 font-semibold">{{ businessTitle }}</strong>, we provide general and preventive dental care tailored to the needs of individuals and families in {{ cityBorough }}. 
              </p>

              <p class="text-slate-600 leading-relaxed text-base">
                Whether you require a routine oral checkup, tooth pain evaluation, professional cleaning, or restorative treatment, our clinic is committed to maintaining proper hygienic standards and ensuring a calm, patient-focused experience.
              </p>

              <div class="space-y-3 pt-2">
                <div class="flex items-start gap-3">
                  <div class="size-6 rounded-full bg-teal-100 text-teal-800 flex items-center justify-center shrink-0 mt-0.5">
                    <UIcon name="i-lucide-check" class="size-4" aria-hidden="true" />
                  </div>
                  <span class="text-slate-700 font-medium">Convenient Delhi Colony address easily accessible for local residents.</span>
                </div>

                <div class="flex items-start gap-3">
                  <div class="size-6 rounded-full bg-teal-100 text-teal-800 flex items-center justify-center shrink-0 mt-0.5">
                    <UIcon name="i-lucide-check" class="size-4" aria-hidden="true" />
                  </div>
                  <span class="text-slate-700 font-medium">Evening and weekend availability designed around your busy day.</span>
                </div>

                <div class="flex items-start gap-3">
                  <div class="size-6 rounded-full bg-teal-100 text-teal-800 flex items-center justify-center shrink-0 mt-0.5">
                    <UIcon name="i-lucide-check" class="size-4" aria-hidden="true" />
                  </div>
                  <span class="text-slate-700 font-medium">Attentive oral health guidance tailored to each patient's comfort.</span>
                </div>
              </div>

              <div class="pt-4">
                <a 
                  href="#contact" 
                  class="inline-flex items-center gap-2 text-teal-700 font-semibold hover:text-teal-900 transition-colors"
                >
                  <span>Get in touch for appointments</span>
                  <UIcon name="i-lucide-arrow-right" class="size-4" aria-hidden="true" />
                </a>
              </div>
            </div>

            <div class="lg:col-span-6">
              <div class="bg-slate-50 border border-slate-200 rounded-2xl p-8 space-y-6 shadow-sm">
                <h3 class="text-xl font-bold text-slate-900 flex items-center gap-2">
                  <UIcon name="i-lucide-building-2" class="size-6 text-teal-600" aria-hidden="true" />
                  <span>Clinic Overview</span>
                </h3>

                <div class="space-y-4 divide-y divide-slate-200/80 text-sm">
                  <div class="pt-3 first:pt-0 flex justify-between items-center">
                    <span class="text-slate-500 font-medium">Business Name</span>
                    <span class="font-semibold text-slate-900">{{ businessTitle }}</span>
                  </div>

                  <div class="pt-3 flex justify-between items-center">
                    <span class="text-slate-500 font-medium">Category</span>
                    <span class="font-semibold text-slate-900">{{ businessCategory }}</span>
                  </div>

                  <div class="pt-3 flex justify-between items-center">
                    <span class="text-slate-500 font-medium">Primary Location</span>
                    <span class="font-semibold text-slate-900">Karachi, Pakistan</span>
                  </div>

                  <div class="pt-3 flex justify-between items-center">
                    <span class="text-slate-500 font-medium">Neighborhood</span>
                    <span class="font-semibold text-slate-900">Delhi Colony</span>
                  </div>

                  <div class="pt-3 flex justify-between items-center">
                    <span class="text-slate-500 font-medium">Contact Number</span>
                    <a :href="telLink" class="font-bold text-teal-700 hover:underline">{{ formattedPhone }}</a>
                  </div>
                </div>

                <div class="bg-teal-50 border border-teal-100 rounded-xl p-4 text-xs text-teal-900 flex items-center gap-3">
                  <UIcon name="i-lucide-shield-alert" class="size-6 text-teal-700 shrink-0" aria-hidden="true" />
                  <p>Prioritizing patient safety with sanitized equipment and clean treatment areas.</p>
                </div>
              </div>
            </div>

          </div>
        </div>
      </section>

      <!-- SERVICES SECTION -->
      <section id="services" class="py-16 sm:py-24 bg-slate-50 border-y border-slate-200/80 scroll-mt-20">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 space-y-12">
          
          <div class="text-center max-w-3xl mx-auto space-y-4">
            <div class="inline-flex items-center gap-2 text-teal-700 bg-teal-100/70 px-3.5 py-1.5 rounded-full text-xs font-semibold uppercase tracking-wider">
              <UIcon name="i-lucide-sparkles" class="size-4" aria-hidden="true" />
              <span>Dental Services</span>
            </div>
            <h2 class="text-3xl sm:text-4xl font-bold text-slate-900 tracking-tight">
              Comprehensive Dental Care Solutions
            </h2>
            <p class="text-slate-600 text-base sm:text-lg">
              We offer essential dental treatments focused on preserving oral hygiene, relieving discomfort, and maintaining healthy teeth.
            </p>
          </div>

          <!-- Services Grid -->
          <div class="grid md:grid-cols-2 lg:grid-cols-3 gap-8">
            
            <!-- Service 1 -->
            <div class="bg-white rounded-2xl p-8 border border-slate-200 shadow-xs hover:shadow-md transition-shadow space-y-4 flex flex-col justify-between">
              <div class="space-y-4">
                <div class="size-12 rounded-xl bg-teal-50 text-teal-700 flex items-center justify-center">
                  <UIcon name="i-lucide-smile" class="size-6" aria-hidden="true" />
                </div>
                <h3 class="text-xl font-bold text-slate-900">General Dental Examinations</h3>
                <p class="text-slate-600 text-sm leading-relaxed">
                  Thorough oral health checkups to identify cavities, gum concerns, and overall dental conditions early.
                </p>
              </div>
              <div class="pt-4 border-t border-slate-100 text-xs font-semibold text-teal-700 flex items-center gap-1">
                <span>Preventive Care</span>
                <UIcon name="i-lucide-arrow-right" class="size-3.5" aria-hidden="true" />
              </div>
            </div>

            <!-- Service 2 -->
            <div class="bg-white rounded-2xl p-8 border border-slate-200 shadow-xs hover:shadow-md transition-shadow space-y-4 flex flex-col justify-between">
              <div class="space-y-4">
                <div class="size-12 rounded-xl bg-teal-50 text-teal-700 flex items-center justify-center">
                  <UIcon name="i-lucide-sparkle" class="size-6" aria-hidden="true" />
                </div>
                <h3 class="text-xl font-bold text-slate-900">Teeth Cleaning & Scaling</h3>
                <p class="text-slate-600 text-sm leading-relaxed">
                  Professional cleaning to remove plaque buildup, prevent gum inflammation, and restore fresh breath.
                </p>
              </div>
              <div class="pt-4 border-t border-slate-100 text-xs font-semibold text-teal-700 flex items-center gap-1">
                <span>Hygiene & Maintenance</span>
                <UIcon name="i-lucide-arrow-right" class="size-3.5" aria-hidden="true" />
              </div>
            </div>

            <!-- Service 3 -->
            <div class="bg-white rounded-2xl p-8 border border-slate-200 shadow-xs hover:shadow-md transition-shadow space-y-4 flex flex-col justify-between">
              <div class="space-y-4">
                <div class="size-12 rounded-xl bg-teal-50 text-teal-700 flex items-center justify-center">
                  <UIcon name="i-lucide-shield-plus" class="size-6" aria-hidden="true" />
                </div>
                <h3 class="text-xl font-bold text-slate-900">Tooth Fillings & Restoration</h3>
                <p class="text-slate-600 text-sm leading-relaxed">
                  Restorative dental care to repair decayed or damaged teeth and protect tooth structure against further deterioration.
                </p>
              </div>
              <div class="pt-4 border-t border-slate-100 text-xs font-semibold text-teal-700 flex items-center gap-1">
                <span>Restorative Dentistry</span>
                <UIcon name="i-lucide-arrow-right" class="size-3.5" aria-hidden="true" />
              </div>
            </div>

            <!-- Service 4 -->
            <div class="bg-white rounded-2xl p-8 border border-slate-200 shadow-xs hover:shadow-md transition-shadow space-y-4 flex flex-col justify-between">
              <div class="space-y-4">
                <div class="size-12 rounded-xl bg-teal-50 text-teal-700 flex items-center justify-center">
                  <UIcon name="i-lucide-zap" class="size-6" aria-hidden="true" />
                </div>
                <h3 class="text-xl font-bold text-slate-900">Tooth Extraction & Relief</h3>
                <p class="text-slate-600 text-sm leading-relaxed">
                  Careful evaluation and gentle procedures for severely compromised or painful teeth requiring extraction.
                </p>
              </div>
              <div class="pt-4 border-t border-slate-100 text-xs font-semibold text-teal-700 flex items-center gap-1">
                <span>Pain Management</span>
                <UIcon name="i-lucide-arrow-right" class="size-3.5" aria-hidden="true" />
              </div>
            </div>

            <!-- Service 5 -->
            <div class="bg-white rounded-2xl p-8 border border-slate-200 shadow-xs hover:shadow-md transition-shadow space-y-4 flex flex-col justify-between">
              <div class="space-y-4">
                <div class="size-12 rounded-xl bg-teal-50 text-teal-700 flex items-center justify-center">
                  <UIcon name="i-lucide-activity-square" class="size-6" aria-hidden="true" />
                </div>
                <h3 class="text-xl font-bold text-slate-900">Gum Health Consultations</h3>
                <p class="text-slate-600 text-sm leading-relaxed">
                  Targeted treatments and advice to manage bleeding gums, gingivitis, and sensitive oral tissues.
                </p>
              </div>
              <div class="pt-4 border-t border-slate-100 text-xs font-semibold text-teal-700 flex items-center gap-1">
                <span>Periodontal Care</span>
                <UIcon name="i-lucide-arrow-right" class="size-3.5" aria-hidden="true" />
              </div>
            </div>

            <!-- Service 6 -->
            <div class="bg-white rounded-2xl p-8 border border-slate-200 shadow-xs hover:shadow-md transition-shadow space-y-4 flex flex-col justify-between">
              <div class="space-y-4">
                <div class="size-12 rounded-xl bg-teal-50 text-teal-700 flex items-center justify-center">
                  <UIcon name="i-lucide-phone-incoming" class="size-6" aria-hidden="true" />
                </div>
                <h3 class="text-xl font-bold text-slate-900">Emergency Dental Consults</h3>
                <p class="text-slate-600 text-sm leading-relaxed">
                  Prompt evaluation for sudden toothache, oral discomfort, or dental trauma during opening hours.
                </p>
              </div>
              <div class="pt-4 border-t border-slate-100 text-xs font-semibold text-teal-700 flex items-center gap-1">
                <span>Urgent Support</span>
                <UIcon name="i-lucide-arrow-right" class="size-3.5" aria-hidden="true" />
              </div>
            </div>

          </div>

        </div>
      </section>

      <!-- MID-PAGE CTA BANNER -->
      <section class="py-12 bg-linear-to-r from-teal-800 to-teal-900 text-white">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 text-center space-y-6">
          <h2 class="text-2xl sm:text-3xl font-bold">Need a Dental Checkup in Delhi Colony, Karachi?</h2>
          <p class="text-teal-100 max-w-2xl mx-auto text-sm sm:text-base">
            Call <strong class="text-white">{{ formattedPhone }}</strong> or submit your contact enquiry to arrange your dental visit today.
          </p>
          <div class="flex flex-wrap justify-center gap-4 pt-2">
            <a 
              :href="telLink"
              class="inline-flex items-center gap-2 px-6 py-3 rounded-xl font-semibold bg-white text-teal-900 hover:bg-teal-50 transition-colors shadow-sm"
            >
              <UIcon name="i-lucide-phone" class="size-4" aria-hidden="true" />
              <span>Call Clinic Now</span>
            </a>
            <a 
              href="#contact"
              class="inline-flex items-center gap-2 px-6 py-3 rounded-xl font-semibold bg-teal-700 text-white border border-teal-600 hover:bg-teal-600 transition-colors"
            >
              <span>Send Message</span>
            </a>
          </div>
        </div>
      </section>

      <!-- REVIEWS SECTION -->
      <section id="reviews" class="py-16 sm:py-24 bg-white scroll-mt-20">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 space-y-12">
          
          <div class="text-center max-w-2xl mx-auto space-y-4">
            <div class="inline-flex items-center gap-2 text-teal-700 bg-teal-50 px-3.5 py-1.5 rounded-full text-xs font-semibold uppercase tracking-wider">
              <UIcon name="i-lucide-message-square" class="size-4" aria-hidden="true" />
              <span>Patient Feedback</span>
            </div>
            <h2 class="text-3xl sm:text-4xl font-bold text-slate-900 tracking-tight">
              Selected Patient Reviews
            </h2>
            <p class="text-slate-600 text-base">
              Here is what patients say about their experience at {{ businessTitle }}.
            </p>
          </div>

          <!-- Overall Rating Box & Cards Grid -->
          <div class="grid lg:grid-cols-12 gap-8 items-start">
            
            <!-- Rating Summary Column -->
            <div class="lg:col-span-4 bg-slate-50 rounded-2xl p-8 border border-slate-200 text-center space-y-6">
              <div class="space-y-2">
                <div class="text-5xl font-extrabold text-slate-900">5.0</div>
                <div class="flex justify-center gap-1 text-amber-400">
                  <UIcon name="i-lucide-star" class="size-6 fill-amber-400" aria-hidden="true" />
                  <UIcon name="i-lucide-star" class="size-6 fill-amber-400" aria-hidden="true" />
                  <UIcon name="i-lucide-star" class="size-6 fill-amber-400" aria-hidden="true" />
                  <UIcon name="i-lucide-star" class="size-6 fill-amber-400" aria-hidden="true" />
                  <UIcon name="i-lucide-star" class="size-6 fill-amber-400" aria-hidden="true" />
                </div>
                <p class="text-slate-600 text-sm font-medium">Overall Rating Score</p>
              </div>

              <div class="space-y-2 text-left text-xs border-t border-slate-200 pt-6">
                <div class="flex items-center gap-2">
                  <span class="w-12 text-slate-600">5 Stars</span>
                  <div class="grow bg-slate-200 h-2 rounded-full overflow-hidden">
                    <div class="bg-amber-400 h-full w-full"></div>
                  </div>
                  <span class="w-8 text-right font-semibold text-slate-700">100%</span>
                </div>
                <div class="flex items-center gap-2 opacity-50">
                  <span class="w-12 text-slate-600">4 Stars</span>
                  <div class="grow bg-slate-200 h-2 rounded-full"></div>
                  <span class="w-8 text-right text-slate-500">0%</span>
                </div>
              </div>
            </div>

            <!-- Reviews List Column -->
            <div class="lg:col-span-8 space-y-6">
              <div 
                v-for="rev in reviewsList" 
                :key="rev.id"
                class="bg-white rounded-2xl p-6 sm:p-8 border border-slate-200 shadow-xs space-y-4"
              >
                <div class="flex items-center justify-between gap-4">
                  <div class="flex items-center gap-3">
                    <div class="size-10 rounded-full bg-teal-100 text-teal-800 font-bold flex items-center justify-center text-sm">
                      {{ rev.name.charAt(0) }}
                    </div>
                    <div>
                      <h3 class="font-bold text-slate-900 text-sm sm:text-base">{{ rev.name }}</h3>
                      <p class="text-xs text-slate-500">{{ rev.date }}</p>
                    </div>
                  </div>

                  <div class="flex items-center gap-0.5 text-amber-400">
                    <UIcon v-for="s in rev.rating" :key="s" name="i-lucide-star" class="size-4 fill-amber-400" aria-hidden="true" />
                  </div>
                </div>

                <p class="text-slate-700 text-base italic leading-relaxed">
                  "{{ rev.text }}"
                </p>
              </div>
            </div>

          </div>

        </div>
      </section>

      <!-- OPENING HOURS SECTION -->
      <section id="hours" class="py-16 sm:py-24 bg-slate-50 border-t border-slate-200/80 scroll-mt-20">
        <div class="max-w-4xl mx-auto px-4 sm:px-6 lg:px-8 space-y-10">
          
          <div class="text-center space-y-4">
            <div class="inline-flex items-center gap-2 text-teal-700 bg-teal-100/70 px-3.5 py-1.5 rounded-full text-xs font-semibold uppercase tracking-wider">
              <UIcon name="i-lucide-clock" class="size-4" aria-hidden="true" />
              <span>Weekly Schedule</span>
            </div>
            <h2 class="text-3xl sm:text-4xl font-bold text-slate-900 tracking-tight">
              Opening Hours
            </h2>
            <p class="text-slate-600 text-base">
              Convenient evening appointments tailored to fit your daily schedule.
            </p>
          </div>

          <div class="bg-white rounded-2xl border border-slate-200 overflow-hidden shadow-xs divide-y divide-slate-100">
            <div 
              v-for="item in normalizedHours" 
              :key="item.day"
              class="px-6 py-4 flex items-center justify-between text-sm sm:text-base transition-colors"
              :class="item.isToday ? 'bg-teal-50/80 font-bold text-teal-950' : 'hover:bg-slate-50/80 text-slate-700'"
            >
              <div class="flex items-center gap-3">
                <span class="w-28 sm:w-32 font-semibold">{{ item.day }}</span>
                <span 
                  v-if="item.isToday" 
                  class="text-xs px-2 py-0.5 rounded-full bg-teal-200 text-teal-900 font-bold"
                >
                  Today
                </span>
              </div>
              
              <div class="text-right font-medium">
                <span v-for="(t, idx) in item.times" :key="idx" class="block">
                  {{ t }}
                </span>
              </div>
            </div>
          </div>

          <div class="text-center text-xs text-slate-500">
            <p>* Timezone: Asia/Karachi. Please arrive 10 minutes prior to your scheduled consultation.</p>
          </div>

        </div>
      </section>

      <!-- LOCATION & MAP SECTION -->
      <section id="location" class="py-16 sm:py-24 bg-white scroll-mt-20 border-t border-slate-200/80">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 space-y-12">
          
          <div class="text-center max-w-3xl mx-auto space-y-4">
            <div class="inline-flex items-center gap-2 text-teal-700 bg-teal-50 px-3.5 py-1.5 rounded-full text-xs font-semibold uppercase tracking-wider">
              <UIcon name="i-lucide-map-pin" class="size-4" aria-hidden="true" />
              <span>Location & Directions</span>
            </div>
            <h2 class="text-3xl sm:text-4xl font-bold text-slate-900 tracking-tight">
              Visit Urooj Dental Clinic
            </h2>
            <p class="text-slate-600 text-base">
              Located in Delhi Colony, Karachi for easy access by local residents and surrounding areas.
            </p>
          </div>

          <div class="grid lg:grid-cols-12 gap-8 items-stretch">
            
            <!-- Address & Directions Column -->
            <div class="lg:col-span-5 bg-slate-50 rounded-2xl p-8 border border-slate-200 space-y-6 flex flex-col justify-between">
              <div class="space-y-6">
                
                <div class="space-y-2">
                  <h3 class="text-xl font-bold text-slate-900">Clinic Address</h3>
                  <p class="text-slate-700 leading-relaxed text-base">
                    {{ fullAddress }}
                  </p>
                  <p class="text-xs text-slate-500">Plus Code: {{ b?.plus_code || 'R2JW+MP Delhi Colony, Karachi' }}</p>
                </div>

                <div class="space-y-3 pt-4 border-t border-slate-200">
                  <div class="flex items-center gap-3 text-slate-700 text-sm">
                    <UIcon name="i-lucide-phone" class="size-5 text-teal-600 shrink-0" aria-hidden="true" />
                    <span>Phone: <a :href="telLink" class="font-bold text-teal-800 hover:underline">{{ formattedPhone }}</a></span>
                  </div>
                  <div class="flex items-center gap-3 text-slate-700 text-sm">
                    <UIcon name="i-lucide-building" class="size-5 text-teal-600 shrink-0" aria-hidden="true" />
                    <span>Borough: Delhi Colony, Karachi</span>
                  </div>
                </div>

              </div>

              <div class="pt-6 border-t border-slate-200 space-y-3">
                <a 
                  :href="googleMapsDirUrl" 
                  target="_blank"
                  rel="noopener noreferrer"
                  class="w-full inline-flex items-center justify-center gap-2 px-6 py-3.5 rounded-xl font-semibold text-white bg-(--brand) hover:bg-(--brand-dark) transition-colors shadow-xs"
                >
                  <UIcon name="i-lucide-navigation" class="size-5" aria-hidden="true" />
                  <span>Get Directions on Google Maps</span>
                </a>
              </div>
            </div>

            <!-- Embedded Google Map -->
            <div class="lg:col-span-7 bg-slate-100 rounded-2xl border border-slate-200 overflow-hidden min-h-[350px]">
              <iframe 
                :src="mapEmbedUrl" 
                width="100%" 
                height="100%" 
                style="border:0; min-height: 380px;" 
                allowfullscreen 
                loading="lazy" 
                referrerpolicy="no-referrer-when-downgrade"
                title="Google Maps Location for Urooj Dental Clinic"
              ></iframe>
            </div>

          </div>

        </div>
      </section>

      <!-- FREQUENTLY ASKED QUESTIONS -->
      <section id="faq" class="py-16 sm:py-24 bg-slate-50 border-t border-slate-200/80 scroll-mt-20">
        <div class="max-w-4xl mx-auto px-4 sm:px-6 lg:px-8 space-y-12">
          
          <div class="text-center space-y-4">
            <div class="inline-flex items-center gap-2 text-teal-700 bg-teal-100/70 px-3.5 py-1.5 rounded-full text-xs font-semibold uppercase tracking-wider">
              <UIcon name="i-lucide-help-circle" class="size-4" aria-hidden="true" />
              <span>Common Questions</span>
            </div>
            <h2 class="text-3xl sm:text-4xl font-bold text-slate-900 tracking-tight">
              Frequently Asked Questions
            </h2>
            <p class="text-slate-600 text-base">
              Find quick answers to key details about visiting our dental clinic.
            </p>
          </div>

          <div class="space-y-4">
            <details 
              v-for="(item, idx) in faqItems" 
              :key="idx" 
              class="group bg-white rounded-2xl border border-slate-200 p-6 [&_summary::-webkit-details-marker]:hidden shadow-xs"
            >
              <summary class="flex items-center justify-between gap-4 cursor-pointer font-bold text-slate-900 text-base sm:text-lg select-none">
                <span>{{ item.q }}</span>
                <span class="size-8 rounded-full bg-slate-100 group-open:rotate-180 flex items-center justify-center shrink-0 transition-transform text-slate-600">
                  <UIcon name="i-lucide-chevron-down" class="size-5" aria-hidden="true" />
                </span>
              </summary>
              <p class="mt-4 text-slate-600 leading-relaxed text-sm sm:text-base border-t border-slate-100 pt-4">
                {{ item.a }}
              </p>
            </details>
          </div>

        </div>
      </section>

      <!-- CONTACT SECTION & FORM -->
      <section id="contact" class="py-16 sm:py-24 bg-white border-t border-slate-200/80 scroll-mt-20">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 space-y-12">
          
          <div class="text-center max-w-3xl mx-auto space-y-4">
            <div class="inline-flex items-center gap-2 text-teal-700 bg-teal-50 px-3.5 py-1.5 rounded-full text-xs font-semibold uppercase tracking-wider">
              <UIcon name="i-lucide-mail" class="size-4" aria-hidden="true" />
              <span>Get in Touch</span>
            </div>
            <h2 class="text-3xl sm:text-4xl font-bold text-slate-900 tracking-tight">
              Contact Urooj Dental Clinic
            </h2>
            <p class="text-slate-600 text-base sm:text-lg">
              Have a question or wish to book a consultation? Send us a message or call us directly.
            </p>
          </div>

          <div class="grid lg:grid-cols-12 gap-12 items-start">
            
            <!-- Contact Info Column -->
            <div class="lg:col-span-5 space-y-8 bg-slate-50 p-8 rounded-2xl border border-slate-200">
              
              <div class="space-y-3">
                <h3 class="text-2xl font-bold text-slate-900">Reach Us Directly</h3>
                <p class="text-slate-600 text-sm leading-relaxed">
                  We are available by phone during clinic operating hours. You may also send an enquiry via our message form.
                </p>
              </div>

              <div class="space-y-5">
                <div class="flex items-start gap-4">
                  <div class="size-11 rounded-xl bg-teal-100 text-teal-800 flex items-center justify-center shrink-0 mt-0.5">
                    <UIcon name="i-lucide-phone" class="size-5" aria-hidden="true" />
                  </div>
                  <div>
                    <h4 class="font-bold text-slate-900 text-sm">Phone Number</h4>
                    <a :href="telLink" class="text-teal-700 hover:underline font-semibold text-base block mt-0.5">
                      {{ formattedPhone }}
                    </a>
                  </div>
                </div>

                <div class="flex items-start gap-4">
                  <div class="size-11 rounded-xl bg-teal-100 text-teal-800 flex items-center justify-center shrink-0 mt-0.5">
                    <UIcon name="i-lucide-map-pin" class="size-5" aria-hidden="true" />
                  </div>
                  <div>
                    <h4 class="font-bold text-slate-900 text-sm">Clinic Location</h4>
                    <p class="text-slate-600 text-sm mt-0.5 leading-relaxed">{{ fullAddress }}</p>
                  </div>
                </div>

                <div class="flex items-start gap-4">
                  <div class="size-11 rounded-xl bg-teal-100 text-teal-800 flex items-center justify-center shrink-0 mt-0.5">
                    <UIcon name="i-lucide-clock" class="size-5" aria-hidden="true" />
                  </div>
                  <div>
                    <h4 class="font-bold text-slate-900 text-sm">Operating Schedule</h4>
                    <p class="text-slate-600 text-xs mt-0.5">Daily evening slots available</p>
                  </div>
                </div>
              </div>

              <div class="p-4 bg-teal-50 border border-teal-100 rounded-xl text-xs text-teal-900 leading-relaxed">
                <strong class="font-bold block mb-1">Note on Form Submissions:</strong>
                Submitting the form will launch your preferred email software pre-filled with your message details ready to send.
              </div>

            </div>

            <!-- Contact Form Column -->
            <div class="lg:col-span-7 bg-white rounded-2xl border border-slate-200 p-8 shadow-xs">
              
              <form @submit.prevent="handleFormSubmit" class="space-y-6" novalidate>
                
                <!-- Silent Honeypot Field -->
                <div class="hidden" aria-hidden="true">
                  <label for="form-website">Website</label>
                  <input 
                    type="text" 
                    id="form-website" 
                    v-model="formState.website" 
                    tabindex="-1" 
                    autocomplete="off" 
                  />
                </div>

                <div class="grid sm:grid-cols-2 gap-6">
                  <!-- Name Input -->
                  <div class="space-y-2">
                    <label for="form-name" class="block text-sm font-semibold text-slate-800">
                      Full Name <span class="text-rose-500">*</span>
                    </label>
                    <input 
                      type="text" 
                      id="form-name" 
                      v-model="formState.name"
                      required
                      maxlength="100"
                      autocomplete="name"
                      placeholder="e.g. Ali Khan"
                      class="w-full px-4 py-3 rounded-xl border border-slate-300 focus:border-teal-600 focus:ring-2 focus:ring-teal-100 outline-hidden transition-all text-sm text-slate-900"
                    />
                  </div>

                  <!-- Email Input -->
                  <div class="space-y-2">
                    <label for="form-email" class="block text-sm font-semibold text-slate-800">
                      Email Address <span class="text-rose-500">*</span>
                    </label>
                    <input 
                      type="email" 
                      id="form-email" 
                      v-model="formState.email"
                      required
                      maxlength="254"
                      autocomplete="email"
                      placeholder="e.g. name@example.com"
                      class="w-full px-4 py-3 rounded-xl border border-slate-300 focus:border-teal-600 focus:ring-2 focus:ring-teal-100 outline-hidden transition-all text-sm text-slate-900"
                    />
                  </div>
                </div>

                <!-- Phone Input -->
                <div class="space-y-2">
                  <label for="form-phone" class="block text-sm font-semibold text-slate-800">
                    Phone Number <span class="text-slate-400 font-normal">(Optional)</span>
                  </label>
                  <input 
                    type="tel" 
                    id="form-phone" 
                    v-model="formState.phone"
                    maxlength="30"
                    autocomplete="tel"
                    placeholder="e.g. +92 300 0000000"
                    class="w-full px-4 py-3 rounded-xl border border-slate-300 focus:border-teal-600 focus:ring-2 focus:ring-teal-100 outline-hidden transition-all text-sm text-slate-900"
                  />
                </div>

                <!-- Message Input -->
                <div class="space-y-2">
                  <label for="form-message" class="block text-sm font-semibold text-slate-800">
                    Your Enquiry / Message <span class="text-rose-500">*</span>
                  </label>
                  <textarea 
                    id="form-message" 
                    v-model="formState.message"
                    rows="4"
                    required
                    maxlength="2000"
                    placeholder="Describe your dental concern or preferred appointment day..."
                    class="w-full px-4 py-3 rounded-xl border border-slate-300 focus:border-teal-600 focus:ring-2 focus:ring-teal-100 outline-hidden transition-all text-sm text-slate-900 resize-y"
                  ></textarea>
                </div>

                <!-- Error Notice -->
                <div 
                  v-if="formStatus === 'error' && formErrorMessage" 
                  class="p-4 rounded-xl bg-rose-50 border border-rose-200 text-rose-800 text-sm flex items-start gap-3"
                  aria-live="polite"
                >
                  <UIcon name="i-lucide-alert-circle" class="size-5 text-rose-600 shrink-0 mt-0.5" aria-hidden="true" />
                  <span>{{ formErrorMessage }}</span>
                </div>

                <!-- Success Notice -->
                <div 
                  v-if="formStatus === 'success' && formSuccessNotice" 
                  class="p-4 rounded-xl bg-emerald-50 border border-emerald-200 text-emerald-900 text-sm flex items-start gap-3"
                  aria-live="polite"
                >
                  <UIcon name="i-lucide-check-circle-2" class="size-5 text-emerald-600 shrink-0 mt-0.5" aria-hidden="true" />
                  <span>{{ formSuccessNotice }}</span>
                </div>

                <div class="space-y-3 pt-2">
                  <button 
                    type="submit" 
                    :disabled="formStatus === 'sending'"
                    class="w-full inline-flex items-center justify-center gap-2 px-6 py-3.5 rounded-xl text-base font-semibold text-white bg-(--brand) hover:bg-(--brand-dark) transition-colors shadow-xs disabled:opacity-50 cursor-pointer"
                  >
                    <UIcon name="i-lucide-send" class="size-5" aria-hidden="true" />
                    <span>{{ formStatus === 'sending' ? 'Preparing Email...' : 'Send Message via Email' }}</span>
                  </button>

                  <p class="text-xs text-slate-500 text-center">
                    This form opens your email app with your message ready to send.
                  </p>
                </div>

              </form>

            </div>

          </div>

        </div>
      </section>

    </main>

    <!-- FOOTER -->
    <footer class="bg-slate-900 text-slate-400 py-12 border-t border-slate-800 text-sm">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 space-y-8">
        
        <div class="grid md:grid-cols-12 gap-8 items-start">
          
          <div class="md:col-span-6 space-y-3">
            <h2 class="text-xl font-bold text-white tracking-tight">{{ businessTitle }}</h2>
            <p class="text-slate-400 text-xs sm:text-sm leading-relaxed max-w-md">
              Providing patient-centered dental care, routine checkups, hygiene treatments, and oral healthcare support in Delhi Colony, Karachi.
            </p>
          </div>

          <div class="md:col-span-3 space-y-2">
            <h3 class="text-white font-semibold text-sm uppercase tracking-wider">Quick Navigation</h3>
            <ul class="space-y-1.5 text-xs">
              <li><a href="#about" class="hover:text-teal-400 transition-colors">About Us</a></li>
              <li><a href="#services" class="hover:text-teal-400 transition-colors">Dental Services</a></li>
              <li><a href="#reviews" class="hover:text-teal-400 transition-colors">Patient Reviews</a></li>
              <li><a href="#hours" class="hover:text-teal-400 transition-colors">Opening Hours</a></li>
              <li><a href="#location" class="hover:text-teal-400 transition-colors">Location</a></li>
            </ul>
          </div>

          <div class="md:col-span-3 space-y-2">
            <h3 class="text-white font-semibold text-sm uppercase tracking-wider">Contact Info</h3>
            <p class="text-xs text-slate-400 leading-relaxed">{{ fullAddress }}</p>
            <p class="text-xs text-slate-300 font-semibold pt-1">
              Phone: <a :href="telLink" class="text-teal-400 hover:underline">{{ formattedPhone }}</a>
            </p>
          </div>

        </div>

        <div class="pt-8 border-t border-slate-800 flex flex-col sm:flex-row items-center justify-between gap-4 text-xs">
          <p>© {{ currentYear }} {{ businessTitle }}. All rights reserved.</p>
          <p class="text-slate-500">Professional Healthcare Services in Karachi, Pakistan</p>
        </div>

      </div>
    </footer>

    <!-- MOBILE STICKY ACTION BAR -->
    <div class="md:hidden fixed bottom-0 left-0 right-0 z-50 bg-white/95 backdrop-blur-md border-t border-slate-200 p-3 pb-[calc(0.75rem+env(safe-area-inset-bottom))] shadow-lg">
      <div class="grid grid-cols-2 gap-3">
        
        <a 
          :href="telLink"
          class="inline-flex items-center justify-center gap-2 px-4 py-2.5 rounded-xl font-semibold text-sm text-white bg-(--brand) active:bg-(--brand-dark) shadow-xs"
        >
          <UIcon name="i-lucide-phone" class="size-4" aria-hidden="true" />
          <span>Call Now</span>
        </a>

        <a 
          :href="googleMapsDirUrl"
          target="_blank"
          rel="noopener noreferrer"
          class="inline-flex items-center justify-center gap-2 px-4 py-2.5 rounded-xl font-semibold text-sm text-slate-700 bg-slate-100 hover:bg-slate-200 active:bg-slate-300 transition-colors"
        >
          <UIcon name="i-lucide-navigation" class="size-4 text-teal-700" aria-hidden="true" />
          <span>Directions</span>
        </a>

      </div>
    </div>

  </div>
</template>
