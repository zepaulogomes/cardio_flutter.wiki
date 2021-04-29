# Diagrama de Casos de Uso
![Casos de uso](https://github.com/GCAS-UFF/CARD.IO/blob/develop/Dados%20Uml/UseCase.png)

# Descrição expandida

## UC01 - Registrar-se
**Atores:** profissional de saúde;

**Descrição:** profissional de saúde realiza seu cadastro no aplicativo;

**Pré-condições:** ter acesso à internet;

**Pós-condições:** o profissional estará cadastrado no aplicativo;

**Gatilho:** não há;

**Fluxo principal:**
 1. O sistema solicita dados do profissional de saúde (nome completo, CPF, registro regional no conselho da profissão, especialidade, e-mail e senha);
 2. O(A) profissional de saúde insere os dados solicitados;
 3. O(A) profissional de saúde confirma o cadastro no aplicativo;
 4. O sistema cria um(a) novo(a) profissional de saúde com os dados inseridos;

**Fluxos alternativos:** não há;

**Exceções:**
1. Profissional já cadastrado
   1. Sistema informa que já há um usuário cadastrado com os dados informados


## UC02 - Registrar paciente
**Atores:** profissional de saúde;

**Descrição:** profissional de saúde realiza o cadastro de um(a) paciente;

**Pré-condições:** ter acesso à internet, ser um profissional de saúde cadastrado e estar logado no sistema;

**Pós-condições:** o paciente será cadastrado no sistema;

**Gatilho:** não há;

**Fluxo principal:**
1. O sistema solicita dados do(a) paciente (nome completo, CPF, endereço, data de nascimento e e-mail);
2. O(A) profissional de saúde insere os dados solicitados;
3. O(A) profissional de saúde confirma o cadastro do(a) paciente no sistema;
4. O sistema cria um(a) novo(a) paciente com os dados inseridos;

**Fluxos alternativos:** não há;

**Exceções:**
1. Profissional já cadastrado
   1. Sistema informa que já há um usuário cadastrado com os dados informados


## UC03 - Fazer _login_
**Atores:** profissional de saúde ou paciente;

**Descrição:** profissional de saúde ou paciente realiza login no sistema;

**Pré-condições:** ter acesso a internet;

**Pós-condições:** o paciente ou profissional de saúde estará na área logada do sistema;

**Gatilho:** não há;

**Fluxo principal:**
1. O sistema solicita credencias de acesso (e-mail e senha);
2. O(A) profissional de saúde ou paciente informa os dados solicitados;
3. O(A) profissional de saúde ou paciente clica no botão "Login";
4. O sistema verifica as credências de acesso;
5. O sistema autoriza acesso;
6. O sistema encaminha o(a) profissional de saúde ou paciente para página principal;

**Fluxos alternativos:** não há;

**Exceções:**
1. Credencias de acesso erradas
   1. O sistema informa que e-mail ou senha estão incorretos;

## UC04 - Fazer _logout_
**Atores:** profissional de saúde ou paciente;

**Descrição:** usuário logado realiza _lougout_ do aplicativo;

**Pré-condições:** estar logado no aplicativo;

**Pós-condições:** o usuário não estará mais logado no sistema e os dados serão apagados do dispositivo;

**Gatilho:** não há;

**Fluxo principal:** 
1. Usuário clica no menu superior;
2. Usuário clica no botão "sair";

**Fluxos alternativos:** não há;

**Exceções:** não há;


## UC05 - Recomendar frequência de aferição dos dados biométricos
**Atores:** profissional de saúde;

**Descrição:** profissional de saúde recomenda a frequência em que paciente informará ao sistema seus dados biométricos (peso, batimentos cardíaco, pressão arterial, inchaço e fadiga);

**Pré-condições:** profissional de saúde estar logado no sistema e ter o paciente cadastrado;

**Pós-condições:** a nova recomendação estará cadastrada no sistema;

**Gatilho:** não há;

**Fluxo principal:**
1. O(A) profissional seleciona o paciente presente na lista;
2. O(A) profissional seleciona "como estou hoje" no menu do paciente;
3. O(A) profissional seleciona "adicionar recomendação";
4. O sistema pede os dados da recomendação (frequência em que o paciente deve inserir seus dados biométricos e  data inicial e final da recomendação);
5. O(A) profissional informa os dados solicitados;
6. O(A) profissional de saúde confirma o cadastro da recomendação;
7. O sistema cadastra a recomendação;

**Fluxos alternativos:**
1. O(A) profissional de saúde cancela o cadastro de recomendação a qualquer momento
   1. O(A) profissional de saúde clica em "cancelar" para canelar a recomendação;

**Exceções:**
1. O(A) profissional de saúde não preencheu, pelo menos, um campo
   1. O sistema solicita preenchimento de todos os campos;


## UC06 - Agendar consulta
**Atores:** profissional de saúde;

**Descrição:** profissional de saúde agenda uma consulta para o paciente;

**Pré-condições:** profissional de saúde estar logado no sistema e ter o paciente cadastrado;

**Pós-condições:** a nova recomendação estará cadastrada no sistema;

**Gatilho:** não há;

**Fluxo principal:**
1. O(A) profissional seleciona o paciente presente na lista;
2. O(A) profissional seleciona "consultas" no menu do paciente;
3. O(A) profissional seleciona "adicionar recomendação";
4. O sistema pede os dados da recomendação (data da consulta, hora da consulta, endereço da clínica/consultório e especialidade do profissional);
5. O(A) profissional informa os dados solicitados;
6. O(A) profissional de saúde confirma o cadastro da recomendação;
7. O sistema cadastra a recomendação;

**Fluxos alternativos:**
1. O(A) profissional de saúde cancela o cadastro de recomendação a qualquer momento
   1. O(A) profissional de saúde clica em "cancelar" para canelar a recomendação;

**Exceções:**
1. O(A) profissional de saúde não preencheu, pelo menos, um campo
   1. O sistema solicita preenchimento de todos os campos;


## UC07 - Recomendar atividade física
**Atores:** profissional de saúde;

**Descrição:** profissional de saúde recomenda uma atividade física ao paciente;

**Pré-condições:** profissional de saúde estar logado no sistema e ter o paciente cadastrado;

**Pós-condições:** a nova recomendação estará cadastrada no sistema;

**Gatilho:** não há;

**Fluxo principal:**
1. O(A) profissional seleciona o paciente presente na lista;
2. O(A) profissional seleciona "exercícios" no menu do paciente;
3. O(A) profissional seleciona "adicionar recomendação";
4. O sistema pede os dados da recomendação (nome da atividade física, frequência diária, intensidade, duração e data inicial e final da recomendação);
5. O(A) profissional informa os dados solicitados;
6. O(A) profissional de saúde confirma o cadastro da recomendação;
7. O sistema cadastra a recomendação;

**Fluxos alternativos:**
1. O(A) profissional de saúde cancela o cadastro de recomendação a qualquer momento
   1. O(A) profissional de saúde clica em "cancelar" para canelar a recomendação;

**Exceções:**
1. O(A) profissional de saúde não preencheu, pelo menos, um campo
   1. O sistema solicita preenchimento de todos os campos;


## UC08 - Recomendar volume máximo de ingestão de líquido
**Atores:** profissional de saúde;

**Descrição:** profissional de saúde prescreve um limite de ingestão diária de líquidos ao paciente;

**Pré-condições:** profissional de saúde estar logado no sistema e ter o paciente cadastrado;

**Pós-condições:** a nova recomendação estará cadastrada no sistema;

**Gatilho:** não há;

**Fluxo principal:**
1. O(A) profissional seleciona o paciente presente na lista;
2. O(A) profissional seleciona "líquidos ingeridos" no menu do paciente;
3. O(A) profissional seleciona "adicionar recomendação";
4. O sistema pede os dados da recomendação (quantidade máxima de mililitros ingeridos diariamente e data inicial e final da recomendação);
5. O(A) profissional informa os dados solicitados;
6. O(A) profissional de saúde confirma o cadastro da recomendação;
7. O sistema cadastra a recomendação;

**Fluxos alternativos:**
1. O(A) profissional de saúde cancela o cadastro de recomendação a qualquer momento
   1. O(A) profissional de saúde clica em "cancelar" para canelar a recomendação;

**Exceções:**
1. O(A) profissional de saúde não preencheu, pelo menos, um campo
   1. O sistema solicita preenchimento de todos os campos;


## UC09 - Recomendar tratamento farmacológico
**Atores:** profissional de saúde;

**Descrição:** profissional de saúde recomenda um tratamento farmacológico ao paciente;

**Pré-condições:** profissional de saúde estar logado no sistema e ter o paciente cadastrado;

**Pós-condições:** a nova recomendação estará cadastrada no sistema;

**Gatilho:** não há;

**Fluxo principal:**
1. O(A) profissional seleciona o paciente presente na lista;
2. O(A) profissional seleciona "medicações" no menu do paciente;
3. O(A) profissional seleciona "adicionar recomendação";
4. O sistema pede os dados da recomendação (nome, dosagem e quantidade do medicamento, frequência diária de consumo, hora inicial do tratamento, observações e data inicial e final da recomendação);
5. O(A) profissional informa os dados solicitados;
6. O(A) profissional de saúde confirma o cadastro da recomendação;
7. O sistema cadastra a recomendação;

**Fluxos alternativos:**
1. O(A) profissional de saúde cancela o cadastro de recomendação a qualquer momento
   1. O(A) profissional de saúde clica em "cancelar" para canelar a recomendação;

**Exceções:**
1. O(A) profissional de saúde não preencheu, pelo menos, um campo
   1. O sistema solicita preenchimento de todos os campos;


## UC10 - Informar dados biométricos 
**Atores:** paciente;

**Descrição:** paciente informa seus dados biométricos;

**Pré-condições:** paciente estar logado no sistema;

**Pós-condições:** dados estarão cadastrados no sistema;

**Gatilho:** intenção de registrar atividade ou notificação do aplicativo;

**Fluxo principal:**
1. O(A) paciente seleciona "como estou hoje" no menu;
4. O sistema pede os dados da recomendação (peso atual, batimentos cardíacos, pressão arterial, estado do inchaço e fadiga);
5. O(A) paciente informa os dados solicitados;
6. O(A) paciente confirma o cadastro das informações;
7. O sistema salva as informações;

**Fluxos alternativos:**
1. O(A) paciente cancela o cadastro das informações a qualquer momento
   1. O(A) paciente volta a tela anterior;

**Exceções:**
1. O(A) paciente não preencheu, pelo menos, um campo
   1. O sistema solicita preenchimento de todos os campos;


## UC11 - Informar comparecimento na consulta
**Atores:** paciente;

**Descrição:** paciente informa se compareceu a consulta;

**Pré-condições:** paciente estar logado no sistema, ter uma consulta marcada e data da consulta ainda não ter passado;

**Pós-condições:** dados estarão cadastrados no sistema e comparecimento não pode ser alterado;

**Gatilho:** intenção de registrar atividade ou notificação do aplicativo;

**Fluxo principal:**
1. O(A) paciente seleciona "consultas" no menu;
4. O sistema mostra uma lista de datas com consultas marcadas;
5. O(A) paciente seleciona uma data;
6. O sistema mostra uma lista de consultas marcadas na data selecionada;
7. O paciente seleciona uma consulta clicando no botão de "+";
8. O sistema mostra um _pop-up_ com os dados da consulta selecionada;
9. O(A) paciente informa ter comparecido a consulta;
10. O paciente confirma o cadastro das informações;
11. O sistema salva as informações;

**Fluxos alternativos:**
1. O(A) paciente cancela o cadastro das informações a qualquer momento
   1. O(A) paciente volta a tela anterior;
2. O(A) paciente não compareceu a consulta
   1. O(A) paciente informa não ter comparecido a consulta;

**Exceções:**
1. O(A) paciente não preencheu, pelo menos, um campo
   1. O sistema solicita preenchimento de todos os campos;


## UC12 - Informar atividade física realizada
**Atores:** paciente;

**Descrição:** paciente informa se realizou uma atividade física;

**Pré-condições:** paciente estar logado no sistema, ter uma atividade física recomendada e não ter passado o período da recomendação;

**Pós-condições:** dados estarão cadastrados no sistema;

**Gatilho:** intenção de registrar atividade ou notificação do aplicativo;

**Fluxo principal:**
1. O(A) paciente seleciona "exercícios" no menu;
4. O sistema mostra uma lista de datas recomendações de exercícios;
5. O(A) paciente seleciona uma data;
6. O sistema mostra uma lista de recomendações na data selecionada;
7. O paciente seleciona um exercício clicando no botão de "+";
8. O sistema mostra um _pop-up_ com os dados da recomendações selecionada;
9. O sistema solicita informações sobre atividade realizada;
10. O(A) paciente informa os dados da atividade realizada (intensidade, duração, horário e sintomas, quando houver);
11. O paciente confirma a realização da atividade;
12. O sistema salva as informações;

**Fluxos alternativos:**
1. O(A) paciente cancela o cadastro das informações a qualquer momento
   1. O(A) paciente clica em "cancelar" e cancela o registro;
2. O(A) paciente não realizou a atividade recomendada
   1. O(A) paciente não adiciona nada ao sistema;

**Exceções:**
1. O(A) paciente não preencheu, pelo menos, um campo obrigatório
   1. O sistema solicita preenchimento de todos os campos obrigatórios;


## UC13 - Informar líquido ingerido
**Atores:** paciente;

**Descrição:** paciente informa o líquido ingerido;

**Pré-condições:** paciente estar logado no sistema, ter um limite de ingestão diária de líquido recomendada e não ter passado o período da recomendação;

**Pós-condições:** dados estarão cadastrados no sistema;

**Gatilho:** intenção de registrar atividade ou notificação do aplicativo;

**Fluxo principal:**
1. O(A) paciente seleciona "líquidos ingeridos" no menu;
4. O sistema mostra uma lista de datas com recomendações de limites de ingestão diária de líquido;
5. O(A) paciente seleciona uma data;
6. O sistema mostra uma lista de recomendações na data selecionada;
7. O paciente seleciona uma recomendação clicando no botão de "+";
8. O sistema mostra um _pop-up_ com os dados da recomendação selecionada;
9. O sistema solicita informações sobre atividade realizada;
10. O(A) paciente informa os dados da atividade realizada (líquido ingerido, medida e quantidade e horário);
11. O paciente confirma a realização da atividade;
12. O sistema salva as informações;

**Fluxos alternativos:**
1. O(A) paciente cancela o cadastro das informações a qualquer momento
   1. O(A) paciente clica em "cancelar" e cancela o registro;
2. O(A) paciente não realizou a atividade recomendada
   1. O(A) paciente não adiciona nada ao sistema;

**Exceções:**
1. O(A) paciente não preencheu, pelo menos, um campo obrigatório
   1. O sistema solicita preenchimento de todos os campos obrigatórios;


## UC14 - Informar medicamento consumido
**Atores:** paciente;

**Descrição:** paciente informa o medicamento consumido;

**Pré-condições:** paciente estar logado no sistema, ter um tratamento farmacológico recomendado e não ter passado o período da recomendação;

**Pós-condições:** dados estarão cadastrados no sistema;

**Gatilho:** intenção de registrar atividade ou notificação do aplicativo;

**Fluxo principal:**
1. O(A) paciente seleciona "líquidos ingeridos" no menu;
4. O sistema mostra uma lista de datas com recomendações de tratamentos farmacológicos;
5. O(A) paciente seleciona uma data;
6. O sistema mostra uma lista de recomendações na data selecionada;
7. O paciente seleciona uma recomendação clicando no botão de "+";
8. O sistema mostra um _pop-up_ com os dados da recomendação selecionada;
9. O sistema solicita informações sobre atividade realizada;
10. O(A) paciente informa os dados da atividade realizada (hora realizada e observação);
11. O paciente confirma a realização da atividade;
12. O sistema salva as informações;

**Fluxos alternativos:**
1. O(A) paciente cancela o cadastro das informações a qualquer momento
   1. O(A) paciente clica em "cancelar" e cancela o registro;
2. O(A) paciente não realizou a atividade recomendada
   1. O(A) paciente não adiciona nada ao sistema;

**Exceções:**
1. O(A) paciente não preencheu, pelo menos, um campo obrigatório
   1. O sistema solicita preenchimento de todos os campos obrigatórios;


## UC15 - Ler informações sobre o aplicativo
**Atores:** profissional de saúde ou paciente;

**Descrição:** usuário deseja saber mais sobre o aplicativo;

**Pré-condições:** usuário estar logado no sistema;

**Pós-condições:** não há;

**Gatilho:** não há;

**Fluxo principal:**
1. O usuário seleciona "informações" no menu;
4. O sistema mostra informações sobre o sistema(sobre e colaboradores);

**Fluxos alternativos:** não há;

**Exceções:** não há;


## UC16 - Ler manual do aplicativo
**Atores:** profissional de saúde ou paciente;

**Descrição:** usuário deseja entender o funcionamento do aplicativo;

**Pré-condições:** usuário estar logado no sistema;

**Pós-condições:** não há;

**Gatilho:** não há;

**Fluxo principal:**
1. O usuário seleciona "dúvidas" no menu;
2. O sistema mostra uma lista de funcionalidades do aplicativo;
3. O usuário clica em um item da lista;
4. O sistema mostra uma descrição sobre a funcionalidade clicada;

**Fluxos alternativos:** não há;

**Exceções:** não há;


## UC17 - Ler orientações sobre a IC
**Atores:** profissional de saúde ou paciente;

**Descrição:** usuário deseja entender mais sobre a Insuficiência Cardíaca (IC);

**Pré-condições:** usuário estar logado no sistema;

**Pós-condições:** não há;

**Gatilho:** não há;

**Fluxo principal:**
1. O usuário seleciona "dúvidas" no menu;
2. O sistema mostra uma lista de orientações e dúvidas sobre a IC;
3. O usuário clica em um item da lista;
4. O sistema mostra uma descrição sobre a orientação/dúvida clicada;

**Fluxos alternativos:** não há;

**Exceções:** não há;


## UC18 - Consultar histórico de ações realizadas
**Atores:** profissional de saúde ou paciente;

**Descrição:** o usuário deseja verificar o histórico de atividades;

**Pré-condições:** usuário estar logado no sistema;

**Pós-condições:** 

**Gatilho:** não há;

**Fluxo principal:**
1. O sistema mostra o menu principal com as ações;
2. O usuário seleciona a ação que deseja ver o histórico;
3. O sistema direciona o usuário para a tela de histórico da ação selecionada;
4. O sistema apresenta o histórico da ação selecionada;

**Fluxos alternativos:**
1. Paciente deseja ver histórico de "Como estou hoje"
   1. O sistema mostra o menu principal com as ações;
   2. O paciente seleciona "Como estou hoje";
   3. O sistema direciona o paciente para a tela "Como estou hoje";
   4. O paciente clica no botão "ver histórico";
   5. O sistema direciona o paciente para a tela de histórico;
   6. O sistema apresenta o histórico da ação selecionada;

**Exceções:** não há;

## UC19 - Dissociar paciente
**Atores:** profissional de saúde;

**Descrição:** O(A) profissional de saúde deseja retirar um paciente da sua lista de pacientes;

**Pré-condições:** usuário estar logado no sistema;

**Pós-condições:** o(a) paciente será dissociado da lista de pacientes do(a) profissional de saúde;

**Gatilho:** não há;

**Fluxo principal:**
1. O sistema mostra uma lista de pacientes cadastrados pelo profissional de saúde logado;
2. O(A) profissional de saúde seleciona o paciente;
3. O sistema mostra os dados do paciente selecionado, junto com um botão "dissociar";
4. O(A) profissional de saúde clica em "dissociar";
5. O sistema retira o paciente da lista de pacientes do profissional;
6. O sistema mostra a lista de pacientes atualizada;

**Fluxos alternativos:** não há;

**Exceções:** 
1. Não há pacientes na lista
   1. O(A) profissional de saúde não poderá excluir;