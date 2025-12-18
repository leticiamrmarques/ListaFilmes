<script>
import ListaFilmes from './components/ListaFilmes.vue';

export default{
  name: 'App',
  components:{
    ListaFilmes
  }
}

</script>

<template>  
  <div id="app">
    <h1>📺 Acompanhe os filmes que você está assistindo</h1>
    <ListaFilmes/>
  </div>
</template>

<style>

body{
  background-color: #f7f5f5;
  margin: 50px;
  font-family: system-ui, -apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, Oxygen, Ubuntu, Cantarell, 'Open Sans', 'Helvetica Neue', sans-serif;
  justify-items: center;
}

</style>
