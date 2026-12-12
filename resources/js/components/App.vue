<template>
  <div class="wrapper">
    <!-- Navigation Bar -->
    <nav class="navbar">
      <div class="logo" @click="switchView('home')">ReserveHub</div>

      <div class="nav-links">
        <button class="btn-link" @click="switchView('home')">Home</button>

        <!-- Unlogged Buttons -->
        <template v-if="!user">
          <button class="btn-outline" @click="switchView('login')">Login</button>
          <button class="btn-primary" @click="switchView('register')">Sign Up</button>
        </template>

        <!-- Logged-in Profile Menu & Logout -->
        <template v-else>
          <div class="profile-menu">
            <button class="btn-outline" @click="showProfile = !showProfile">
              Profile ({{ user.username }}) ▾
            </button>
            <div v-if="showProfile" class="profile-dropdown">
              <p class="dropdown-title">User Profile</p>
              <p><strong>Username:</strong> {{ user.username }}</p>
              <p><strong>Phone:</strong> {{ user.phone }}</p>
              <p><strong>Email:</strong> {{ user.email }}</p>
              <button class="btn-danger full-width" @click="handleLogout">Logout</button>
            </div>
          </div>
        </template>
      </div>
    </nav>

    <!-- Main Content -->
    <main class="container">
      <!-- HOMEPAGE (Unlogged & Logged-in) -->
      <section v-if="currentView === 'home'">
        <!-- Unlogged Hero Banner -->
        <div v-if="!user" class="hero">
          <h1>Discover & Reserve Top Restaurants</h1>
          <p>Explore exclusive dining offers across the city. Create an account to book your table.</p>
          <button class="btn-primary" @click="switchView('register')">Get Started</button>
        </div>

        <!-- Logged-in Hero Banner + User Profile Card -->
        <div v-else class="hero logged-hero">
          <div>
            <h1>Welcome back, {{ user.username }}!</h1>
            <p>Pick a restaurant below to reserve your table instantly.</p>
          </div>
          <div class="profile-card">
            <h3>My Profile</h3>
            <p><strong>Username:</strong> {{ user.username }}</p>
            <p><strong>Phone:</strong> {{ user.phone }}</p>
          </div>
        </div>

        <!-- Restaurant Ads Grid -->
        <h2 class="section-title">Featured Restaurant Ads</h2>
        <div class="grid">
          <div v-for="ad in restaurantAds" :key="ad.id" class="card">
            <span class="badge">{{ ad.offer }}</span>
            <h3>{{ ad.name }}</h3>
            <p class="cuisine">{{ ad.cuisine }} • ★ {{ ad.rating }}</p>
            <p class="desc">{{ ad.description }}</p>

            <button
              v-if="user"
              class="btn-primary full-width"
              @click="reserveTable(ad.name)"
            >
              Reserve Now
            </button>
            <button
              v-else
              class="btn-outline full-width"
              @click="switchView('login')"
            >
              Login to Reserve
            </button>
          </div>
        </div>
      </section>

      <!-- LOGIN PAGE -->
      <section v-if="currentView === 'login'" class="auth-box">
        <h2>Login to ReserveHub</h2>
        <p v-if="errorMessage" class="error">{{ errorMessage }}</p>

        <form @submit.prevent="handleLogin">
          <label>Email or Phone Number</label>
          <input
            v-model="loginForm.login"
            type="text"
            placeholder="Enter your email or phone number"
            required
          />

          <label>Password</label>
          <input
            v-model="loginForm.password"
            type="password"
            placeholder="Enter your password"
            required
          />

          <button type="submit" class="btn-primary full-width">Login</button>
        </form>

        <p class="switch-text">
          Don't have an account?
          <a href="#" @click.prevent="switchView('register')">Sign Up</a>
        </p>
      </section>

      <!-- SIGN UP PAGE -->
      <section v-if="currentView === 'register'" class="auth-box">
        <h2>Create an Account</h2>
        <p v-if="errorMessage" class="error">{{ errorMessage }}</p>

        <form @submit.prevent="handleRegister">
          <label>Username</label>
          <input
            v-model="registerForm.username"
            type="text"
            placeholder="e.g. siam_dev"
            required
          />

          <label>Phone Number</label>
          <input
            v-model="registerForm.phone"
            type="text"
            placeholder="e.g. 01712345678"
            required
          />

          <label>Email</label>
          <input
            v-model="registerForm.email"
            type="email"
            placeholder="e.g. siam@example.com"
            required
          />

          <label>Password</label>
          <input
            v-model="registerForm.password"
            type="password"
            placeholder="Minimum 6 characters"
            required
          />

          <button type="submit" class="btn-primary full-width">Sign Up</button>
        </form>

        <p class="switch-text">
          Already have an account?
          <a href="#" @click.prevent="switchView('login')">Login</a>
        </p>
      </section>
    </main>
  </div>
