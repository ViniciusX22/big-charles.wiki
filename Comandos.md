Por enquanto, Big Charles possui 5 comandos disponíveis via mensagens em canais. São estes:
- `pattern`: Adição, alteração ou remoção de padrões de correspondência.
- `patterns`: Listagem dos padrões cadastrados no servidor.
- `delimiter`: Altera o delimitador para comandos no servidor. O padrão é `!`.
- `figlet`: Exibe textos como caracteres ASCII (baseado em [FIGlet](http://www.figlet.org/)).
- `help`: Mostra o link para esta documentação.

***

### pattern

> **Sintaxe**: `!pattern [action] [arg1] [arg2] ...`

`[action]` deve ser uma das seguintes:
- [**set**](#set): Adiciona ou altera um padrão.
- [**del**](#del): Remove um padrão.

#### set

  **_Exemplo_**:

  ```
  !pattern set olá oi
  ```

  Isso irá definir a resposta do padrão "olá" como "oi" (adicionando-o se não existir).

  Todo padrão será correspondido se encontrado em qualquer posição da mensagem, sem distinção de letras maiúsculas ou minúsculas.

  Para padrões e/ou respostas compostas (múltiplas palavras), envolva os valores entre acentos graves (` `` `):

  ```
  !pattern set `olá, tudo bem?` `oi, tudo sim`
  ```

  É possível também ajustar a frequência cuja correspondência desse padrão gerará a resposta selecionada. Para isso, coloque como terceiro argumento a chance em `porcentagem%`:

  ```
  !pattern set olá oi 30
  ```

  Dessa forma, apenas 30% das vezes ele será acionado. Se omitida, será 100% como padrão.

  A princípio, o valor do padrão passado é interpretado como um texto simples, logo é necessário uma mensagem contendo _exatamente_ o texto definido, seja no começo, meio ou final da frase. Para correspondências mais dinâmicas e robustas, use a sintaxe `<texto_regex>` para criar padrões baseados em [expressões regulares](https://pt.wikipedia.org/wiki/Express%C3%A3o_regular).

  ```
  !pattern set <oi|olá|ola> `oi, tudo bem?` 80
  ```
  
  O padrão acima é uma expressão regular que corresponderá a uma mensagem contendo "oi", "olá" ou "ola" (sem acento), respondendo com "oi, tudo bem?" em 80% das vezes.

  Note que, da mesma maneira dos textos simples, para utilizar frases em expressões regulares é necessário o uso de acentos graves (` `` `):

  ```
  !pattern set `<oi|olá|e aí>` `oi, tudo bem?` 80
  ```

  Ou pode-se utilizar o caractere especial `\s` cujo equivale a um espaço em branco:

  ```
  !pattern set <oi|olá|e\saí> `oi, tudo bem?` 80
  ```

  Se, por algum acaso, precisar criar um padrão de texto simples que comece com `<` e termine com `>`, basta apenas _escapar_ esses delimitadores com uma barra invertida (`\`):

  ```
  !pattern set `\<texto simples\>` resposta
  ```

  Outra maneira de correspondência seria pelo autor da mensagem, ou seja, a resposta seria enviada com base no _usuário_ que a escreveu ao invés do _conteúdo_ da mensagem escrita:

  ```
  !pattern set user:123456789 `Olá, tudo bem?`
  ```
  
  A sintaxe `user:<id>` é usada para identificar o usuário alvo, onde _\<id\>_ seria o `id` do mesmo dentro do Discord (é possível obtê-lo selecionando a opção "Copiar ID" no menu de contexto do membro, tendo o Modo Desenvolvedor ativado). A razão de se usar algo tão _baixo nível_ é para não precisar marcar a pessoa em questão sempre que for adicionar uma nova frase resposta (também ajuda no efeito _surpresa_).
  
#### del

  **__Exemplo__**:

  ```
  !pattern del olá
   ```

  Também pode-se utilizar o `índice` do padrão exibido na [listagem](#patterns):

  ```
  !pattern del 1
  ```

***

### patterns

> **Sintaxe**: `!patterns [page]`

**_Exemplo_**:

```
!patterns
```

Exibe a lista completa de padrões ou em uma página específica, contendo a resposta e chance de correspondência:

```
Página [1/4]
1 - olá = (100%) oi
2 - ei = (50%) eai
3 - olá, tudo bem? = (100%) oi, tudo sim
```

Opcionalmente, forneça um número como argumento para listar uma página específica:

```
!patterns 3

Página [3/4]
7 - olá = (100%) oi
8 - ei = (50%) eai
9 - olá, tudo bem? = (100%) oi, tudo sim
```

O máximo de padrões exibidos por página é `30`, devido ao limite de caracteres por mensagem do Discord. Para mostrar todos de uma vez (divido em diferentes linhas), use `full`:

```
!patterns full

1 - olá = (100%) oi
2 - ei = (50%) eai
3 - olá, tudo bem? = (100%) oi, tudo sim
4 - hey = (100%) opa
5 - opa = (50%) opa meu bom
6 - fala tu = (100%) eai, como tá?
7 - eai! = (100%) opa, eai?
8 - ow = (50%) ow
9 - bora? = (100%) bora
```

***

### delimiter

> **Sintaxe**: `!delimiter [char]`

`[char]` deve ser o caractere para se iniciar comandos _(cuidado para não causar conflitos com demais Bots)_.

**_Exemplo_**:

```
!delimiter $
```

Em seguida use o caractere para executar comandos:

```
$pattern set `bom dia` `bom dia` 
```

***

### figlet

> **Sintaxe**: `!figlet [options] [text...]`

Opções:
`f=<fonte>, font=<fonte>` - (Opcional) Utilize `f=` ou `font=`para especificar a fonte desejada. 

**_Exemplo_**:

```
!figlet f=avatar opa

 ____  ____  ____ 
/  _ \/  __\/  _ \
| / \||  \/|| / \|
| \_/||  __/| |-||
\____/\_/   \_/ \|
```

```
!figlet font=3-d fonte daora


   ****                     **          
  /**/                     /**          
 ******  ******  *******  ******  ***** 
///**/  **////**//**///**///**/  **///**
  /**  /**   /** /**  /**  /**  /*******
  /**  /**   /** /**  /**  /**  /**//// 
  /**  //******  ***  /**  //** //******
  //    //////  ///   //    //   ////// 
      **                                    
     /**                                    
     /**  ******    ******  ******  ******  
  ****** //////**  **////**//**//* //////** 
 **///**  ******* /**   /** /** /   ******* 
/**  /** **////** /**   /** /**    **////** 
//******//********//****** /***   //********
 //////  ////////  //////  ///     //////// 
```

Caso omita a fonte, `standard` será utilizada como padrão. Você pode encontrar exemplos de fontes disponíveis [aqui](http://www.figlet.org/examples.html).