# Teste-Tecnico-QA-Tester
Processo Seletivo – 4blue
# Bug Report – Tela de login 4Blue

Este documento contém os bugs e sugestões de melhoria identificados durante os testes.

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

## 🔴 Conta criada não persiste após fechar e reabrir o site

**Severidade:** Crítico  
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

## 🟠 É possível realizar cadastros de múltiplas contas utilizando o mesmo e-mail

**Severidade:** Alta  
**Prioridade:** Média

### Descrição
Na página de criação de conta, o sistema não realiza a validação para verificar se o e-mail informado já está registrado no banco de dados. Como resultado, é possível criar uma nova conta utilizando um e-mail que já possui cadastro na plataforma, o que pode gerar múltiplas contas associadas ao mesmo endereço de e-mail. Ao realizar esse novo cadastro com o mesmo e-mail, o sistema permite definir uma nova senha normalmente e concluir o registro sem apresentar qualquer aviso ou bloqueio.


### Passos para Reproduzir
1. Abra a página de login
2. Aperte no botão “Criar Conta”
3. Preencha os campos e crie uma conta
4. Volte para a página de “Crie sua conta”
5. Faça um novo cadastro com o mesmo email
6. Observe que uma nova conta foi registrada com o mesmo email

### Resultado Atual
O sistema permite a criação de uma nova conta utilizando um e-mail que já está registrado na plataforma, possibilitando inclusive a definição de uma nova senha para esse novo cadastro.

### Resultado Esperado
O sistema deve verificar se o e-mail informado já está associado a uma conta existente e impedir a criação de um novo cadastro com o mesmo endereço, exibindo uma mensagem informando que o e-mail já está em uso.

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
