# PROMPT PARA LOVABLE — PROJETO miauFOOD

## 1. Visão geral do projeto

Desenvolva uma aplicação web responsiva chamada **miauFOOD**, uma plataforma de assinatura de alimentação para pets.

O objetivo do miauFOOD é simplificar a compra de ração para cães e gatos por meio de planos personalizados, entregas programadas e atendimento humanizado via WhatsApp.

A plataforma deverá conectar tutores de pets a uma solução de abastecimento recorrente de ração, oferecendo praticidade, previsibilidade e conveniência.

**Importante:** inicialmente, a operação comercial será parcialmente manual. Os clientes preencherão um formulário de interesse, receberemos uma notificação por e-mail e a equipe comercial entrará em contato pelo WhatsApp para apresentar uma proposta personalizada.

A arquitetura deverá permitir a automatização futura de pagamentos, assinaturas, gestão de clientes e entregas.

---

## 2. Identidade visual e experiência do usuário (UI/UX)

Desenvolva uma interface moderna, amigável, sofisticada e acolhedora.

O conceito visual deve transmitir:
- Carinho e cuidado com os animais.
- Praticidade para os tutores.
- Confiança e transparência.
- Modernidade e tecnologia.
- Leveza e simplicidade.

### Paleta de cores

Utilize as seguintes cores como identidade visual:

- **Salmão:** cor de destaque para ações e elementos importantes.
- **Rosa-bebê:** fundos e elementos de apoio.
- **Amarelo-claro:** destaques, informações e indicadores.
- **Verde-água:** elementos de confirmação, sucesso e tranquilidade.
- **Branco e tons neutros:** equilíbrio e legibilidade.

Evite uma aparência excessivamente infantil. A proposta deve ser elegante, contemporânea e profissional.

Utilize:
- Cantos arredondados.
- Ícones minimalistas.
- Ilustrações delicadas de cães e gatos.
- Cards com sombras suaves.
- Tipografia moderna e legível.
- Microinterações discretas.
- Layout responsivo para computadores, tablets e celulares.

---

## 3. Área pública — experiência do cliente

### 3.1. Página inicial

Criar uma landing page que explique de maneira simples como funciona a assinatura miauFOOD.

A página deverá apresentar:

**Seção principal (Hero):**
- Nome e identidade visual miauFOOD.
- Frase de impacto: "A alimentação do seu pet, sempre em dia."
- Texto explicativo sobre a conveniência da assinatura.
- Botão principal: "Montar plano do meu pet".

**Seção: Como funciona?**

Apresentar quatro etapas:

1. Conte para nós sobre seu pet.
2. Conheça sua proposta personalizada.
3. Escolha seu plano e forma de pagamento.
4. Receba a ração programadamente em sua casa.

**Seção: Benefícios**
- Nunca mais fique sem ração.
- Planejamento das compras.
- Entregas programadas.
- Atendimento personalizado.
- Planos adequados à necessidade do seu pet.

**Seção: Chamada para ação**

Reforçar o botão "Montar plano do meu pet".

Adicionar também um botão flutuante de WhatsApp para contato direto.

### 3.2. Formulário de cadastro do pet

Ao clicar em "Montar plano do meu pet", abrir uma página ou formulário organizado em etapas.

O formulário deverá coletar as seguintes informações:

**Dados do tutor:**
- Nome completo.
- Bairro.
- Telefone/WhatsApp.

**Dados do pet:**
- Tipo de pet (Cachorro ou Gato).
- Peso (kg).
- Idade.
- Marca atual da ração.

**Hábitos de consumo:**
- Frequência de compra:
  - Semanal.
  - Quinzenal.
  - Mensal.
  - A cada 45 dias.
  - A cada 60 dias.
- Gasto mensal aproximado com ração.

**Finalização:**
- Campo para observações adicionais (opcional).
- Consentimento para tratamento dos dados pessoais, conforme a LGPD.
- Botão "Enviar solicitação".

Após o envio:
- Salvar todas as informações no banco de dados.
- Registrar data e horário da solicitação.
- Gerar um identificador único para o cadastro.
- Exibir uma mensagem de sucesso.
- Informar que a equipe miauFOOD entrará em contato pelo WhatsApp.

Mensagem sugerida:

"Recebemos as informações do seu pet! Nossa equipe vai preparar uma proposta especial para você. Em breve entraremos em contato pelo WhatsApp."

---

## 4. Atendimento comercial e WhatsApp

O processo inicial de vendas será humanizado e manual.

Fluxo esperado:

1. O tutor preenche o formulário.
2. O sistema armazena os dados.
3. O administrador recebe um alerta por e-mail sobre o novo interessado.
4. O administrador acessa o dashboard.
5. Analisa as informações do tutor e do pet.
6. Entra em contato pelo WhatsApp.
7. Elabora uma proposta personalizada.
8. Registra a proposta no sistema.

Criar um botão de WhatsApp no cadastro de cada cliente.

Ao clicar, abrir uma conversa com o número informado, utilizando uma mensagem inicial pré-preenchida.

