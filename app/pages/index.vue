<script setup lang="ts">
/**
 * SH by sam(Salon) - Official Landing Page
 * Created with Nuxt 4, Tailwind CSS v4, and Nuxt UI.
 */

// 1. Data Fetching
const { data: live } = await useFetch('/api/info.json', {
  default: () => null
})

// 2. Data Normalization & Defensive Helpers
const b = computed(() => live.value || {
  title: "SH by sam(Salon)",
  category: "Beauty salon",
  phone: "+92 51 2354174",
  review_rating: 4.6,
  review_count: 723,
  address: "G-10 Markaz, Islamabad, Pakistan",
  complete_address: { city: "Islamabad", country: "PK", borough: "G-10 Markaz" },
  open_hours: {
    Monday: ["9 AM–9:30 PM"],
    Tuesday: ["9 AM–9:30 PM"],
    Wednesday: ["9 AM–9:30 PM"],
    Thursday: ["9 AM–9:30 PM"],
    Friday: ["9 AM–9:30 PM"],
    Saturday: ["9 AM–9:30 PM"],
    Sunday: ["9 AM–9:30 PM"]
  },
  thumbnail: "https://lh3.googleusercontent.com/grass-cs/AABkmLcaCe8ZSrB0l-uyVzLV0Rbw1ynGjPXPiqzvA3qGyCsMJuQKnDJvxgI5X6Ui3p2ZlJe8mCk5H58pBhz5_nXA-pco4UhTayT9SBdc2JwLUPyJmevMOkhHj75-qCLJzPGoVJgVhMl0=w408-h471-k-no",
  user_reviews: []
})

function clean(v: any): string {
  return typeof v === 'string' ? v.trim().replace(/\s+/g, ' ') : ''
}

const businessName = computed(() => clean(b.value?.title) || 'SH by sam(Salon)')
const phoneNumber = computed(() => clean(b.value?.phone))
const rating = computed(() => b.value?.review_rating || 0)
const reviewCount = computed(() => b.value?.review_count || 0)

// 3. SEO & Metadata
useHead({
  htmlAttrs: { lang: 'en', class: 'scroll-smooth' }
})

useSeoMeta({
  title: `${businessName.value} | Premium Beauty Salon in Islamabad`,
  description: `Experience professional hair coloring, bridal makeup, and skincare at SH by sam(Salon) in G-10 Markaz, Islamabad. Over ${reviewCount.value} happy customers.`,
  ogTitle: businessName.value,
  ogDescription: `Top-rated beauty salon in Islamabad specializing in hair treatments, makeup, and waxing.`,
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
      streetAddress: b.value?.complete_address?.street || 'G-10 Markaz',
      addressLocality: b.value?.complete_address?.city || 'Islamabad',
      addressCountry: b.value?.complete_address?.country || 'PK'
    },
    geo: {
      latitude: b.value?.latitude,
      longitude: b.value?.longitude || b.value?.longtitude
    },
    telephone: phoneNumber.value,
    ratingValue: rating.value,
    ratingCount: reviewCount.value
  })
])

// 4. State & Interactive Logic
const isMenuOpen = ref(false)
const todayDay = ref('')
const form = reactive({
  name: '',
  email: '',
  phone: '',
  message: '',
  website: '' // Honeypot
})
const formStatus = ref<'idle' | 'sending' | 'success' | 'error'>('idle')

onMounted(() => {
  const days = ['Sunday', 'Monday', 'Tuesday', 'Wednesday', 'Thursday', 'Friday', 'Saturday']
  todayDay.value = days[new Date().getDay()]
  
  // Handle Escape key for menu
  window.addEventListener('keydown', (e) => {
    if (e.key === 'Escape') isMenuOpen.value = false
  })
})

function toggleMenu() { isMenuOpen.value = !isMenuOpen.value }
function closeMenu() { isMenuOpen.value = false }

