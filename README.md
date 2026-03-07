# Teste-Tecnico-QA-Tester
Processo Seletivo – 4blue
# Bug Report – Tela de login 4Blue

Este documento contém os bugs e sugestões de melhoria identificados durante os testes.

Link da página: https://qa-play-sim.lovable.app/
---

## 🔴 Exposição de credenciais no console do navegador

**Severidade:** Crítico  
**Prioridade:** Alta

### Descrição
Ao realizar o login na plataforma, seja para entrar em uma conta existente ou logo após a criação de uma nova conta, os dados informados pelo usuário (e-mail e senha) ficam expostos diretamente no console do navegador (DOM), sem qualquer tipo de criptografia. Isso faz com que informações sensíveis possam ser visualizadas em texto puro por qualquer pessoa com acesso ao navegador naquele momento, simplesmente inspecionando o console. Esse bug foi testado em 2 navegadores (Chrome e Edge), ambos apresentam o mesmo problema.


### Passos para Reproduzir
1. Abra a página de login
2. Adicione um email e senha 
3. Abra o console do navegador
4. Clique em “Entrar”
5. Observe que o email e a Senha estão expostos no Console

### Link: https://drive.google.com/file/d/1ZHVjxLr3I6uoqvpvFIyVuXFDhViybGDj/view?usp=drive_link

### Resultado Atual
Informações de login estão expostos no console do navegador sem nenhuma criptografia

### Resultado Esperado
As informações de login são criptografadas e não estão visíveis no console do navegador

---

## 🔴 Falha de validação permite criar contas com campos obrigatórios vazios

**Severidade:** Crítico  
**Prioridade:** Alta

### Descrição
A página de criação de conta contém falhas no sistema de validação. Durante os testes, foi possível concluir o processo de cadastro mesmo sem preencher alguns, ou até nenhum, dos campos do formulário, incluindo Nome, E-mail, Senha e Número de Telefone. 
Além disso, foi possível criar uma conta informando uma senha no campo “Senha” e uma senha completamente diferente no campo “Confirmar senha”, sem que o sistema bloqueasse o cadastro ou exibisse qualquer mensagem de erro. A ausência dessas validações indica que o formulário não está aplicando corretamente as regras básicas de integridade de dados antes de enviar as informações para o sistema.


### Passos para Reproduzir
1. Abra a página de login
2. Aperte no botão “Criar Conta”
3. Deixe um ou mais campos em branco (Nome, E-mail, Senha ou Telefone)
4. Clique no botão “Criar Conta”
5. Observe que um usuário foi registrado mesmo sem preencher algumas ou nenhuma informação

### Link: https://drive.google.com/file/d/1Uj2z2Nu1611ff3mH9YWTjFUBXs2iwMUP/view?usp=drive_link

### Resultado Atual
O sistema permite que o cadastro seja concluído mesmo com campos obrigatórios vazios ou com valores inconsistentes entre Senha e Confirmar senha, sem apresentar qualquer validação ou mensagem de erro.

### Resultado Esperado
O sistema deve validar corretamente os campos obrigatórios antes de permitir o cadastro, impedindo o registro quando houver campos vazios ou quando a senha e a confirmação de senha não corresponderem, além de apresentar mensagens de erro apropriadas ao usuário, como por exemplo “Todos os campos obrigatórios devem ser preenchidos”.

---

## 🔴 É possível realizar cadastros de múltiplas contas utilizando o mesmo e-mail

**Severidade:** Crítico  
**Prioridade:** Alta

### Descrição
Na página de criação de conta, o sistema não realiza a validação para verificar se o e-mail informado já está registrado no banco de dados. Como resultado, é possível criar uma nova conta utilizando um e-mail que já possui cadastro na plataforma, o que pode gerar múltiplas contas associadas ao mesmo endereço de e-mail. Ao realizar esse novo cadastro com o mesmo e-mail, o sistema permite definir uma nova senha normalmente e concluir o registro sem apresentar qualquer aviso ou bloqueio.


