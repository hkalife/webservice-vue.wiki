Para a requisição, precisamos criar uma classe AeroportoApi, onde teremos as informações para enviar a requisição de forma assíncrona.

```javascript
import Aeroporto from './aeroporto.js'

export default class AeroportoApi {
    constructor() {
      this.url = "https://airport-info.p.rapidapi.com/airport"
    }
  
    async buscar( iata ) {
      let urlAeroporto = `${ this.url }?iata=${ iata }`
      
      return new Promise( resolve => {
        fetch(urlAeroporto, {
            "method": "GET",
            "headers": {
                "x-rapidapi-host": "airport-info.p.rapidapi.com",
                "x-rapidapi-key": "40d38d0a69msh47619cff54e96bdp184687jsn03897a24b184"
            }
        })
        .then( j => j.json() )
        .then( a => {
            const aeroporto = new Aeroporto(a)
            resolve(aeroporto)
        })
      })
      //
    }
} 
```
O primeiro método (construtor) possibilita a chamada da classe, onde nele consiste a URL que é montada no método 'buscar'.
O método 'buscar', por sua vez, recebe por parâmetro o código IATA que será utilizado para busca na Api. Para isso, a URL é montada na variável _urlAeroporto_. A requisição passa por uma promise do Javascript que possui as informações necessárias para a requisição (no caso, headers e method) e tudo isso acaba vindo para uma _arrow function_ onde chamamos a classe Aeroporto para passar informações e dar o método resolve, que retorna o objeto da Promise.