# Assistente para o SIIE

Extensão gratuita para o Chrome que ajuda dirigentes a organizar o trabalho da secção e a preparar os Censos no Sistema Integrado de Informação Escutista (SIIE) do Corpo Nacional de Escutas (CNE), em Portugal.

> Para que sobre mais tempo para o escutismo. Uma iniciativa voluntária e independente de apoio aos agrupamentos. Não é uma ferramenta oficial do CNE.

**A extensão está em avaliação.** Na Chrome Web Store, só a podem instalar as pessoas convidadas para a testar. Pode não vir a ser aceite.

[Página do projeto](https://linhas.github.io/siie-assistente/) · [Privacidade](https://linhas.github.io/siie-assistente/privacidade.html) · [Versões](versoes.md) · [Segurança](SECURITY.md) · [Direitos](DIREITOS.md)

## O que está previsto para a versão pública

| Separador | Como te ajuda | Grava no SIIE? |
|---|---|---|
| **Censos** | Lê o resultado de «Validar Censos» e indica onde corrigir cada ponto. | Não. Nunca entrega os Censos. |
| **Elementos** | Confere a categoria, as datas e o Progresso. Assinala contactos em falta e propõe datas. | Apenas as datas que revires e escolheres, em campos vazios. Não substitui datas já registadas. **Esta gravação está hoje desligada.** |
| **Atividades** | Encontra atividades e permite selecionar várias pessoas de uma só vez. Encontra e abre as inscrições do agrupamento em atividades. | Cria atividades e associa pessoas. As inscrições preenches tu, no SIIE. |
| **Reuniões** | Organiza os dados das reuniões da secção e do agrupamento. | Cria registos de reuniões. |
| **Ano e equipas** | Lê uma tabela com a composição das equipas. | Cria o ano escutista e as equipas. Associa os elementos. |

A [versão 7.10](versoes.md) foi testada num ambiente simulado com dados fictícios.

## Como manténs o controlo

1. Entra no SIIE como habitualmente. O assistente nunca te pede a palavra-passe. Só acede ao SIIE quando carregas no ícone e apenas nesse separador, com as permissões da tua sessão.
2. Na primeira utilização, consulta os dados que o assistente usa e decide se queres continuar.
3. Revê o que vai ser gravado. Nas operações em série, o assistente confirma o primeiro registo antes de te deixar avançar com os restantes.

Se uma gravação ficar por confirmar, o assistente para e avisa-te. **Verifica o resultado no SIIE antes de repetires a operação.** O assistente não apaga registos nem altera categorias.

## Dados e privacidade

Os dados das fichas são tratados no teu navegador e no SIIE. O assistente não lê dados de saúde, registo criminal ou contactos dos pais.

Para verificar se pode funcionar, a extensão consulta o ficheiro assinado `estado.siie` no GitHub Pages. Nessa consulta, o GitHub recebe o teu endereço IP, sem receber dados das fichas. Consulta a [política de privacidade](https://linhas.github.io/siie-assistente/privacidade.html) para saberes que dados cada tarefa utiliza e o que fica no computador.

## Sugestões e apoio

- **Textos e acessibilidade** — [Sugere uma melhoria](https://github.com/Linhas/siie-assistente/issues/new/choose) à documentação ou às instruções. As Issues são públicas. Usa apenas exemplos inventados, sem nomes, números de associado (NIN), imagens, ficheiros ou mensagens de erro.
- **Apoio individual ou erros de gravação** — Escreve em privado para <assistsiie@duck.com>. Consulta [o que deves indicar](SECURITY.md#apoio-individual).
- **Risco de abuso, acesso indevido ou exposição de dados** — [Comunica a falha em privado](https://github.com/Linhas/siie-assistente/security/advisories/new). Em caso de dúvida, segue as [orientações de segurança](SECURITY.md).

## Direitos

Este repositório contém a página pública, a documentação e o ficheiro de estado. O código não está publicado aqui. Vai dentro da extensão, onde qualquer pessoa o pode ler depois de a instalar.

© 2026 Linhas · [Direitos reservados sobre os conteúdos próprios](DIREITOS.md).