### Passos para Reproduzir
1. Abra a página de login
2. Aperte no botão “Criar Conta”
3. Preencha os campos e crie uma conta
4. Volte para a página de “Crie sua conta”
5. Faça um novo cadastro com o mesmo email criado no passo 3
6. Observe que uma nova conta foi registrada com o mesmo email

### Resultado Atual
O sistema permite a criação de uma nova conta utilizando um e-mail que já está registrado na plataforma, possibilitando inclusive a definição de uma nova senha para esse novo cadastro.

### Resultado Esperado
O sistema deve verificar se o e-mail informado já está associado a uma conta existente e impedir a criação de um novo cadastro com o mesmo endereço, exibindo uma mensagem informando que o e-mail já está em uso.

---

## 🟠 Conta criada não persiste após fechar e reabrir o site

**Severidade:** Alto  
**Prioridade:** Alta

### Descrição
As contas criadas no site não permanecem registradas após o usuário fechar e acessar novamente a página. Durante os testes, uma conta foi criada com sucesso e o cadastro foi concluído normalmente. No entanto, após fechar o site e acessá-lo novamente, o usuário recém-criado não pôde mais ser encontrado no sistema. Ao tentar realizar login utilizando as credenciais cadastradas anteriormente, o sistema não reconhece o usuário, indicando que o registro não foi armazenado corretamente.

### Passos para Reproduzir
1. Crie uma conta na página
2. Confirme que o cadastro foi concluído
3. Feche completamente o site ou o navegador
4. Acesse o site novamente
5. Tente realizar o login utilizando as credenciais da conta criada anteriormente
6. Observe que o site retorna uma mensagem de que a conta não foi encontrada

 ### Link: https://drive.google.com/file/d/16_mfbqkcJ4zD1KUb0LsvAoVuyhNLI3K6/view?usp=sharing

### Resultado Atual
O sistema não reconhece a conta criada anteriormente, impedindo o login e indicando que o usuário não está registrado.

### Resultado Esperado
Após a criação de uma conta, os dados do usuário devem ser armazenados de forma persistente no sistema, permitindo que o usuário consiga acessar sua conta normalmente mesmo após fechar e reabrir o site.

---

## 🟡 Regra de senha não é aplicada durante a criação de conta

**Severidade:** Médio  
**Prioridade:** Média

### Descrição
O sistema não está aplicando corretamente as regras de validação definidas para a criação de senhas. A senha deve possuir no mínimo 8 caracteres e pelo menos 1 caractere especial, no entanto, atualmente é possível concluir o cadastro utilizando senhas que não atendem a esses critérios, como senhas com menos de 8 caracteres ou sem a presença de qualquer caractere especial. 

### Passos para Reproduzir
1. Abra a página de login
2. Aperte no botão “Criar Conta”
3. Preencha os campos necessários para o cadastro
4. No campo Senha, inserir uma senha com menos de 8 caracteres ou sem caracteres especiais (12345 ou abcdefg por exemplo).
5. Clique no botão para criar conta.
6. Observe que a conta foi registrada

 ### Link: https://drive.google.com/file/d/1lTpa0TcalNwTvvhxPAdkQFXJYTrZ7QO8/view?usp=sharing

### Resultado Atual
O sistema permite a criação da conta mesmo quando a senha não atende aos critérios mínimos de segurança definidos na página.

### Resultado Esperado
O sistema deve validar a senha informada e impedir a criação da conta caso ela não possua pelo menos 8 caracteres e um caractere especial, exibindo uma mensagem informando ao usuário que a senha não atende aos requisitos de segurança.

---

## 🟡  Campo de telefone permite inserção de caracteres inválidos

**Severidade:** Médio  
**Prioridade:** Média

### Descrição
Durante os testes no formulário de criação de conta, foi identificado que o campo destinado ao número de telefone permite a inserção de caracteres não numéricos, como letras e símbolos. Atualmente, o sistema não realiza validação para restringir o conteúdo desse campo apenas a números ou ao formato esperado de telefone. Esse comportamento pode comprometer a qualidade e a consistência dos dados armazenados no sistema. 

