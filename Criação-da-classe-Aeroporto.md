Para trazermos a informação da Api futuramente, precisamos criar uma classe Aeroporto com as informações necessárias.

```javascript
export default class Aeroporto {
    constructor( jsonVindoDaApi ) {
      this.nome = jsonVindoDaApi.name
      this.icao = jsonVindoDaApi.icao
      this.localizacao = jsonVindoDaApi.location
      this.website = jsonVindoDaApi.website
    }
}
```

Note que estamos utilizando um construtor que será utilizado para chamar a classe futuramente.