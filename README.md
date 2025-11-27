# Infonalia - React szybki start

## Zadanie 1 - rozgrzewka

Stwórz komponent `Clock`, który przechowuje w state aktualną datę.

Dodaj do swojego komponentu interval, który co 1 sekundę aktualizuje datę w state na aktualną.

Stwórz dwa subkomponenty:

`ClockTime` - przyjmuje przez props datę (date) i wyświetla samą godzinę (w formacie godziny:minuty:sekundy) w elemencie h1 za pomocą `Date.toLocaleTimeString()`.

`ClockDate` - przyjmuje przez props datę (date) i wyświetla samą datę w elemencie h1 za pomocą `Date.toLocaleDateString()`.

Główny komponent - `Clock` renderuje odpowiednio dwa subkomponenty przekazując im aktualną datę ze swojego state.


## Zadanie 2 - aplikacja pogodowa

1. Stwórz nową aplikację pogodynka.
1. Stwórz nawigację z 3 podstronami `Home`, `CityWeather`, `FindWeather`.
1. Przygotuj nawigację, która pozwoli poruszać się po stronie.
1. W komponencie `Home` stwórz tablicę z listą wybranych miast.
1. Przygotuj komponent w celu wyrenderowania listy miast z przyciskiem przekierowującym na podstronę CityWeather.
1. W przekierowaniu powinieneś przekazać nazwę miasta.
1. Utwórz konto na portalu https://openweathermap.org/api .
1. W komponencie `CityWeather` na podstawie przekazywanej nazwy miasta utwórz zapytanie do powyższego api, które zwróci prognozę pogody. Żeby odczytać parametr miasta skorzystaj z hooka useParams.
1. Wyświetl w komponencie nazwę miasta, aktualną temperaturę i ogólny opis pogody.
1. Utwórz konto w portalu https://pixabay.com/api/docs/ .
1. Na podstawie opisu pogody z API pogodowego wyślij zapytanie do portalu pixabay i znajdź obrazek ilustrujący opisaną pogodę.
1. Wyświetl go w komponencie.
1. W komponencie `FindWeather` stwórz prosty formularz z inputem i buttonem. Pozwól użytkownikowi wpisać nazwę miasta i zapisać ją w stanie komponentu.
1. Po naciśnięciu guzika wyślij zapytanie do API o pogodę dla danego miasta.
1. Jeśli pogoda dla danego miasta zostanie znaleziona wykonaj kroki z punktów 9-12.
1. Odpytaj API OpenAI i poproś o wygenerowanie ogólnej informacji o mieście.
1. Wyświetl tą informację poniżej pogody.
1. Spróbuj wykorzystać bibliotekę Material UI.

### Krok 0 – Start projektu

1. Utwórz nową aplikację (np. Vite + React):
```bash
   npm create vite@latest weather-app -- --template react
   cd weather-app
   npm install
```

2. Zainstaluj biblioteki:
```bash
   npm install react-router-dom
   npm install @mui/material @emotion/react @emotion/styled
```
3. Struktura (minimalna):
``` 
src/
  main.jsx
  App.jsx
  components/
    NavBar.jsx
    Home.jsx
    CityWeather.jsx
    FindWeather.jsx
    WeatherDetails.jsx
```

### Krok 1 – Konfiguracja Routera i podstawowy layout

src/main.jsx

1. Podłączamy `BrowserRouter`:
```jsx
import React from "react";
import ReactDOM from "react-dom/client";
import { BrowserRouter } from "react-router-dom";
import App from "./App";

ReactDOM.createRoot(document.getElementById("root")).render(
  <React.StrictMode>
    <BrowserRouter>
      <App />
    </BrowserRouter>
  </React.StrictMode>
);
```
2. Tworzymy bazową strukturę z trzema podstronami:
src/App.jsx
/ → Home
/city/:cityName → CityWeather
/find → FindWeather

```jsx  
import { Routes, Route } from "react-router-dom";
import { Container } from "@mui/material";
import NavBar from "./components/NavBar";
import Home from "./components/Home";
import CityWeather from "./components/CityWeather";
import FindWeather from "./components/FindWeather";

function App() {
  return (
    <>
      <NavBar />
      <Container sx={{ mt: 4 }}>
        <Routes>
          <Route path="/" element={<Home />} />
          <Route path="/city/:cityName" element={<CityWeather />} />
          <Route path="/find" element={<FindWeather />} />
        </Routes>
      </Container>
    </>
  );
}

export default App;
```

### Krok 2 – Nawigacja (Material UI + React Router)

src/components/NavBar.jsx

