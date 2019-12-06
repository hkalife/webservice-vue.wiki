Partimos para o arquivo Body, onde vamos colocar nosso layout. Antes disso, devemos chamar o mesmo através do arquivo App

**Arquivo App.vue**

Apesar de criado automaticamente quando o projeto é gerado no terminal, precisamos alterar para a inclusão do arquivo/componente Body.

```html
<template>
  <div id="app">
    <Body msg="Busca de Aeroportos"/>
  </div>
</template>
```

Feito isso, precisamos importar o componente Body para o App.

```javascript
import Body from './components/Body.vue'

export default {
  name: 'app',
  components: {
    Body
  }
}
```

**Arquivo Body.vue**

Primeira coisa a ser feita no componente Body é criar o layout utilizando os atributos do Vue.js. Note que usamos as diretivas do Vue começando com a letra 'v' (v-bind, v-if, etc.) como operações lógicas para renderizar os elementos da página com o comportamento desejado.

```html
  <div id="main" class="main col-12">
    <img alt="Vue logo" src="../assets/airport.png">
    <h1>{{ msg }}</h1>
    
    <div id="secaoRequisicao">
      <p>Digite o código IATA de um aeroporto: </p>
      <input type="text" placeholder="ex: POA" v-on:blur="buscar()" v-model="iataParaBuscar">
    </div>
    <div id="resultado">
      <div v-if="requisicaoOk" id="secaoResultado">
        <p>{{ nome }}</p>
        <p>Código ICAO: {{ icao }}</p>
        <p>{{ localizacao }}</p>
      </div>
    </div>
    <button v-if="requisicaoOk" id="botaoAcesso" type="button" class="btn btn-outline-light" v-on:click="acessarSite()">Acessar website</button>
    <h2 id="avisoErro" v-if="algoErrado">Houve algo de errado. Reveja o IATA digitado.</h2>
  </div>
```

**Script no Body.vue**

Aqui colocamos a lógica para chamar os dados da Api, utilizando o método 'buscar'. No Vue.Js, também utilizamos a estrutura disponível na export default para utilizar facilidades como 'data' para especificar variáveis iniciais que são utilizadas pela página.

```javascript
import AeroportoApi from '../aeroportoApi.js';

export default {
  name: 'Body',
  data: () => {
    return {
      msg: 'Busca de Aeroportos',
      iataParaBuscar: '',
      nome: '',
      anterior: '0',
      avisoAnterior: false,
      icao: '',
      localizacao: '',
      website: '',
      requisicaoOk: false,
      algoErrado: false
    }
  },
  methods: {
    async buscar() {
      if (this.anterior !== this.iataParaBuscar) {
        const api = new AeroportoApi()
        const response = await api.buscar( this.iataParaBuscar )

        this.nome = response.nome
        this.icao = response.icao
        this.localizacao = response.localizacao
        this.website = response.website

        if (response !== null || response !== undefined) {
          if (this.nome !== undefined) {
            this.requisicaoOk = true
            this.algoErrado = false
          }
          else {
            this.algoErrado = true
            this.requisicaoOk = false
          }
        }
      }
      else {
        this.avisoAnterior = true
      }
      this.anterior = this.iataParaBuscar
    },
    acessarSite(){
      window.open(this.website);
    }
  }
}
```