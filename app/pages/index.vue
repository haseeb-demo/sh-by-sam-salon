<script setup lang="ts">
/**
 * SH by sam(Salon) - Islamabad
 * Built with Nuxt 4, Nuxt UI, and Tailwind CSS v4.
 * Conversion-focused beauty salon landing page.
 */

definePageMeta({
  colorMode: 'light'
})

// --- Data Fetching ---
const { data: live } = await useFetch('/api/info.json', {
  default: () => null
})

// Standardizing data source
const b = computed(() => live.value || null)

// --- Helper Functions ---
function cleanString(value: unknown): string {
  if (typeof value !== 'string') return ''
  const result = value.trim().replace(/\s+/g, ' ')
  return (!result || result.toLowerCase() === 'n/a') ? '' : result
}

function safeArray<T>(value: unknown): T[] {
  return Array.isArray(value) ? value as T[] : []
}

function safeNumber(value: unknown): number | null {
  if (value === null || value === undefined || value === '') return null
  const number = Number(value)
  return Number.isFinite(number) ? number : null
}

const businessName = computed(() => cleanString(b.value?.title) || 'SH by sam(Salon)')
const category = computed(() => cleanString(b.value?.category) || 'Beauty Salon')
const city = computed(() => cleanString(b.value?.complete_address?.city) || 'Islamabad')
const phone = computed(() => cleanString(b.value?.phone))
const rating = computed(() => safeNumber(b.value?.review_rating))
const reviewCount = computed(() => safeNumber(b.value?.review_count))

