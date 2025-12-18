<script>
export default {
  name: 'ListaFilmes',
  data() {
    return {
      filme: '',
      filmes: [],
    }
  },
  methods: {
    adicionarFilme() {
      if (this.filme.trim()) {
        this.filmes.push({
          nome: this.filme,
          assistido: true
        })
        this.filme = ''
      }
    },
    removerFilme(index) {
      this.filmes.splice(index, 1)
    },
    assistirFilme(index) {
      this.filmes[index].assistido = !this.filmes[index].assistido
    },
  },
  computed: {
    filmesAssistidos() {
      return this.filmes.filter(f => f.assistido).length
    }
  }
}
</script>

<template>

  <div class="contagem-completo">
    <div id="filmes-assistidos">
      <p>🎬 Filmes assistidos</p>
    </div>
    <div id="contagem">
      <p>{{ filmesAssistidos }}/{{ filmes.length }}</p>
    </div>
  </div>

  <h3>Adicione filmes à sua lista</h3>
  <div id="container-input">
    <input id="filmes-input"
  placeholder="Digite o nome do filme"
  v-model="filme"
  @keyup.enter="adicionarFilme"
  >
  <div id="btn-adicionar" @click="adicionarFilme">
    <svg xmlns="http://www.w3.org/2000/svg" height="34px" viewBox="0 -960 960 960" width="34px" fill="#7d6b9e"><path d="M448.36-279.33h67.59v-164.31h164.72v-67.59H515.95v-169.44h-67.59v169.44H279.33v67.59h169.03v164.31Zm31.58 200.66q-83.25 0-156.17-31.77-72.93-31.77-127.23-86.05T110.45-323.8q-31.78-73.03-31.78-156.47 0-83.19 31.83-156.39 31.83-73.21 86.33-127.74 54.51-54.54 127.26-85.74 72.76-31.19 155.88-31.19 83.23 0 156.63 31.18 73.41 31.18 127.8 85.71 54.4 54.53 85.67 127.92 31.26 73.4 31.26 156.66 0 83.53-31.18 156.01-31.18 72.47-85.7 126.86-54.51 54.39-127.89 86.35-73.37 31.97-156.62 31.97Zm.39-67.59q138.64 0 236.03-97.59 97.38-97.59 97.38-236.48 0-138.64-97.26-236.03-97.26-97.38-236.48-97.38-138.56 0-236.15 97.26T146.26-480q0 138.56 97.59 236.15t236.48 97.59ZM480-480Z"/></svg>
  </div>
  </div>

  <div id="adicionados" v-if="filmes.length > 0">
      <ul class="lista-filmes">
        <li v-for="(t, index) in filmes" :key="index" :class="{ assistido: t.assistido }">
          <span>{{ t.nome }}</span>
          <div>
            <button class="btn" @click="assistirFilme(index)">
              <svg v-if="!t.assistido" xmlns="http://www.w3.org/2000/svg" height="34px" viewBox="0 -960 960 960" width="34px" fill="#66cc00">
                <path d="m421.74-310.92 269.34-269.34-37.29-36.87-232.05 232.31-116.97-116.97-36.62 36.87 153.59 154ZM480.07-100q-78.43 0-147.67-29.92-69.24-29.92-120.89-81.54-51.64-51.63-81.58-120.84Q100-401.51 100-479.93q0-78.84 29.92-148.21t81.54-120.68q51.63-51.31 120.84-81.25Q401.51-860 479.93-860q78.84 0 148.21 29.92t120.68 81.21q51.31 51.29 81.25 120.63Q860-558.9 860-480.07q0 78.43-29.92 147.67-29.92 69.24-81.21 120.89-51.29 51.64-120.63 81.58Q558.9-100 480.07-100Zm-.07-50.26q137.79 0 233.77-96.18 95.97-96.18 95.97-233.56 0-137.79-95.97-233.77-95.98-95.97-233.77-95.97-137.38 0-233.56 95.97-96.18 95.98-96.18 233.77 0 137.38 96.18 233.56T480-150.26ZM480-480Z"/>
              </svg>
              
              <svg v-else xmlns="http://www.w3.org/2000/svg" height="34px" viewBox="0 -960 960 960" width="34px" fill="#66cc00">
                <path d="m421.74-297.59 284-284-49.28-48.87-234.72 234.97-118.3-118.3-48.62 48.87 166.92 167.33Zm58.02 218.92q-82.76 0-155.84-31.77t-127.38-86.05q-54.3-54.28-86.09-127.42-31.78-73.13-31.78-156.02 0-83.32 31.83-156.63t86.33-127.84q54.51-54.54 127.37-85.74 72.86-31.19 155.44-31.19 83.35 0 156.86 31.18 73.51 31.18 127.9 85.71 54.4 54.53 85.67 127.92 31.26 73.4 31.26 156.84 0 83.04-31.18 155.67-31.18 72.63-85.7 127.14-54.51 54.51-127.89 86.36-73.37 31.84-156.8 31.84Z"/>
              </svg>
            </button>
            
            <button @click="removerFilme(index)" class="btn">
              <svg xmlns="http://www.w3.org/2000/svg" height="34px" viewBox="0 -960 960 960" width="34px" fill="#f65656">
                <path d="m332-285.33 148-148 148 148L674.67-332l-148-148 148-148L628-674.67l-148 148-148-148L285.33-628l148 148-148 148L332-285.33ZM480-80q-82.33 0-155.33-31.5-73-31.5-127.34-85.83Q143-251.67 111.5-324.67T80-480q0-83 31.5-156t85.83-127q54.34-54 127.34-85.5T480-880q83 0 156 31.5T763-763q54 54 85.5 127T880-480q0 82.33-31.5 155.33-31.5 73-85.5 127.34Q709-143 636-111.5T480-80Zm0-66.67q139.33 0 236.33-97.33t97-236q0-139.33-97-236.33t-236.33-97q-138.67 0-236 97-97.33 97-97.33 236.33 0 138.67 97.33 236 97.33 97.33 236 97.33ZM480-480Z"/>
              </svg>
            </button>
          </div>
        </li>
      </ul>
    </div>