function submitForm() {
  if (form.website) {
    formStatus.value = 'success'
    return
  }

  if (!form.name || !form.email || !form.message) return

  formStatus.value = 'sending'
  
  const subject = encodeURIComponent(`Enquiry from ${form.name} via Website`)
  const body = encodeURIComponent(
    `Name: ${form.name}\n` +
    `Email: ${form.email}\n` +
    `Phone: ${form.phone || 'Not provided'}\n\n` +
    `Message:\n${form.message}`
  )
  
  const mailtoUrl = `mailto:${b.value?.emails?.[0] || 'info@shbysam.example'}?subject=${subject}&body=${body}`
  
  window.location.href = mailtoUrl
  formStatus.value = 'success'
}

// 5. Computed Assets
const heroImage = computed(() => {
  if (Array.isArray(b.value?.images) && b.value.images.length > 0) return b.value.images[0]
  return b.value?.thumbnail || ''
})

const galleryImages = computed(() => {
  const imgs = Array.isArray(live.value?.images) ? live.value.images : []
  return imgs.slice(0, 9)
})

const featuredReviews = computed(() => {
  const revs = Array.isArray(live.value?.user_reviews) ? live.value.user_reviews : []
  return revs.filter(r => r.Rating >= 4 && (r.Description || r.text_original)).slice(0, 6)
})

const faqItems = [
  { label: 'What are your opening hours?', content: 'We are open daily from 9:00 AM to 9:30 PM, Monday through Sunday.' },
  { label: 'Where is the salon located?', content: 'We are located in G-10 Markaz, Islamabad. You can find us easily in the main commercial hub of G-10.' },
  { label: 'Do I need an appointment for bridal makeup?', content: 'While we welcome walk-ins for some services, we highly recommend booking in advance for bridal and party makeup to ensure availability.' },
  { label: 'What services do you specialize in?', content: 'We specialize in professional hair coloring (dark to light), bridal makeup, skincare treatments, and waxing services.' }
]

definePageMeta({
  colorMode: 'light'
})
</script>