</template>

<script>
import axios from 'axios';

export default {
  data() {
    return {
      user: null,
      currentView: 'home',
      showProfile: false,
      errorMessage: '',
      loginForm: {
        login: '',
        password: '',
      },
      registerForm: {
        username: '',
        phone: '',
        email: '',
        password: '',
      },
      restaurantAds: [
        {
          id: 1,
          name: 'Spice Garden Bistro',
          cuisine: 'South Asian Fusion',
          rating: '4.8',
          offer: '20% OFF Dinner',
          description: 'Authentic slow-cooked curries, tandoori platters, and rooftop seating.',
        },
        {
          id: 2,
          name: 'Sakura Izakaya',
          cuisine: 'Japanese',
          rating: '4.9',
          offer: 'Free Appetizer',
          description: 'Fresh sushi rolls, ramen bowls, and charcoal-grilled skewers.',
        },
        {
          id: 3,
          name: 'Bella Napoli',
          cuisine: 'Italian',
          rating: '4.7',
          offer: 'Buy 1 Get 1 Pasta',
          description: 'Wood-fired Neapolitan pizzas and handmade pasta in a cozy setting.',
        },
        {
          id: 4,
          name: 'The Smokehouse Grill',
          cuisine: 'BBQ & Steaks',
          rating: '4.6',
          offer: '15% OFF Weekends',
          description: 'Dry-aged steaks, smoked brisket, and signature house sauces.',
        },
      ],
    };
  },

  async mounted() {
    await this.fetchUser();
  },

  methods: {
    switchView(view) {
      this.errorMessage = '';
      this.showProfile = false;
      this.currentView = view;
    },

    async fetchUser() {
      try {
        const res = await axios.get('/auth/user');
        this.user = res.data.user;
      } catch (err) {
        this.user = null;
      }
    },

    async handleRegister() {
      this.errorMessage = '';
      try {
        const res = await axios.post('/auth/register', this.registerForm);
        this.user = res.data.user;
        this.registerForm = { username: '', phone: '', email: '', password: '' };
        this.currentView = 'home';
      } catch (err) {
        const errors = err.response?.data?.errors;
        this.errorMessage = errors
          ? Object.values(errors)[0][0]
          : (err.response?.data?.message || 'Registration failed.');
      }
    },

    async handleLogin() {
      this.errorMessage = '';
      try {
        const res = await axios.post('/auth/login', this.loginForm);
        this.user = res.data.user;
        this.loginForm = { login: '', password: '' };
        this.currentView = 'home';
      } catch (err) {
        this.errorMessage = err.response?.data?.message || 'Login failed.';
      }
    },

    async handleLogout() {
      await axios.post('/auth/logout');
      this.user = null;
      this.showProfile = false;
      this.currentView = 'home';
    },

    reserveTable(restaurantName) {
      alert(`Demo reservation requested for ${restaurantName} under ${this.user.username} (${this.user.phone})!`);
    },
  },
};
</script>