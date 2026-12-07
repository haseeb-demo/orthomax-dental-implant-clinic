<script setup lang="ts">
import { ref, computed, onMounted } from 'vue'

definePageMeta({
  colorMode: 'light'
})

const { data: b } = await useFetch('/api/info.json', {
  default: () => null
})

// Mandatory SEO & OG
useSeoMeta({
  title: `${b.value?.title || 'Dental Clinic'} | Dental Clinic in Karachi`,
  description: 'Professional dental care and implant services in Karachi. Experienced team, modern facilities, and a patient-centered approach. Book your visit today.',
  ogTitle: `${b.value?.title || 'Dental Clinic'}`,
  ogDescription: 'Professional dental care and implant services in Karachi.',
  ogType: 'website',
  twitterCard: 'summary_large_image',
  twitterTitle: `${b.value?.title || 'Dental Clinic'}`,
  twitterDescription: 'Professional dental care and implant services in Karachi.'
})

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
  defineWebPage({ name: b.value?.title || 'Home' }),
  defineLocalBusiness({
    name: b.value?.title || 'Dental Clinic',
    image: b.value?.thumbnail,
    telephone: b.value?.phone,
    address: b.value?.address,
    aggregateRating: {
      ratingValue: b.value?.review_rating,
      reviewCount: b.value?.review_count
    }
  })
])

// Helpers
function cleanString(val: unknown) {
  return typeof val === 'string' ? val.trim().replace(/\s+/g, ' ') : ''
}

const businessName = computed(() => b.value?.title || 'OrthoMax Dental')
const today = ref<number | null>(null)
onMounted(() => {
  today.value = new Date().getDay()
})

const days = ['Sunday', 'Monday', 'Tuesday', 'Wednesday', 'Thursday', 'Friday', 'Saturday']

const isOpenToday = computed(() => {
  if (today.value === null) return false
  const dayName = days[today.value]
  return !!b.value?.open_hours?.[dayName]
})

const mobileMenuOpen = ref(false)
const contactForm = ref({ name: '', email: '', phone: '', message: '', website: '' })

function submitForm() {
  const { name, email, phone, message, website } = contactForm.value
  if (website) return 
  if (!name || !email || !message) return

  const subject = encodeURIComponent(`Enquiry from ${name} via website`)
  const body = encodeURIComponent(`Name: ${name}\nEmail: ${email}\nPhone: ${phone || 'N/A'}\n\nMessage:\n${message}`)
  window.location.href = `mailto:${b.value?.emails?.[0] || 'info@orthomax.com'}?subject=${subject}&body=${body}`
}
</script>