### Passos para Reproduzir
1. Abra a página de login
2. Aperte no botão “Criar Conta”
3. Insira letras ou caracteres especiais no campo "Telefone"
4. Conclua o processo de criação de conta

 ### Link: https://drive.google.com/file/d/1EtXJ-s4dxMkBSrBPC-gZ992hDBani5j5/view?usp=drive_link

### Resultado Atual
O sistema permite a inserção de caracteres não numéricos no campo de telefone e aceita o cadastro mesmo com valores inválidos.

### Resultado Esperado
O campo de telefone deve aceitar apenas números ou seguir um formato específico de telefone definido pelo sistema, bloqueando a inserção de caracteres inválidos ou exibindo uma mensagem de erro caso o valor inserido não seja válido.

---

## 🟡  Campo de telefone permite números ilimitados e remove indicação de formato ao digitar

**Severidade:** Médio  
**Prioridade:** Baixa

### Descrição
O campo destinado ao número de telefone não possui qualquer limitação de caracteres. Atualmente, é possível inserir uma quantidade indefinida de números ou caracteres no campo sem que o sistema imponha um limite ou apresente validação. Além disso, ao começar a digitar no campo, o exemplo de formato do número de telefone exibido inicialmente desaparece completamente. Como não há máscara de preenchimento ou orientação adicional, isso pode gerar confusão para alguns usuários sobre qual formato de telefone deve ser utilizado.

### Passos para Reproduzir
1. Abra a página de login
2. Aperte no botão “Criar Conta”
3. No campo “Telefone” insira uma sequência longa de números no campo
4. Observe que não há limite de caracteres
5. Note que, ao iniciar a digitação, o exemplo de formato do telefone desaparece

 ### Link: https://drive.google.com/file/d/1AxEjl7zCyrmte1n_AF4uHnLPIYLEG_Cm/view?usp=drive_link

### Resultado Atual
O campo permite a inserção de uma quantidade ilimitada de números e remove o exemplo de formatação assim que o usuário começa a digitar, sem fornecer orientação adicional.

### Resultado Esperado
O campo de telefone deve possuir um limite de números adequado ao formato esperado e manter algum tipo de orientação visual ao usuário, como máscara de preenchimento ou indicação clara do formato correto do número.

---

## 🟢 Campos apresentam dimensionamento incorreto e ultrapassam o layout da página

**Severidade:** Baixo  
**Prioridade:** Baixa

### Descrição
Na página de Crie sua conta, há um problema visual nos campos “Telefone” e “Confirmar Senha”. As caixas de texto desses campos apresentam um tamanho maior do que o restante dos elementos do formulário, fazendo com que ultrapassem os limites do layout da página. Esse comportamento causa um desalinhamento visual em relação aos demais campos do formulário, prejudicando a consistência da interface e a organização do design da página.

### Passos para Reproduzir
1. Abra a página de login
2. Aperte no botão “Criar Conta”
3. Observe o tamanho das caixas de texto "Telefone" e " Confirmar Senha" em relação aos demais campos da página.

 ### Link: https://drive.google.com/file/d/1hjVrwH8HzK1hB5pf4aRYIyJwidhXwull/view?usp=drive_link

### Resultado Atual
As caixas de texto dos campos Telefone e Confirmar Senha apresentam largura maior que o restante dos campos do formulário, ultrapassando os limites visuais do layout da página.

### Resultado Esperado
Os campos devem seguir o mesmo padrão de dimensionamento dos demais inputs do formulário, mantendo alinhamento e consistência com o layout geral da interface.

---

## 🟢 Mensagem de erro no login informa apenas que a conta não foi encontrada

**Severidade:** Baixo  
**Prioridade:** Baixa

### Descrição
A mensagem exibida quando ocorre uma falha na autenticação informa apenas: “Conta não encontrada, crie uma conta primeiro.” Essa mensagem pode ser confusa ou enganosa para o usuário, pois não considera a possibilidade de que o erro possa ter ocorrido devido à digitação incorreta do e-mail ou da senha. Como resultado, usuários que já possuem uma conta podem acreditar que seu cadastro não existe ou que houve algum problema com seu registro no sistema.