Używamy AppBar z MUI:
```jsx
import { AppBar, Toolbar, Typography, Button } from "@mui/material";
import { Link as RouterLink } from "react-router-dom";

function NavBar() {
  return (
    <AppBar position="static">
      <Toolbar>
        <Typography variant="h6" sx={{ flexGrow: 1 }}>
          Pogodynka
        </Typography>

        <Button color="inherit" component={RouterLink} to="/">
          Home
        </Button>
        <Button color="inherit" component={RouterLink} to="/find">
          Find Weather
        </Button>
      </Toolbar>
    </AppBar>
  );
}

export default NavBar;
```

### Krok 3 – Home: lista wybranych miast + przyciski do CityWeather

Założenia
1. W Home tworzymy tablicę wybranych miast (np. „Warsaw”, „London”, „New York”).
1. Każde miasto renderujemy jako kartę z przyciskiem, który przekierowuje do /city/:cityName.

src/components/Home.jsx
```jsx
import { Card, CardContent, CardActions, Button, Typography, Grid } from "@mui/material";
import { useNavigate } from "react-router-dom";

const CITIES = ["Warsaw", "London", "New York", "Paris", "Tokyo"];

function Home() {
  const navigate = useNavigate();

  const handleShowWeather = (city) => {
    navigate(`/city/${encodeURIComponent(city)}`);
  };

  return (
    <>
      <Typography variant="h4" gutterBottom>
        Ulubione miasta
      </Typography>

      <Grid container spacing={2}>
        {CITIES.map((city) => (
          <Grid item xs={12} sm={6} md={4} key={city}>
            <Card>
              <CardContent>
                <Typography variant="h6">{city}</Typography>
              </CardContent>
              <CardActions>
                <Button size="small" onClick={() => handleShowWeather(city)}>
                  Zobacz pogodę
                </Button>
              </CardActions>
            </Card>
          </Grid>
        ))}
      </Grid>
    </>
  );
}

export default Home;
```

### Krok 4 – Komponent współdzielony: `WeatherDetails`


Założenia API (na warsztacie):

1. W jednym pliku zrób „konfigurację”:
src/apiConfig.js (wersja edukacyjna – nie na produkcję)
- export const OPENWEATHER_API_KEY = "TWOJ_OPENWEATHER_API_KEY";
- export const PIXABAY_API_KEY = "TWOJ_PIXABAY_API_KEY";
- export const OPENAI_API_KEY = "TWOJ_OPENAI_API_KEY"; // normalnie na backend!

src/components/WeatherDetails.jsx

Ten komponent:
- Przyjmuje cityName w propsach.
- Pobiera pogodę (OpenWeather).
- Na podstawie opisu pogody pobiera obrazek z Pixabay.
- Odpytuje OpenAI o ogólną informację o mieście.
- Obsługuje ładowanie, błędy, 404.

