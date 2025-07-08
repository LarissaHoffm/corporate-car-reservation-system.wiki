### ✅ Requisitos Funcionais (RF):

* RF01: O sistema deve permitir ao administrador criar, atualizar e remover usuários.
* RF02: O sistema deve permitir ao administrador atribuir e revogar permissões de aprovador.
* RF03: O sistema deve autenticar os usuários com base em login/senha.
* RF04: O sistema deve permitir que administradores e aprovadores cadastrem novos carros informando placa, modelo, cor e quilometragem.
* RF05: O sistema deve permitir que administradores e aprovadores atualizem os dados dos carros.
* RF06: O sistema deve permitir que administradores e aprovadores removam carros.
* RF07: O sistema deve permitir que administradores e aprovadores cadastrem postos credenciados.
* RF08: O sistema deve permitir que administradores e aprovadores atualizem e removam dos postos cadastrados.
* RF09: O sistema deve permitir que usuários solicitem reservas informando local de saída, chegada, data e horário.
* RF10: O sistema deve permitir que o administrador exclua solicitações de reserva.
* RF11: O sistema deve permitir que aprovadores aprovem ou cancelem reservas pendentes.
* RF12: O sistema deve permitir que usuários façam upload de documentos após o uso do carro (CNH, recibo de posto, foto da quilometragem, outros gastos).
* RF13: O sistema deve permitir que administradores e aprovadores consultem e validem os documentos enviados.
* RF14: O sistema deve permitir que administradores cadastrem, atualizem e removam modelos de checklist.
* RF15: O sistema deve permitir que usuários preencham o checklist ao devolver o carro.
* RF16: O sistema deve permitir que os aprovadores preencham um checklist de validação na devolução do carro.
* RF17: O sistema deve permitir a geração de relatórios filtráveis por: Usuário; Carro; Filial; Período.
* RF18: O sistema deve permitir que usuários visualizem seu histórico pessoal de uso de veículos.
* RF19: O sistema deve permitir ao usuário visualizar os postos cadastrados no caminho entre origem e destino da reserva.

### ⚙️ Requisitos Não-Funcionais (RNF):
* RNF01: O sistema deve ser acessível via navegador web responsivo.
* RNF02: A autenticação dos usuários deve ser realizada de forma segura, utilizando JWT e OAuth2.
* RNF03: O backend deve ser implementado utilizando o framework NestJS.
* RNF04: O frontend deve ser desenvolvido com React.js.
* RNF05: O sistema deve utilizar banco de dados relacional PostgreSQL para persistência de dados.
* RNF06: O sistema deve utilizar Redis como mecanismo de cache.
* RNF07: A aplicação deve seguir arquitetura baseada em micro serviços.
* RNF08: O sistema deve manter logs de auditoria com rastreabilidade de ações por usuário.
* RNF09: A interface do usuário deve ser intuitiva, seguindo boas práticas de UX/UI.
* RNF10: A aplicação deve possuir tempo médio de resposta inferior a 2 segundos para operações comuns.
* RNF11: O sistema deve seguir o padrão arquitetural MVC.
* RNF12: O sistema deve garantir alta disponibilidade.

### 3.1.1 Funcionalidades Futuras
* RF20 (Futuro): Sugestão de rota com API do Google Maps.
* RF21 (Futuro): Vincular multas a usuários com base na reserva ativa.
* RF22 (Futuro): Integração com Active Directory (AD).
* RF23 (Futuro): Integração com Microsoft Teams e Outlook.