<template>
  <div class="min-h-dvh bg-white text-gray-900 font-sans antialiased [--brand:#9d174d] [--brand-dark:#831843] [--brand-soft:#fdf2f8] [--brand-ink:#9d174d]">
    
    <!-- Accessibility: Skip to Content -->
    <a href="#content" class="sr-only focus:not-sr-only focus:fixed focus:top-4 focus:left-4 z-100 bg-(--brand) text-white px-4 py-2 rounded-md">
      Skip to content
    </a>

    <!-- Navigation Header -->
    <header class="sticky top-0 z-50 bg-white/90 backdrop-blur-md border-b border-gray-100 shadow-sm">
      <nav class="max-w-7xl mx-auto px-4 h-20 flex items-center justify-between">
        <div class="flex items-center gap-2">
          <span class="text-xl font-bold tracking-tight text-(--brand-ink)">SH</span>
          <span class="hidden sm:inline-block text-lg font-medium text-gray-600">by sam</span>
        </div>

        <!-- Desktop Menu -->
        <div class="hidden md:flex items-center gap-8">
          <a href="#about" class="text-sm font-medium hover:text-(--brand-ink) transition-colors">About</a>
          <a href="#services" class="text-sm font-medium hover:text-(--brand-ink) transition-colors">Services</a>
          <a href="#reviews" class="text-sm font-medium hover:text-(--brand-ink) transition-colors">Reviews</a>
          <a href="#contact" class="text-sm font-medium hover:text-(--brand-ink) transition-colors">Contact</a>
          <UButton :to="`tel:${phoneNumber}`" color="pink" size="md" class="bg-(--brand) hover:bg-(--brand-dark) text-white font-semibold shadow-sm">
            Call Now
          </UButton>
        </div>

        <!-- Mobile Toggle -->
        <button 
          @click="toggleMenu"
          class="md:hidden p-2 text-gray-600 hover:text-(--brand-ink) transition-colors"
          :aria-expanded="isMenuOpen"
          aria-controls="mobile-menu"
        >
          <UIcon :name="isMenuOpen ? 'i-lucide-x' : 'i-lucide-menu'" class="size-7" />
        </button>
      </nav>

      <!-- Mobile Menu Overlay -->
      <Transition
        enter-active-class="transition duration-200 ease-out"
        enter-from-class="opacity-0 -translate-y-4"
        enter-to-class="opacity-100 translate-y-0"
        leave-active-class="transition duration-150 ease-in"
        leave-from-class="opacity-100 translate-y-0"
        leave-to-class="opacity-0 -translate-y-4"
      >
        <div v-if="isMenuOpen" id="mobile-menu" class="absolute top-full left-0 w-full bg-white border-b border-gray-100 md:hidden p-6 shadow-xl">
          <div class="flex flex-col gap-5 text-center">
            <a @click="closeMenu" href="#about" class="text-lg font-medium py-2">About Us</a>
            <a @click="closeMenu" href="#services" class="text-lg font-medium py-2">Services</a>
            <a @click="closeMenu" href="#reviews" class="text-lg font-medium py-2">Testimonials</a>
            <a @click="closeMenu" href="#contact" class="text-lg font-medium py-2">Location</a>
            <UButton :to="`tel:${phoneNumber}`" block color="pink" size="lg" class="bg-(--brand) text-white">
              Call {{ phoneNumber }}
            </UButton>
          </div>
        </div>
      </Transition>
    </header>

    <main id="content">
      <!-- Hero Section -->
      <section class="relative min-h-[80dvh] flex items-center py-20 overflow-hidden">
        <div class="max-w-7xl mx-auto px-4 grid lg:grid-cols-2 gap-12 items-center">
          <div class="relative z-10 space-y-8 animate-fade-in">
            <div class="space-y-4">
              <UBadge variant="subtle" color="pink" class="text-xs uppercase tracking-widest font-bold px-3 py-1 bg-(--brand-soft) text-(--brand-ink)">
                {{ b.category || 'Beauty Salon' }}
              </UBadge>
              <h1 class="text-5xl md:text-7xl font-bold tracking-tight text-pretty leading-[1.1]">
                {{ businessName }}
              </h1>
              <p class="text-xl text-gray-600 max-w-lg leading-relaxed text-balance">
                Professional beauty care in the heart of Islamabad. Specializing in high-end hair coloring, bridal makeup, and rejuvenating skincare.
              </p>
            </div>

            <div class="flex flex-wrap gap-4">
              <UButton :to="`tel:${phoneNumber}`" size="xl" class="bg-(--brand) hover:bg-(--brand-dark) text-white px-8 h-14 font-bold shadow-md">
                Book an Appointment
              </UButton>
              <UButton to="#services" variant="outline" color="pink" size="xl" class="px-8 h-14 font-semibold border-2">
                Our Services
              </UButton>
            </div>

            <div v-if="rating" class="flex items-center gap-4 pt-4 border-t border-gray-100 max-w-xs">
              <div class="flex items-center text-yellow-400">
                <UIcon v-for="i in 5" :key="i" :name="i <= Math.floor(rating) ? 'i-lucide-star' : 'i-lucide-star-half'" class="size-5" />
              </div>
              <span class="font-bold text-lg">{{ rating }} / 5</span>
              <span class="text-gray-400 text-sm">({{ reviewCount }} reviews)</span>
            </div>
          </div>

          <div class="relative group">
            <div class="absolute -inset-4 bg-(--brand-soft) rounded-3xl -rotate-2 group-hover:rotate-0 transition-transform duration-500"></div>
            <div class="relative h-[500px] lg:h-[600px] rounded-2xl overflow-hidden shadow-2xl border-8 border-white">
              <img 
                v-if="heroImage"
                :src="heroImage" 
                :alt="businessName"
                class="size-full object-cover"
                loading="eager"
                fetchpriority="high"
                referrerpolicy="no-referrer"
              >
              <div v-else class="size-full bg-linear-to-br from-(--brand-soft) to-gray-50 flex items-center justify-center">
                <UIcon name="i-lucide-sparkles" class="size-20 text-(--brand-ink) opacity-20" />
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Highlights Bar -->
      <section class="bg-gray-50 py-12 border-y border-gray-100">
        <div class="max-w-7xl mx-auto px-4 grid grid-cols-2 md:grid-cols-4 gap-8">
          <div class="text-center space-y-1">
            <p class="text-3xl font-bold text-(--brand-ink)">{{ reviewCount }}+</p>
            <p class="text-xs uppercase font-bold text-gray-500 tracking-tighter">Happy Clients</p>
          </div>
          <div class="text-center space-y-1">
            <p class="text-3xl font-bold text-(--brand-ink)">G-10</p>
            <p class="text-xs uppercase font-bold text-gray-500 tracking-tighter">Prime Location</p>
          </div>
          <div class="text-center space-y-1">
            <p class="text-3xl font-bold text-(--brand-ink)">12h</p>
            <p class="text-xs uppercase font-bold text-gray-500 tracking-tighter">Daily Service</p>
          </div>
          <div class="text-center space-y-1">
            <p class="text-3xl font-bold text-(--brand-ink)">4.6★</p>
            <p class="text-xs uppercase font-bold text-gray-500 tracking-tighter">Google Rating</p>
          </div>
        </div>
      </section>

      <!-- Services Section -->
      <section id="services" class="py-24 bg-white scroll-mt-20">
        <div class="max-w-7xl mx-auto px-4 space-y-16">
          <div class="max-w-3xl space-y-4">
            <h2 class="text-4xl font-bold tracking-tight">Our Specialties</h2>
            <p class="text-lg text-gray-600">Expert beauty services tailored to your unique style and needs.</p>
          </div>

          <div class="grid md:grid-cols-2 lg:grid-cols-4 gap-6">
            <div class="group p-8 rounded-2xl bg-white border border-gray-100 shadow-xs hover:shadow-lg hover:border-(--brand-soft) transition-all">
              <div class="size-14 rounded-xl bg-(--brand-soft) text-(--brand-ink) flex items-center justify-center mb-6">
                <UIcon name="i-lucide-scissors" class="size-7" />
              </div>
              <h3 class="text-xl font-bold mb-3">Hair Styling</h3>
              <p class="text-gray-500 text-sm leading-relaxed">From professional dark-to-light transformations to precision cutting and Xtenso treatments.</p>
            </div>

            <div class="group p-8 rounded-2xl bg-white border border-gray-100 shadow-xs hover:shadow-lg hover:border-(--brand-soft) transition-all">
              <div class="size-14 rounded-xl bg-(--brand-soft) text-(--brand-ink) flex items-center justify-center mb-6">
                <UIcon name="i-lucide-palette" class="size-7" />
              </div>
              <h3 class="text-xl font-bold mb-3">Bridal Makeup</h3>
              <p class="text-gray-500 text-sm leading-relaxed">Signature bridal and party looks crafted with precision for your most special occasions.</p>
            </div>

            <div class="group p-8 rounded-2xl bg-white border border-gray-100 shadow-xs hover:shadow-lg hover:border-(--brand-soft) transition-all">
              <div class="size-14 rounded-xl bg-(--brand-soft) text-(--brand-ink) flex items-center justify-center mb-6">
                <UIcon name="i-lucide-heart" class="size-7" />
              </div>
              <h3 class="text-xl font-bold mb-3">Skincare</h3>
              <p class="text-gray-500 text-sm leading-relaxed">Advanced skincare treatments to restore your skin's natural glow and health.</p>
            </div>

            <div class="group p-8 rounded-2xl bg-white border border-gray-100 shadow-xs hover:shadow-lg hover:border-(--brand-soft) transition-all">
              <div class="size-14 rounded-xl bg-(--brand-soft) text-(--brand-ink) flex items-center justify-center mb-6">
                <UIcon name="i-lucide-sparkles" class="size-7" />
              </div>
              <h3 class="text-xl font-bold mb-3">Expert Waxing</h3>
              <p class="text-gray-500 text-sm leading-relaxed">Gentle and professional waxing services for smooth, flawless results every time.</p>
            </div>
          </div>
        </div>
      </section>

      <!-- About Section / Editorial -->
      <section id="about" class="py-24 bg-(--brand-soft) scroll-mt-20">
        <div class="max-w-7xl mx-auto px-4 grid lg:grid-cols-2 gap-16 items-center">
          <div class="order-2 lg:order-1 relative">
            <div class="aspect-square rounded-3xl overflow-hidden shadow-xl">
              <img 
                v-if="b.thumbnail" 
                :src="b.thumbnail" 
                alt="Inside SH by sam(Salon)" 
                class="size-full object-cover"
                loading="lazy"
              >
              <div v-else class="size-full bg-white flex items-center justify-center">
                <UIcon name="i-lucide-store" class="size-20 text-(--brand-ink) opacity-10" />
              </div>
            </div>
          </div>

          <div class="order-1 lg:order-2 space-y-8">
            <h2 class="text-4xl font-bold tracking-tight">The Art of Beauty</h2>
            <div class="space-y-6 text-lg text-gray-700 leading-relaxed">
              <p>
                At <strong>{{ businessName }}</strong>, we believe every woman deserves to look and feel her best. Our expert team, led by skilled professionals, brings years of experience in high-end transformations.
              </p>
              <p>
                Our clients frequently highlight our expertise in dark-to-light hair coloring and our signature makeup looks that stay flawless throughout your celebrations. We take pride in our gentle approach and attention to detail.
              </p>
            </div>
            
            <ul class="grid grid-cols-1 sm:grid-cols-2 gap-4">
              <li class="flex items-center gap-3 text-gray-600 font-medium">
                <UIcon name="i-lucide-check-circle" class="text-(--brand-ink) size-5" />
                Professional Staff
              </li>
              <li class="flex items-center gap-3 text-gray-600 font-medium">
                <UIcon name="i-lucide-check-circle" class="text-(--brand-ink) size-5" />
                Premium Products
              </li>
              <li class="flex items-center gap-3 text-gray-600 font-medium">
                <UIcon name="i-lucide-check-circle" class="text-(--brand-ink) size-5" />
                Modern Techniques
              </li>
              <li class="flex items-center gap-3 text-gray-600 font-medium">
                <UIcon name="i-lucide-check-circle" class="text-(--brand-ink) size-5" />
                Welcoming Environment
              </li>
            </ul>
          </div>
        </div>
      </section>

      <!-- Gallery -->
      <section v-if="galleryImages.length > 0" class="py-24 bg-white">
        <div class="max-w-7xl mx-auto px-4 space-y-12">
          <div class="text-center space-y-2">
            <h2 class="text-3xl font-bold tracking-tight">Our Work</h2>
            <p class="text-gray-500">A glimpse into the transformations at our salon.</p>
          </div>
          
          <div class="grid grid-cols-2 md:grid-cols-3 gap-4 lg:gap-6">
            <div v-for="(img, i) in galleryImages" :key="i" class="group relative aspect-square rounded-xl overflow-hidden bg-gray-100">
              <img 
                :src="img" 
                :alt="`Salon Work ${i+1}`" 
                class="size-full object-cover transition-transform duration-500 group-hover:scale-110"
                loading="lazy"
                referrerpolicy="no-referrer"
              >
            </div>
          </div>
        </div>
      </section>

      <!-- Reviews Section -->
      <section id="reviews" class="py-24 bg-gray-50 scroll-mt-20">
        <div class="max-w-7xl mx-auto px-4 space-y-16">
          <div class="flex flex-col md:flex-row md:items-end justify-between gap-6">
            <div class="space-y-4">
              <h2 class="text-4xl font-bold tracking-tight">Client Love</h2>
              <p class="text-lg text-gray-600">Hear from our clients who have experienced the SH by sam difference.</p>
            </div>
            <div class="bg-white p-6 rounded-2xl shadow-sm border border-gray-100 flex items-center gap-6">
              <div class="text-center">
                <p class="text-4xl font-bold text-gray-900">{{ rating }}</p>
                <div class="flex text-yellow-400 mt-1">
                  <UIcon v-for="i in 5" :key="i" name="i-lucide-star" class="size-4" />
                </div>
              </div>
              <div class="h-12 w-px bg-gray-100"></div>
              <div>
                <p class="font-bold text-gray-900">Highly Rated</p>
                <p class="text-sm text-gray-500">Based on {{ reviewCount }} Google reviews</p>
              </div>
            </div>
          </div>

          <div class="grid md:grid-cols-2 lg:grid-cols-3 gap-8">
            <div 
              v-for="review in featuredReviews" 
              :key="review.review_id"
              class="bg-white p-8 rounded-3xl shadow-xs border border-gray-100 flex flex-col h-full"
            >
              <div class="flex items-center gap-4 mb-6">
                <UAvatar 
                  :src="review.ProfilePicture" 
                  :alt="review.Name" 
                  size="lg"
                  class="bg-(--brand-soft) text-(--brand-ink)"
                />
                <div>
                  <p class="font-bold text-gray-900">{{ review.Name }}</p>
                  <p class="text-xs text-gray-400 uppercase tracking-wider">{{ review.When }}</p>
                </div>
              </div>
              
              <div class="flex text-yellow-400 mb-4">
                <UIcon v-for="i in Math.floor(review.Rating)" :key="i" name="i-lucide-star" class="size-4" />
              </div>

              <blockquote class="text-gray-600 italic leading-relaxed line-clamp-6 flex-grow">
                "{{ review.Description || review.text_original }}"
              </blockquote>
            </div>
          </div>
        </div>
      </section>

      <!-- Opening Hours & FAQ -->
      <section class="py-24 bg-white">
        <div class="max-w-7xl mx-auto px-4 grid lg:grid-cols-2 gap-20">
          <div class="space-y-12">
            <div class="space-y-4">
              <h2 class="text-3xl font-bold">Opening Hours</h2>
              <p class="text-gray-500">We are open 7 days a week to accommodate your schedule.</p>
            </div>

            <div class="bg-gray-50 rounded-3xl p-8 border border-gray-100 space-y-4">
              <div v-for="(hours, day) in b.open_hours" :key="day" 
                class="flex justify-between items-center py-3 border-b border-gray-200 last:border-0"
                :class="{ 'text-(--brand-ink) font-bold': day === todayDay }"
              >
                <span class="flex items-center gap-3">
                  <UIcon v-if="day === todayDay" name="i-lucide-calendar" class="size-5" />
                  {{ day }}
                </span>
                <span v-if="hours && hours.length > 0">{{ hours[0] }}</span>
                <span v-else class="text-gray-400">Closed</span>
              </div>
            </div>
          </div>

          <div class="space-y-12">
            <h2 class="text-3xl font-bold">Common Questions</h2>
            <UAccordion :items="faqItems" color="pink" variant="ghost" size="lg" />
          </div>
        </div>
      </section>

      <!-- Contact & Map -->
      <section id="contact" class="py-24 bg-gray-50 scroll-mt-20">
        <div class="max-w-7xl mx-auto px-4 space-y-16">
          <div class="grid lg:grid-cols-2 gap-16">
            
            <!-- Contact Info & Form -->
            <div class="space-y-12">
              <div class="space-y-4">
                <h2 class="text-4xl font-bold tracking-tight">Get in Touch</h2>
                <p class="text-lg text-gray-600">Send us a message or find us at our salon in Islamabad.</p>
              </div>

              <div class="space-y-6">
                <div v-if="phoneNumber" class="flex items-center gap-6 p-6 bg-white rounded-2xl border border-gray-100 shadow-xs">
                  <div class="size-12 rounded-full bg-(--brand-soft) text-(--brand-ink) flex items-center justify-center shrink-0">
                    <UIcon name="i-lucide-phone" class="size-6" />
                  </div>
                  <div>
                    <p class="text-xs font-bold text-gray-400 uppercase tracking-widest">Call Us</p>
                    <p class="text-xl font-bold">{{ phoneNumber }}</p>
                  </div>
                </div>

                <div v-if="b.address" class="flex items-center gap-6 p-6 bg-white rounded-2xl border border-gray-100 shadow-xs">
                  <div class="size-12 rounded-full bg-(--brand-soft) text-(--brand-ink) flex items-center justify-center shrink-0">
                    <UIcon name="i-lucide-map-pin" class="size-6" />
                  </div>
                  <div>
                    <p class="text-xs font-bold text-gray-400 uppercase tracking-widest">Visit Us</p>
                    <p class="text-lg font-bold leading-tight">{{ b.address }}</p>
                  </div>
                </div>
              </div>

              <!-- Form -->
              <div class="bg-white p-10 rounded-3xl border border-gray-100 shadow-md space-y-8">
                <div v-if="formStatus === 'success'" class="text-center py-8 space-y-4" aria-live="polite">
                  <UIcon name="i-lucide-mail-check" class="size-16 text-green-500 mx-auto" />
                  <h3 class="text-2xl font-bold">Email Ready!</h3>
                  <p class="text-gray-600">Your email application should have opened. If not, please email us directly at {{ b.emails?.[0] || 'shbysam@example.com' }}.</p>
                  <UButton variant="outline" @click="formStatus = 'idle'" class="mt-4">Send another message</UButton>
                </div>

                <form v-else @submit.prevent="submitForm" class="space-y-6">
                  <div class="grid sm:grid-cols-2 gap-6">
                    <div class="space-y-2">
                      <label for="name" class="text-sm font-bold text-gray-700">Name *</label>
                      <input 
                        v-model="form.name" 
                        type="text" id="name" required maxlength="100"
                        class="w-full px-4 py-3 rounded-xl border border-gray-200 focus:border-(--brand) focus:ring-2 focus:ring-(--brand-soft) outline-hidden transition-all"
                        placeholder="Your full name"
                      >
                    </div>
                    <div class="space-y-2">
                      <label for="email" class="text-sm font-bold text-gray-700">Email *</label>
                      <input 
                        v-model="form.email" 
                        type="email" id="email" required maxlength="254"
                        class="w-full px-4 py-3 rounded-xl border border-gray-200 focus:border-(--brand) focus:ring-2 focus:ring-(--brand-soft) outline-hidden transition-all"
                        placeholder="your@email.com"
                      >
                    </div>
                  </div>

                  <div class="space-y-2">
                    <label for="message" class="text-sm font-bold text-gray-700">Message *</label>
                    <textarea 
                      v-model="form.message" 
                      id="message" required rows="4" maxlength="2000"
                      class="w-full px-4 py-3 rounded-xl border border-gray-200 focus:border-(--brand) focus:ring-2 focus:ring-(--brand-soft) outline-hidden transition-all resize-none"
                      placeholder="How can we help you?"
                    ></textarea>
                  </div>

                  <!-- Honeypot -->
                  <div class="hidden">
                    <input v-model="form.website" type="text" tabindex="-1" aria-hidden="true" autocomplete="off">
                  </div>

                  <p class="text-xs text-gray-400">
                    This form opens your email app with your message ready to send.
                  </p>

                  <UButton 
                    type="submit" 
                    block size="xl" 
                    class="bg-(--brand) text-white font-bold h-14"
                    :loading="formStatus === 'sending'"
                  >
                    Prepare Email Enquiry
                  </UButton>
                </form>
              </div>
            </div>

            <!-- Map View -->
            <div class="relative h-full min-h-[400px] lg:min-h-0 rounded-3xl overflow-hidden shadow-xl border-4 border-white">
              <iframe
                v-if="b.latitude && (b.longitude || b.longtitude)"
                width="100%"
                height="100%"
                style="border:0; min-height: 500px;"
                loading="lazy"
                allowfullscreen
                referrerpolicy="no-referrer-when-downgrade"
                :src="`https://www.google.com/maps/embed/v1/place?key=&q=${b.latitude},${b.longitude || b.longtitude}`"
              ></iframe>
              <div v-else class="size-full bg-gray-200 flex items-center justify-center p-12 text-center">
                <div class="space-y-4">
                  <UIcon name="i-lucide-map" class="size-16 text-gray-400 mx-auto" />
                  <p class="text-gray-500 font-medium">{{ b.address }}</p>
                  <UButton :to="`https://www.google.com/maps/search/?api=1&query=${encodeURIComponent(b.address || businessName)}`" target="_blank" color="white" variant="solid">
                    View on Google Maps
                  </UButton>
                </div>
              </div>
            </div>
          </div>
        </div>
      </section>
    </main>

    <!-- Footer -->
    <footer class="bg-gray-900 text-white py-16">
      <div class="max-w-7xl mx-auto px-4 grid md:grid-cols-3 gap-12">
        <div class="space-y-6">
          <div class="flex items-center gap-2">
            <span class="text-2xl font-bold text-(--brand-soft)">SH</span>
            <span class="text-xl font-medium">by sam</span>
          </div>
          <p class="text-gray-400 leading-relaxed max-w-xs">
            Premium beauty care in Islamabad. Experience the best in hair styling, makeup, and skincare.
          </p>
        </div>

        <div class="space-y-6">
          <h4 class="text-lg font-bold">Quick Links</h4>
          <nav class="flex flex-col gap-3">
            <a href="#about" class="text-gray-400 hover:text-white transition-colors">About</a>
            <a href="#services" class="text-gray-400 hover:text-white transition-colors">Services</a>
            <a href="#reviews" class="text-gray-400 hover:text-white transition-colors">Reviews</a>
            <a href="#contact" class="text-gray-400 hover:text-white transition-colors">Contact</a>
          </nav>
        </div>

        <div class="space-y-6">
          <h4 class="text-lg font-bold">Business Info</h4>
          <div class="space-y-4 text-gray-400">
            <p class="flex items-start gap-3">
              <UIcon name="i-lucide-map-pin" class="size-5 shrink-0 text-(--brand-soft)" />
              {{ b.address }}
            </p>
            <p class="flex items-center gap-3">
              <UIcon name="i-lucide-phone" class="size-5 shrink-0 text-(--brand-soft)" />
              {{ phoneNumber }}
            </p>
            <p class="flex items-center gap-3">
              <UIcon name="i-lucide-clock" class="size-5 shrink-0 text-(--brand-soft)" />
              Open Daily: 9 AM - 9:30 PM
            </p>
          </div>
        </div>
      </div>

      <div class="max-w-7xl mx-auto px-4 mt-16 pt-8 border-t border-gray-800 flex flex-col md:flex-row justify-between items-center gap-4 text-sm text-gray-500">
        <p>&copy; {{ new Date().getFullYear() }} {{ businessName }}. All rights reserved.</p>
        <div class="flex items-center gap-6">
          <a v-if="b.link" :href="b.link" target="_blank" rel="noopener" class="hover:text-white transition-colors">Find us on Google</a>
        </div>
      </div>
    </footer>

    <!-- Mobile Sticky Action Bar -->
    <div class="md:hidden fixed bottom-0 left-0 right-0 z-50 bg-white/95 backdrop-blur-md border-t border-gray-200 p-4 pb-[calc(1rem+env(safe-area-inset-bottom))] shadow-2xl flex gap-4">
      <UButton 
        :to="`tel:${phoneNumber}`" 
        block color="pink" size="lg" 
        class="flex-1 bg-(--brand) text-white h-12 font-bold"
      >
        <UIcon name="i-lucide-phone" class="mr-2" />
        Call
      </UButton>
      <UButton 
        :to="`https://www.google.com/maps/search/?api=1&query=${encodeURIComponent(b.address || businessName)}`"
        target="_blank"
        block color="gray" variant="solid" size="lg" 
        class="flex-1 h-12 font-bold"
      >
        <UIcon name="i-lucide-map" class="mr-2" />
        Directions
      </UButton>
    </div>
  </div>
</template>

<style>
.animate-fade-in {
  animation: fadeIn 0.8s ease-out forwards;
}

@keyframes fadeIn {
  from { opacity: 0; transform: translateY(20px); }
  to { opacity: 1; transform: translateY(0); }
}

@media (prefers-reduced-motion: reduce) {
  .animate-fade-in {
    animation: none;
    opacity: 1;
    transform: none;
  }
}
</style>
