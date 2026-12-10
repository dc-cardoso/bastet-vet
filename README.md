# Bastet Vet — Sistema de Gestão da Clínica

Sistema de gerenciamento da clínica veterinária **Bastet Vet (Clínica Veterinária Integrativa)**, com agenda, consultas, tutores, pets, serviços, vacinas, insumos, fornecedores, equipe, financeiro e usuários.

Site no ar (GitHub Pages): **https://dc-cardoso.github.io/bastet-vet/**

## Objetivo do projeto

Dar à clínica um sistema próprio, acessível pelo celular e pelo computador, para organizar a rotina: agendar banhos e tosas, registrar consultas com anamnese e prescrição, acompanhar pets, vacinas e protocolos, controlar insumos, fornecedores, equipe e o financeiro — tudo salvo em um banco de dados hospedado, sincronizado entre os aparelhos da equipe.

## Logo

A logo foi criada a partir da arte usada pela clínica no Instagram: a gata Bastet preta de perfil, com adereço dourado na cabeça e colar egípcio dourado e turquesa, dentro de um disco dourado com raios de sol, com o nome `BASTET VET` em letras douradas e `CLÍNICA VETERINÁRIA INTEGRATIVA` abaixo.

- Arquivo: [`logo/bastet-vet-logo.png`](logo/bastet-vet-logo.png)
- Formato: PNG com fundo transparente, 1390 × 1645 px
- Aprovada pelo Daniel em 09/12/2026.
- A logo também está integrada ao sistema: versão completa na tela de login e o símbolo da gata no cabeçalho de todas as telas.

## Estrutura do sistema

O sistema é um único arquivo, [`index.html`](index.html), que funciona direto no navegador, sem instalação:

- **Tela de login** — acesso por usuário e senha de 4 dígitos.
- **Agenda** — agenda de banho e tosa (visão por dia e por semana).
- **Consultas** — registro de consultas com anamnese e prescrição.
- **Tutores** — cadastro de tutores e seus dados de contato.
- **Pets** — cadastro de pets, com pacotes e preferências.
- **Serviços** — catálogo de serviços da clínica.
- **Vacinas** — vacinas aplicadas e protocolos vacinais.
- **Insumos** — controle de estoque de insumos.
- **Fornecedores** — cadastro de fornecedores.
- **Equipe** — equipe e veterinários.
- **Financeiro** — financeiro e caixa.
- **Usuários & Senhas (Admin)** — criação de usuários e troca de senhas, visível apenas para o administrador.

O layout é adaptado para celular: o menu vira grade no topo, as tabelas viram cartões empilhados e os formulários ficam em coluna única, sem rolagem lateral.

## Acesso — logins de demonstração

Estes são os usuários que já vêm cadastrados no sistema (os mesmos mostrados na tela inicial dele):

| Usuário | Senha | Perfil |
|---------|-------|--------|
| `admin` | `1234` | Administrador (acesso a Usuários & Senhas) |
| `recepcao` | `1111` | Recepção |
| `vet` | `2222` | Veterinária |

> ⚠️ **Atenção:** este repositório é público e as senhas acima estão no código do sistema. **Troque as senhas no painel "Usuários & Senhas (Admin)"** logo no primeiro acesso, antes de divulgar o link do site.

## Banco de dados hospedado (Firebase)

Os dados não ficam só no navegador: o sistema salva tudo no **Firebase Realtime Database**, projeto `bastetvet-83bcc`, nó `bastetvet_dados`, e sincroniza entre aparelhos — o que é lançado em um celular ou computador aparece nos outros automaticamente. Se a nuvem estiver temporariamente inacessível, o sistema continua funcionando com a cópia local do navegador e sincroniza quando a conexão volta.

## Desenvolvimento

- **09/12/2026** — logo criada a partir do print do Instagram da clínica e aprovada; sistema original (arquivo `index.html` enviado) estudado, com navegação por todas as páginas e teste de login dos três usuários; versão hospedada montada com a logo integrada e adaptação para mobile; integração com o Firebase restaurada a partir do arquivo original.
- **10/12/2026** — publicação no GitHub Pages a partir deste repositório.