```jsx
import { useEffect, useState } from "react";
import {
  Card,
  CardContent,
  CardMedia,
  Typography,
  CircularProgress,
  Alert,
  Stack,
} from "@mui/material";
import {
  OPENWEATHER_API_KEY,
  PIXABAY_API_KEY,
  OPENAI_API_KEY,
} from "../apiConfig";

function WeatherDetails({ cityName }) {
  const [weather, setWeather] = useState(null);
  const [imageUrl, setImageUrl] = useState(null);
  const [cityInfo, setCityInfo] = useState("");
  const [loading, setLoading] = useState(true);
  const [error, setError] = useState(null); // np. "not-found" albo string

  useEffect(() => {
    if (!cityName) return;

    let isCancelled = false;

    const fetchData = async () => {
      setLoading(true);
      setError(null);
      setWeather(null);
      setImageUrl(null);
      setCityInfo("");

      try {
        // 1. OpenWeather – pobranie pogody
        const weatherRes = await fetch(
          `https://api.openweathermap.org/data/2.5/weather?q=${encodeURIComponent(
            cityName
          )}&appid=${OPENWEATHER_API_KEY}&units=metric&lang=pl`
        );

        if (!weatherRes.ok) {
          if (weatherRes.status === 404) {
            throw new Error("not-found");
          }
          throw new Error("weather-error");
        }

        const weatherData = await weatherRes.json();
        if (isCancelled) return;

        const description = weatherData.weather?.[0]?.description || "";
        setWeather({
          city: weatherData.name,
          temp: weatherData.main?.temp,
          description,
        });

        // 2. Pixabay – obrazek na podstawie opisu pogody
        const pixabayRes = await fetch(
          `https://pixabay.com/api/?key=${PIXABAY_API_KEY}&q=${encodeURIComponent(
            description || "weather"
          )}&image_type=photo&orientation=horizontal`
        );

        if (pixabayRes.ok) {
          const pixabayData = await pixabayRes.json();
          if (!isCancelled && pixabayData.hits?.length > 0) {
            setImageUrl(pixabayData.hits[0].webformatURL);
          }
        }

        // 3. OpenAI – ogólna informacja o mieście
        if (OPENAI_API_KEY) {
          const openAiRes = await fetch(
            "https://api.openai.com/v1/chat/completions",
            {
              method: "POST",
              headers: {
                "Content-Type": "application/json",
                Authorization: `Bearer ${OPENAI_API_KEY}`,
              },
              body: JSON.stringify({
                model: "gpt-4o-mini",
                messages: [
                  {
                    role: "system",
                    content:
                      "Jesteś asystentem, który krótko i prosto opisuje miasta (2-3 zdania, język polski).",
                  },
                  {
                    role: "user",
                    content: `Napisz krótką, ogólną informację o mieście ${cityName}.`,
                  },
                ],
                max_tokens: 120,
              }),
            }
          );

          if (openAiRes.ok) {
            const openAiData = await openAiRes.json();
            const text =
              openAiData.choices?.[0]?.message?.content?.trim() || "";
            if (!isCancelled) {
              setCityInfo(text);
            }
          }
        }
      } catch (err) {
        if (isCancelled) return;
        if (err.message === "not-found") {
          setError("not-found");
        } else {
          setError("unknown");
        }
      } finally {
        if (!isCancelled) setLoading(false);
      }
    };

    fetchData();

    return () => {
      isCancelled = true;
    };
  }, [cityName]);

  if (loading) {
    return (
      <Stack alignItems="center" mt={4}>
        <CircularProgress />
        <Typography variant="body1" mt={2}>
          Ładuję dane...
        </Typography>
      </Stack>
    );
  }

  if (error === "not-found") {
    return (
      <Alert severity="error">
        Error 404 – brak danych dla miasta: <strong>{cityName}</strong>.
      </Alert>
    );
  }

  if (error) {
    return (
      <Alert severity="error">
        Wystąpił błąd podczas pobierania danych. Spróbuj ponownie później.
      </Alert>
    );
  }

  if (!weather) {
    return null;
  }

  return (
    <Card>
      {imageUrl && (
        <CardMedia
          component="img"
          height="200"
          image={imageUrl}
          alt={weather.description}
        />
      )}
      <CardContent>
        <Typography variant="h5" gutterBottom>
          {weather.city}
        </Typography>
        <Typography variant="h6">
          Temperatura: {Math.round(weather.temp)}°C
        </Typography>
        <Typography variant="subtitle1" gutterBottom>
          Opis pogody: {weather.description}
        </Typography>

        {cityInfo && (
          <>
            <Typography variant="h6" mt={2}>
              Kilka słów o mieście:
            </Typography>
            <Typography variant="body1">{cityInfo}</Typography>
          </>
        )}
      </CardContent>
    </Card>
  );
}

export default WeatherDetails;

```

### Krok 5 – CityWeather: odczyt parametru z URL (useParams)

Teraz CityWeather jest bardzo prosty:

- pobiera cityName z URL,
- przekazuje do WeatherDetails.

src/components/CityWeather.jsx

```jsx  
import { useParams } from "react-router-dom";
import { Typography } from "@mui/material";
import WeatherDetails from "./WeatherDetails";

function CityWeather() {
  const { cityName } = useParams();

  return (
    <>
      <Typography variant="h4" gutterBottom>
        Pogoda dla: {decodeURIComponent(cityName)}
      </Typography>
      <WeatherDetails cityName={decodeURIComponent(cityName)} />
    </>
  );
}

export default CityWeather;
```

### Krok 6 – FindWeather: formularz z inputem i buttonem

Wymagania:

Input + Button (MUI).
Po wpisaniu nazwy miasta:

nawigować do /city/<miasto> → CityWeather + WeatherDetails zrobią resztę.

src/components/FindWeather.jsx

```jsx
import { useState } from "react";
import { TextField, Button, Stack, Typography } from "@mui/material";
import { useNavigate } from "react-router-dom";

function FindWeather() {
  const [city, setCity] = useState("");
  const navigate = useNavigate();

  const handleSubmit = (e) => {
    e.preventDefault();
    if (!city.trim()) return;

    // Po prostu przechodzimy na CityWeather – on już odpytuje API
    navigate(`/city/${encodeURIComponent(city.trim())}`);
  };

  return (
    <>
      <Typography variant="h4" gutterBottom>
        Znajdź pogodę dla miasta
      </Typography>

      <form onSubmit={handleSubmit}>
        <Stack direction="row" spacing={2} alignItems="center">
          <TextField
            label="Nazwa miasta"
            variant="outlined"
            value={city}
            onChange={(e) => setCity(e.target.value)}
          />
          <Button type="submit" variant="contained">
            Pokaż pogodę
          </Button>
        </Stack>
      </form>
    </>
  );
}

export default FindWeather;
```