</template>

<style scoped>

h1 {
  font-weight: 300;
  font-size: 2.5rem;
  position: relative;
}

h3 {
  font-size: 1.2rem;
}

.contagem-completo{
  background-color: white;
  box-shadow: 0px 0px 10px rgba(0,0,0,0.2);
  width: 250px;
  text-align: center;
  padding: 3px 0;
  border-radius: 5px;
  justify-items: center;
  justify-self: center;
}

#filmes-assistidos{
  border-bottom: 1px solid rgb(216, 216, 216);
}

#filmes-assistidos, #contagem{
  font-weight: 500;
  font-size: 1.2rem;
}

#container-input{
  display: flex;
  justify-content: space-between;
  position: relative;
}

#filmes-input{
  width: 100%;
  padding: 12px;
  font-size: 16px;
  border: 2px solid #ddd;
  border-radius: 4px;
  box-sizing: border-box;
  margin-bottom: 20px;
}

#btn-adicionar{
  position: absolute;
  right: 11px;
  top: 6px;
  cursor: pointer;
  transition: all 0.5s ease;
}

#filmes-input:focus {
  outline: none;
  border-color: #7d6b9e;
}

.lista-filmes{
  padding: 0;
  margin: 0;
}

.lista-filmes li{
  display: flex;
  justify-content: space-between;
  margin: 15px 0;
  background-color: white;
  border-radius: 5px;
  padding-left: 15px;
  border: #7d6b9e solid 1px;
  align-items: center;
  font-weight: 500;
}

.lista-filmes .assistido {
border-bottom: #66cc00 solid 4px;
}

.btn{
  background: none !important;
  border: none;
  cursor: pointer;
  font-size: 16px;
  padding: 5px 10px;
  transition: all 0.5s ease;
}

.btn:hover , #btn-adicionar:hover {
  transform: scale(1.08);
}

</style>