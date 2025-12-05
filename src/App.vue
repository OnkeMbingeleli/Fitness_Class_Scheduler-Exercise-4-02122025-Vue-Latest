<template>
  <div id="app" class="container">
    <header class="app-header">
      <h1>🏋️‍♀️ FlexZone Fitness</h1>
      <p>Schedule your group workouts with ease</p>
    </header>

    <section class="form-section">
      <h2>Add New Class</h2>
      <form @submit.prevent="addClass" class="class-form">
        <div class="form-row">
          <input v-model.trim="newClass.name" type="text" placeholder="Class Name *" required />
          <input v-model.trim="newClass.coach" type="text" placeholder="Coach *" required />
        </div>
        <div class="form-row">
          <input v-model="newClass.date" type="date" required />
          <input v-model="newClass.time" type="time" required />
          <input v-model.number="newClass.capacity" type="number" min="1" placeholder="Capacity *" required />
        </div>
        <button type="submit" class="btn-primary">+ Add Class</button>
      </form>
    </section>

    <div class="stats-bar">
      <span class="total-count">Total Classes: <strong>{{ totalClasses }}</strong></span>
      <span v-if="nextSession" class="next-session">
        🚀 Next: {{ nextSession.name }} on {{ formatDate(nextSession.date) }}
      </span>
    </div>

    <TransitionGroup name="list" tag="ul" class="class-list" v-if="classes.length > 0">
      <li v-for="(cls, index) in classes" :key="cls.id" class="class-card">
        <div class="class-info">
          <h3>{{ cls.name }}</h3>
          <p class="coach">Coach: {{ cls.coach }}</p>
          <p class="datetime">
            📅 {{ formatDate(cls.date) }}<br />
            ⏰ {{ formatTime(cls.time) }} • Max: {{ cls.capacity }} people
          </p>
        </div>
        <button @click="deleteClass(index)" class="btn-delete" aria-label="Delete class">
          🗑️
        </button>
      </li>
    </TransitionGroup>

    <div v-else class="empty-state">
      <div class="empty-icon">🧘</div>
      <h2>No classes scheduled yet</h2>
      <p>Add your first fitness session using the form above!</p>
    </div>
  </div>
</template>

<script>
export default {
  name: 'App',
  data() {
    return {
      newClass: {
        name: '',
        coach: '',
        date: '',
        time: '',
        capacity: null
      },
      classes: []
    };
  },
  computed: {
    totalClasses() {
      return this.classes.length;
    },
    nextSession() {
      const now = new Date();
      return this.classes
        .map(c => ({ ...c, datetime: new Date(`${c.date}T${c.time}`) }))
        .filter(c => c.datetime > now)
        .sort((a, b) => a.datetime - b.datetime)[0];
    }
  },
  methods: {
    addClass() {
      if (!this.newClass.name || !this.newClass.coach || !this.newClass.date || !this.newClass.time || !this.newClass.capacity) {
        alert('⚠️ Please fill in all fields.');
        return;
      }

      const newEntry = {
        ...this.newClass,
        id: Date.now()
      };
      this.classes.push(newEntry);
      this.resetForm();
    },
    deleteClass(index) {
      this.classes.splice(index, 1);
    },
    resetForm() {
      this.newClass = { name: '', coach: '', date: '', time: '', capacity: null };
    },
    formatDate(dateStr) {
      return new Date(dateStr).toLocaleDateString('en-US', {
        weekday: 'short',
        month: 'short',
        day: 'numeric'
      });
    },
    formatTime(timeStr) {
      return new Date(`2000-01-01T${timeStr}`).toLocaleTimeString('en-US', {
        hour: '2-digit',
        minute: '2-digit'
      });
    }
  }
};
</script>

<style scoped>
:root {
  --primary: #4361ee;
  --primary-dark: #3a56d4;
  --danger: #e63946;
  --light-bg: #f8f9fa;
  --card-bg: #ffffff;
  --text: #212529;
  --text-light: #6c757d;
  --shadow: 0 4px 12px rgba(0,0,0,0.08);
  --radius: 12px;
}

