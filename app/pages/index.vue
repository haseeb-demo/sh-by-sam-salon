<script setup lang="ts">
import { ref } from 'vue'

const business = {
  title: "SH by sam(Salon)",
  category: "Beauty salon",
  address: "M2G8+RH4 SH by sam(Salon), G-10 Markaz G 10 Markaz G-10, Islamabad, Pakistan",
  phone: "+92 51 2354174",
  review_count: 723,
  review_rating: 4.6,
  thumbnail: "https://lh3.googleusercontent.com/grass-cs/AABkmLcaCe8ZSrB0l-uyVzLV0Rbw1ynGjPXPiqzvA3qGyCsMJuQKnDJvxgI5X6Ui3p2ZlJe8mCk5H58pBhz5_nXA-pco4UhTayT9SBdc2JwLUPyJmevMOkhHj75-qCLJzPGoVJgVhMl0=w408-h471-k-no",
  open_hours: {
    "Monday": ["9 AM–9:30 PM"],
    "Tuesday": ["9 AM–9:30 PM"],
    "Wednesday": ["9 AM–9:30 PM"],
    "Thursday": ["9 AM–9:30 PM"],
    "Friday": ["9 AM–9:30 PM"],
    "Saturday": ["9 AM–9:30 PM"],
    "Sunday": ["9 AM–9:30 PM"]
  },
  complete_address: {
    borough: "G-10 Markaz G 10 Markaz G-10",
    street: "M2G8+RH4",
    city: "Islamabad",
    country: "PK"
  },
  user_reviews: [
    {
      Name: "Farheen Javaid",
      Rating: 5,
      Description: "Second visit to SH by Sam Nadeem, and I'm beyond satisfied. My hair color came out gorgeous, perfectly even, and exactly what I wanted. This is my second time going from dark to light, and I've had both done here because no one can do it better than her. Highly recommend",
      When: "a week ago"
    },
    {
      Name: "Sehar Gull",
      Rating: 5,
      Description: "I had such a wonderful experience at this salon! The two twin sisters were absolutely adorable, so sweet, welcoming, and professional. 💗 Irum and Kiran did an amazing job with the waxing service, and I’m genuinely so happy with the experience.",
      When: "a month ago"
    },
    {
      Name: "Laiba Noor",
      Rating: 5,
      Description: "I got my makeup done at the salon on two occasions for my sister’s wedding: once for her Mehndi and again for her Walima, and I had a wonderful experience both times! Habiba, Arzoo, Sumaira, and the entire team were fantastic.",
      When: "2 weeks ago"
    },
    {
      Name: "Mishmal khan",
      Rating: 5,
      Description: "Then I came to this salon, and I was genuinely amazed by the results! They completely removed the dead, dull layer from my skin and brought back a much healthier and fresher look. Highly recommended!",
      When: "3 months ago"
    },
    {
      Name: "Laiba Malik",
      Rating: 5,
      Description: "I had my Xtenso treatment done by Sh Sam nadeem and I'm absolutely in love with the results! Special thanks to Aiman, she was so professional, hardworking and extremely gentle with my hair.",
      When: "3 weeks ago"
    }
  ],
  services: [
    { name: "Hair Styling & Coloring", description: "Expert cuts, gorgeous coloring, and specialized treatments like Xtenso by top stylists." },
    { name: "Bridal & Party Makeup", description: "Signature looks tailored to your skin type for weddings, mehndi, walima, and special occasions." },
    { name: "Professional Skincare", description: "Rejuvenating facials, tan removal, and treatments designed to restore healthy, glowing skin." },
    { name: "Salon Grooming & Waxing", description: "Gentle, attentive care and grooming services delivered by our professional team." }
  ]
}

const mobileMenuOpen = ref(false)

useSeoMeta({
  title: `${business.title} | ${business.category} in Islamabad`,
  description: `Visit ${business.title} in G-10 Markaz, Islamabad. Top-rated beauty salon offering expert hair coloring, bridal makeup, skincare treatments, and professional salon care.`,
  ogTitle: `${business.title} | ${business.category}`,
  ogDescription: `Experience premium beauty and skincare services at ${business.title} in Islamabad. Rated ${business.review_rating}/5 by over ${business.review_count} happy clients.`,
})

defineOgImage('BusinessInfo.takumi', {}, {
  width: 1200,
  height: 630
})
</script>

