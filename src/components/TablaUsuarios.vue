<template>
  <div class="container-tabla">
    <h1 class="titulo-tabla">Panel de Control: Lectores Activos</h1>
    <table>
      <thead>
        <tr>
          <th>ID</th>
          <th>Identificación</th>
          <th>Nombre del Lector</th>
          <th>Apellido</th>
        </tr>
      </thead>
      <tbody>
        <tr v-for="u in lectores" :key="u.id">
          <td>{{ u.id }}</td>
          <td>{{ u.identificacion }}</td>
          <td>{{ u.nombre }}</td>
          <td>{{ u.apellido }}</td>
        </tr>
      </tbody>
    </table>
  </div>
</template>

<script>
export default {
  name: 'TablaUsuarios',
  props: {
    // Cambiamos el nombre a 'lectores' para que coincida con el padre
    lectores: {
      type: Array,
      required: true
    }
  }
}
</script>

<style scoped>
.container-tabla {
    margin: 1rem;
    padding: 1rem;
    background-color: #fff;
    box-shadow: 0 0 15px rgba(106, 27, 154, 0.1); /* Sombra morada sutil */
    border-radius: 10px;
}

.titulo-tabla {
    color: #4a148c; /* Morado oscuro */
    font-size: 1.5rem;
    margin-bottom: 1rem;
    text-align: center;
}

table {
    width: 100%;
    border-collapse: collapse;
}

th, td {
    padding: 12px;
    text-align: left;
    border: 1px solid #eee;
}

th {
    /* Usamos el azul/morado de tu diseño anterior */
    background-color: #6a1b9a; 
    color: #fff;
    text-transform: uppercase;
    font-size: 0.9rem;
}

tr:hover {
    background-color: #f3e5f5; /* Efecto hover morado claro */
}
</style>