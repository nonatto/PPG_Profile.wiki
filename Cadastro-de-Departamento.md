# Regras da tela de cadastro de Departamento

O campo "Instituição" deve ser o primeiro campo dessa tela. Não permitir continuar o cadastro sem a seleção da Instituição

## Instituição 
Radiobutton com duas opções: campo seletor a partir de dados existentes; botão para a criação de nova Instituição, que abre a tela de cadastro de Instituição e depois de salvar, retorna para a tela de cadastro de Departamento
 testar:
- seleção de um valor existente
- valor default "Selecione", mas não é considerado um valor válido
- Campo
- valores possíveis: dados obtidos da tabela Instituição.
- tratar situação de dados nulos na tabela de Instituição

## Nome
 testar:
- tamanho máximo do campo (maxlengh = tamanho do banco)
- preenchimento além do tamanho máximo (maxlengh = tamanho do banco)
- o não preenchimento do campo (em branco) (html 5.0 required)
- Verificar a unicidade do campo na hora de salvar

## Regras em banco de dados:
- unicidade de dados através da tupla lógica (Departamento.idDepartamento, Instituicao.idInstituicao)

[<< Voltar](https://github.com/nonatto/PPG_Profile/wiki)