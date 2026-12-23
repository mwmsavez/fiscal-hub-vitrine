# Fiscal HUB

Aplicativo de Windows que reúne em um só lugar quatro ferramentas fiscais de um escritório de contabilidade. Ele audita o SPED Fiscal contra os XML das notas, detalha o ajuste do DIFAL, apura o crédito presumido de ICMS e levanta os créditos de fornecedores do Simples Nacional.

> **Repositório de vitrine.** Aqui está a descrição do projeto; não há código para instalar. O código é privado, porque o programa trabalha com dados de clientes. As telas mostram o programa funcionando com empresa, fornecedores, notas, usuários e horários inventados.

**Situação:** em produção desde dezembro de 2026, com todas as ferramentas em uso pelo setor fiscal.

![Ferramentas do setor fiscal reunidas em uma tela, com a última vez em que cada uma foi usada](telas/ferramentas.png)

## O problema

O SPED Fiscal é o arquivo que uma empresa entrega ao governo com as notas e a apuração do ICMS e do IPI de cada mês. Para conferir e ajustar esse arquivo, o setor já tinha três ferramentas, cada uma em um programa separado: uma abria no navegador e duas tinham janela própria.

Na auditoria, a pessoa ainda precisava juntar os XML das notas, embora eles já ficassem guardados em uma pasta da rede. E não havia um histórico único que mostrasse quem processou o quê.

## O que faz

São quatro ferramentas, com 12 funções. Outras duas funções, do Crédito Presumido, buscam os XML sozinhas e ainda estão em teste.

| Grupo | Resultado |
|---|---|
| Auditor SPED | Compara o SPED com os XML e gera cinco planilhas: notas não lançadas, diferenciais de alíquota, auditoria, entradas e saídas. |
| Ajuste SPED Fiscal | Calcula a planilha do DIFAL (diferencial de alíquota do ICMS entre estados) e detalha o ajuste no SPED: os registros E113, por nota e item, somam o total do E111. |
| Crédito Presumido | Apura o crédito presumido de ICMS de fábricas de móveis do Rio Grande do Sul e gera o SPED ajustado em duas etapas: rascunho e versão final. |
| Crédito de ICMS do Simples Nacional | Lista as notas de fornecedores do Simples que informam crédito de ICMS. |

O aplicativo também tem:

- histórico compartilhado, com os arquivos enviados e gerados em cada processamento;
- andamento linha a linha e botão Parar;
- busca automática dos XML, pelo CNPJ e pelo período, na auditoria e no crédito do Simples Nacional;
- lista de empresas lida de uma planilha do Google;
- atalhos da equipe.

## Telas

| Auditoria do SPED com os XML do acervo | SPED ajustado, com o crédito presumido |
|---|---|
| ![Pacote completo da auditoria: andamento e planilhas geradas](telas/auditoria-sped.png) | ![Rascunho do SPED ajustado: E110 recalculado e contagem de registros antes e depois](telas/credito-presumido.png) |

**Histórico do setor**

![Histórico com quem pediu, quando e a situação de cada processamento](telas/historico.png)

**Planilha de entradas**

![Planilha de entradas gerada a partir do SPED](telas/planilha-entradas.png)

## Como se usa

1. A pessoa escolhe a ferramenta e arrasta o arquivo.
2. Na auditoria, basta o SPED: o programa lê a empresa e o período nele e busca os XML.
3. O andamento aparece na janela enquanto o arquivo é processado.
4. O resultado vai para a pasta escolhida e fica no histórico do setor.

## Como funciona

```mermaid
flowchart LR
    P["Pessoa"] --> T["Telas<br/>C# / Windows Forms"]
    T -- "pedido em JSON" --> M["Motor<br/>Python"]
    M -- "andamento em JSON" --> T
    X["Acervo de XML<br/>índice SQLite"] --> M
    G["Lista de empresas<br/>planilha do Google"] --> M
    M --> F["Ferramentas<br/>um processo cada"]
    F --> S["Planilhas e<br/>SPED ajustado"]
    M --> H["Histórico<br/>SQLite"]
```

Não há serviço rodando no servidor. Cada pessoa abre o aplicativo na própria sessão do Windows, e o histórico é comum a todas.

## Decisões de projeto

- **O cálculo não foi reescrito.** As regras fiscais entraram como estavam nos programas originais. Os testes conferem o SHA-256 dos arquivos de cálculo e acusam qualquer mudança.
- **A tela é separada do processamento.** A primeira versão era uma página web e virou aplicativo no mesmo dia, sem refazer as ferramentas.
- **A janela vem do catálogo.** Cada ferramenta declara os campos de que precisa, e a janela é montada a partir disso. Uma ferramenta nova não exige mudar o C#.
- **Nada é sobrescrito.** O arquivo original não é alterado. Se já existe um resultado com o mesmo nome, o novo recebe (2), (3) e assim por diante.
- **O SPED ajustado nasce como rascunho.** No crédito presumido, a versão final só sai depois que a pessoa valida o arquivo no PVA, o programa oficial do governo.

## Números

| Medida | Valor | Data |
|---|---|---|
| Comparações com os programas originais, com arquivos reais | 39, todas iguais | 01/12/2026 |
| Testes automáticos | 52, todos aprovados | 22/12/2026 |
| Tempo para localizar os XML de uma empresa com milhares de notas no mês, da primeira versão da busca (arquivo por arquivo) para a que usa o índice | de 230 para 25 segundos | 01/12/2026 |

As comparações conferem planilhas célula a célula e arquivos de SPED byte a byte. O tempo foi medido uma vez, durante o desenvolvimento, e não inclui a cópia dos arquivos. O tempo economizado pela equipe não foi medido.

## Tecnologias

| Camada | Tecnologia |
|---|---|
| Telas | C#, Windows Forms, .NET Framework 4 |
| Motor | Python 3.14, embutido no pacote |
| Dados | SQLite |
| Planilhas e XML | openpyxl, xlrd, XlsxWriter, defusedxml |
| Integrações | APIs do Google (Drive, Planilhas e Gmail), Agendador de Tarefas do Windows |
| Instalação | PowerShell |

## Limitações

- O programa repete as regras das ferramentas originais e não substitui a conferência de um profissional da área fiscal.
- Não transmite arquivos ao governo. O SPED ajustado precisa ser validado no PVA.
- A auditoria depende de um acervo de XML completo no período.
- As regras do DIFAL e do crédito presumido são as do Rio Grande do Sul.
- No Simples Nacional, só as vendas comuns entram nos totais.
- As telas não têm teste automático.

## Autoria e uso de IA

A ideia do aplicativo e a da busca automática dos XML foram do coordenador do setor fiscal. Desenvolvi com assistência de IA (Claude Code). A especificação, os testes em produção e a validação são meus.

Das quatro ferramentas reunidas, três são minhas, também feitas com assistência de IA: Ajuste SPED Fiscal, Crédito Presumido e Crédito de ICMS do Simples Nacional. Esta última partiu da ideia e de um primeiro teste de uma pessoa do setor. O Auditor SPED é do coordenador.

## Autor

**Max William Minetto** · [GitHub](https://github.com/mwmsavez) · [Portfólio](https://savez-portfolio.vercel.app)
