<script setup lang="ts">
const business = {
  title: "SH by sam(Salon)",
  category: "Beauty salon",
  description: "A premier beauty salon in Islamabad offering professional hair styling, skincare treatments, makeup, and premium salon services. Experience expert care in a welcoming and professional environment.",
  address: "M2G8+RH4, G-10 Markaz, Islamabad, Pakistan",
  phone: "+92 51 2354174",
  rating: 4.6,
  reviewCount: 723,
  hours: {
    Friday: "9 AM – 9:30 PM",
    Monday: "9 AM – 9:30 PM",
    Saturday: "9 AM – 9:30 PM",
    Sunday: "9 AM – 9:30 PM",
    Thursday: "9 AM – 9:30 PM",
    Tuesday: "9 AM – 9:30 PM",
    Wednesday: "9 AM – 9:30 PM"
  },
  reviews: [
    { name: "Farheen Javaid", rating: 5, text: "My hair color came out gorgeous, perfectly even, and exactly what I wanted. Highly recommend." },
    { name: "Sehar Gull", rating: 5, text: "Wonderful experience! The staff is so sweet, welcoming, and professional. Attention to detail is amazing." },
    { name: "Laiba Noor", rating: 5, text: "Got my makeup done for a wedding. They handled my skin with care and created a beautiful signature look." },
    { name: "Mishmal khan", rating: 5, text: "Professional skincare treatments with visible results. My skin looks fresher and healthier." },
    { name: "Laiba Malik", rating: 5, text: "Had my Xtenso treatment done and I'm absolutely in love with the results!" }
  ]
}

useSeoMeta({
  title: `${business.title} | ${business.category}`,
  description: business.description,
  ogTitle: business.title,
  ogDescription: business.description
})

defineOgImage('BusinessInfo.takumi', {}, {
  width: 1200,
  height: 630
})

defineOgImage('BusinessInfoSquare.takumi', {}, {
  key: 'whatsapp',
  width: 800,
  height: 800
})

const isOpen = ref(false)
const navLinks = [
  { name: 'Home', href: '#home' },
  { name: 'Services', href: '#services' },
  { name: 'Reviews', href: '#reviews' },
  { name: 'Contact', href: '#contact' }
]
</script>

<template>
  <div class="min-h-screen bg-white text-gray-900 font-sans">
    <header class="sticky top-0 z-50 bg-white/90 backdrop-blur-sm border-b border-gray-100">
      <nav class="max-w-7xl mx-auto px-6 py-4 flex items-center justify-between">
        <div class="text-xl font-bold tracking-tight text-gray-900">{{ business.title }}</div>
        <div class="hidden md:flex items-center gap-8">
          <a v-for="link in navLinks" :key="link.name" :href="link.href" class="text-sm font-medium text-gray-600 hover:text-gray-900 transition">
            {{ link.name }}
          </a>
          <UButton label="Book Now" :to="`tel:${business.phone}`" />
        </div>
        <UButton icon="i-lucide-menu" variant="ghost" class="md:hidden" @click="isOpen = !isOpen" />
      </nav>
    </header>

    <main>
      <section id="home" class="max-w-7xl mx-auto px-6 py-16 md:py-24 grid md:grid-cols-2 gap-12 items-center">
        <div>
          <span class="inline-block px-3 py-1 rounded-full bg-pink-50 text-pink-700 text-xs font-semibold mb-6">
            {{ business.category }}
          </span>
          <h1 class="text-5xl md:text-6xl font-bold text-gray-900 leading-tight mb-6">
            Experience Premium Beauty in Islamabad
          </h1>
          <p class="text-lg text-gray-600 mb-8 max-w-lg leading-relaxed">
            {{ business.description }}
          </p>
          <div class="flex gap-4">
            <UButton size="lg" label="Call to Book" :to="`tel:${business.phone}`" />
            <UButton size="lg" label="Get Directions" variant="outline" to="https://maps.app.goo.gl/yQJ4Vq1d8a39RjWw9" />
          </div>
        </div>
        <div class="relative">
          <img src="https://lh3.googleusercontent.com/grass-cs/AABkmLcaCe8ZSrB0l-uyVzLV0Rbw1ynGjPXPiqzvA3qGyCsMJuQKnDJvxgI5X6Ui3p2ZlJe8mCk5H58pBhz5_nXA-pco4UhTayT9SBdc2JwLUPyJmevMOkhHj75-qCLJzPGoVJgVhMl0=w408-h471-k-no" 
               alt="Salon Interior" class="rounded-2xl shadow-xl w-full object-cover aspect-[4/3]" />
        </div>
      </section>

      <section id="services" class="bg-gray-50 py-20">
        <div class="max-w-7xl mx-auto px-6">
          <h2 class="text-3xl font-bold text-center mb-16">Our Services</h2>
          <div class="grid md:grid-cols-3 gap-8">
            <div v-for="service in ['Hair Styling', 'Skincare Treatments', 'Professional Makeup']" :key="service" 
                 class="bg-white p-8 rounded-2xl border border-gray-100 shadow-sm">
              <div class="w-12 h-12 bg-pink-50 rounded-lg mb-6 flex items-center justify-center">
                <UIcon name="i-lucide-sparkles" class="text-pink-600 text-xl" />
              </div>
              <h3 class="text-xl font-semibold mb-4">{{ service }}</h3>
              <p class="text-gray-600">Expert care tailored to your specific needs using premium products.</p>
            </div>
          </div>
        </div>
      </section>

      <section id="reviews" class="py-20 max-w-7xl mx-auto px-6">
        <div class="flex items-center justify-between mb-12">
          <h2 class="text-3xl font-bold">Client Reviews</h2>
          <div class="flex items-center gap-2">
            <UIcon name="i-lucide-star" class="text-yellow-400" />
            <span class="font-bold text-lg">{{ business.rating }} / 5.0</span>
            <span class="text-gray-500">({{ business.reviewCount }} reviews)</span>
          </div>
        </div>
        <div class="grid md:grid-cols-2 lg:grid-cols-3 gap-8">
          <div v-for="review in business.reviews" :key="review.name" class="bg-white p-6 border border-gray-100 rounded-2xl shadow-sm">
            <div class="flex text-yellow-400 mb-4">
              <UIcon v-for="i in 5" :key="i" name="i-lucide-star" />
            </div>
            <p class="text-gray-600 mb-6 italic">"{{ review.text }}"</p>
            <div class="font-semibold text-gray-900">- {{ review.name }}</div>
          </div>
        </div>
      </section>

      <section id="contact" class="bg-gray-900 text-white py-20">
        <div class="max-w-7xl mx-auto px-6 grid md:grid-cols-2 gap-16">
          <div>
            <h2 class="text-3xl font-bold mb-8">Visit Us</h2>
            <p class="text-gray-400 mb-6">{{ business.address }}</p>
            <a :href="`tel:${business.phone}`" class="block text-2xl font-semibold hover:text-pink-400 transition mb-2">{{ business.phone }}</a>
          </div>
          <div>
            <h2 class="text-3xl font-bold mb-8">Opening Hours</h2>
            <div class="space-y-2">
              <div v-for="(time, day) in business.hours" :key="day" class="flex justify-between border-b border-gray-800 pb-2">
                <span class="text-gray-400">{{ day }}</span>
                <span class="font-medium">{{ time }}</span>
              </div>
            </div>
          </div>
        </div>
      </section>
    </main>

    <footer class="py-10 text-center text-gray-500 text-sm border-t border-gray-100">
      &copy; {{ new Date().getFullYear() }} {{ business.title }}. All rights reserved.
    </footer>
  </div>
</template>
