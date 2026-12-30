# Assistente para o SIIE

Extensão do Chrome, gratuita e não oficial, que ajuda dirigentes a preparar a secção e os Censos no SIIE sem repetir o mesmo formulário para cada pessoa.

**Estado:** em avaliação. Pode não vir a ser aceite se causar entropia no sistema e, nesse caso, não será disponibilizada. Ainda não está na Chrome Web Store.

## O que faz (versão 7.8)

| Separador | Para que serve | Grava no SIIE? |
|---|---|---|
| **Censos** | Lê o resultado de "Validar Censos" e diz onde se corrige cada ponto | Não |
| **Elementos** | Confere a ficha de cada elemento de uma secção: categoria pela idade, datas, Progresso e se faltam contactos. Propõe as datas em falta | Só datas vazias, e só quando essa parte for ligada pela autora. Hoje está desligada |
| **Atividades** | Cria atividades, encontra as que já existem e associa um grupo de pessoas de uma vez | Sim |
| **Reuniões** | Cria os registos das reuniões do agrupamento e das secções | Sim |
| **Ano e equipas** | Cria o ano escutista e as equipas, e coloca lá os elementos, a partir de uma tabela ou do Excel | Sim |

Em todos há o botão **O SIIE mudou?**, que só lê: confirma se o SIIE está igual ao que o assistente conhece.

## Como grava

1. **Rever.** Mostra o que vai ser gravado.
2. **Criar só a primeira.** Grava um registo e confirma-o na lista do SIIE.
3. **Criar as outras.** Só fica disponível depois de o primeiro estar confirmado.

Se não tiver a certeza de que um registo ficou gravado, para e avisa. Não repete sozinho.

## O que não faz

- Não entrega os Censos, não apaga registos e não muda categorias.
- Não lê dados de saúde, registo criminal nem contactos dos pais.
- Não pede a palavra-passe e não tem acesso permanente a nenhum site. Só entra no separador do SIIE onde carregares no ícone.
- Não envia dados de pessoas para fora do SIIE.

## Neste repositório

- `estado.siie`: ficheiro assinado que diz à extensão se pode ser usada. Não tem código nem dados de pessoas.
- [O que mudou em cada versão](versoes.md)
- [Privacidade](https://linhas.github.io/siie-assistente/privacidade.html)
- [Comunicar uma falha de segurança](SECURITY.md)
- [Página para quem vai usar](https://linhas.github.io/siie-assistente/)

O código não está aqui. Vai dentro da extensão, onde qualquer pessoa o pode ler depois de a instalar.

Não escrever aqui nomes, NIN nem outros dados de pessoas. Este repositório é público. Ferramenta sem ligação ao Corpo Nacional de Escutas, disponibilizada.