Exemplo:

"Olá, [nome do tutor]! Aqui é da equipe miauFOOD. Recebemos seu cadastro e gostaríamos de conversar sobre a melhor opção de alimentação para o [tipo de pet]!"

Não enviar mensagens automaticamente sem autorização.

---

## 5. Painel administrativo (Dashboard)

Criar uma área administrativa protegida por autenticação.

O acesso deverá ser realizado por login e senha.

### 5.1. Dashboard principal

O dashboard deverá apresentar indicadores de desempenho (KPIs):

- Total de clientes cadastrados.
- Total de clientes ativos.
- Novos interessados.
- Propostas pendentes.
- Assinaturas ativas.
- Entregas programadas.
- Clientes com entregas próximas.
- Receita mensal recorrente (MRR).

Os indicadores deverão ser alimentados pelos dados reais do banco de dados, sem utilizar números fictícios.

### 5.2. Gestão de clientes

Criar uma tabela com:

- Nome do tutor.
- Bairro.
- WhatsApp.
- Tipo de pet.
- Peso.
- Idade.
- Marca atual de ração.
- Frequência de compra.
- Gasto mensal aproximado.
- Data do cadastro.
- Status do cliente.

Permitir:
- Pesquisar clientes.
- Filtrar por status.
- Filtrar por bairro.
- Visualizar detalhes.
- Editar informações.
- Excluir registros, respeitando as regras de segurança e integridade dos dados.
- Abrir conversa no WhatsApp.

### 5.3. Cadastro manual de clientes

Esta funcionalidade é fundamental para a operação inicial.

Criar um botão chamado "Adicionar cliente".

O administrador deverá conseguir cadastrar manualmente clientes que já fecharam uma assinatura fora da plataforma.

O cadastro deverá permitir informar:
- Dados do tutor.
- Dados do pet.
- Plano contratado.
- Valor mensal.
- Frequência de entrega.
- Data da próxima entrega.
- Forma de pagamento.
- Status da assinatura.

Esses clientes deverão aparecer normalmente no dashboard e nos relatórios.

### 5.4. Gestão de propostas

Criar uma área específica para controlar as propostas comerciais.

Status possíveis:

- Novo interessado.
- Em atendimento.
- Proposta enviada.
- Aguardando aprovação.
- Convertido em cliente.
- Não convertido.

Permitir registrar:
- Produto ou ração proposta.
- Marca.
- Quantidade.
- Valor.
- Frequência de entrega.
- Observações comerciais.

O administrador deverá conseguir transformar uma proposta aprovada em cliente ativo.

---

## 6. Gestão de assinaturas e pagamentos

Criar uma área para administrar os planos contratados.

Cada assinatura deverá possuir:

- Cliente vinculado.
- Pet vinculado.
- Produto contratado.
- Quantidade de ração.
- Valor recorrente.
- Periodicidade.
- Data de início.
- Próxima cobrança.
- Status.

Status possíveis:
- Ativa.
- Pendente.
- Em atraso.
- Suspensa.
- Cancelada.

### Pagamento recorrente

Preparar a arquitetura para integração com um gateway de pagamento recorrente.

A integração deverá permitir futuramente:
- Cadastro de cartão.
- Cobrança automática.
- Controle de pagamentos.
- Identificação de pagamentos aprovados e recusados.
- Histórico financeiro.
- Cancelamento e suspensão de assinaturas.

Não simular pagamentos reais nem apresentar transações fictícias como concluídas.

A estrutura deverá permitir que inicialmente o administrador registre manualmente a forma de pagamento e o status financeiro.

Deixar a integração com o gateway preparada para implementação e configuração posterior.

---

## 7. Gestão de entregas

Criar uma área administrativa para controlar as entregas programadas.

Informações necessárias:

- Cliente.
- Endereço ou bairro.
- Pet.
- Produto.
- Quantidade.
- Data prevista de entrega.
- Frequência.
- Status da entrega.

Status:
- Agendada.
- Em preparação.
- Em rota.
- Entregue.
- Reprogramada.
- Cancelada.

Permitir cadastrar, editar e reprogramar entregas manualmente.

Criar uma visualização em calendário para facilitar o planejamento logístico.

---

## 8. Lembretes automáticos

Criar uma funcionalidade de lembretes antes da próxima entrega.

O sistema deverá permitir configurar antecedência de:
- 3 dias.
- 5 dias.
- 7 dias.

O administrador deverá poder visualizar os clientes que receberão lembretes.

Preparar integração com WhatsApp para envio de notificações, respeitando as exigências de consentimento e os modelos de mensagem aprovados pela plataforma.

Também deverá existir um histórico dos lembretes enviados.

---

## 9. Configurações administrativas

Adicionar um ícone de engrenagem no canto superior direito do painel administrativo.

Ao clicar, abrir uma área de configurações com:

- Dados da empresa.
- Usuários e permissões.
- Configuração de notificações por e-mail.
- Integração com WhatsApp.
- Configuração de pagamentos.
- Configuração de entregas.
- Antecedência dos lembretes.
- Preferências gerais da plataforma.

