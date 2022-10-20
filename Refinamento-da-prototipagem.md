## Refinamento do Protótipo - Grupo 7

### Casos de uso: 

Funcionalidade1 – Pesquisar os jogos; 

Funcionalidade2 – Ordenar os jogos na pesquisa; 

Funcionalidade3 – Filtrar os jogos na pesquisa; 

Funcionalidade3 –Manter reviews; 

Funcionalidade4 – Manter listas de jogos; 

Funcionalidade5 – Adicionar amigos; 

Funcionalidade6 - Consultar amigos; 

Funcionalidade7 - Alterar descrição do perfil; 

Funcionalidade8 – Alterar foto do perfil. 

### Entidades de domínio: 

Pessoas 

Jogo 

Avaliações 

 

### Respectivos responsáveis por entidade de domínio:  

Lucas – Avaliações 

Vinicius – Jogos 

Raul – Pessoas 

### Priorização dos casos de uso 

<html>
<body>
<!--StartFragment-->

Caso de Uso | Prioridade
-- | --
Manter lista de jogos | 1
Manter Review | 2
Manter amigos | 3
Pesquisar os jogos | 4
Ordenar e filtrar os jogos na pesquisa | 5
Consultar perfil | 6
Cadastrar Usuário | 7
Alterar descrição do perfil | 8
Alterar foto do perfil | 9

<!--EndFragment-->
</body>
</html>

###  Funcionalidade x Entidade de domínio 

<html>
<body>
<!--StartFragment-->

↓ Funcionalidades / Entidades → | Pessoa | Jogos | Avaliações
-- | -- | -- | --
Pesquisar os jogos |   | R |  
Ordenar e filtrar os jogos na pesquisa |   | R |  
Manter Review |   | R | CRUD
Manter lista de jogos |   | CRUD |  
Cadastrar Usuário | C |   |  
Manter lista de amigos | CRUD |   |  
Consultar perfil | R |   |  
Alterar descrição do perfil | UD |   |  
Alterar foto do perfil | UD |   |  

<!--EndFragment-->
</body>
</html>

### Funcionalidade x Perfil 

<html>
<body>
<!--StartFragment-->

↓ Funcionalidades / Perfil → | Droppr User
-- | --
Pesquisar os jogos | x
Ordenar e filtrar os jogos na pesquisa | x
Manter Review | x
Manter lista de jogos | x
Cadastrar Usuário | x
Manter lista de amigos | x
Consultar perfil | x
Alterar descrição do perfil | x
Alterar foto do perfil | x

<!--EndFragment-->
</body>
</html>