<template>
  <UApp>
    <div class="min-h-screen bg-white text-gray-900 font-sans selection:bg-rose-100 selection:text-rose-900">
      <!-- Header -->
      <header class="sticky top-0 z-50 bg-white/90 backdrop-blur-md border-b border-gray-100">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 h-20 flex items-center justify-between">
          <a href="#" class="flex items-center gap-2 group">
            <div class="w-10 h-10 rounded-xl bg-rose-50 flex items-center justify-center text-rose-600 font-bold text-lg border border-rose-100 group-hover:bg-rose-100 transition-colors">
              SH
            </div>
            <div>
              <span class="font-bold text-lg text-gray-900 tracking-tight block leading-none">SH by sam</span>
              <span class="text-xs text-rose-600 font-medium tracking-wider uppercase">Beauty Salon</span>
            </div>
          </a>

          <nav class="hidden md:flex items-center gap-8">
            <a href="#about" class="text-sm font-medium text-gray-600 hover:text-rose-600 transition-colors">About</a>
            <a href="#services" class="text-sm font-medium text-gray-600 hover:text-rose-600 transition-colors">Services</a>
            <a href="#reviews" class="text-sm font-medium text-gray-600 hover:text-rose-600 transition-colors">Reviews</a>
            <a href="#hours" class="text-sm font-medium text-gray-600 hover:text-rose-600 transition-colors">Hours</a>
            <a href="#contact" class="text-sm font-medium text-gray-600 hover:text-rose-600 transition-colors">Contact</a>
          </nav>

          <div class="hidden md:flex items-center gap-4">
            <UButton
              :to="`tel:${business.phone}`"
              color="rose"
              variant="solid"
              icon="i-lucide-phone"
              class="rounded-full px-5 py-2.5 font-medium shadow-sm hover:shadow transition-all"
            >
              Call Now
            </UButton>
          </div>

          <button
            @click="mobileMenuOpen = !mobileMenuOpen"
            class="md:hidden p-2 rounded-lg text-gray-600 hover:bg-gray-50 transition-colors"
            aria-label="Toggle Menu"
          >
            <UIcon :name="mobileMenuOpen ? 'i-lucide-x' : 'i-lucide-menu'" class="w-6 h-6" />
          </button>
        </div>

        <!-- Mobile Navigation Drawer -->
        <div v-if="mobileMenuOpen" class="md:hidden border-b border-gray-100 bg-white px-4 pt-2 pb-6 space-y-3">
          <a
            href="#about"
            @click="mobileMenuOpen = false"
            class="block px-3 py-2 rounded-lg text-base font-medium text-gray-700 hover:bg-rose-50 hover:text-rose-600"
          >
            About
          </a>
          <a
            href="#services"
            @click="mobileMenuOpen = false"
            class="block px-3 py-2 rounded-lg text-base font-medium text-gray-700 hover:bg-rose-50 hover:text-rose-600"
          >
            Services
          </a>
          <a
            href="#reviews"
            @click="mobileMenuOpen = false"
            class="block px-3 py-2 rounded-lg text-base font-medium text-gray-700 hover:bg-rose-50 hover:text-rose-600"
          >
            Reviews
          </a>
          <a
            href="#hours"
            @click="mobileMenuOpen = false"
            class="block px-3 py-2 rounded-lg text-base font-medium text-gray-700 hover:bg-rose-50 hover:text-rose-600"
          >
            Hours
          </a>
          <a
            href="#contact"
            @click="mobileMenuOpen = false"
            class="block px-3 py-2 rounded-lg text-base font-medium text-gray-700 hover:bg-rose-50 hover:text-rose-600"
          >
            Contact
          </a>
          <div class="pt-2">
            <UButton
              :to="`tel:${business.phone}`"
              color="rose"
              block
              icon="i-lucide-phone"
              class="rounded-xl py-3 font-medium"
            >
              Call {{ business.phone }}
            </UButton>
          </div>
        </div>
      </header>

      <main>
        <!-- Hero Section -->
        <section class="relative pt-12 pb-20 md:py-24 overflow-hidden bg-gradient-to-b from-rose-50/50 to-white">
          <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
            <div class="grid grid-cols-1 lg:grid-cols-12 gap-12 items-center">
              <div class="lg:col-span-7 space-y-6 text-center lg:text-left">
                <div class="inline-flex items-center gap-2 px-3.5 py-1.5 rounded-full bg-rose-100/80 text-rose-800 text-xs font-semibold tracking-wide uppercase">
                  <UIcon name="i-lucide-sparkles" class="w-4 h-4 text-rose-600" />
                  Islamabad's Premier Beauty Destination
                </div>
                
                <h1 class="text-4xl sm:text-5xl lg:text-6xl font-extrabold text-gray-900 tracking-tight leading-[1.1]">
                  Elevate Your Natural Beauty at <span class="text-rose-600">SH by sam</span>
                </h1>
                
                <p class="text-lg text-gray-600 max-w-2xl mx-auto lg:mx-0 font-normal leading-relaxed">
                  Experience exceptional hair coloring, stunning bridal makeup, professional skincare treatments, and personalized salon services in G-10 Markaz, Islamabad.
                </p>

                <div class="flex flex-col sm:flex-row items-center justify-center lg:justify-start gap-4 pt-2">
                  <UButton
                    :to="`tel:${business.phone}`"
                    color="rose"
                    size="xl"
                    icon="i-lucide-phone-call"
                    class="rounded-full px-8 py-4 font-semibold shadow-lg shadow-rose-600/20 hover:shadow-xl transition-all w-full sm:w-auto justify-center"
                  >
                    Book an Appointment
                  </UButton>
                  <UButton
                    to="#services"
                    color="gray"
                    variant="outline"
                    size="xl"
                    class="rounded-full px-8 py-4 font-semibold border-gray-300 text-gray-700 hover:bg-gray-50 transition-all w-full sm:w-auto justify-center"
                  >
                    Explore Services
                  </UButton>
                </div>

                <!-- Rating badge -->
                <div class="pt-6 flex items-center justify-center lg:justify-start gap-4 border-t border-gray-200/60">
                  <div class="flex items-center gap-1 text-amber-500">
                    <UIcon v-for="i in 5" :key="i" name="i-lucide-star" class="w-5 h-5 fill-amber-400 text-amber-400" />
                  </div>
                  <div class="text-sm font-medium text-gray-700">
                    <strong class="text-gray-900 font-bold">{{ business.review_rating }}</strong> / 5.0 rating based on <strong class="text-gray-900 font-bold">{{ business.review_count }}+</strong> Google reviews
                  </div>
                </div>
              </div>

              <div class="lg:col-span-5 relative">
                <div class="relative mx-auto max-w-md lg:max-w-none">
                  <div class="absolute -inset-2 bg-gradient-to-r from-rose-200 to-pink-200 rounded-3xl blur-xl opacity-70"></div>
                  <div class="relative rounded-3xl overflow-hidden shadow-2xl border border-gray-100 bg-white aspect-[4/5]">
                    <img
                      :src="business.thumbnail"
                      :alt="business.title"
                      class="w-full h-full object-cover transform hover:scale-105 transition-transform duration-700"
                    />
                    <div class="absolute bottom-0 inset-x-0 bg-gradient-to-t from-black/80 via-black/40 to-transparent p-6 text-white">
                      <div class="flex items-center gap-2 mb-1">
                        <UIcon name="i-lucide-map-pin" class="w-4 h-4 text-rose-400 shrink-0" />
                        <span class="text-sm font-medium text-rose-200">G-10 Markaz, Islamabad</span>
                      </div>
                      <p class="text-sm font-light text-gray-200">Dedicated professionals delivering flawless results.</p>
                    </div>
                  </div>
                </div>
              </div>
            </div>
          </div>
        </section>

        <!-- Trust / Highlights Section -->
        <section class="py-12 bg-white border-y border-gray-100">
          <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
            <div class="grid grid-cols-2 md:grid-cols-4 gap-6 text-center">
              <div class="p-6 rounded-2xl bg-gray-50/60 border border-gray-100 hover:bg-rose-50/30 transition-colors">
                <div class="w-12 h-12 rounded-xl bg-rose-100 text-rose-600 flex items-center justify-center mx-auto mb-3">
                  <UIcon name="i-lucide-star" class="w-6 h-6 fill-rose-600" />
                </div>
                <div class="text-2xl sm:text-3xl font-bold text-gray-900">{{ business.review_rating }} / 5</div>
                <div class="text-sm text-gray-600 mt-1">Google Rating</div>
              </div>

              <div class="p-6 rounded-2xl bg-gray-50/60 border border-gray-100 hover:bg-rose-50/30 transition-colors">
                <div class="w-12 h-12 rounded-xl bg-rose-100 text-rose-600 flex items-center justify-center mx-auto mb-3">
                  <UIcon name="i-lucide-users" class="w-6 h-6" />
                </div>
                <div class="text-2xl sm:text-3xl font-bold text-gray-900">{{ business.review_count }}+</div>
                <div class="text-sm text-gray-600 mt-1">Happy Clients</div>
              </div>

              <div class="p-6 rounded-2xl bg-gray-50/60 border border-gray-100 hover:bg-rose-50/30 transition-colors">
                <div class="w-12 h-12 rounded-xl bg-rose-100 text-rose-600 flex items-center justify-center mx-auto mb-3">
                  <UIcon name="i-lucide-clock" class="w-6 h-6" />
                </div>
                <div class="text-2xl sm:text-3xl font-bold text-gray-900">Open Daily</div>
                <div class="text-sm text-gray-600 mt-1">9:00 AM – 9:30 PM</div>
              </div>

              <div class="p-6 rounded-2xl bg-gray-50/60 border border-gray-100 hover:bg-rose-50/30 transition-colors">
                <div class="w-12 h-12 rounded-xl bg-rose-100 text-rose-600 flex items-center justify-center mx-auto mb-3">
                  <UIcon name="i-lucide-map-pin" class="w-6 h-6" />
                </div>
                <div class="text-2xl sm:text-3xl font-bold text-gray-900">G-10</div>
                <div class="text-sm text-gray-600 mt-1">Islamabad Markaz</div>
              </div>
            </div>
          </div>
        </section>

        <!-- About Section -->
        <section id="about" class="py-20 md:py-28 bg-gray-50/50">
          <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
            <div class="grid grid-cols-1 lg:grid-cols-12 gap-12 items-center">
              <div class="lg:col-span-6 relative">
                <div class="rounded-3xl overflow-hidden shadow-xl border border-gray-200 aspect-[4/3] bg-white">
                  <img
                    :src="business.thumbnail"
                    alt="SH by sam salon interior and styling"
                    class="w-full h-full object-cover"
                  />
                </div>
                <div class="absolute -bottom-6 -right-6 bg-white p-6 rounded-2xl shadow-xl border border-gray-100 hidden sm:block max-w-xs">
                  <div class="flex items-center gap-3 mb-2">
                    <div class="w-10 h-10 rounded-full bg-rose-100 flex items-center justify-center text-rose-600">
                      <UIcon name="i-lucide-heart" class="w-5 h-5 fill-rose-600" />
                    </div>
                    <div>
                      <h4 class="font-bold text-gray-900 text-sm">Expert Care</h4>
                      <p class="text-xs text-gray-500">Personalized attention</p>
                    </div>
                  </div>
                  <p class="text-xs text-gray-600">Dedicated professionals focused on delivering gorgeous, even coloring and revitalized skincare results.</p>
                </div>
              </div>

              <div class="lg:col-span-6 space-y-6">
                <div class="inline-flex items-center gap-2 px-3 py-1 rounded-full bg-rose-100 text-rose-800 text-xs font-semibold uppercase tracking-wider">
                  About Our Salon
                </div>
                <h2 class="text-3xl sm:text-4xl font-bold text-gray-900 tracking-tight">
                  Where Expertise Meets Personalized Beauty Care
                </h2>
                <p class="text-base text-gray-600 leading-relaxed">
                  Located in the heart of G-10 Markaz, Islamabad, <strong class="text-gray-900 font-semibold">{{ business.title }}</strong> has built a stellar reputation for delivering exceptional hair transformations, bridal styling, waxing, and specialized skincare treatments.
                </p>
                <p class="text-base text-gray-600 leading-relaxed">
                  Our professional team pays meticulous attention to detail, carefully assessing your hair and skin type to customize treatments that leave you looking and feeling your absolute best. Whether you are preparing for a wedding or seeking a rejuvenating skincare session, our welcoming environment ensures a wonderful salon experience every time.
                </p>

                <div class="grid grid-cols-1 sm:grid-cols-2 gap-4 pt-4">
                  <div class="flex items-start gap-3">
                    <div class="w-6 h-6 rounded-full bg-rose-100 text-rose-600 flex items-center justify-center shrink-0 mt-0.5">
                      <UIcon name="i-lucide-check" class="w-4 h-4 font-bold" />
                    </div>
                    <div>
                      <h3 class="font-semibold text-gray-900 text-sm">Professional Stylists</h3>
                      <p class="text-xs text-gray-600 mt-0.5">Experienced specialists in hair & makeup.</p>
                    </div>
                  </div>

                  <div class="flex items-start gap-3">
                    <div class="w-6 h-6 rounded-full bg-rose-100 text-rose-600 flex items-center justify-center shrink-0 mt-0.5">
                      <UIcon name="i-lucide-check" class="w-4 h-4 font-bold" />
                    </div>
                    <div>
                      <h3 class="font-semibold text-gray-900 text-sm">Custom Skincare</h3>
                      <p class="text-xs text-gray-600 mt-0.5">Treatments tailored for your skin type.</p>
                    </div>
                  </div>

                  <div class="flex items-start gap-3">
                    <div class="w-6 h-6 rounded-full bg-rose-100 text-rose-600 flex items-center justify-center shrink-0 mt-0.5">
                      <UIcon name="i-lucide-check" class="w-4 h-4 font-bold" />
                    </div>
                    <div>
                      <h3 class="font-semibold text-gray-900 text-sm">Bridal Specialists</h3>
                      <p class="text-xs text-gray-600 mt-0.5">Exquisite looks for your special occasions.</p>
                    </div>
                  </div>

                  <div class="flex items-start gap-3">
                    <div class="w-6 h-6 rounded-full bg-rose-100 text-rose-600 flex items-center justify-center shrink-0 mt-0.5">
                      <UIcon name="i-lucide-check" class="w-4 h-4 font-bold" />
                    </div>
                    <div>
                      <h3 class="font-semibold text-gray-900 text-sm">Welcoming Ambiance</h3>
                      <p class="text-xs text-gray-600 mt-0.5">Friendly, cooperative, and attentive staff.</p>
                    </div>
                  </div>
                </div>
              </div>
            </div>
          </div>
        </section>

        <!-- Services / Offerings Section -->
        <section id="services" class="py-20 md:py-28 bg-white">
          <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
            <div class="text-center max-w-3xl mx-auto mb-16 space-y-4">
              <div class="inline-flex items-center gap-2 px-3 py-1 rounded-full bg-rose-100 text-rose-800 text-xs font-semibold uppercase tracking-wider">
                Our Offerings
              </div>
              <h2 class="text-3xl sm:text-4xl font-bold text-gray-900 tracking-tight">
                Professional Beauty & Salon Services
              </h2>
              <p class="text-base text-gray-600">
                Discover our range of expert beauty treatments designed to enhance your natural grace and provide ultimate relaxation.
              </p>
            </div>

            <div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-4 gap-8">
              <div
                v-for="(service, idx) in business.services"
                :key="idx"
                class="bg-gray-50/60 rounded-3xl p-8 border border-gray-100 hover:border-rose-200 hover:bg-rose-50/20 transition-all duration-300 flex flex-col justify-between group"
              >
                <div>
                  <div class="w-14 h-14 rounded-2xl bg-rose-100 text-rose-600 flex items-center justify-center mb-6 group-hover:bg-rose-600 group-hover:text-white transition-colors duration-300">
                    <UIcon
                      :name="idx === 0 ? 'i-lucide-scissors' : idx === 1 ? 'i-lucide-sparkles' : idx === 2 ? 'i-lucide-smile' : 'i-lucide-heart-handshake'"
                      class="w-7 h-7"
                    />
                  </div>
                  <h3 class="text-xl font-bold text-gray-900 mb-3">{{ service.name }}</h3>
                  <p class="text-sm text-gray-600 leading-relaxed">{{ service.description }}</p>
                </div>
                <div class="pt-6 mt-6 border-t border-gray-200/60 flex items-center justify-between">
                  <span class="text-xs font-semibold text-rose-600 uppercase tracking-wider">Book Now</span>
                  <UIcon name="i-lucide-arrow-right" class="w-4 h-4 text-rose-600 transform group-hover:translate-x-1 transition-transform" />
                </div>
              </div>
            </div>

            <div class="mt-12 text-center">
              <UButton
                :to="`tel:${business.phone}`"
                color="rose"
                size="lg"
                icon="i-lucide-phone"
                class="rounded-full px-8 py-3.5 font-medium shadow-md hover:shadow-lg transition-all"
              >
                Call to Book an Appointment
              </UButton>
            </div>
          </div>
        </section>

        <!-- Why Choose Us -->
        <section class="py-20 md:py-28 bg-gray-900 text-white relative overflow-hidden">
          <div class="absolute inset-0 opacity-10 bg-[radial-gradient(#e11d48_1px,transparent_1px)] [background-size:16px_16px]"></div>
          <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 relative z-10">
            <div class="grid grid-cols-1 lg:grid-cols-12 gap-12 items-center">
              <div class="lg:col-span-6 space-y-6">
                <div class="inline-flex items-center gap-2 px-3 py-1 rounded-full bg-rose-900/60 text-rose-300 text-xs font-semibold uppercase tracking-wider border border-rose-800">
                  The SH Difference
                </div>
                <h2 class="text-3xl sm:text-4xl font-bold tracking-tight text-white">
                  Why Clients Keep Coming Back to SH by Sam
                </h2>
                <p class="text-base text-gray-300 leading-relaxed">
                  We believe beauty care is an art that requires precision, high-quality products, and a gentle, welcoming touch. Our clients trust us for consistent, remarkable results.
                </p>

                <div class="space-y-4 pt-2">
                  <div class="flex items-start gap-4">
                    <div class="w-8 h-8 rounded-full bg-rose-500/20 text-rose-400 flex items-center justify-center shrink-0 mt-1 border border-rose-500/30">
                      <UIcon name="i-lucide-check" class="w-5 h-5" />
                    </div>
                    <div>
                      <h3 class="font-semibold text-white text-base">Exceptional Hair Transformations</h3>
                      <p class="text-sm text-gray-400 mt-1">From dark to light, vibrant hair coloring, and smoothing treatments executed flawlessly.</p>
                    </div>
                  </div>

                  <div class="flex items-start gap-4">
                    <div class="w-8 h-8 rounded-full bg-rose-500/20 text-rose-400 flex items-center justify-center shrink-0 mt-1 border border-rose-500/30">
                      <UIcon name="i-lucide-check" class="w-5 h-5" />
                    </div>
                    <div>
                      <h3 class="font-semibold text-white text-base">Skin-Friendly Precision</h3>
                      <p class="text-sm text-gray-400 mt-1">Carefully assessed products tailored for combination and sensitive skin types.</p>
                    </div>
                  </div>

                  <div class="flex items-start gap-4">
                    <div class="w-8 h-8 rounded-full bg-rose-500/20 text-rose-400 flex items-center justify-center shrink-0 mt-1 border border-rose-500/30">
                      <UIcon name="i-lucide-check" class="w-5 h-5" />
                    </div>
                    <div>
                      <h3 class="font-semibold text-white text-base">Warm & Cooperative Team</h3>
                      <p class="text-sm text-gray-400 mt-1">Friendly twin sisters and professional stylists dedicated to making you feel at home.</p>
                    </div>
                  </div>
                </div>
              </div>

              <div class="lg:col-span-6 bg-gray-800/80 rounded-3xl p-8 sm:p-10 border border-gray-700/60 shadow-2xl backdrop-blur-sm">
                <h3 class="text-2xl font-bold text-white mb-6">Quick Overview</h3>
                <div class="space-y-6">
                  <div class="flex items-center justify-between pb-4 border-b border-gray-700">
                    <span class="text-gray-400 text-sm">Rating</span>
                    <div class="flex items-center gap-2">
                      <span class="font-bold text-white text-lg">4.6 / 5.0</span>
                      <div class="flex text-amber-400">
                        <UIcon name="i-lucide-star" class="w-4 h-4 fill-amber-400" />
                      </div>
                    </div>
                  </div>

                  <div class="flex items-center justify-between pb-4 border-b border-gray-700">
                    <span class="text-gray-400 text-sm">Total Reviews</span>
                    <span class="font-bold text-white text-lg">723+ Google Reviews</span>
                  </div>

                  <div class="flex items-center justify-between pb-4 border-b border-gray-700">
                    <span class="text-gray-400 text-sm">Location</span>
                    <span class="font-medium text-white text-sm text-right">G-10 Markaz, Islamabad</span>
                  </div>

                  <div class="flex items-center justify-between">
                    <span class="text-gray-400 text-sm">Working Hours</span>
                    <span class="font-medium text-rose-400 text-sm">9:00 AM – 9:30 PM (Daily)</span>
                  </div>
                </div>

                <div class="mt-8">
                  <UButton
                    :to="`tel:${business.phone}`"
                    color="rose"
                    block
                    size="xl"
                    icon="i-lucide-phone-call"
                    class="rounded-2xl py-4 font-semibold shadow-lg shadow-rose-600/30"
                  >
                    Call {{ business.phone }}
                  </UButton>
                </div>
              </div>
            </div>
          </div>
        </section>

        <!-- Customer Reviews / Testimonials -->
        <section id="reviews" class="py-20 md:py-28 bg-white">
          <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
            <div class="text-center max-w-3xl mx-auto mb-16 space-y-4">
              <div class="inline-flex items-center gap-2 px-3 py-1 rounded-full bg-rose-100 text-rose-800 text-xs font-semibold uppercase tracking-wider">
                Testimonials
              </div>
              <h2 class="text-3xl sm:text-4xl font-bold text-gray-900 tracking-tight">
                Loved by Our Clients
              </h2>
              <p class="text-base text-gray-600">
                Read authentic reviews from clients who experienced our hair styling, makeup, and skincare services.
              </p>
            </div>

            <div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-8">
              <div
                v-for="(review, idx) in business.user_reviews"
                :key="idx"
                class="bg-gray-50/60 rounded-3xl p-8 border border-gray-100 flex flex-col justify-between shadow-sm hover:shadow-md transition-shadow"
              >
                <div class="space-y-4">
                  <div class="flex items-center justify-between">
                    <div class="flex items-center gap-1 text-amber-400">
                      <UIcon v-for="i in review.Rating" :key="i" name="i-lucide-star" class="w-4 h-4 fill-amber-400" />
                    </div>
                    <span class="text-xs text-gray-400 font-medium">{{ review.When }}</span>
                  </div>
                  <p class="text-gray-700 text-sm leading-relaxed italic">
                    "{{ review.Description }}"
                  </p>
                </div>

                <div class="pt-6 mt-6 border-t border-gray-200/60 flex items-center gap-3">
                  <div class="w-10 h-10 rounded-full bg-rose-100 text-rose-700 font-bold flex items-center justify-center text-sm">
                    {{ review.Name.charAt(0) }}
                  </div>
                  <div>
                    <h4 class="font-bold text-gray-900 text-sm">{{ review.Name }}</h4>
                    <span class="text-xs text-rose-600 font-medium">Verified Google Reviewer</span>
                  </div>
                </div>
              </div>
            </div>

            <div class="mt-12 text-center">
              <p class="text-sm text-gray-500">
                Rated <strong class="text-gray-900">4.6 out of 5</strong> across <strong class="text-gray-900">723 reviews</strong> on Google.
              </p>
            </div>
          </div>
        </section>

        <!-- Opening Hours -->
        <section id="hours" class="py-20 md:py-28 bg-gray-50/50 border-t border-gray-100">
          <div class="max-w-4xl mx-auto px-4 sm:px-6 lg:px-8">
            <div class="text-center max-w-2xl mx-auto mb-16 space-y-4">
              <div class="inline-flex items-center gap-2 px-3 py-1 rounded-full bg-rose-100 text-rose-800 text-xs font-semibold uppercase tracking-wider">
                Timing
              </div>
              <h2 class="text-3xl sm:text-4xl font-bold text-gray-900 tracking-tight">
                Opening Hours
              </h2>
              <p class="text-base text-gray-600">
                We are open all week to serve you with your beauty and grooming needs.
              </p>
            </div>

            <div class="bg-white rounded-3xl p-8 sm:p-10 shadow-sm border border-gray-200/60 max-w-2xl mx-auto">
              <div class="space-y-4">
                <div
                  v-for="(hours, day) in business.open_hours"
                  :key="day"
                  class="flex items-center justify-between py-3 border-b border-gray-100 last:border-0"
                >
                  <span class="font-semibold text-gray-900 text-base">{{ day }}</span>
                  <span class="text-sm font-medium text-rose-600 bg-rose-50 px-3 py-1 rounded-full">
                    {{ hours[0] }}
                  </span>
                </div>
              </div>

              <div class="mt-8 pt-6 border-t border-gray-100 text-center">
                <p class="text-xs text-gray-500 mb-4">Timezone: Asia/Karachi</p>
                <UButton
                  :to="`tel:${business.phone}`"
                  color="rose"
                  block
                  icon="i-lucide-calendar-check"
                  class="rounded-xl py-3 font-medium"
                >
                  Book Your Slot Today
                </UButton>
              </div>
            </div>
          </div>
        </section>

        <!-- Location / Visit Us & Contact -->
        <section id="contact" class="py-20 md:py-28 bg-white">
          <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
            <div class="grid grid-cols-1 lg:grid-cols-12 gap-12 items-center">
              <div class="lg:col-span-6 space-y-6">
                <div class="inline-flex items-center gap-2 px-3 py-1 rounded-full bg-rose-100 text-rose-800 text-xs font-semibold uppercase tracking-wider">
                  Location & Contact
                </div>
                <h2 class="text-3xl sm:text-4xl font-bold text-gray-900 tracking-tight">
                  Visit Our Salon in Islamabad
                </h2>
                <p class="text-base text-gray-600 leading-relaxed">
                  Conveniently located in G-10 Markaz. Drop by or give us a call to schedule your appointment with our expert stylists and estheticians.
                </p>

                <div class="space-y-4 pt-2">
                  <div class="flex items-start gap-4 p-4 rounded-2xl bg-gray-50 border border-gray-100">
                    <div class="w-10 h-10 rounded-xl bg-rose-100 text-rose-600 flex items-center justify-center shrink-0">
                      <UIcon name="i-lucide-map-pin" class="w-5 h-5" />
                    </div>
                    <div>
                      <h4 class="font-bold text-gray-900 text-sm">Address</h4>
                      <p class="text-sm text-gray-600 mt-0.5">{{ business.address }}</p>
                    </div>
                  </div>

                  <div class="flex items-start gap-4 p-4 rounded-2xl bg-gray-50 border border-gray-100">
                    <div class="w-10 h-10 rounded-xl bg-rose-100 text-rose-600 flex items-center justify-center shrink-0">
                      <UIcon name="i-lucide-phone" class="w-5 h-5" />
                    </div>
                    <div>
                      <h4 class="font-bold text-gray-900 text-sm">Phone Number</h4>
                      <a :href="`tel:${business.phone}`" class="text-sm text-rose-600 font-semibold hover:underline mt-0.5 block">
                        {{ business.phone }}
                      </a>
                    </div>
                  </div>

                  <div class="flex items-start gap-4 p-4 rounded-2xl bg-gray-50 border border-gray-100">
                    <div class="w-10 h-10 rounded-xl bg-rose-100 text-rose-600 flex items-center justify-center shrink-0">
                      <UIcon name="i-lucide-clock" class="w-5 h-5" />
                    </div>
                    <div>
                      <h4 class="font-bold text-gray-900 text-sm">Working Hours</h4>
                      <p class="text-sm text-gray-600 mt-0.5">Monday – Sunday: 9:00 AM – 9:30 PM</p>
                    </div>
                  </div>
                </div>

                <div class="pt-2 flex flex-col sm:flex-row gap-4">
                  <UButton
                    :to="`tel:${business.phone}`"
                    color="rose"
                    size="xl"
                    icon="i-lucide-phone-call"
                    class="rounded-full px-8 py-4 font-semibold shadow-md hover:shadow-lg transition-all justify-center"
                  >
                    Call Now
                  </UButton>
                  <UButton
                    :to="`https://www.google.com/maps/search/?api=1&query=${encodeURIComponent(business.address)}`"
                    target="_blank"
                    color="gray"
                    variant="outline"
                    size="xl"
                    icon="i-lucide-navigation"
                    class="rounded-full px-8 py-4 font-semibold border-gray-300 text-gray-700 hover:bg-gray-50 transition-all justify-center"
                  >
                    Get Directions
                  </UButton>
                </div>
              </div>

              <div class="lg:col-span-6">
                <div class="rounded-3xl overflow-hidden shadow-xl border border-gray-200 aspect-[4/3] bg-gray-100 relative flex items-center justify-center">
                  <div class="absolute inset-0 bg-rose-50/30 flex flex-col items-center justify-center p-8 text-center space-y-4">
                    <div class="w-16 h-16 rounded-full bg-rose-100 text-rose-600 flex items-center justify-center shadow-sm">
                      <UIcon name="i-lucide-map-pin" class="w-8 h-8" />
                    </div>
                    <div>
                      <h3 class="text-xl font-bold text-gray-900">SH by sam(Salon)</h3>
                      <p class="text-sm text-gray-600 mt-1">G-10 Markaz G 10 Markaz G-10, Islamabad</p>
                    </div>
                    <UButton
                      :to="`https://www.google.com/maps/search/?api=1&query=${encodeURIComponent(business.address)}`"
                      target="_blank"
                      color="rose"
                      variant="solid"
                      size="sm"
                      icon="i-lucide-external-link"
                      class="rounded-full px-5 py-2 font-medium"
                    >
                      Open in Google Maps
                    </UButton>
                  </div>
                </div>
              </div>
            </div>
          </div>
        </section>
      </main>

      <!-- Footer -->
      <footer class="bg-gray-900 text-gray-400 py-16 border-t border-gray-800">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-4 gap-10 pb-12 border-b border-gray-800">
            <div class="space-y-4">
              <div class="flex items-center gap-2">
                <div class="w-8 h-8 rounded-lg bg-rose-600 flex items-center justify-center text-white font-bold text-sm">
                  SH
                </div>
                <span class="font-bold text-lg text-white tracking-tight">SH by sam</span>
              </div>
              <p class="text-sm text-gray-400 leading-relaxed">
                Islamabad's premier beauty salon offering professional hair coloring, bridal makeup, skincare, and grooming services in G-10 Markaz.
              </p>
            </div>

            <div>
              <h4 class="font-bold text-white text-sm uppercase tracking-wider mb-4">Quick Links</h4>
              <ul class="space-y-2.5 text-sm">
                <li><a href="#about" class="hover:text-rose-400 transition-colors">About Us</a></li>
                <li><a href="#services" class="hover:text-rose-400 transition-colors">Services & Offerings</a></li>
                <li><a href="#reviews" class="hover:text-rose-400 transition-colors">Customer Reviews</a></li>
                <li><a href="#hours" class="hover:text-rose-400 transition-colors">Opening Hours</a></li>
                <li><a href="#contact" class="hover:text-rose-400 transition-colors">Contact & Location</a></li>
              </ul>
            </div>

            <div>
              <h4 class="font-bold text-white text-sm uppercase tracking-wider mb-4">Contact Info</h4>
              <ul class="space-y-3 text-sm">
                <li class="flex items-start gap-2">
                  <UIcon name="i-lucide-map-pin" class="w-4 h-4 text-rose-500 shrink-0 mt-1" />
                  <span>G-10 Markaz, Islamabad, Pakistan</span>
                </li>
                <li class="flex items-center gap-2">
                  <UIcon name="i-lucide-phone" class="w-4 h-4 text-rose-500 shrink-0" />
                  <a :href="`tel:${business.phone}`" class="hover:text-rose-400 transition-colors">{{ business.phone }}</a>
                </li>
                <li class="flex items-center gap-2">
                  <UIcon name="i-lucide-clock" class="w-4 h-4 text-rose-500 shrink-0" />
                  <span>Daily: 9:00 AM – 9:30 PM</span>
                </li>
              </ul>
            </div>

            <div>
              <h4 class="font-bold text-white text-sm uppercase tracking-wider mb-4">Appointments</h4>
              <p class="text-sm text-gray-400 mb-4">Call us directly to book your next salon or skincare appointment.</p>
              <UButton
                :to="`tel:${business.phone}`"
                color="rose"
                block
                icon="i-lucide-phone"
                class="rounded-xl py-3 font-medium"
              >
                Call {{ business.phone }}
              </UButton>
            </div>
          </div>

          <div class="pt-8 flex flex-col sm:flex-row items-center justify-between text-xs text-gray-500 gap-4">
            <p>&copy; {{ new Date().getFullYear() }} SH by sam(Salon). All rights reserved.</p>
            <p>Beauty Salon in G-10 Markaz, Islamabad</p>
          </div>
        </div>
      </footer>
    </div>
  </UApp>
</template>
