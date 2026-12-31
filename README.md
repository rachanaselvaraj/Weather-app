import json
import urllib.request
import urllib.parse

city = input("Enter city name: ")

try:
    city_url = (
        "https://geocoding-api.open-meteo.com/v1/search?"
        + urllib.parse.urlencode({"name": city, "count": 1})
    )

    with urllib.request.urlopen(city_url, timeout=10) as response:
        location = json.loads(response.read().decode())

    if "results" not in location:
        print("City not found!")

    else:
        place = location["results"][0]
        latitude = place["latitude"]
        longitude = place["longitude"]

        weather_url = (
            "https://api.open-meteo.com/v1/forecast?"
            + urllib.parse.urlencode({
                "latitude": latitude,
                "longitude": longitude,
                "current": "temperature_2m,relative_humidity_2m,wind_speed_10m"
            })
        )

        with urllib.request.urlopen(weather_url, timeout=10) as response:
            weather = json.loads(response.read().decode())

        current = weather["current"]

        print("\nWeather Report")
        print("City:", place["name"])
        print("Temperature:", current["temperature_2m"], "°C")
        print("Humidity:", current["relative_humidity_2m"], "%")
        print("Wind Speed:", current["wind_speed_10m"], "km/h")

except Exception:
    print("Weather service not reachable. Please try again.")
