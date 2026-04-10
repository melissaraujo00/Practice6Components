<template>
  <div class="app-container">
    
    <header class="navbar">
      <div class="logo-area">
        <div class="logo-icon">🎬</div>
        <h1>MOVIEBAY</h1>
      </div>

      <nav class="nav-links">
        <button class="active">Recommendations</button>
        <button>Search</button>
        <button>Watchlist (0)</button>
        <button>History (0)</button>
      </nav>

      <div class="user-area">
        <span class="user-email">👤 daliarivas11@gmail.com</span>
        <button class="logout-btn">↪ Logout</button>
      </div>
    </header>

    <main class="main-content">
      
      <TopMovies :movies="topMovies" @seleccionar="verDetalles" />

      <div class="section-header categories-header">
        <div class="icon-box bg-orange">📅</div>
        <div>
          <h2>Latest Releases by Genre</h2>
          <p>Discover new movies in your favorite genres</p>
        </div>
      </div>

      <MovieCategory 
        v-for="category in movieCategories" 
        :key="category.name" 
        :category="category"
        @seleccionar="verDetalles"
      />

    </main>
  </div>
</template>

<script setup>
import { ref } from 'vue'
import TopMovies from '../components/TopMovies.vue'
import MovieCategory from '../components/MovieCategory.vue'

const topMovies = ref([
  { id: 1, rank: 1, title: 'The Shawshank Redemption', year: 1994, rating: 9.3, genre: 'Drama', image: 'https://images.unsplash.com/photo-1485846234645-a62644f84728?q=80&w=400&auto=format&fit=crop' },
  { id: 2, rank: 2, title: 'The Dark Knight', year: 2008, rating: 9.0, genre: 'Action, Crime', image: 'https://images.unsplash.com/photo-1509347528160-9a9e33742cdb?q=80&w=400&auto=format&fit=crop' }
])

const movieCategories = ref([
  {
    name: 'Action',
    movies: [
      { id: 101, title: 'Spider-Man', year: 2023, rating: 8.7, genre: 'Action, Adventure', image: 'https://images.unsplash.com/photo-1635805737707-575885ab0820?q=80&w=400&auto=format&fit=crop' },
      { id: 102, title: 'Camera Action', year: 2022, rating: 7.9, genre: 'Action, Thriller', image: 'https://images.unsplash.com/photo-1516724562728-afc824a36e84?q=80&w=400&auto=format&fit=crop' }
    ]
  }
])

const verDetalles = (pelicula) => {
  alert(`Seleccionaste: ${pelicula.title} (${pelicula.year})`);
}
</script>

<style scoped>
.app-container {
  min-height: 100vh;
  padding-bottom: 80px;
}

.navbar {
  display: flex;
  justify-content: space-between;
  align-items: center;
  padding: 16px 32px;
  background-color: #170a30;
  border-bottom: 1px solid rgba(255, 255, 255, 0.05);
  flex-wrap: wrap;
  gap: 16px;
}

.logo-area { display: flex; align-items: center; gap: 12px; }
.logo-icon { background: linear-gradient(135deg, #a855f7, #ec4899); padding: 8px; border-radius: 8px; }
.logo-area h1 { font-size: 1.25rem; letter-spacing: 2px; }

.nav-links {
  display: flex;
  background-color: #2a164d;
  border-radius: 50px;
  padding: 4px;
}
.nav-links button {
  background: transparent; border: none; color: #9ca3af;
  padding: 8px 24px; cursor: pointer; border-radius: 50px;
  transition: all 0.3s;
}
.nav-links button:hover { color: white; }
.nav-links button.active { background-color: #1c0c3a; color: white; box-shadow: 0 2px 4px rgba(0,0,0,0.2); }

.user-area { display: flex; align-items: center; gap: 16px; }
.user-email { color: #d1d5db; font-size: 0.875rem; }
.logout-btn {
  background: transparent; border: 1px solid #4b5563; color: white;
  padding: 8px 16px; border-radius: 8px; cursor: pointer; transition: 0.3s;
}
.logout-btn:hover { background-color: rgba(255, 255, 255, 0.1); }

@media (max-width: 768px) {
  .nav-links { display: none; }
  .user-email { display: none; }
}

.main-content {
  max-width: 1280px;
  margin: 0 auto;
  padding: 32px;
}

.categories-header {
  display: flex;
  align-items: center;
  gap: 16px;
  margin-bottom: 32px;
  margin-top: 48px;
}
.icon-box { padding: 12px; border-radius: 12px; font-size: 1.5rem; }
.bg-orange { background-color: #f97316; }
.categories-header h2 { font-size: 1.5rem; }
.categories-header p { color: #9ca3af; font-size: 0.875rem; margin-top: 4px; }
</style>