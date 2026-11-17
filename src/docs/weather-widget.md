# Väderwidget (Djurö) – kopiera till annan app

Två delar behövs i den andra appen: en backend-funktion som hämtar prognosen från SMHI, och en widget som visar den.

SMHI:s öppna data kräver ingen API-nyckel och inget konto.

---

## 1. Backend-funktion

Skapa funktionen `getWeather` i den andra appen och klistra in:

```ts
// base44/functions/getWeather/entry.ts
Deno.serve(async (req) => {
    try {
        // Djurö koordinater – ändra här om en annan plats önskas
        const lon = 18.69;
        const lat = 59.31;

        // SMHI öppna data (snow1g)
        const response = await fetch(
            `https://opendata-download-metfcst.smhi.se/api/category/snow1g/version/1/geotype/point/lon/${lon}/lat/${lat}/data.json?timeseries=1`
        );

        if (!response.ok) {
            throw new Error(`SMHI API error: ${response.status}`);
        }

        const data = await response.json();
        const currentForecast = data.timeSeries[0];
        const parameters = currentForecast.data;

        const weatherData = {
            temperature: parameters.air_temperature,
            windSpeed: parameters.wind_speed,
            windDirection: parameters.wind_from_direction,
            precipitation: parameters.predominant_precipitation_type_at_surface || 0,
            precipitationIntensity: parameters.precipitation_amount_mean || 0,
            humidity: parameters.relative_humidity,
            visibility: parameters.visibility,
            weatherSymbol: parameters.symbol_code,
            timestamp: currentForecast.time
        };

        return Response.json(weatherData);
    } catch (error) {
        return Response.json({ error: error.message }, { status: 500 });
    }
});
```

Obs: i den här appen finns en domänkontroll överst i funktionen (origin/referer). Den är borttagen här, eftersom den annars blockerar den andra appens adress.

## 2. Widget-komponent

```jsx
// src/components/WeatherWidget.jsx
import React, { useState, useEffect } from 'react';
import { base44 } from '@/api/base44Client';
import { Cloud, CloudRain, Sun, Wind, Droplets } from 'lucide-react';

export default function WeatherWidget() {
    const [weather, setWeather] = useState(null);
    const [loading, setLoading] = useState(true);

    useEffect(() => {
        const fetchWeather = async () => {
            try {
                const response = await base44.functions.invoke('getWeather');
                setWeather(response.data);
            } catch (error) {
                console.error('Error fetching weather:', error);
            } finally {
                setLoading(false);
            }
        };

        fetchWeather();
        const interval = setInterval(fetchWeather, 30 * 60 * 1000);
        return () => clearInterval(interval);
    }, []);

    if (loading || !weather) {
        return null;
    }

    const getWeatherIcon = () => {
        const symbol = weather.weatherSymbol;
        if (symbol >= 1 && symbol <= 2) return <Sun className="w-6 h-6 md:w-8 md:h-8 text-white" />;
        if (symbol >= 3 && symbol <= 6) return <Cloud className="w-6 h-6 md:w-8 md:h-8 text-white" />;
        if (symbol >= 7 && symbol <= 27) return <CloudRain className="w-6 h-6 md:w-8 md:h-8 text-white" />;
        return <Sun className="w-6 h-6 md:w-8 md:h-8 text-white" />;
    };

    return (
        <div className="flex items-center gap-3 md:gap-8 bg-white/10 backdrop-blur-md rounded-2xl px-3 py-2 md:px-6 md:py-4 border border-white/20">
            <div className="flex items-center gap-2 md:gap-3">
                {getWeatherIcon()}
                <div>
                    <div className="text-xl md:text-4xl font-bold text-white">
                        {Math.round(weather.temperature)}°C
                    </div>
                </div>
            </div>

            <div className="h-8 md:h-12 w-px bg-white/20" />

            <div className="flex flex-col items-center">
                <Droplets className="w-4 h-4 md:w-5 md:h-5 text-white/70 mb-0.5 md:mb-1" />
                <div className="text-sm md:text-lg font-semibold text-white">
                    {weather.precipitationIntensity.toFixed(1)} mm
                </div>
                <div className="text-[0.6rem] md:text-xs text-white/60">Regn</div>
            </div>

            <div className="h-8 md:h-12 w-px bg-white/20" />

            <div className="flex flex-col items-center">
                <Wind
                    className="w-4 h-4 md:w-5 md:h-5 text-white/70 mb-0.5 md:mb-1"
                    style={{ transform: `rotate(${weather.windDirection}deg)` }}
                />
                <div className="text-sm md:text-lg font-semibold text-white">
                    {weather.windSpeed.toFixed(1)} m/s
                </div>
                <div className="text-[0.6rem] md:text-xs text-white/60">{weather.windDirection}°</div>
            </div>
        </div>
    );
}
```

## 3. Använd widgeten

```jsx
import WeatherWidget from '@/components/WeatherWidget';

// i valfri sektion:
<div className="flex justify-center">
    <WeatherWidget />
</div>
```

Widgeten har vit text och glasmorfond, så den är gjord för att ligga på en mörk eller bildfylld bakgrund.