// --- SEO & Meta ---
useSeoMeta({
  title: `${businessName.value} | Premium ${category.value} in ${city.value}`,
  description: `Experience professional hair color, makeup, and skincare at SH by sam(Salon) in G-10 Islamabad. Rated ${rating.value}/5 with ${reviewCount.value} reviews.`,
  ogTitle: `${businessName.value} | ${category.value} Islamabad`,
  ogDescription: `Elite beauty services in G-10 Markaz. Hair color by Sam Nadeem, professional makeup, and advanced skincare treatments.`,
  ogType: 'website',
  twitterCard: 'summary_large_image'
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

useSchemaOrg([
  defineLocalBusiness({
    name: businessName.value,
    address: {
      streetAddress: b.value?.complete_address?.street || '',
      addressLocality: b.value?.complete_address?.city || 'Islamabad',
      addressRegion: b.value?.complete_address?.state || '',
      postalCode: b.value?.complete_address?.postal_code || '',
      addressCountry: b.value?.complete_address?.country || 'PK'
    },
    geo: {
      latitude: b.value?.latitude,
      longitude: b.value?.longitude || b.value?.longtitude
    },
    telephone: phone.value,
    ratingValue: rating.value,
    reviewCount: reviewCount.value,
    priceRange: 'PKR'
  })
])

useHead({
  htmlAttrs: {
    lang: 'en',
    class: 'scroll-smooth'
  }
})

// --- State Management ---
const isMenuOpen = ref(false)
const todayDay = ref<string | null>(null)
const mounted = ref(false)

onMounted(() => {
  mounted.value = true
  const days = ['Sunday', 'Monday', 'Tuesday', 'Wednesday', 'Thursday', 'Friday', 'Saturday']
  todayDay.value = days[new Date().getDay()]

  const handleEscape = (e: KeyboardEvent) => {
    if (e.key === 'Escape') isMenuOpen.value = false
  }
  window.addEventListener('keydown', handleEscape)
  onUnmounted(() => window.removeEventListener('keydown', handleEscape))
})

// --- Derived Sections ---

// Services based on review mentions
const services = [
  {
    title: 'Professional Hair Styling',
    description: 'Specializing in hair color, dark-to-light transitions, and Xtenso treatments by Sam Nadeem and Aiman.',
    icon: 'i-lucide-scissors'
  },
  {
    title: 'Bridal & Party Makeup',
    description: 'Bespoke makeup looks by experts Habiba, Arzoo, and Sumaira for weddings, Mehndi, and special occasions.',
    icon: 'i-lucide-sparkles'
  },
  {
    title: 'Skincare & Facials',
    description: 'Advanced skincare treatments designed to restore health and radiance to sun-damaged or dull skin.',
    icon: 'i-lucide-heart'
  },
  {
    title: 'Personal Grooming',
    description: 'Dedicated threading, waxing, and grooming services provided by our gentle and professional team.',
    icon: 'i-lucide-user'
  }
]

// FAQ content
const faqs = [
  {
    label: 'Where is the salon located?',
    content: `We are located in G-10 Markaz, Islamabad, conveniently situated for clients across the capital.`
  },
  {
    label: 'What are your opening hours?',
    content: `We are open daily from 9:00 AM to 9:30 PM, seven days a week.`
  },
  {
    label: 'Do I need an appointment?',
    content: `While we welcome walk-ins, we highly recommend booking in advance for hair color and bridal services to ensure availability with our specialists.`
  },
  {
    label: 'Which specialists work here?',
    content: `Our team includes Sam Nadeem (Hair Color), Habiba (Makeup), Arzoo, Sumaira, and our dedicated skin specialists Kiran and Irum.`
  }
]

// Reviews Processing
const reviews = computed(() => {
  const list = safeArray<any>(b.value?.user_reviews)
  return list
    .filter(r => cleanString(r.Description || r.text_original))
    .slice(0, 6)
})

// --- Form Logic ---
const form = reactive({
  name: '',
  email: '',
  phone: '',
  message: '',
  website: '' // Honeypot
})

const formStatus = ref<'idle' | 'sending' | 'success' | 'error'>('idle')
const formFeedback = ref('')

const validateEmail = (email: string) => /^[^\s@]+@[^\s@]+\.[^\s@]+$/.test(email)

const handleContactSubmit = () => {
  if (formStatus.value === 'sending') return
  formStatus.value = 'sending'
  formFeedback.value = ''

  // Honeypot check
  if (form.website) {
    setTimeout(() => {
      formStatus.value = 'success'
      formFeedback.value = "Thank you! Your message has been prepared."
    }, 1000)
    return
  }

  // Validation
  if (!form.name.trim() || !form.email.trim() || !form.message.trim()) {
    formStatus.value = 'error'
    formFeedback.value = "Please fill in all required fields."
    return
  }

  if (!validateEmail(form.email)) {
    formStatus.value = 'error'
    formFeedback.value = "Please enter a valid email address."
    return
  }

  const recipient = b.value?.emails?.[0] || 'info@shbysam.example'
  const subject = `Enquiry from ${form.name.trim()} via Website`
  const body = `Name: ${form.name.trim()}\nEmail: ${form.email.trim()}\nPhone: ${form.phone.trim()}\n\nMessage:\n${form.message.trim()}`
  
  const mailtoUrl = `mailto:${recipient}?subject=${encodeURIComponent(subject)}&body=${encodeURIComponent(body)}`
  
  try {
    window.location.href = mailtoUrl
    formStatus.value = 'success'
    formFeedback.value = "Your email application has been opened. Please click 'Send' in your app."
  } catch (err) {
    formStatus.value = 'error'
    formFeedback.value = "Could not open email application. Please email us directly."
  }
}

// Maps and Directions
const coordinates = computed(() => {
  const lat = safeNumber(b.value?.latitude)
  const lng = safeNumber(b.value?.longitude || b.value?.longtitude)
  return (lat !== null && lng !== null) ? { lat, lng } : null
})

const directionsUrl = computed(() => {
  if (coordinates.value) {
    return `https://www.google.com/maps/dir/?api=1&destination=${coordinates.value.lat},${coordinates.value.lng}`
  }
  return b.value?.link || '#'
})

const mapsEmbedUrl = computed(() => {
  if (coordinates.value) {
    return `https://www.google.com/maps/embed?pb=!1m14!1m8!1m3!1d13284.14!2d${coordinates.value.lng}!3d${coordinates.value.lat}!3m2!1i1024!2i768!4f13.1!3m3!1m2!1s${b.value?.place_id || ''}!2s${encodeURIComponent(businessName.value)}!5e0!3m2!1sen!2spk!4v1700000000000!5m2!1sen!2spk`
  }
  return null
})
</script>

<template>
  <div class="min-h-dvh bg-white font-sans text-slate-900 selection:bg-rose-100 selection:text-rose-900"
    :style="{
      '--brand': '#b17a7a',
      '--brand-dark': '#8c5e5e',
      '--brand-soft': '#fdf2f2',
      '--brand-ink': '#6b4444'
    }"
  >
    <!-- Header -->
    <header class="sticky top-0 z-50 border-b border-slate-100 bg-white/90 backdrop-blur-md">
      <div class="mx-auto flex h-16 max-w-7xl items-center justify-between px-4 sm:px-6 lg:px-8">
        <a href="#top" class="flex items-center gap-2 group outline-hidden">
          <div class="size-8 rounded-full bg-(--brand) flex items-center justify-center text-white font-bold group-hover:scale-110 transition-transform">S</div>
          <span class="text-xl font-serif font-bold tracking-tight text-slate-900">{{ businessName }}</span>
        </a>

        <!-- Desktop Nav -->
        <nav class="hidden md:flex items-center gap-8 text-sm font-medium text-slate-600">
          <a href="#about" class="hover:text-(--brand) transition-colors">About</a>
          <a href="#services" class="hover:text-(--brand) transition-colors">Services</a>
          <a href="#reviews" class="hover:text-(--brand) transition-colors">Reviews</a>
          <a href="#location" class="hover:text-(--brand) transition-colors">Location</a>
          <UButton :to="phone ? `tel:${phone}` : '#contact'" 
            class="bg-(--brand) hover:bg-(--brand-dark) text-white px-6 py-2 rounded-full shadow-sm">
            Book Now
          </UButton>
        </nav>

        <!-- Mobile Menu Toggle -->
        <button 
          @click="isMenuOpen = !isMenuOpen"
          class="md:hidden p-2 rounded-lg text-slate-600 hover:bg-slate-50 transition-colors"
          aria-label="Toggle menu"
          :aria-expanded="isMenuOpen"
        >
          <UIcon :name="isMenuOpen ? 'i-lucide-x' : 'i-lucide-menu'" class="size-6" />
        </button>
      </div>

      <!-- Mobile Menu Overlay -->
      <Transition
        enter-active-class="transition duration-200 ease-out"
        enter-from-class="opacity-0 -translate-y-4"
        enter-to-class="opacity-100 translate-y-0"
        leave-active-class="transition duration-150 ease-in"
        leave-from-class="opacity-100 translate-y-0"
        leave-to-class="opacity-0 -translate-y-4"
      >
        <div v-if="isMenuOpen" class="absolute top-full left-0 w-full bg-white border-b border-slate-100 shadow-xl md:hidden py-6 px-4 flex flex-col gap-4">
          <a href="#about" @click="isMenuOpen = false" class="text-lg font-medium py-2">About Us</a>
          <a href="#services" @click="isMenuOpen = false" class="text-lg font-medium py-2">Services</a>
          <a href="#reviews" @click="isMenuOpen = false" class="text-lg font-medium py-2">Reviews</a>
          <a href="#location" @click="isMenuOpen = false" class="text-lg font-medium py-2">Location</a>
          <UButton :to="phone ? `tel:${phone}` : '#contact'" @click="isMenuOpen = false"
            class="bg-(--brand) hover:bg-(--brand-dark) text-white w-full py-4 text-lg rounded-xl">
            Call to Book
          </UButton>
        </div>
      </Transition>
    </header>

    <main id="top">
      <!-- Hero -->
      <section class="relative overflow-hidden pt-16 pb-24 md:pt-24 md:pb-32 bg-linear-to-b from-(--brand-soft) to-white">
        <div class="mx-auto max-w-7xl px-4 sm:px-6 lg:px-8 grid md:grid-cols-2 gap-12 items-center">
          <div class="max-w-xl">
            <UBadge v-if="city" class="bg-white text-(--brand-ink) border-(--brand)/20 mb-6 px-3 py-1 text-sm font-semibold">{{ city }}'s Premier Salon</UBadge>
            <h1 class="text-4xl md:text-6xl font-serif font-bold text-slate-900 leading-tight mb-6">
              {{ businessName }}
            </h1>
            <p class="text-lg md:text-xl text-slate-600 mb-8 text-pretty">
              Elite beauty services in the heart of Islamabad. Specializing in advanced hair color, professional makeup artistry, and luxury skincare treatments for your most special moments.
            </p>
            
            <div class="flex flex-col sm:flex-row gap-4">
              <UButton v-if="phone" :to="`tel:${phone}`"
                class="bg-(--brand) hover:bg-(--brand-dark) text-white px-8 py-4 rounded-xl text-lg font-bold shadow-lg shadow-(--brand)/20 flex items-center justify-center gap-2">
                <UIcon name="i-lucide-phone" class="size-5" />
                Call Now
              </UButton>
              <UButton href="#contact" variant="outline"
                class="border-slate-200 text-slate-700 hover:bg-slate-50 px-8 py-4 rounded-xl text-lg font-bold flex items-center justify-center">
                Inquire Online
              </UButton>
            </div>

            <div v-if="rating" class="mt-10 flex items-center gap-4">
              <div class="flex text-amber-400">
                <UIcon name="i-lucide-star" class="size-5 fill-current" v-for="i in 5" :key="i" />
              </div>
              <span class="text-sm font-medium text-slate-500">
                <strong class="text-slate-900">{{ rating }} / 5</strong> rating from {{ reviewCount }} happy clients
              </span>
            </div>
          </div>

          <div class="relative group">
            <div class="absolute inset-0 bg-(--brand) rounded-3xl translate-x-4 translate-y-4 -z-10 opacity-10"></div>
            <div class="aspect-[4/5] md:aspect-square rounded-3xl overflow-hidden bg-slate-100 shadow-2xl">
              <img 
                v-if="b?.thumbnail"
                :src="b.thumbnail" 
                :alt="businessName"
                class="w-full h-full object-cover"
                fetchpriority="high"
                decoding="async"
                referrerpolicy="no-referrer"
              />
              <div v-else class="w-full h-full flex items-center justify-center bg-linear-to-br from-(--brand) to-slate-200">
                <UIcon name="i-lucide-scissors" class="size-24 text-white/50" />
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Highlights & Today's Hours -->
      <section class="py-12 border-y border-slate-50">
        <div class="mx-auto max-w-7xl px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-2 md:grid-cols-4 gap-8">
            <div class="flex flex-col items-center text-center md:items-start md:text-left">
              <span class="text-xs uppercase tracking-widest text-slate-400 font-bold mb-2">Location</span>
              <span class="text-sm font-semibold text-slate-900">G-10 Markaz, Islamabad</span>
            </div>
            <div class="flex flex-col items-center text-center md:items-start md:text-left">
              <span class="text-xs uppercase tracking-widest text-slate-400 font-bold mb-2">Category</span>
              <span class="text-sm font-semibold text-slate-900">{{ category }}</span>
            </div>
            <div class="flex flex-col items-center text-center md:items-start md:text-left">
              <span class="text-xs uppercase tracking-widest text-slate-400 font-bold mb-2">Experience</span>
              <span class="text-sm font-semibold text-slate-900">Professional Specialists</span>
            </div>
            <div class="flex flex-col items-center text-center md:items-start md:text-left">
              <span class="text-xs uppercase tracking-widest text-slate-400 font-bold mb-2">Today's Hours</span>
              <span class="text-sm font-semibold text-slate-900">
                <span v-if="mounted && todayDay && b?.open_hours?.[todayDay]">
                  {{ b.open_hours[todayDay][0] }}
                </span>
                <span v-else>9:00 AM – 9:30 PM</span>
              </span>
            </div>
          </div>
        </div>
      </section>

      <!-- Services -->
      <section id="services" class="py-24 scroll-mt-24">
        <div class="mx-auto max-w-7xl px-4 sm:px-6 lg:px-8">
          <div class="max-w-2xl mx-auto text-center mb-16">
            <h2 class="text-3xl md:text-4xl font-serif font-bold mb-6">World-Class Beauty Services</h2>
            <p class="text-slate-600 text-pretty">
              At SH by sam(Salon), we combine artistry with technical expertise to deliver results that exceed expectations.
            </p>
          </div>
          <div class="grid sm:grid-cols-2 lg:grid-cols-4 gap-6">
            <div v-for="service in services" :key="service.title" 
              class="p-8 rounded-2xl bg-white border border-slate-100 shadow-sm hover:shadow-xl hover:-translate-y-1 transition-all duration-300">
              <div class="size-12 rounded-xl bg-(--brand-soft) text-(--brand-ink) flex items-center justify-center mb-6">
                <UIcon :name="service.icon" class="size-6" />
              </div>
              <h3 class="text-xl font-bold mb-4">{{ service.title }}</h3>
              <p class="text-sm text-slate-600 leading-relaxed">{{ service.description }}</p>
            </div>
          </div>
        </div>
      </section>

      <!-- Reviews -->
      <section id="reviews" class="py-24 bg-slate-50 scroll-mt-24 overflow-hidden">
        <div class="mx-auto max-w-7xl px-4 sm:px-6 lg:px-8">
          <div class="flex flex-col md:flex-row md:items-end justify-between gap-8 mb-16">
            <div class="max-w-2xl">
              <h2 class="text-3xl md:text-4xl font-serif font-bold mb-4">Loved by Our Clients</h2>
              <p class="text-slate-600">With over {{ reviewCount }} reviews, see why SH by sam(Salon) is Islamabad's favorite beauty destination.</p>
            </div>
            <UButton :to="b?.link || '#'" target="_blank" variant="link" class="text-(--brand-ink) font-bold p-0 flex items-center gap-2 underline">
              View all Google Reviews
            </UButton>
          </div>

          <div class="grid md:grid-cols-2 lg:grid-cols-3 gap-6">
            <div v-for="review in reviews" :key="review.review_id" 
              class="bg-white p-8 rounded-2xl shadow-sm border border-slate-100 flex flex-col h-full">
              <div class="flex items-center gap-4 mb-6">
                <UAvatar :src="review.ProfilePicture" :alt="review.Name" size="md" 
                  class="border-2 border-(--brand-soft)"
                />
                <div>
                  <h4 class="font-bold text-slate-900">{{ review.Name || 'Verified Guest' }}</h4>
                  <div class="flex text-amber-400 scale-75 origin-left">
                    <UIcon name="i-lucide-star" class="size-4 fill-current" v-for="i in 5" :key="i" />
                  </div>
                </div>
              </div>
              <p class="text-slate-600 text-sm leading-relaxed line-clamp-6 italic grow">
                "{{ review.Description || review.text_original }}"
              </p>
              <div class="mt-6 pt-6 border-t border-slate-50 text-[10px] uppercase tracking-widest text-slate-400 font-bold">
                {{ review.When || 'Recently' }} via Google
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Hours & Location -->
      <section id="location" class="py-24 scroll-mt-24">
        <div class="mx-auto max-w-7xl px-4 sm:px-6 lg:px-8">
          <div class="grid lg:grid-cols-3 gap-12">
            <!-- Opening Hours -->
            <div class="bg-(--brand-soft) p-10 rounded-3xl h-fit">
              <h3 class="text-2xl font-serif font-bold text-(--brand-ink) mb-8">Opening Hours</h3>
              <ul class="space-y-4">
                <li v-for="(hours, day) in b?.open_hours || {}" :key="day" 
                  class="flex justify-between items-center text-sm"
                  :class="mounted && todayDay === day ? 'font-bold text-(--brand-ink)' : 'text-slate-600'">
                  <span>{{ day }}</span>
                  <span v-if="Array.isArray(hours)">{{ hours[0] }}</span>
                  <span v-else>Closed</span>
                </li>
              </ul>
              <div class="mt-10 pt-10 border-t border-(--brand)/10">
                <p class="text-xs font-bold text-(--brand-ink)/60 uppercase tracking-widest mb-4">Contact Details</p>
                <div v-if="phone" class="flex items-center gap-3 mb-4">
                  <UIcon name="i-lucide-phone" class="size-5 text-(--brand-ink)" />
                  <a :href="`tel:${phone}`" class="font-bold hover:underline">{{ phone }}</a>
                </div>
                <div v-if="b?.address" class="flex items-start gap-3">
                  <UIcon name="i-lucide-map-pin" class="size-5 text-(--brand-ink) shrink-0" />
                  <p class="text-sm leading-relaxed">{{ b.address }}</p>
                </div>
              </div>
            </div>

            <!-- Map -->
            <div class="lg:col-span-2 space-y-8">
              <div class="aspect-video w-full rounded-3xl overflow-hidden bg-slate-100 shadow-inner border border-slate-200">
                <iframe
                  v-if="mapsEmbedUrl"
                  :src="mapsEmbedUrl"
                  class="w-full h-full border-0"
                  loading="lazy"
                  referrerpolicy="no-referrer-when-downgrade"
                ></iframe>
                <div v-else class="w-full h-full flex flex-col items-center justify-center gap-4 text-slate-400">
                  <UIcon name="i-lucide-map" class="size-12" />
                  <p>Location map unavailable</p>
                </div>
              </div>
              <div class="flex gap-4">
                <UButton :to="directionsUrl" target="_blank"
                  class="bg-slate-900 hover:bg-slate-800 text-white px-8 py-4 rounded-xl flex-1 justify-center gap-2">
                  <UIcon name="i-lucide-map" class="size-5" />
                  Get Directions
                </UButton>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- FAQ -->
      <section class="py-24 bg-white">
        <div class="mx-auto max-w-3xl px-4 sm:px-6 lg:px-8">
          <h2 class="text-3xl md:text-4xl font-serif font-bold text-center mb-12">Frequently Asked Questions</h2>
          <UAccordion :items="faqs" variant="ghost" size="lg" color="white" 
            :ui="{ 
              item: { padding: 'pb-6 pt-2' },
              container: 'space-y-4 border-b border-slate-100'
            }"
          />
        </div>
      </section>

      <!-- Contact Form -->
      <section id="contact" class="py-24 bg-slate-50 scroll-mt-24">
        <div class="mx-auto max-w-7xl px-4 sm:px-6 lg:px-8">
          <div class="grid lg:grid-cols-2 gap-16 items-start">
            <div>
              <h2 class="text-3xl md:text-4xl font-serif font-bold mb-6">Get in Touch</h2>
              <p class="text-slate-600 mb-10">Have a question or want to book a bridal consultation? Use the form below or contact us directly.</p>
              
              <div class="space-y-8">
                <div class="flex items-center gap-4">
                  <div class="size-12 rounded-full bg-white shadow-sm flex items-center justify-center text-(--brand)">
                    <UIcon name="i-lucide-phone" class="size-6" />
                  </div>
                  <div>
                    <p class="text-xs font-bold text-slate-400 uppercase tracking-widest">Call us</p>
                    <a :href="`tel:${phone}`" class="text-lg font-bold hover:text-(--brand) transition-colors">{{ phone }}</a>
                  </div>
                </div>
                <div class="flex items-center gap-4">
                  <div class="size-12 rounded-full bg-white shadow-sm flex items-center justify-center text-(--brand)">
                    <UIcon name="i-lucide-mail" class="size-6" />
                  </div>
                  <div>
                    <p class="text-xs font-bold text-slate-400 uppercase tracking-widest">Email us</p>
                    <p class="text-lg font-bold">info@shbysam.example</p>
                  </div>
                </div>
              </div>
            </div>

            <div class="bg-white p-8 md:p-12 rounded-3xl shadow-xl border border-slate-100">
              <form @submit.prevent="handleContactSubmit" class="space-y-6">
                <!-- Honeypot -->
                <div class="hidden" aria-hidden="true">
                  <input v-model="form.website" type="text" tabindex="-1" autocomplete="off" />
                </div>

                <div class="grid md:grid-cols-2 gap-6">
                  <div class="space-y-2">
                    <label for="name" class="text-sm font-bold text-slate-700">Full Name *</label>
                    <input v-model="form.name" id="name" type="text" required maxlength="100"
                      class="w-full px-4 py-3 rounded-xl border border-slate-200 focus:ring-2 focus:ring-(--brand)/20 focus:border-(--brand) outline-hidden transition-all" />
                  </div>
                  <div class="space-y-2">
                    <label for="email" class="text-sm font-bold text-slate-700">Email Address *</label>
                    <input v-model="form.email" id="email" type="email" required maxlength="254"
                      class="w-full px-4 py-3 rounded-xl border border-slate-200 focus:ring-2 focus:ring-(--brand)/20 focus:border-(--brand) outline-hidden transition-all" />
                  </div>
                </div>

                <div class="space-y-2">
                  <label for="phone-input" class="text-sm font-bold text-slate-700">Phone Number (Optional)</label>
                  <input v-model="form.phone" id="phone-input" type="tel" maxlength="30"
                    class="w-full px-4 py-3 rounded-xl border border-slate-200 focus:ring-2 focus:ring-(--brand)/20 focus:border-(--brand) outline-hidden transition-all" />
                </div>

                <div class="space-y-2">
                  <label for="message" class="text-sm font-bold text-slate-700">Your Message *</label>
                  <textarea v-model="form.message" id="message" rows="4" required maxlength="2000"
                    class="w-full px-4 py-3 rounded-xl border border-slate-200 focus:ring-2 focus:ring-(--brand)/20 focus:border-(--brand) outline-hidden transition-all resize-none"></textarea>
                </div>

                <div class="flex flex-col gap-4">
                  <button 
                    type="submit" 
                    :disabled="formStatus === 'sending'"
                    class="w-full bg-(--brand) hover:bg-(--brand-dark) text-white font-bold py-4 rounded-xl transition-all shadow-lg shadow-(--brand)/20 disabled:opacity-50"
                  >
                    {{ formStatus === 'sending' ? 'Opening Email App...' : 'Send Message' }}
                  </button>
                  
                  <p class="text-[10px] text-center text-slate-400 italic">
                    This form opens your email app with your message ready to send.
                  </p>

                  <div v-if="formFeedback" 
                    aria-live="polite"
                    :class="formStatus === 'success' ? 'bg-emerald-50 text-emerald-800' : 'bg-rose-50 text-rose-800'"
                    class="p-4 rounded-xl text-sm font-medium text-center">
                    {{ formFeedback }}
                  </div>
                </div>
              </form>
            </div>
          </div>
        </div>
      </section>
    </main>

    <!-- Footer -->
    <footer class="bg-slate-900 text-slate-400 py-20">
      <div class="mx-auto max-w-7xl px-4 sm:px-6 lg:px-8">
        <div class="grid md:grid-cols-4 gap-12 mb-16">
          <div class="md:col-span-2">
            <h3 class="text-2xl font-serif font-bold text-white mb-6">{{ businessName }}</h3>
            <p class="max-w-md mb-8 leading-relaxed">
              Elevating beauty through precision and passion. Islamabad's trusted choice for elite hair styling, bridal transformations, and professional skincare.
            </p>
            <div class="flex gap-4">
              <UButton v-if="b?.link" :to="b.link" target="_blank" icon="i-lucide-map" variant="outline" class="border-white/10 text-white hover:bg-white/5" />
            </div>
          </div>
          <div>
            <h4 class="text-white font-bold mb-6">Quick Links</h4>
            <ul class="space-y-4 text-sm">
              <li><a href="#about" class="hover:text-white transition-colors">About Us</a></li>
              <li><a href="#services" class="hover:text-white transition-colors">Services</a></li>
              <li><a href="#reviews" class="hover:text-white transition-colors">Reviews</a></li>
              <li><a href="#location" class="hover:text-white transition-colors">Find Us</a></li>
            </ul>
          </div>
          <div>
            <h4 class="text-white font-bold mb-6">Address</h4>
            <p class="text-sm leading-relaxed mb-6">{{ b?.address || 'G-10 Markaz, Islamabad' }}</p>
            <UButton v-if="phone" :to="`tel:${phone}`" class="text-white font-bold p-0" variant="link">
              {{ phone }}
            </UButton>
          </div>
        </div>
        <div class="pt-8 border-t border-white/5 flex flex-col md:flex-row justify-between items-center gap-4 text-xs">
          <p>&copy; {{ new Date().getFullYear() }} {{ businessName }}. All rights reserved.</p>
          <p>Professional Beauty Services in Islamabad</p>
        </div>
      </div>
    </footer>

    <!-- Mobile Sticky Bar -->
    <div class="md:hidden fixed bottom-0 left-0 w-full z-40 bg-white border-t border-slate-100 p-4 pb-[env(safe-area-inset-bottom)] shadow-[0_-8px_30px_rgb(0,0,0,0.1)]">
      <div class="flex gap-3">
        <UButton v-if="phone" :to="`tel:${phone}`"
          class="flex-1 bg-(--brand) text-white font-bold h-12 rounded-xl flex items-center justify-center gap-2">
          <UIcon name="i-lucide-phone" class="size-5" />
          Call
        </UButton>
        <UButton :to="directionsUrl" target="_blank"
          class="flex-1 bg-slate-900 text-white font-bold h-12 rounded-xl flex items-center justify-center gap-2">
          <UIcon name="i-lucide-map" class="size-5" />
          Map
        </UButton>
      </div>
    </div>
  </div>
</template>

<style>
:root {
  --brand: #b17a7a;
  --brand-dark: #8c5e5e;
  --brand-soft: #fdf2f2;
  --brand-ink: #6b4444;
}

@keyframes fadeIn {
  from { opacity: 0; transform: translateY(10px); }
  to { opacity: 1; transform: translateY(0); }
}

[data-enter] {
  animation: fadeIn 0.8s ease-out forwards;
}

/* Reduced Motion Support */
@media (prefers-reduced-motion: reduce) {
  .scroll-smooth { scroll-behavior: auto !important; }
  [data-enter] { animation: none !important; }
  .transition-all { transition: none !important; }
}
</style>
