<script setup lang="ts">
/**
 * SH by sam(Salon) - G-10 Markaz, Islamabad
 * Expert beauty services including hair color, makeup, and skincare.
 */

definePageMeta({
  colorMode: 'light',
})

const business = {
  title: "SH by sam(Salon)",
  category: "Beauty salon",
  categories: ["Beauty salon"],
  address: "M2G8+RH4 SH by sam(Salon), G-10 Markaz G 10 Markaz G-10, Islamabad, Pakistan",
  complete_address: {
    borough: "G-10 Markaz G 10 Markaz G-10",
    street: "M2G8+RH4",
    city: "Islamabad",
    postal_code: "",
    state: "",
    country: "PK"
  },
  phone: "+92 51 2354174",
  review_count: 723,
  review_rating: 4.6,
  reviews_per_rating: {
    "1": 30,
    "2": 18,
    "3": 25,
    "4": 34,
    "5": 616
  },
  latitude: 33.677023,
  longitude: 73.0164661,
  timezone: "Asia/Karachi",
  thumbnail: "https://lh3.googleusercontent.com/grass-cs/AABkmLcaCe8ZSrB0l-uyVzLV0Rbw1ynGjPXPiqzvA3qGyCsMJuQKnDJvxgI5X6Ui3p2ZlJe8mCk5H58pBhz5_nXA-pco4UhTayT9SBdc2JwLUPyJmevMOkhHj75-qCLJzPGoVJgVhMl0=w1200-k-no",
  open_hours: {
    "Monday": ["9 AM–9:30 PM"],
    "Tuesday": ["9 AM–9:30 PM"],
    "Wednesday": ["9 AM–9:30 PM"],
    "Thursday": ["9 AM–9:30 PM"],
    "Friday": ["9 AM–9:30 PM"],
    "Saturday": ["9 AM–9:30 PM"],
    "Sunday": ["9 AM–9:30 PM"]
  },
  user_reviews: [
    {
      "Name": "Farheen Javaid",
      "ProfilePicture": "https://lh3.googleusercontent.com/a/ACg8ocIPPtWgqLbVYrZ-R8yup2Ky2O432OjVRCh7tHkgKJxDZChXZQ=s120-c-rp-mo-br100",
      "Rating": 5,
      "text_original": "Second visit to SH by Sam Nadeem, and I'm beyond satisfied. My hair color came out gorgeous, perfectly even, and exactly what I wanted. This is my second time going from dark to light, and I've had both done here because no one can do it better than her. Highly recommend",
      "published_at": "2026-11-24T16:28:32.943045Z"
    },
    {
      "Name": "Sehar Gull",
      "ProfilePicture": "https://lh3.googleusercontent.com/a/ACg8ocLt8wh7ub2Y_9MbpasKZHocKvUlC0MLOL_JkXEp_38dWjJ8RQ=s120-c-rp-mo-br100",
      "Rating": 5,
      "text_original": "I had such a wonderful experience at this salon! The two twin sisters were absolutely adorable, so sweet, welcoming, and professional. 💗 Ir um and Kiran did an amazing job with the waxing service, and I’m genuinely so happy with the experience.",
      "published_at": "2026-10-13T05:42:54.129584Z"
    },
    {
      "Name": "Laiba Noor",
      "ProfilePicture": "https://lh3.googleusercontent.com/a-/ALV-UjWNwee2q265t6D2jaWBuGW3H4KkfnPVmzIa3QYLNspWWTuxSJ8=s120-c-rp-mo-br100",
      "Rating": 5,
      "text_original": "I got my makeup done at the salon on two occasions for my sister’s wedding: once for her Mehndi and again for her Shalima, and I had a wonderful experience both times! Habiba created her signature look beautifully.",
      "published_at": "2026-11-12T11:23:31.890137Z"
    },
    {
      "Name": "Mishmal khan",
      "ProfilePicture": "https://lh3.googleusercontent.com/a/ACg8ocKL8yZaqR6xRMg_gtL26MnBo5GUYe2th8_vU9u1K806nT-Ar3zE=s120-c-rp-mo-br100",
      "Rating": 5,
      "text_original": "They completely removed the dead, dull layer from my skin and brought back a much healthier and fresher look. I truly appreciate their efforts and the quality of service they provide.",
      "published_at": "2026-08-22T14:15:24.311559Z"
    },
    {
      "Name": "Laiba Malik",
      "ProfilePicture": "https://lh3.googleusercontent.com/a/ACg8ocLML2Ru55vVYcF0BF5Qesp-nNBykLz7jc_X-crY9jvxun5G2A=s120-c-rp-mo-br100",
      "Rating": 5,
      "text_original": "I had my Xtenso treatment done by Sh Sam nadeem and I'm absolutely in love with the results! Special thanks to AIMAN, she was so professional, hardworking and extremely gentle with my hair.",
      "published_at": "2026-11-07T11:59:13.354758Z"
    }
  ]
}