### Passos para Reproduzir
1. Abra a página de login
2. Insira um e-mail ou senha incorretos
3. Clicar no botão de entrar
4. Observe a mensagem de erro

 ### Link: https://drive.google.com/file/d/1v9i_GB6RLzO9Ak2ONKdEKRWBMVE9po6c/view?usp=sharing

### Resultado Atual
O sistema exibe apenas a mensagem “Conta não encontrada, crie uma conta primeiro.”, sem sugerir que o usuário possa ter digitado o e-mail ou a senha incorretamente.

### Resultado Esperado
O sistema deve exibir uma mensagem de erro mais clara e orientativa, como por exemplo: “E-mail ou senha incorreta. Tente novamente ou crie uma conta.”

---

## ⚠️ 2 bugs que recomendo a correção imediata

### 1. Exposição de credenciais no console do navegador
 Recomendo que esse bug seja considerado como prioridade máxima, pois pode apresentar brechas de segurança para os usuários do site, colocando em risco possíveis informações pessoais. Credenciais de autenticação nunca devem ser exibidas em texto puro em ambientes onde terceiros possam ter acesso ao dispositivo ou após realizarem inspeções simples no console. Os usuários confiam e esperam que nosso site seja seguro, mas com a senha e email se mostrando no console do navegador sem nenhuma criptografia, mostra um sério risco na nossa credibilidade e confiança com o cliente, podendo transmitir a percepção de que o sistema em geral não segue boas práticas de segurança.

 ### 2. É possível realizar cadastros de múltiplas contas utilizando o mesmo e-mail
 Recomendo que este bug também seja tratado com alta prioridade, pois a possibilidade de criar múltiplas contas utilizando o mesmo e-mail representa um risco relevante tanto para a segurança quanto para a integridade dos dados do sistema. Quando o sistema permite que mais de uma conta seja registrada com o mesmo endereço, essa identificação deixa de ser confiável. Isso pode gerar situações em que terceiros, ao conhecer ou descobrir o e-mail de um usuário,algo relativamente fácil em muitos contextos, consigam criar novos cadastros utilizando esse mesmo endereço e inserir informações falsas ou inconsistentes associadas a ele. Além dos riscos de segurança, essa falha também pode causar confusão interna no sistema, dificultando a identificação de qual conta é a legítima ou qual delas deve ser utilizada em processos como autenticação, recuperação de senha, suporte ao cliente ou gerenciamento de dados do usuário. A correção dessa falha contribui diretamente para a segurança da plataforma e para a manutenção da integridade dos dados dos usuários.

 ---

 ## 💡 Sugestões de melhorias

 ---

## ✨ Opção de “Esqueci minha senha”

### Descrição
Atualmente, a página de login do site não possui uma opção que permita ao usuário recuperar ou redefinir sua senha caso ele a esqueça. A ausência dessa funcionalidade pode dificultar o acesso de usuários que não se lembram de suas credenciais, obrigando-os potencialmente a criar uma nova conta ou abandonar o processo de acesso à plataforma.

### Resultado Esperado
Ao clicar na opção “Esqueci minha senha”, o usuário deve ser direcionado para uma página ou fluxo de recuperação, onde poderá informar seu e-mail cadastrado para receber instruções de redefinição de senha.

### Beneficios
A implementação dessa funcionalidade melhora a experiência do usuário, reduz frustrações durante o processo de login e oferece um método seguro para recuperação de acesso à conta sem a necessidade de criar novos cadastros

---

## ✨ Texto de requerimento da senha aparecendo na página de login

### Descrição
Atualmente, ao acessar a página de login, é exibida automaticamente a mensagem: “A senha precisa ter no mínimo 8 caracteres e 1 caractere especial.” mesmo antes de qualquer interação do usuário. Essa mensagem normalmente está associada ao processo de criação ou redefinição de senha.

### Resultado Esperado
A mensagem é exibida apenas em contextos apropriados, como durante o cadastro de uma nova conta, criação de senha, redefinição de senha ou caso o usuário tenha errado a senha na tela de login.

### Beneficios
Esse ajuste tornaria a interface mais clara e alinhada ao fluxo esperado de autenticação, evitando confusão para os usuários e melhorando a experiência geral durante o processo de login.
