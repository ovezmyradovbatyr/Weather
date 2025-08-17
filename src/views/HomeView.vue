<template>
  <main class="container text-white">
    <div class="pt-4 mb-8 relative">
      <input
        v-model="searchQuery"
        @input="getSearchResult"
        type="text"
        placeholder="Search for a city or state"
        class="py-2 px-1 w-full bg-transparent border-b focus:border-weather-secondary focus:outline-none focus:shadow-[0px_1px_0_0_#004E71]"
      />

      <ul
        v-if="searchResults"
        class="absolute bg-weather-secondary text-white w-full shadow-md py-2 px-1 top-[66px]"
      >
        <p v-if="searchError">Sorry, something went wrong, please try again.</p>
        <p v-if="!searchError && searchResults.length === 0">
          No results match your query, try a different term.
        </p>
        <template v-else>
          <li v-for="place in searchResults" :key="place.id" class="py-2 cursor-pointer" @click="previewCity(place)">
            {{ place.display_name }}
          </li>
        </template>
      </ul>
    </div>

    <div class="flex flex-col gap-4">
      <Suspense>
        <CityList/>
        <template #fallback>
          <CityCardSkeleton/>
        </template>
      </Suspense>
    </div>
  </main>
</template>

<script setup>
import CityCardSkeleton from '@/components/CityCardSkeleton.vue'
import CityList from '@/components/CityList.vue'
import axios from 'axios'
import { ref } from 'vue'
import { useRouter } from 'vue-router'
const router = useRouter()
const previewCity = (place) => {
  console.log(place.display_name)
  const [city, state] = place.display_name.split(",")
  router.push({
    name: 'cityView',
    params: {state: state.replaceAll(" ", ""), city: city},
    query: {
      lat: parseFloat(place.lat),
      lon: parseFloat(place.lon),
      preview: true
    }
  })
}
const searchQuery = ref('')
const queryTimeout = ref(null)
const apiKey = '689d9c393b4c0348305465zxk2ed98c'
const searchResults = ref(null)
const searchError = ref(null)
const getSearchResult = () => {
  clearTimeout(queryTimeout.value)
  queryTimeout.value = setTimeout(async () => {
    if (searchQuery.value !== '') {
      try {
        const result = await axios.get(
          `https://geocode.maps.co/search?q=${searchQuery.value}&api_key=${apiKey}`,
        )
        searchResults.value = result.data
      } catch {
        searchError.value = true
      }

      return
    }
    searchResults.value = null
  }, 300)
}
</script>
