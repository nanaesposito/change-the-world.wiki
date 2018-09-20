Abaixo as funcionalidades iniciais do nosso MVP:


## 1 Premissas
**1.1** Obrigatório que toda a causa tenha foto de capa

**1.2** Uma causa pode ser **classificada** em: ação, história e ONG

**1.3 Tipo de causa** define a quem a causa atende, por exemplo, crianças carentes, idosos, câncer e etc.

**1.4 Forma de ajuda** define como o usuário pode ajudar: financeira, produtos ou serviços

**1.5** Usuário não precisa se logar para acessar as funcionalidades de home, mapa e busca

## 2 Homepage do App
### 2.1 Tags de classificação da causa
**2.1.1** Exibir tags para filtrar a exibição do carrossel e dos cards. As opções são: ação, história e ONG

**2.1.2** Caso o usuário selecione uma (ou mais) deve filtrar o conteúdo da home

### 2.2 Carrossel
**2.2.1** Deve exibir as últimas causas vistas pelo usuário. Caso seja a primeira vez no app, deve exibir as causas mais próximas considerando a geolocalização atual

**2.2.2** Deve também mostrar coisas semelhantes aos itens buscados anteriormente, baseado no tipo de causa, tipo de ajuda, geolocalização (100km) e data próxima

### 2.3 Cards de causas
**2.3.1** Deve exibir uma lista de cards com carregamento on demand, de acordo com a rolagem do usuário

**2.3.2** A exibição deve ser filtrada por geolocalização e data da ação

**2.3.3** Cada card deve conter: uma foto ou duas fotos, nome, headline (limitar caracterers), endereço, telefone, link para site, tipos de causa (tags), tag classificação (ação, história e ONG), 

**2.3.4** Para implantação posterior: _ícone de tipo de ajuda (produtos, serviço e doação), ao clicar no ícone abre a lista de opções_


## 3 Tela de Filtro de Causas
### 3.1 Busca por nome
### 3.2 Busca por localização
**3.2.1** Deve iniciar buscando pela geolocalização atual e um raio de X km (checkbox de seleção)

**3.2.2** Usuário pode inserir outro endereço e mudar o raio de kms
### 3.3 Busca por tipo de Causa
**3.3.1** Pode selecionar vários tipos

**3.3.2** Caso não selecione nenhum, deve considerar todas as opções
### 3.4 Busca por classificação da Causa
**3.4.1** Pode selecionar várias classificações

**3.4.2** Caso não selecione nenhuma, deve considerar todas as opções
### 3.5 Busca por forma de ajuda
**3.5.1** Inserir um acordeom para todos os cadastrados (permite rolagem)

**3.5.2** Pode selecionar várias formas

**3.5.3** Caso não selecione nenhuma, deve considerar todas as opções

**3.5.4** Para implementação posterior: _Caso não tenha resultado, exibir mensagem que não encontrou e sugerir outros resultados aumentando distância e adicionando todos os serviços. Também seria legal a associação de tipos de causas que costumam atrair o mesmo público_

**3.5.5** O filtro deve ser aplicado quando o usuário seleciona a opção voltar