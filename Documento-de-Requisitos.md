## Documento de Requisistos

Documento de Requisitos

### 1 Introdução

 - **Este documento propõe a especificação dos requisitos do sistema Espaço Vivenciar, um sistema para realizar agendamentos de consultas médicas, que será aplicado na clínica Espaço Vivenciar.**

### 1.1 Escopo do produto
 - **O sistema tem como objetivo auxiliar o gerenciamento de agendamento de consultas médicas, permitindo uma flexibilidade para o uso de pacientes e administradores.**

### 1.2 Visão geral do documento
 - **Este documento apresenta uma visão geral do sistema, descrevendo suas funcionalidades e delimitações de requisitos, seja pelo contexto no qual será aplicado ou por questões de segurança.**

### 2 Descrição Geral
 - **O sistema proposto tem como principal função facilitar o gerenciamento de agendamentos de consultas. Oferece aos pacientes a comodidade de realizar agendamentos online, enquanto os administradores mantêm controle total sobre a gestão dos agendamentos da clínica. Essa abordagem visa otimizar o processo de marcação de consultas, promovendo eficiência tanto para os pacientes quanto para a equipe administrativa da clínica.**

### 2.1 Restrições Gerais
 - **Para utilizar o sistema, é necessário que cada paciente realize o seu cadastro. Os administradores têm a capacidade de gerenciar os profissionais da clínica, incluindo o cadastro de suas agendas, o controle dos serviços disponibilizados por cada profissional, bem como a administração de pacientes e agendamentos no sistema. Essa estrutura garante um controle eficiente sobre as operações clínicas, proporcionando uma gestão integrada e facilitada para ambos os pacientes e administradores.**


### 3 Requisitos
Requisitos Funcionais

### RF001
_**Paciente pode realizar seu cadastro no sistema**_
* Detalhes: 
Dados do(a) Paciente: Nome completo, data de nascimento, gênero, e-mail, telefone e CPF.
* **Importância:**
Obrigatório
***


### RF002
**_Paciente pode fazer alterações de dados pessoais no seu perfil._**
* **Detalhes:**
  * Dados do(a) Paciente: Data de Nascimento, gênero, e-mail, contato, CPF
  * Dados opcionais: Endereço, foto de perfil
* **Importância:**
  * Obrigatório
***

### RF003
**_Paciente pode solicitar um agendamento_**
* **Detalhes:**
  * Ao escolher o profissional que ele deseja consultar-se, será apresentado os serviços oferecidos(motivo da consulta), as datas e horários disponíveis para realizar uma solicitação.
* **Restrições:**
  * O agendamento é realizado apenas quando a solicitação é aprovada pelo Administrador.
* **Importância:**
  * Obrigatório
***

### RF004
**_Paciente mantém agendamentos_**
* **Detalhes:**
  * Listar os agendamentos efetuados e seus detalhes(data e horário), cancelar agendamento ou realizar reagendamento e entrar em contato com o profissional.
* **Restrições:**
  * O paciente só poderá solicitar um reagendamento caso exista uma agenda/horário disponível no sistema.
* **Importância:**
  * Obrigatório
***

### RF005
**_Administrador mantém agenda de atendimentos de cada profissional_**
* **Detalhes:**
  * Aplicar a agenda completa de cada profissional com a data e os horários de atendimento, excluir ou editar.
* **Importância:**
  * Obrigatório
***

### RF006
**_Administrador mantém agendamentos de cada profissional_**
* **Detalhes:**
  * Criar agendamento para um paciente, cancelar ou reagendar existentes e entrar em contato com o paciente.
* **Restrições:**
  * O administrador só poderá realizar um reagendamento para um paciente caso exista uma agenda/horário disponível no sistema.
* **Importância:**
  * Obrigatório
***

### RF007
**_Administrador mantém profissionais_**
* **Detalhes:**
  * Criar novo profissional, remover ou editar os já existentes
* **Importância:**
  * Obrigatório
***

### RF008
**_Administrador mantém os serviços dos profissionais no sistema._**
* **Detalhes:**
  * Criar uma listagem de serviços disponibilizados para cada profissional juntamente com o tempo de duração de cada serviço, excluir ou editar.
* **Importância:**
  * Obrigatório
***

### RF009
**_Administrador confirma ou recusa solicitações de agendamentos_**
* **Detalhes:**
  * Administrador visualiza solicitações de agendamentos e pode aceitar ou recusar o pedido.
* **Restrições:**
  * O agendamento dos pacientes só será atribuído ao sistema quando o administrador confirmar a solicitação.
* **Importância:**
  * Obrigatório
***

### RF010
**_Administrador e Paciente terão acesso ao sistema através de login._**
* **Detalhes:**
  * O acesso do sistema será através de login(e-mail e senha).
* **Importância:**
  * Obrigatório
***

### RF011
**_Administrador mantém pacientes no sistema_**
* **Detalhes:**
  * Criar novos pacientes, editar ou remover existentes.
* **Importância:**
  * Obrigatório
***