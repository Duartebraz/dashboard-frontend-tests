🧪 Testes Automatizados
Para garantir a qualidade e a estabilidade do front-end, especialmente da interface dashboard que é o núcleo visual do produto, o projeto conta com uma robusta suíte de testes automatizados.

Estratégia de Testes:
Nossa estratégia foi construir uma base sólida com testes unitários, garantindo o isolamento completo de cada componente. Utilizamos "mocking" estratégico para simular as respostas da API e outras dependências externas, permitindo testar a lógica de renderização de componentes e gerenciamento de estado de forma confiável e rápida.

Como Executar os Testes:
Para rodar a suíte de testes do front-end, execute o seguinte comando:

npm test

Cobertura e Resultados Atuais:

Testes Abrangentes: O dashboard possui uma suíte com testes automatizados cobrindo componentes críticos, todos executados com sucesso, organizados em 5 grandes grupos de validação.

Alta Cobertura de Código: Nossos testes validam aproximadamente 85% de todo o código-fonte testado, garantindo que a maior parte das funcionalidades foi verificada.

Validação Completa das Funções: 100% das funções utilitárias e 95% dos componentes principais foram testados, incluindo Button, Dashboard Context, useToast Hook e Dashboard Page.

Confiabilidade da Interface: A cobertura inclui testes de renderização, estados de loading, tratamento de erros e interações do usuário, garantindo uma experiência consistente e confiável.

## 🚀 Como Executar os Testes

1. Clone o repositório e acesse a pasta do projeto:
   ```bash
   git clone https://github.com/Duartebraz/testes.git
   cd testes
   
2. Instale as dependências:

Bash
npm install

3.Execute a suíte de testes:

Bash
npm test

📊 Cobertura e Resultados Atuais
A suíte está organizada em 5 grandes grupos de validação, cobrindo os fluxos e elementos mais críticos do dashboard:

Cobertura Geral: ~85% do código-fonte validado com sucesso.

Funções Utilitárias: 100% de cobertura.

Componentes e Hooks Principais (95% de cobertura):

Dashboard Page (fluxos principais, estados de loading e erro)

Dashboard Context (gerenciamento de estado global)

useToast Hook (disparo e controle de notificações)

Button (variações, estados e eventos de clique)