* {
  box-sizing: border-box;
}

body {
  margin: 0;
  font-family: 'Segoe UI', system-ui, sans-serif;
  background-color: #f0f4f8;
  color: var(--text);
}

.container {
  max-width: 720px;
  margin: 0 auto;
  padding: 24px;
}

.app-header {
  text-align: center;
  margin-bottom: 32px;
}
.app-header h1 {
  font-size: 2.2rem;
  color: var(--primary);
  margin-bottom: 8px;
}
.app-header p {
  color: var(--text-light);
  font-size: 1.05rem;
}

.form-section {
  background: var(--card-bg);
  padding: 24px;
  border-radius: var(--radius);
  box-shadow: var(--shadow);
  margin-bottom: 24px;
}
.form-section h2 {
  margin-top: 0;
  color: var(--primary);
  font-size: 1.3rem;
}

.class-form {
  display: flex;
  flex-direction: column;
  gap: 16px;
}
.form-row {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(150px, 1fr));
  gap: 12px;
}
.class-form input {
  padding: 12px;
  border: 1px solid #ddd;
  border-radius: 8px;
  font-size: 1rem;
  transition: border 0.2s;
}
.class-form input:focus {
  outline: none;
  border-color: var(--primary);
  box-shadow: 0 0 0 3px rgba(67, 97, 238, 0.15);
}

.btn-primary {
  background: var(--primary);
  color: white;
  border: none;
  padding: 14px;
  font-size: 1.05rem;
  font-weight: 600;
  border-radius: 8px;
  cursor: pointer;
  transition: background 0.2s;
}
.btn-primary:hover {
  background: var(--primary-dark);
}

.stats-bar {
  display: flex;
  justify-content: space-between;
  align-items: center;
  margin-bottom: 20px;
  flex-wrap: wrap;
  gap: 8px;
  font-size: 0.95rem;
  color: var(--text-light);
}
.stats-bar .total-count {
  font-weight: 600;
}

.class-list {
  list-style: none;
  padding: 0;
  margin: 0;
}
.class-card {
  display: flex;
  justify-content: space-between;
  align-items: flex-start;
  background: var(--card-bg);
  padding: 20px;
  border-radius: var(--radius);
  box-shadow: var(--shadow);
  margin-bottom: 16px;
  transition: transform 0.2s;
}
.class-card:hover {
  transform: translateY(-2px);
}
.class-info h3 {
  margin: 0 0 6px;
  color: var(--primary);
}
.coach {
  color: var(--text-light);
  margin: 0 0 8px;
}
.datetime {
  font-size: 0.95rem;
  color: #555;
  line-height: 1.4;
}
.btn-delete {
  background: none;
  border: none;
  font-size: 1.4rem;
  cursor: pointer;
  color: var(--danger);
  width: 40px;
  height: 40px;
  display: flex;
  align-items: center;
  justify-content: center;
  border-radius: 50%;
  transition: background 0.2s;
}
.btn-delete:hover {
  background: rgba(230, 57, 70, 0.1);
}

.empty-state {
  text-align: center;
  padding: 40px 20px;
  color: var(--text-light);
}
.empty-icon {
  font-size: 3rem;
  margin-bottom: 16px;
}
.empty-state h2 {
  color: var(--text);
  margin: 12px 0;
}

.list-enter-active,
.list-leave-active {
  transition: all 0.4s ease;
}
.list-enter-from {
  opacity: 0;
  transform: translateY(20px);
}
.list-leave-to {
  opacity: 0;
  transform: translateX(50px);
}

@media (max-width: 600px) {
  .container {
    padding: 16px;
  }
  .stats-bar {
    flex-direction: column;
    align-items: flex-start;
  }
  .class-card {
    flex-direction: column;
    gap: 12px;
  }
  .btn-delete {
    align-self: flex-end;
  }
}
</style>