<template>
  <div class="min-h-screen bg-white text-gray-900" style="--brand: #0891b2; --brand-dark: #075985; --brand-soft: #ecfeff; --brand-ink: #155e75;">
    <a href="#main" class="sr-only">Skip to content</a>
    
    <header class="sticky top-0 z-50 bg-white/90 backdrop-blur-sm border-b border-gray-100">
      <nav class="max-w-7xl mx-auto px-6 h-20 flex items-center justify-between">
        <div class="text-xl font-bold text-(--brand)">{{ businessName }}</div>
        <div class="hidden md:flex gap-8 text-sm font-medium">
          <a href="#about" class="hover:text-(--brand)">About</a>
          <a href="#reviews" class="hover:text-(--brand)">Reviews</a>
          <a href="#contact" class="hover:text-(--brand)">Contact</a>
        </div>
        <UButton :to="`tel:${b?.phone}`" class="hidden md:flex bg-(--brand) hover:bg-(--brand-dark)">Call Now</UButton>
        <button class="md:hidden" @click="mobileMenuOpen = !mobileMenuOpen" aria-label="Menu">
          <UIcon name="i-lucide-menu" class="size-6" />
        </button>
      </nav>
    </header>

    <main id="main">
      <section class="max-w-7xl mx-auto px-6 py-20 md:py-32">
        <h1 class="text-5xl md:text-7xl font-extrabold tracking-tight mb-6">{{ businessName }}</h1>
        <p class="text-xl text-gray-600 mb-10 max-w-2xl">Professional dental and implant care in Karachi. Providing modern, reliable treatment in a comfortable environment.</p>
        <div class="flex gap-4">
          <UButton href="#contact" size="lg" class="bg-(--brand) hover:bg-(--brand-dark)">Book an Appointment</UButton>
          <UButton href="https://wa.me/923259226956" variant="outline" size="lg">WhatsApp Us</UButton>
        </div>
      </section>

      <section id="about" class="bg-gray-50 py-20">
        <div class="max-w-7xl mx-auto px-6 grid md:grid-cols-2 gap-12 items-center">
          <div>
            <h2 class="text-3xl font-bold mb-6">Expert Dental Care</h2>
            <p class="text-gray-600 leading-relaxed">Located in Gizri, Karachi, our clinic specializes in dental implants, root canal treatments, and cosmetic procedures. Our team is dedicated to providing high-quality care with modern facilities.</p>
          </div>
          <img :src="b?.thumbnail" alt="Clinic interior" class="rounded-2xl shadow-lg" loading="eager" referrerpolicy="no-referrer" />
        </div>
      </section>

      <section id="reviews" class="py-20 max-w-7xl mx-auto px-6">
        <h2 class="text-3xl font-bold mb-12 text-center">Selected Reviews</h2>
        <div class="grid md:grid-cols-3 gap-8">
          <div v-for="review in b?.user_reviews?.slice(0, 3)" :key="review.review_id" class="p-6 border rounded-xl bg-white shadow-sm">
            <div class="flex items-center gap-3 mb-4">
              <UAvatar :src="review.ProfilePicture" :alt="review.Name" />
              <div>
                <p class="font-semibold text-sm">{{ review.Name }}</p>
                <div class="text-(--brand)">★ {{ review.Rating }}</div>
              </div>
            </div>
            <p class="text-gray-600 text-sm italic line-clamp-4">"{{ review.Description }}"</p>
          </div>
        </div>
      </section>

      <section id="contact" class="py-20 bg-(--brand-soft)">
        <div class="max-w-7xl mx-auto px-6 grid md:grid-cols-2 gap-16">
          <div>
            <h2 class="text-3xl font-bold mb-6">Get In Touch</h2>
            <p class="mb-8">Have questions about our treatments or want to book a visit? Contact us directly.</p>
            <div class="space-y-4">
              <p class="flex items-center gap-3"><UIcon name="i-lucide-phone" /> {{ b?.phone }}</p>
              <p class="flex items-center gap-3"><UIcon name="i-lucide-map-pin" /> {{ b?.complete_address?.street }}, {{ b?.complete_address?.city }}</p>
            </div>
          </div>
          <form @submit.prevent="submitForm" class="bg-white p-8 rounded-2xl shadow-sm border">
            <input type="text" name="website" tabindex="-1" class="hidden" v-model="contactForm.website" />
            <div class="mb-4">
              <label class="block text-sm font-medium mb-1">Name</label>
              <input v-model="contactForm.name" required class="w-full p-3 border rounded-md" />
            </div>
            <div class="mb-4">
              <label class="block text-sm font-medium mb-1">Email</label>
              <input v-model="contactForm.email" type="email" required class="w-full p-3 border rounded-md" />
            </div>
            <div class="mb-6">
              <label class="block text-sm font-medium mb-1">Message</label>
              <textarea v-model="contactForm.message" required class="w-full p-3 border rounded-md h-32" />
            </div>
            <UButton type="submit" class="w-full bg-(--brand) hover:bg-(--brand-dark) justify-center py-3">Send Enquiry via Email</UButton>
            <p class="text-xs text-gray-500 mt-4 text-center">This form opens your email app with your message ready to send.</p>
          </form>
        </div>
      </section>
    </main>

    <footer class="py-10 border-t text-center text-sm text-gray-500">
      <p>&copy; {{ new Date().getFullYear() }} {{ businessName }}. All rights reserved.</p>
    </footer>

    <div class="md:hidden fixed bottom-0 left-0 right-0 p-4 bg-white border-t flex gap-4 pb-[env(safe-area-inset-bottom)]">
      <UButton :to="`tel:${b?.phone}`" class="flex-1 bg-(--brand) justify-center">Call</UButton>
      <UButton :to="b?.link" target="_blank" variant="outline" class="flex-1 justify-center">Directions</UButton>
    </div>
  </div>
</template>

<style>
.scroll-smooth { scroll-behavior: smooth; }
</style>
