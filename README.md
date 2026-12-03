# Radar Vortyx (demonstração)

Ferramenta de prospecção de clientes para a [Vortyx](https://somosvortyx.com.br): encontra empresas de um nicho em qualquer cidade do Brasil **com telefone ou e-mail** (dados abertos da Receita Federal), tira da lista quem já tem site no mapa e organiza os contatos num mini CRM, com a mensagem de apresentação pronta.

**Demonstração:** https://ruangdev0-ux.github.io/radar-vortyx/

> Este repositório mostra só a interface, com **dados fictícios**: a busca não consulta nenhuma base real e os botões não abrem o WhatsApp. A versão completa (back-end, processador da base da Receita, automações e testes) fica num repositório privado, porque é usada no dia a dia da Vortyx. Posso apresentar o código completo em uma entrevista.

## O que a ferramenta faz

- Busca empresas com telefone ou e-mail na base da Receita Federal e tira da lista quem já tem site no OpenStreetMap.
- Dá uma nota de prioridade para cada empresa (celular primeiro) e monta a **Lista do dia**.
- Gera a mensagem de apresentação de acordo com o nicho.
- Programa 3 lembretes de acompanhamento: 2, 4 e 7 dias depois do primeiro contato.
- Organiza os status: novos, enviados, responderam, fecharam e sem interesse.
- **Envio sempre manual:** a ferramenta organiza, e quem envia a mensagem é sempre uma pessoa.

## Tecnologia (versão completa)

- **Python 3.12** + **FastAPI**, com **SQLite**
- **Receita Federal** (dados abertos do CNPJ), processada todo mês no **GitHub Actions**
- **OpenStreetMap** (Nominatim + Overpass) para saber quem já tem site
- Página em **HTML, CSS e JavaScript** puros, que funciona até no celular
- **pytest** + **Playwright** (teste da página num navegador de verdade) + **GitHub Actions** (CI)

## Status

| Etapa | Entrega | Situação |
|---|---|---|
| 1 | Busca por nicho + cidade, filtro "sem site", banco e API | ✅ |
| 1b | Varredura automática, nota de prioridade, mensagem pronta, lista do dia com botão do WhatsApp | ✅ |
| 1c | Base da Receita Federal (CNPJ) com telefone/e-mail para o Brasil todo, atualizada todo mês | ✅ |
| 2 | Mensagem gerada por IA (mais variada e personalizada) | ⏳ |
| 3 | Painel do CRM com histórico e métricas | ⏳ |
| 4 | Deploy e documentação final | ⏳ |

## Uso responsável

- Só dados públicos de empresas, e o envio é sempre manual.
- Empresário individual e MEI aparecem com a etiqueta **MEI/individual**: o contato é de uma pessoa física, então a abordagem deve ser ainda mais cuidadosa (LGPD).
- A Receita não informa se a empresa tem site. Por isso, vale conferir no Google antes de enviar.

---

Projeto de [Ruan Gomes](https://ruangdev0-ux.github.io/ruan-gomes-dev) · Desenvolvedor de Software em formação (ADS Unifran, 2º período), foco em back-end e full stack.
