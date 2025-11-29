<script>
  const latitude = 33.3406;
  const longitude = 44.4009;
  let weatherIcon = "";

  // Map Open-Meteo weather codes to descriptions/icons
  const weatherMap = {
    0: "Clear Sky",
    1: "Mainly Clear",
    2: "Partly Cloudy",
    3: "Overcast",
    45: "Fog",
    48: "Depositing Rime Fog",
    51: "Drizzle Light",
    53: "Drizzle Moderate",
    55: "Drizzle Dense",
    56: "Freezing Drizzle Light",
    57: "Freezing Drizzle Dense",
    61: "Rain Slight",
    63: "Rain Moderate",
    65: "Rain Heavy",
    66: "Freezing Rain Light",
    67: "Freezing Rain Heavy",
    71: "Snow Slight",
    73: "Snow Moderate",
    75: "Snow Heavy",
    80: "Rain Showers",
    81: "Rain Showers Moderate",
    82: "Rain Showers Violent",
    95: "Thunderstorm",
    96: "Thunderstorm with Hail",
    99: "Thunderstorm with Heavy Hail"
  };

  async function getWeather() {
    try {
      const res = await fetch(
        `https://api.open-meteo.com/v1/forecast?latitude=${latitude}&longitude=${longitude}&hourly=temperature_2m,relative_humidity_2m,apparent_temperature,wind_speed_10m,weather_code`
      );
      const data = await res.json();

      const now = new Date();
      const currentHour = now.getHours();
      const index = data.hourly.time.findIndex(time => new Date(time).getHours() === currentHour);
      const temp = index !== -1 ? data.hourly.temperature_2m[index] : "N/A";
      const humidity = index !== -1 ? data.hourly.relative_humidity_2m[index] : "N/A";
      const feelsLike = index !== -1 ? data.hourly.apparent_temperature[index] : "N/A";
      const wind = index !== -1 ? data.hourly.wind_speed_10m[index] : "N/A";
      const weatherCode = index !== -1 ? data.hourly.weather_code[index] : 0;
      const weatherText = weatherMap[weatherCode] || "Unknown";

      
      if ([0, 1].includes(weatherCode)) {
        // Clear or mainly clear
        weatherIcon = "/src/assets/sun.png"; } 

      else if ([2, 3].includes(weatherCode)) {
      // Partly cloudy / overcast
        weatherIcon = "/src/assets/cloudy.png";} 
      
      else if ([45, 48].includes(weatherCode)) {
      // Fog
        weatherIcon = "/src/assets/cloud.png"; 
      } 
      else if ([51, 53, 55, 61, 63, 65, 80, 81, 82].includes(weatherCode)) {
      // Rain / Drizzle
        weatherIcon = "/src/assets/rain.png"; 
      } 
      else if ([56, 57, 66, 67].includes(weatherCode)) {
      // Freezing rain / drizzle
        weatherIcon = "/src/assets/freezing-rain.png"; 
      } 
      else if ([71, 73, 75].includes(weatherCode)) {
      // Snow
        weatherIcon = "/src/assets/snow.png"; 
      } 
      else if ([95, 96, 99].includes(weatherCode)) {
      // Thunderstorm
        weatherIcon = "/src/assets/thunderstorm.png"; 
      } 
      else {
      // Default icon
        weatherIcon = "unknown.svg";
    }


      document.getElementById("current-temp").textContent = `${temp} °C`;
      document.getElementById("current-humidity").textContent = `${humidity} %`;
      document.getElementById("current-feels").textContent = `${feelsLike} °C`;
      document.getElementById("current-wind").textContent = `${wind} m/s`;
      document.getElementById("current-weather").textContent = weatherText;
      document.getElementById("weather-icon").src = weatherIcon;


      // Update highlights
      document.getElementById("feels-highlight").textContent = `${feelsLike} °C`;
      document.getElementById("humidity-highlight").textContent = `${humidity} %`;
      document.getElementById("wind-highlight").textContent = `${wind} m/s`;

      // Update time
      const hours = now.getHours() > 12 ? now.getHours() - 12 : now.getHours();
      const minutes = now.getMinutes().toString().padStart(2, "0");
      const ampm = now.getHours() >= 12 ? "PM" : "AM";
      document.getElementById("current-time").textContent = `${hours}:${minutes} ${ampm}`;

    } catch (err) {
      console.error("Error fetching weather:", err);
    }
  }

  getWeather();
</script>

<main class="flex p-10 gap-10 items-center justify-center h-screen">
  <div class="flex flex-col bg-gray-800/30 rounded-4xl p-3 h-120 w-150 justify-between shadow-xl shadow-white/30">
    <div class="flex-1 flex justify-between items-center px-5 py-3">
      <div>
        <div class="text-3xl font-bold">Baghdad</div>
        <div class="text-xl font-bold">Iraq</div>
      </div>
      
      <span id="current-time" class="text-2xl bg-amber-50/20 px-3 py-3 rounded-2xl ">--:--</span>
      
    </div>
    
    <div class="text-center flex items-center justify-center gap-5">
      <img id="weather-icon" class="h-35" src="default.svg" alt="Weather Icon">
      <div class="flex flex-col">
        <div id="current-temp" class="text-4xl font-bold">-- °C</div>
        <div id="current-weather" class="text-2xl">--</div>
      </div>
    </div>

    <div class="flex justify-between p-10 gap-3">
      <div class="flex flex-col bg-amber-50/20 h-20 w-40 rounded-2xl px-7 py-3">
        Feels like
        <div id="current-feels">-- °C</div>
      </div>
      <div class="flex flex-col bg-amber-50/20 h-20 w-40 rounded-2xl px-7 py-3">
        Humidity
        <div id="current-humidity">-- %</div>
      </div>
      <div class="flex flex-col bg-amber-50/20 h-20 w-40 rounded-2xl px-7 py-3">
        Wind
        <div id="current-wind">-- m/s</div>
      </div>
    </div>
  </div>

  <div class="flex flex-col gap-5 bg-gray-800/30 rounded-4xl h-120 w-150 px-10 py-5 shadow-xl shadow-white/30">
    <div class="text-3xl font-bold my-10">
      Today's Highlights
    </div>
    <div class="flex justify-start items-center gap-5 flex-wrap ">
      <div class="flex flex-col bg-black/40 h-25 w-60 rounded-2xl p-4">
        <div>Real Feel</div>
        <div id="feels-highlight">-- °C</div>
        <div>Compared to actual</div>
      </div>

      <div class="flex flex-col bg-black/40 h-25 w-60 rounded-2xl p-4">
        <div>Humidity</div>
        <div id="humidity-highlight">-- %</div>
        <div>Comfort level of humid</div>
      </div>

      <div class="flex flex-col bg-black/40 h-25 w-60 rounded-2xl p-4">
        <div>Wind</div>
        <div id="wind-highlight">-- m/s</div>
        <div>Fresh Wind</div>
      </div>
    </div>
  </div>
</main>
