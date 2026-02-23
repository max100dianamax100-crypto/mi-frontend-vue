<template>
  <div class="usuarios-container">
    <header class="admin-header">
      <h2>Panel de Administración de Lectores</h2>
      <p>Datos recuperados desde la base de datos (Spring Boot Backend)</p>
    </header>

    <section class="table-section">
      <table class="data-table">
        <thead>
          <tr>
            <th>ID</th>
            <th>Nombre de Usuario</th>
            <th>Email</th>
            <th>Velocidad Máxima (WPM)</th>
            <th>Estado</th>
          </tr>
        </thead>
        <tbody>
          <tr v-for="usuario in listaUsuarios" :key="usuario.id">
            <td>{{ usuario.id }}</td>
            <td><strong>{{ usuario.username }}</strong></td>
            <td>{{ usuario.email }}</td>
            <td>{{ usuario.topWpm }} ppm</td>
            <td>
              <span :class="['status', usuario.activo ? 'online' : 'offline']">
                {{ usuario.activo ? 'Activo' : 'Inactivo' }}
              </span>
            </td>
          </tr>
        </tbody>
      </table>
    </section>
  </div>
</template>

<script setup>
import { ref, onMounted } from 'vue';

// 1. Definimos la variable reactiva que almacenará los datos
const listaUsuarios = ref([]);

// 2. Lógica de conexión (Placeholder para tu tarea)
const obtenerUsuarios = async () => {
  try {
    // Aquí es donde ocurre la magia con Spring Boot
    // Ejemplo: const response = await fetch('http://localhost:8080/api/usuarios');
    // listaUsuarios.value = await response.json();
    
    // Datos de ejemplo para que veas la gráfica mientras conectas el backend:
    listaUsuarios.value = [
      { id: 1, username: 'lector_veloz', email: 'juan@mail.com', topWpm: 450, activo: true },
      { id: 2, username: 'estudiante_22', email: 'ana@mail.com', topWpm: 320, activo: false },
    ];
  } catch (error) {
    console.error("Error al conectar con Spring Boot:", error);
  }
};

// Ejecutar la conexión al cargar la vista
onMounted(() => {
  obtenerUsuarios();
});
</script>

<style scoped>
.usuarios-container {
  padding: 20px;
  /* Un fondo gris muy ligero con un toque de azul para resaltar el violeta */
  background-color: #f4f4f9; 
  min-height: 100vh;
  font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
}

.admin-header {
  margin-bottom: 30px;
  /* Cambiamos el verde por un violeta vibrante */
  border-left: 5px solid #8b5cf6; 
  padding-left: 15px;
}

.admin-header h2 {
  color: #4c1d95; /* Violeta oscuro para el título */
}

.data-table {
  width: 100%;
  border-collapse: collapse;
  background: white;
  box-shadow: 0 10px 15px -3px rgba(139, 92, 246, 0.1); /* Sombra sutil color violeta */
  border-radius: 12px;
  overflow: hidden;
}

.data-table th {
  /* Fondo violeta oscuro para el encabezado de la tabla */
  background-color: #6d28d9; 
  color: white;
  padding: 15px;
  text-align: left;
  font-weight: 600;
  text-transform: uppercase;
  font-size: 0.85rem;
  letter-spacing: 0.05em;
}

.data-table td {
  padding: 15px;
  border-bottom: 1px solid #ede9fe; /* Línea divisoria en lila muy claro */
  color: #4b5563;
}

.data-table tr:hover {
  background-color: #f5f3ff; /* Efecto hover en lila suave */
}

.status {
  padding: 6px 10px;
  border-radius: 20px; /* Bordes más redondeados para un look moderno */
  font-size: 0.75em;
  font-weight: 800;
  text-transform: uppercase;
}

/* Estados adaptados a la paleta violeta */
.online { 
  background-color: #ddd6fe; 
  color: #5b21b6; 
}

.offline { 
  background-color: #f3f4f6; 
  color: #6b7280; 
}
</style>