// Computed & Helpers
const formattedAddress = computed(() => {
  const parts = business.complete_address
  return [parts.street, parts.borough, parts.city, parts.country]
    .filter(p => p && p !== 'M2G8+RH4') // Filter out plus code if it matches street
    .join(', ')
    .replace(/\|/g, '')
    .trim()
})

const telLink = computed(() => `tel:${business.phone.replace(/[^\d+]/g, '')}`)

const googleMapsDirUrl = computed(() => `https://www.google.com/maps/dir/?api=1&destination=${business.latitude},${business.longitude}&destination_place_id=${business.place_id || ''}`)

const googleMapsEmbedUrl = computed(() => `https://www.google.com/maps?q=${business.latitude},${business.longitude}&output=embed`)

const currentWeekday = ref<string | null>(null)
onMounted(() => {
  try {
    currentWeekday.value = new Intl.DateTimeFormat('en-US', {
      weekday: 'long',
      timeZone: business.timezone
    }).format(new Date())
  } catch (e) {
    currentWeekday.value = new Intl.DateTimeFormat('en-US', { weekday: 'long' }).format(new Date())
  }
})

const services = [
  { name: 'Expert Hair Color', icon: 'i-lucide-sparkles', description: 'Specializing in transformative color from dark to light and perfectly even tones.' },
  { name: 'Xtenso Hair Treatment', icon: 'i-lucide-scissors', description: 'Professional hair smoothing and strengthening treatments for a silky finish.' },
  { name: 'Bridal & Party Makeup', icon: 'i-lucide-palette', description: 'Signature looks for Mehndi, Shalima, and special occasions.' },
  { name: 'Advanced Skincare', icon: 'i-lucide-heart', description: 'Professional treatments to rejuvenate tanned, dull, or damaged skin.' },
  { name: 'Waxing Services', icon: 'i-lucide-check-circle', description: 'Gentle and professional waxing services with attention to detail.' }
]

const isMenuOpen = ref(false)
const toggleMenu = () => {
  isMenuOpen.value = !isMenuOpen.value
}

// SEO
useSeoMeta({
  title: `${business.title} | Premium Beauty Salon in G-10 Markaz, Islamabad`,
  description: `Experience professional beauty care at ${business.title}. Specializing in hair color, Xtenso treatments, bridal makeup, and skincare in Islamabad. 4.6 star rated with 700+ reviews.`,
  ogTitle: `${business.title} | Premium Beauty Salon in Islamabad`,
  ogDescription: `Expert hair color, makeup, and skincare services at ${business.title} in G-10 Markaz. Book your transformation today.`,
  ogType: 'website',
  twitterCard: 'summary_large_image',
})

useHead({
  htmlAttrs: {
    lang: 'en',
    class: 'scroll-smooth'
  }
})

