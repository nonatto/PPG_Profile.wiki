# Regras da tela de login

- Todos os campos devem estar em português

## Nome de usuário (username)
 testar:
- o não preenchimento do campo (em branco) (html 5.0 required)
- nome de usuário inválido (não corresponde a um usuário no banco de dados, tabela Usuario)

## Senha (password)
 testar:
- o não preenchimento do campo (em branco) (html 5.0 required)
- senha inválida (não corresponde a uma senha no banco de dados, tabela Usuario)

## Regras gerais
- validar a tupla lógica (Usuario.username, Usuario.password)
- evitar que cliques repetidos no botão "Enviar" gerem requests repetidas
- a senha deve ser enviada criptografada (verificar se o html já faz isso)

[<< Voltar](https://github.com/nonatto/PPG_Profile/wiki)