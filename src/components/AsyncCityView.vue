<template>
  <div class="flex flex-col flex-1 items-center">
    <!-- Banner -->
    <div v-if="route.query.preview" class="text-white p-4 bg-weather-secondary w-full text-center">
      <p>You are currently previewing this city, click the "+" icon to start tracking this city.</p>
    </div>

    <!-- Current -->
    <div class="flex flex-col items-center text-white py-12">
      <h1 class="text-4xl mb-2">{{ route.params.city }}</h1>
      <p class="text-sm mb-12">
        {{ weatherData.currentTime }}
      </p>

      <p class="text-8xl mb-8">{{ Math.round(weatherData.main.temp) }}&deg;C</p>

      <p>
        Feels like
        {{ Math.round(weatherData.main.feels_like) }}&deg;C
      </p>
      <p class="capitalize">
        {{ weatherData.weather[0].description }}
      </p>
      <img
        class="w-[150px] h-auto"
        :src="`http://openweathermap.org/img/wn/${weatherData.weather[0].icon}@2x.png`"
        :alt="`${weatherData.weather[0].description}`"
      />
    </div>

    <hr class="border-white border-opacity-10 border w-full" />

    <!-- Hourly weather -->
    <div class="max-w-screen-md w-full py-12">
      <div class="mx-8 text-white text-center">
        <h2 class="mb-4 text-xl">Hourly Weather</h2>
        <div class="flex gap-10 overflow-x-scroll">
          <div
            class="flex flex-col gap-4 items-center"
            v-for="(hour, index) in weatherData.hourly.filter((h) => {
              const forecastDate = DateTime.fromMillis(h.dt * 1000)
                .setZone(`UTC+${weatherData.timezone / 3600}`)
                .toFormat('yyyy-MM-dd')
              const todayDate = DateTime.now()
                .setZone(`UTC+${weatherData.timezone / 3600}`)
                .toFormat('yyyy-MM-dd')
              return forecastDate === todayDate
            })"
            :key="index"
          >
            <p class="whitespace-nowrap text-md">{{ hour.time }}</p>
            <img
              :src="`http://openweathermap.org/img/wn/${hour.icon}@2x.png`"
              alt=""
              class="w-auto h-[50px] object-cover"
            />
            <p class="text-xl">{{ Math.round(hour.temp) }}&deg;C</p>
          </div>
        </div>
      </div>
    </div>

    <hr class="border-white border-opacity-10 border w-full" />

    <!-- Weekly weather -->
    <div class="max-w-screen-md w-full py-12">
      <div class="mx-8 text-white">
        <h2 class="mb-4">5 Day Forecast</h2>
        <div v-for="(day, index) in weatherData.daily" :key="index" class="flex items-center">
          <p class="flex-1">{{ day.date }}</p>
          <img
            class="w-[50px] h-[50px] object-cover"
            :src="`http://openweathermap.org/img/wn/${day.icon}@2x.png`"
            alt=""
          />
          <div class="flex flex-1 justify-end">
            <p>{{ day.temp }}&deg;C</p>
          </div>
        </div>
      </div>
    </div>

    <div
      @click="removeCity"
      class="flex items-center gap-2 py-12 text-white cursor-pointer duration-150 hover:text-red-500"
    >
      <i class="fa-solid fa-trash"></i>
      <p>Remove City</p>
    </div>
  </div>
</template>

<script setup>
import axios from 'axios'
import { useRoute, useRouter } from 'vue-router'
import { DateTime } from 'luxon'

const route = useRoute()
const apiKey = '9cfb8ab81bf7b39532883c14ec1d77ab'

const getWeatherDate = async () => {
  try {
    const { data } = await axios.get(
      `https://api.openweathermap.org/data/2.5/weather?lat=${route.query.lat}&lon=${route.query.lon}&appid=${apiKey}&units=metric`,
    )

    data.currentTime = DateTime.fromMillis(data.dt * 1000)
      .setZone(`UTC+${data.timezone / 3600}`)
      .toFormat('ccc, dd LLL HH:mm')

    const forecastRes = await axios.get(
      `https://api.openweathermap.org/data/2.5/forecast?lat=${route.query.lat}&lon=${route.query.lon}&appid=${apiKey}&units=metric`,
    )

    // 3️⃣ Add hourly forecast to the same data object
    data.hourly = forecastRes.data.list.map((item) => ({
      dt: item.dt,
      time: DateTime.fromMillis(item.dt * 1000)
        .setZone(`UTC+${forecastRes.data.city.timezone / 3600}`)
        .toFormat('HH:mm'),
      temp: Math.round(item.main.temp),
      description: item.weather[0].description,
      icon: item.weather[0].icon,
    }))

    // 4️⃣ Add daily forecast (this is where your dailyMap code goes)
    const dailyMap = {}
    forecastRes.data.list.forEach((item) => {
      const date = DateTime.fromMillis(item.dt * 1000)
        .setZone(`UTC+${forecastRes.data.city.timezone / 3600}`)
        .toFormat('yyyy-MM-dd') // group by day

      if (!dailyMap[date]) dailyMap[date] = item // take first entry per day
    })

    data.daily = Object.values(dailyMap).map((item) => ({
      date: DateTime.fromMillis(item.dt * 1000)
        .setZone(`UTC+${forecastRes.data.city.timezone / 3600}`)
        .toFormat('EEEE'), // weekday name
      temp: Math.round(item.main.temp),
      description: item.weather[0].description,
      icon: item.weather[0].icon,
    }))


    //Flicker Delay
    await new Promise((res) => setTimeout(res, 1000))

    return data
  } catch (err) {
    console.error(err)
    return null
  }
}

const weatherData = await getWeatherDate()
const router = useRouter()
const removeCity = () => {
  const cities = JSON.parse(localStorage.getItem('savedCities'))
  const newCities = cities.filter(
    (city) => city.id !== route.query.id
  )

  localStorage.setItem('savedCities', JSON.stringify(newCities))

  router.push({
    name: 'home'
  })
}
</script>