useSchemaOrg([
  defineLocalBusiness({
    name: business.title,
    address: {
      addressLocality: business.complete_address.city,
      addressRegion: business.complete_address.state,
      postalCode: business.complete_address.postal_code,
      streetAddress: business.complete_address.street,
      addressCountry: business.complete_address.country,
    },
    geo: {
      latitude: business.latitude,
      longitude: business.longitude,
    },
    telephone: business.phone,
    aggregateRating: {
      ratingValue: business.review_rating,
      reviewCount: business.review_count,
    }
  })
])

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

const brandStyles = {
  '--brand': '#be185d',
  '--brand-dark': '#9d174d',
  '--brand-soft': '#fff1f2',
  '--brand-ink': '#881337',
}
</script>

<template>
  <div :style="brandStyles" class="min-h-dvh bg-white font-sans text-gray-900">
    <a href="#main" class="sr-only focus:not-sr-only focus:absolute focus:z-50 focus:bg-white focus:p-4 focus:text-(--brand-ink) focus:ring-2 focus:ring-(--brand) focus:outline-hidden">
      Skip to content
    </a>

    <!-- Header -->
    <header class="sticky top-0 z-40 border-b border-gray-100 bg-white/95 backdrop-blur-md">
      <nav class="mx-auto flex max-w-7xl items-center justify-between px-4 py-4 md:px-6">
        <div class="flex items-center gap-2">
          <span class="font-serif text-xl font-bold tracking-tight text-(--brand-ink)">{{ business.title }}</span>
        </div>

        <!-- Desktop Nav -->
        <div class="hidden items-center gap-8 md:flex">
          <a href="#about" class="text-sm font-medium text-gray-600 transition-colors hover:text-(--brand-ink)">About</a>
          <a href="#services" class="text-sm font-medium text-gray-600 transition-colors hover:text-(--brand-ink)">Services</a>
          <a href="#reviews" class="text-sm font-medium text-gray-600 transition-colors hover:text-(--brand-ink)">Reviews</a>
          <a href="#contact" class="text-sm font-medium text-gray-600 transition-colors hover:text-(--brand-ink)">Contact</a>
          <a :href="telLink" class="inline-flex items-center justify-center rounded-full bg-(--brand) px-5 py-2 text-sm font-semibold text-white shadow-sm transition-all hover:bg-(--brand-dark) active:scale-95">
            Call Now
          </a>
        </div>

        <!-- Mobile Toggle -->
        <button 
          @click="toggleMenu"
          class="flex h-10 w-10 items-center justify-center rounded-md md:hidden focus-visible:ring-2 focus-visible:ring-(--brand) focus-visible:outline-hidden"
          :aria-expanded="isMenuOpen"
          aria-controls="mobile-menu"
          aria-label="Toggle navigation menu"
        >
          <UIcon :name="isMenuOpen ? 'i-lucide-x' : 'i-lucide-menu'" class="size-6" />
        </button>
      </nav>

      <!-- Mobile Menu -->
      <Transition
        enter-active-class="transition duration-200 ease-out"
        enter-from-class="translate-y-[-10px] opacity-0"
        enter-to-class="translate-y-0 opacity-100"
        leave-active-class="transition duration-150 ease-in"
        leave-from-class="translate-y-0 opacity-100"
        leave-to-class="translate-y-[-10px] opacity-0"
      >
        <div v-if="isMenuOpen" id="mobile-menu" class="absolute inset-x-0 top-full border-b border-gray-100 bg-white p-4 shadow-xl md:hidden">
          <div class="flex flex-col gap-4">
            <a href="#about" @click="isMenuOpen = false" class="block py-2 text-lg font-medium text-gray-700">About</a>
            <a href="#services" @click="isMenuOpen = false" class="block py-2 text-lg font-medium text-gray-700">Services</a>
            <a href="#reviews" @click="isMenuOpen = false" class="block py-2 text-lg font-medium text-gray-700">Reviews</a>
            <a href="#contact" @click="isMenuOpen = false" class="block py-2 text-lg font-medium text-gray-700">Contact</a>
            <a :href="telLink" class="mt-2 flex w-full items-center justify-center rounded-xl bg-(--brand) py-4 font-bold text-white shadow-sm">
              Call {{ business.phone }}
            </a>
          </div>
        </div>
      </Transition>
    </header>

    <main id="main">
      <!-- Hero -->
      <section class="relative overflow-hidden bg-gray-50 pt-16 pb-24 md:pt-24 md:pb-32">
        <div class="mx-auto flex max-w-7xl flex-col items-center px-4 md:flex-row md:px-6">
          <div class="w-full text-center md:w-1/2 md:text-left">
            <UBadge color="neutral" variant="subtle" size="lg" class="mb-6 font-medium tracking-wide text-(--brand-ink)">
              {{ business.category }}
            </UBadge>
            <h1 class="mb-6 font-serif text-4xl font-bold tracking-tight text-gray-900 md:text-6xl lg:text-7xl">
              {{ business.title }}
            </h1>
            <p class="mx-auto mb-10 max-w-lg text-lg leading-relaxed text-gray-600 md:mx-0 md:text-xl">
              Experience the pinnacle of beauty care in Islamabad. Specializing in expert hair transformations, signature bridal makeup, and professional skincare.
            </p>
            
            <div class="flex flex-col items-center gap-4 sm:flex-row md:justify-start">
              <a :href="telLink" class="group flex w-full items-center justify-center gap-2 rounded-full bg-(--brand) px-8 py-4 text-lg font-bold text-white shadow-lg transition-all hover:bg-(--brand-dark) hover:shadow-rose-200/50 sm:w-auto">
                <UIcon name="i-lucide-phone" class="size-5" />
                Book Your Session
              </a>
              <a :href="googleMapsDirUrl" target="_blank" rel="noopener noreferrer" class="flex w-full items-center justify-center gap-2 rounded-full border-2 border-gray-200 bg-white px-8 py-4 text-lg font-bold text-gray-700 transition-all hover:border-(--brand) hover:text-(--brand-ink) sm:w-auto">
                <UIcon name="i-lucide-map-pin" class="size-5" />
                Directions
              </a>
            </div>

            <div class="mt-8 flex items-center justify-center gap-2 md:justify-start">
              <div class="flex text-amber-400">
                <UIcon v-for="i in 5" :key="i" name="i-lucide-star" :class="['size-5', i <= Math.floor(business.review_rating) ? 'fill-current' : 'text-gray-200']" />
              </div>
              <span class="font-bold text-gray-900">{{ business.review_rating }}</span>
              <span class="text-gray-400">·</span>
              <span class="text-gray-600">{{ business.review_count }} Reviews on Google</span>
            </div>
          </div>

          <div class="relative mt-16 w-full md:mt-0 md:w-1/2">
            <div class="relative mx-auto aspect-square max-w-md overflow-hidden rounded-3xl shadow-2xl md:max-w-none">
              <img 
                :src="business.thumbnail" 
                :alt="`${business.title} interior`"
                class="h-full w-full object-cover"
                width="800"
                height="800"
                fetchpriority="high"
                loading="eager"
                referrerpolicy="no-referrer"
                decoding="async"
                @error="(e) => (e.target as HTMLElement).parentElement?.classList.add('hidden')"
              >
              <div class="absolute inset-0 bg-linear-to-t from-black/40 via-transparent to-transparent"></div>
              <div class="absolute bottom-6 left-6 text-white">
                <p class="font-medium">Premier G-10 Markaz Salon</p>
                <p class="text-sm opacity-80">Islamabad, Pakistan</p>
              </div>
            </div>
            <!-- Decorative Element -->
            <div class="absolute -top-6 -right-6 -z-10 h-32 w-32 rounded-full bg-(--brand-soft) blur-3xl"></div>
            <div class="absolute -bottom-6 -left-6 -z-10 h-48 w-48 rounded-full bg-rose-100/50 blur-3xl"></div>
          </div>
        </div>
      </section>

      <!-- Highlights -->
      <section class="border-y border-gray-100 bg-white py-12">
        <div class="mx-auto max-w-7xl px-4 md:px-6">
          <div class="grid grid-cols-2 gap-8 md:grid-cols-4">
            <div class="text-center">
              <p class="text-sm font-medium tracking-widest text-gray-400 uppercase">Reviews</p>
              <p class="mt-2 text-3xl font-bold text-gray-900">700+</p>
            </div>
            <div class="text-center">
              <p class="text-sm font-medium tracking-widest text-gray-400 uppercase">Rating</p>
              <p class="mt-2 text-3xl font-bold text-gray-900">4.6/5</p>
            </div>
            <div class="text-center">
              <p class="text-sm font-medium tracking-widest text-gray-400 uppercase">Specialty</p>
              <p class="mt-2 text-3xl font-bold text-gray-900">Hair & Makeup</p>
            </div>
            <div class="text-center">
              <p class="text-sm font-medium tracking-widest text-gray-400 uppercase">Status</p>
              <p class="mt-2 text-3xl font-bold text-gray-900" v-if="currentWeekday">
                Open Daily
              </p>
              <p class="mt-2 text-3xl font-bold text-gray-900" v-else>Active</p>
            </div>
          </div>
        </div>
      </section>

      <!-- About -->
      <section id="about" class="scroll-mt-24 py-24 md:py-32">
        <div class="mx-auto max-w-7xl px-4 md:px-6">
          <div class="flex flex-col gap-16 lg:flex-row lg:items-center">
            <div class="lg:w-1/2">
              <h2 class="mb-8 font-serif text-3xl font-bold text-gray-900 md:text-5xl">Where Beauty Meets Expertise</h2>
              <div class="space-y-6 text-lg leading-relaxed text-gray-600">
                <p>
                  At {{ business.title }}, led by the renowned Sam Nadeem, we provide a sanctuary for transformation and relaxation. Our dedicated team of professionals, including specialists like Habiba and Aiman, focus on delivering personalized results that exceed expectations.
                </p>
                <p>
                  Reviewers frequently mention our "signature signature looks" for weddings and our mastery in hair coloring—specifically our ability to guide hair beautifully from dark to light tones with precision and care.
                </p>
                <ul class="grid grid-cols-1 gap-4 pt-4 sm:grid-cols-2">
                  <li class="flex items-center gap-3">
                    <div class="flex size-6 shrink-0 items-center justify-center rounded-full bg-(--brand-soft) text-(--brand-ink)">
                      <UIcon name="i-lucide-check" class="size-4" />
                    </div>
                    <span class="font-medium text-gray-900">Expert Hair Technicians</span>
                  </li>
                  <li class="flex items-center gap-3">
                    <div class="flex size-6 shrink-0 items-center justify-center rounded-full bg-(--brand-soft) text-(--brand-ink)">
                      <UIcon name="i-lucide-check" class="size-4" />
                    </div>
                    <span class="font-medium text-gray-900">Bridal Makeup Specialists</span>
                  </li>
                  <li class="flex items-center gap-3">
                    <div class="flex size-6 shrink-0 items-center justify-center rounded-full bg-(--brand-soft) text-(--brand-ink)">
                      <UIcon name="i-lucide-check" class="size-4" />
                    </div>
                    <span class="font-medium text-gray-900">Premium Skincare Results</span>
                  </li>
                  <li class="flex items-center gap-3">
                    <div class="flex size-6 shrink-0 items-center justify-center rounded-full bg-(--brand-soft) text-(--brand-ink)">
                      <UIcon name="i-lucide-check" class="size-4" />
                    </div>
                    <span class="font-medium text-gray-900">Cooperative Environment</span>
                  </li>
                </ul>
              </div>
            </div>
            <div class="lg:w-1/2">
              <div class="relative">
                <div class="aspect-4/5 overflow-hidden rounded-3xl bg-gray-100 shadow-xl">
                  <img 
                    src="https://lh3.googleusercontent.com/p/AF1QipOn5T-h6I-K-6K-6K-6K-6K-6K-6K-6K-6K-6K-6=w800"
                    alt="Salon Ambience"
                    class="h-full w-full object-cover"
                    loading="lazy"
                    width="600"
                    height="750"
                    referrerpolicy="no-referrer"
                    @error="(e) => (e.target as HTMLElement).parentElement?.classList.add('hidden')"
                  >
                </div>
                <div class="absolute -bottom-10 -left-10 hidden rounded-2xl bg-(--brand-ink) p-8 text-white shadow-2xl md:block">
                  <p class="font-serif text-3xl font-bold">100%</p>
                  <p class="text-sm opacity-90">Customer Dedication</p>
                </div>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Services -->
      <section id="services" class="scroll-mt-24 bg-gray-50 py-24 md:py-32">
        <div class="mx-auto max-w-7xl px-4 md:px-6">
          <div class="mb-16 text-center">
            <h2 class="mb-4 font-serif text-3xl font-bold text-gray-900 md:text-5xl">Our Signature Services</h2>
            <p class="mx-auto max-w-2xl text-lg text-gray-600">
              Discover professional treatments tailored to your unique beauty needs, delivered with precision and care.
            </p>
          </div>

          <div class="grid gap-6 md:grid-cols-2 lg:grid-cols-3">
            <div 
              v-for="service in services" 
              :key="service.name"
              class="group flex flex-col rounded-3xl border border-gray-100 bg-white p-8 transition-all hover:border-(--brand-soft) hover:shadow-xl hover:shadow-rose-100/20"
            >
              <div class="mb-6 inline-flex size-14 items-center justify-center rounded-2xl bg-(--brand-soft) text-(--brand-ink) transition-transform group-hover:scale-110">
                <UIcon :name="service.icon" class="size-7" />
              </div>
              <h3 class="mb-3 text-xl font-bold text-gray-900">{{ service.name }}</h3>
              <p class="mb-6 flex-grow leading-relaxed text-gray-600">
                {{ service.description }}
              </p>
              <div class="flex items-center gap-2 font-semibold text-(--brand-ink)">
                <span>Learn more</span>
                <UIcon name="i-lucide-arrow-right" class="size-4 transition-transform group-hover:translate-x-1" />
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Reviews -->
      <section id="reviews" class="scroll-mt-24 py-24 md:py-32">
        <div class="mx-auto max-w-7xl px-4 md:px-6">
          <div class="mb-16 flex flex-col items-end justify-between gap-8 md:flex-row">
            <div class="max-w-xl">
              <h2 class="mb-4 font-serif text-3xl font-bold text-gray-900 md:text-5xl">Loved by Islamabad</h2>
              <p class="text-lg text-gray-600">
                Join hundreds of satisfied clients who have transformed their look at our salon. Real feedback from our Google community.
              </p>
            </div>
            <div class="shrink-0 rounded-2xl bg-(--brand-soft) p-6 text-center">
              <div class="mb-1 text-4xl font-bold text-(--brand-ink)">{{ business.review_rating }}</div>
              <div class="mb-2 flex justify-center text-amber-400">
                <UIcon v-for="i in 5" :key="i" name="i-lucide-star" class="size-5 fill-current" />
              </div>
              <div class="text-sm font-medium text-(--brand-ink)">{{ business.review_count }} Reviews</div>
            </div>
          </div>

          <!-- Review Distribution -->
          <div class="mb-20 max-w-3xl space-y-3">
            <div v-for="star in ['5', '4', '3', '2', '1']" :key="star" class="flex items-center gap-4">
              <span class="w-4 text-sm font-bold text-gray-600">{{ star }}</span>
              <UIcon name="i-lucide-star" class="size-4 fill-current text-amber-400" />
              <div class="h-2.5 flex-grow overflow-hidden rounded-full bg-gray-100">
                <div 
                  class="h-full bg-amber-400 transition-all duration-1000" 
                  :style="{ width: `${(Number(business.reviews_per_rating[star as keyof typeof business.reviews_per_rating]) / business.review_count) * 100}%` }"
                ></div>
              </div>
              <span class="w-12 text-right text-sm text-gray-400">{{ business.reviews_per_rating[star as keyof typeof business.reviews_per_rating] }}</span>
            </div>
          </div>

          <!-- Reviews Grid -->
          <div class="grid gap-8 md:grid-cols-2 lg:grid-cols-3">
            <div 
              v-for="review in business.user_reviews" 
              :key="review.Name"
              class="flex flex-col rounded-3xl bg-gray-50 p-8"
            >
              <div class="mb-6 flex items-center gap-4">
                <UAvatar :src="review.ProfilePicture" :alt="review.Name" size="lg" />
                <div>
                  <p class="font-bold text-gray-900">{{ review.Name }}</p>
                  <p class="text-xs text-gray-400">{{ new Date(review.published_at).toLocaleDateString('en-US', { month: 'long', year: 'numeric' }) }}</p>
                </div>
              </div>
              <div class="mb-4 flex text-amber-400">
                <UIcon v-for="i in 5" :key="i" name="i-lucide-star" class="size-4 fill-current" />
              </div>
              <p class="flex-grow italic leading-relaxed text-gray-700 whitespace-pre-line line-clamp-6">
                "{{ review.text_original }}"
              </p>
            </div>
          </div>

          <div class="mt-12 text-center">
            <a :href="business.link" target="_blank" rel="noopener noreferrer" class="inline-flex items-center gap-2 font-bold text-(--brand-ink) hover:underline">
              Read all reviews on Google
              <UIcon name="i-lucide-arrow-right" class="size-4" />
            </a>
          </div>
        </div>
      </section>

      <!-- Hours & Visit -->
      <section id="contact" class="scroll-mt-24 bg-gray-900 py-24 text-white md:py-32">
        <div class="mx-auto max-w-7xl px-4 md:px-6">
          <div class="grid flex-col gap-16 lg:grid-cols-2">
            <div>
              <h2 class="mb-8 font-serif text-3xl font-bold md:text-5xl">Plan Your Visit</h2>
              <p class="mb-12 text-lg text-gray-400">
                Located in the vibrant G-10 Markaz, we are open seven days a week to serve you better.
              </p>

              <div class="space-y-6">
                <div v-for="(hours, day) in business.open_hours" :key="day" 
                  class="flex items-center justify-between border-b border-gray-800 pb-4 transition-colors"
                  :class="{ 'text-(--brand-soft)': day === currentWeekday }"
                >
                  <span class="flex items-center gap-3 font-medium">
                    <UIcon v-if="day === currentWeekday" name="i-lucide-clock" class="size-4" />
                    {{ day }}
                  </span>
                  <span class="font-mono text-sm opacity-80">{{ hours[0] }}</span>
                </div>
              </div>
            </div>

            <div class="overflow-hidden rounded-3xl bg-gray-800">
              <div class="p-8">
                <h3 class="mb-6 text-xl font-bold">Contact Details</h3>
                <div class="space-y-6">
                  <div class="flex gap-4">
                    <div class="flex size-10 shrink-0 items-center justify-center rounded-xl bg-gray-700">
                      <UIcon name="i-lucide-map-pin" class="size-5 text-rose-400" />
                    </div>
                    <div>
                      <p class="text-sm font-bold text-gray-400 uppercase tracking-tight">Address</p>
                      <p class="mt-1 text-lg">{{ formattedAddress }}</p>
                    </div>
                  </div>
                  <div class="flex gap-4">
                    <div class="flex size-10 shrink-0 items-center justify-center rounded-xl bg-gray-700">
                      <UIcon name="i-lucide-phone" class="size-5 text-rose-400" />
                    </div>
                    <div>
                      <p class="text-sm font-bold text-gray-400 uppercase tracking-tight">Call Us</p>
                      <a :href="telLink" class="mt-1 block text-lg hover:text-rose-400">{{ business.phone }}</a>
                    </div>
                  </div>
                </div>
                
                <div class="mt-10 flex flex-col gap-4">
                  <a :href="telLink" class="flex w-full items-center justify-center rounded-2xl bg-(--brand) py-4 font-bold text-white transition-colors hover:bg-(--brand-dark)">
                    Call to Book
                  </a>
                  <a :href="googleMapsDirUrl" target="_blank" rel="noopener noreferrer" class="flex w-full items-center justify-center rounded-2xl border border-gray-600 py-4 font-bold text-white transition-colors hover:bg-gray-700">
                    Get Directions
                  </a>
                </div>
              </div>
              
              <div class="h-64 w-full grayscale contrast-125 md:h-80">
                <iframe
                  :src="googleMapsEmbedUrl"
                  width="100%"
                  height="100%"
                  style="border:0;"
                  allowfullscreen
                  loading="lazy"
                  referrerpolicy="no-referrer-when-downgrade"
                  title="SH by sam(Salon) Map Location"
                ></iframe>
              </div>
            </div>
          </div>
        </div>
      </section>
    </main>

    <!-- Footer -->
    <footer class="border-t border-gray-100 bg-white pt-24 pb-12">
      <div class="mx-auto max-w-7xl px-4 md:px-6">
        <div class="mb-16 grid gap-12 md:grid-cols-2 lg:grid-cols-4">
          <div class="lg:col-span-1">
            <span class="mb-6 block font-serif text-2xl font-bold text-(--brand-ink)">{{ business.title }}</span>
            <p class="text-gray-500">
              Islamabad's trusted destination for professional hair styling, bridal makeup, and skincare.
            </p>
          </div>
          <div>
            <h4 class="mb-6 font-bold text-gray-900">Quick Links</h4>
            <ul class="space-y-4 text-gray-600">
              <li><a href="#about" class="hover:text-(--brand-ink)">Our Story</a></li>
              <li><a href="#services" class="hover:text-(--brand-ink)">Treatments</a></li>
              <li><a href="#reviews" class="hover:text-(--brand-ink)">Testimonials</a></li>
              <li><a href="#contact" class="hover:text-(--brand-ink)">Visit Us</a></li>
            </ul>
          </div>
          <div>
            <h4 class="mb-6 font-bold text-gray-900">Services</h4>
            <ul class="space-y-4 text-gray-600">
              <li>Hair Coloring</li>
              <li>Bridal Makeup</li>
              <li>Party Makeup</li>
              <li>Skincare & Facials</li>
            </ul>
          </div>
          <div>
            <h4 class="mb-6 font-bold text-gray-900">Location</h4>
            <p class="text-gray-600">{{ business.complete_address.city }}, {{ business.complete_address.country }}</p>
            <p class="mt-2 text-gray-600">{{ business.phone }}</p>
            <a :href="business.link" target="_blank" rel="noopener noreferrer" class="mt-4 inline-flex items-center gap-2 font-bold text-(--brand-ink) hover:underline">
              Google Maps Profile
            </a>
          </div>
        </div>
        
        <div class="flex flex-col items-center justify-between border-t border-gray-100 pt-12 md:flex-row">
          <p class="text-sm text-gray-400">
            &copy; {{ new Date().getFullYear() }} {{ business.title }}. All rights reserved.
          </p>
          <div class="mt-4 flex items-center gap-6 text-sm text-gray-400 md:mt-0">
            <p>Designed with Care</p>
            <p>G-10 Markaz, Islamabad</p>
          </div>
        </div>
      </div>
    </footer>
  </div>
</template>

<style>
/* Custom Serif Fallback */
@font-face {
  font-family: 'BrandSerif';
  src: local('Playfair Display'), local('Georgia'), serif;
}

h1, h2, h3, .font-serif {
  font-family: 'BrandSerif', serif;
}

.line-clamp-6 {
  display: -webkit-box;
  -webkit-line-clamp: 6;
  -webkit-box-orient: vertical;
  overflow: hidden;
}

@media (prefers-reduced-motion: reduce) {
  .scroll-smooth {
    scroll-behavior: auto !important;
  }
}
</style>
