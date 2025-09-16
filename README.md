# 🍿 usePopcorn

A movie discovery and watchlist app where users can search movies, view details, rate them, and keep track of their watched list.

## 🚀 Features
- Search movies using the OMDb API.
- View detailed movie information (runtime, ratings, etc.).
- Rate movies and add them to your watched list.
- See stats: number of watched movies, average rating, and runtime.
- Responsive design.

## 🛠️ Technologies Used
- React (functional components)
- React Hooks: `useState`, `useEffect`, `useRef`
- Custom Hooks (`useMovies`, `useLocalStorage`)
- OMDb API
- HTML5, CSS3

## 📂 How to Run
1. Clone the repository.
2. Run `npm install` to install dependencies.
3. Get a free API key from [OMDb API](https://www.omdbapi.com/apikey.aspx).
4. Create a `.env` file in the project root and add:
   ```bash
   REACT_APP_OMDB_KEY=your_api_key_here