Permitir que o administrador configure o e-mail que receberá as notificações de novos cadastros.

---

## 10. Banco de dados e infraestrutura

Utilizar preferencialmente o Supabase como infraestrutura de backend, integrado ao Lovable.

Estruturar o banco de dados para contemplar:

- Usuários administrativos.
- Tutores.
- Pets.
- Solicitações de planos.
- Propostas comerciais.
- Produtos.
- Assinaturas.
- Pagamentos.
- Entregas.
- Notificações.
- Configurações.

Criar relacionamentos adequados entre as tabelas.

Implementar:
- Autenticação segura.
- Controle de acesso por perfil.
- Row Level Security (RLS).
- Validação dos formulários.
- Proteção de dados pessoais.
- Registro de datas de criação e atualização.
- Tratamento de erros.
- Estrutura preparada para crescimento da operação.

Não expor chaves secretas no frontend.

---

## 11. Notificações por e-mail

Quando um novo tutor preencher o formulário, enviar uma notificação para o e-mail administrativo configurado.

O e-mail deverá conter:

**Assunto:** Novo interessado miauFOOD!

**Conteúdo:**
- Nome do tutor.
- Bairro.
- WhatsApp.
- Tipo de pet.
- Peso.
- Idade.
- Marca atual da ração.
- Frequência de compra.
- Gasto mensal aproximado.
- Data e horário do cadastro.

Incluir um link para acessar o cadastro no painel administrativo.

Utilizar integração segura de envio de e-mails, sem expor credenciais.

---

## 12. Navegação do painel administrativo

Criar um menu lateral com os seguintes itens:

1. Dashboard.
2. Clientes.
3. Novos interessados.
4. Propostas comerciais.
5. Assinaturas.
6. Pagamentos.
7. Entregas.
8. Notificações.
9. Relatórios.
10. Configurações.

O menu deverá ser intuitivo, organizado e adaptável a dispositivos móveis.

---

## 13. Relatórios e indicadores

Criar uma área de relatórios com:

- Evolução de clientes cadastrados.
- Crescimento de assinaturas.
- Receita recorrente mensal.
- Taxa de conversão de interessados em clientes.
- Clientes por bairro.
- Produtos mais vendidos.
- Entregas por período.
- Assinaturas canceladas.

Adicionar filtros por período e permitir exportação dos dados para Excel ou CSV.

---

## 14. Regras importantes de desenvolvimento

1. Desenvolver primeiro uma aplicação funcional, não apenas um protótipo visual.
2. Utilizar banco de dados real.
3. Garantir que formulários salvem informações corretamente.
4. Garantir que o dashboard apresente informações reais.
5. Garantir que o cadastro manual de clientes funcione.
6. Implementar autenticação para a área administrativa.
7. Implementar notificações por e-mail.
8. Preparar integrações para WhatsApp e pagamentos recorrentes.
9. Não criar funcionalidades falsas ou botões sem ação.
10. Priorizar segurança, escalabilidade e facilidade de manutenção.
11. Garantir responsividade em computadores e smartphones.
12. Não preencher o sistema com clientes ou transações fictícias.

Antes de implementar integrações externas, identificar quais credenciais e configurações serão necessárias.

---

## 15. Estratégia de desenvolvimento

Organizar o desenvolvimento em etapas:

**FASE 1 — MVP (primeira versão)**

- Landing page.
- Explicação da assinatura.
- Formulário de cadastro do pet.
- Armazenamento no Supabase.
- Notificação por e-mail.
- Dashboard administrativo.
- Cadastro manual de clientes.
- Gestão de interessados.
- Atendimento via WhatsApp.
- Cadastro manual de propostas e assinaturas.

**FASE 2 — Operação automatizada**

- Integração com gateway de pagamento.
- Cobrança recorrente.
- Gestão automatizada de assinaturas.
- Controle de entregas.
- Lembretes automáticos.
- Integração com WhatsApp Business.

**FASE 3 — Inteligência e crescimento**

- Relatórios avançados.
- Indicadores de desempenho.
- Automação de processos comerciais.
- Análise de comportamento de compra.
- Gestão de recorrência e retenção de clientes.

---

## 16. Orientação final ao Lovable

Construa o miauFOOD como uma plataforma comercial completa, com duas experiências bem definidas:

**Experiência do tutor:** simples, agradável, intuitiva e focada em converter visitantes em interessados.

**Experiência administrativa:** robusta, organizada e orientada à gestão da operação, dos clientes, das propostas, das assinaturas e das entregas.

A prioridade é permitir que o miauFOOD comece a operar comercialmente mesmo com processos manuais, sem precisar reconstruir a aplicação quando as automações forem implementadas.

O resultado deverá transmitir a sensação de uma empresa moderna, confiável e especializada em facilitar a alimentação dos pets.

**Nome da solução: miauFOOD.**

**Slogan sugerido: "Seu pet bem alimentado. Sua rotina mais leve."**
