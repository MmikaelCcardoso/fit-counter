# FITCOUNTER

FITCOUNTER é um aplicativo e site de academia que utiliza inteligência artificial para ajudar os usuários a criar planos de treino personalizados com base em suas informações, como peso, altura e objetivos de fitness. Além disso, o FITCOUNTER oferece um plano de assinatura que inclui dicas de alimentação para maximizar os resultados dos treinos.

## Estrutura do Projeto

O projeto é dividido em várias partes, cada uma responsável por uma funcionalidade específica:

- **apps/web**: Contém o aplicativo web, incluindo páginas, componentes, hooks, serviços e estilos.
- **apps/mobile**: Contém o aplicativo móvel, com telas, componentes, navegação e estilos.
- **services/api**: Implementa a API que gerencia a lógica de negócios e interações com o banco de dados.
- **services/ai**: Integra a inteligência artificial que gera planos de treino personalizados.
- **packages/ui**: Contém componentes reutilizáveis e definições de tema para o projeto.
- **packages/types**: Define tipos que podem ser utilizados em todo o projeto.
- **infra**: Contém configurações para Docker e orquestração de serviços.

## Tecnologias Utilizadas

- **Frontend**: React (para web e mobile), TypeScript
- **Backend**: Node.js, Express
- **Banco de Dados**: MongoDB (ou outro de sua escolha)
- **Inteligência Artificial**: Modelos de IA para geração de planos de treino
- **Docker**: Para containerização do aplicativo

## Instalação

Para instalar o projeto, siga os passos abaixo:

1. Clone o repositório:
   ```
   git clone <URL_DO_REPOSITORIO>
   cd fitcounter
   ```

2. Instale as dependências:
   ```
   pnpm install
   ```

3. Configure as variáveis de ambiente:
   - Copie o arquivo `.env.example` para `.env` em `services/api` e `services/ai` e preencha as informações necessárias.

4. Inicie os serviços:
   ```
   docker-compose up
   ```

## Uso

Após a instalação e inicialização dos serviços, você pode acessar o aplicativo web em `http://localhost:3000` e o aplicativo móvel em um emulador ou dispositivo físico.

## Contribuição

Contribuições são bem-vindas! Sinta-se à vontade para abrir issues ou pull requests.

## Licença

Este projeto está licenciado sob a MIT License. Veja o arquivo LICENSE para mais detalhes.