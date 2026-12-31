# JF Central

Ferramentas de uso interno da Jaqueline Ferreira Assessoria Contábil: simuladores, calculadoras, checklists e modelos de documentos.
Cada simulador é um arquivo único (`index.html`), sem servidor e sem enviar dados para fora.

| Pasta | Simulador |
|---|---|
| `relatorio-retorno-cliente/` | Relatório de Retorno ao Cliente: lista item a item o que foi encontrado errado, como deve ficar, base legal e o que conversar. Modelos de erro, PDF e texto para WhatsApp. |
| `manual-ferramentas/` | Manual das Ferramentas: lista tudo o que existe no menu, para que serve, quando usar, o que preencher e a ordem sugerida nas rotinas (emitir nota, fechar o mês, cliente novo, reforma 2027, 5x2). Com busca e PDF. |
| `fator-r/` | Calculadora de Fator R (Simples Nacional) |
| `jornadas-remuneracao/` | Jornadas e Remuneração (v12, 23/11/2026) |
| `papelada-5x2/` | Papelada da Jornada 5x2: por funcionário, gera termo aditivo (2 vias), comunicado, recibo de ciência, acordo de banco de horas e contrato de experiência na jornada de 42 h; e, para a empresa, comunicado do mural, quadro de horário e resumo para o eSocial. Confere 42 h, 8h24, 2 folgas, intervalo e 11 h entre jornadas. |
| `escala-mensal-5x2/` | Escala Mensal 5x2: monta as folgas da equipe no mês (2 por semana, até 6 dias seguidos, rodízio de domingos: comércio 1 a cada 3 semanas, mulheres quinzenal), com cobertura mínima por dia; ficha de troca de folga, controle de domingos e cálculo de quantas pessoas a empresa precisa. Puxa os funcionários da Papelada 5x2. |
| `checklist-visita-fiscal/` | Checklist da Visita do Fiscal (5x2): 30 itens com a base legal (EC 141/2026, Portaria MTE 2.041/2026, CLT), salvos por empresa no navegador, com a lista do que ajustar primeiro. |
| `simples-hibrido/` | Simples Integral × Híbrido (CBS/IBS pelo regime regular) |
| `emissor-nfse/` | Emissor de NFS-e (nota recorrente): importa o XML de uma nota anterior para criar o modelo do cliente (MEI/Simples), monta a DPS no leiaute v1.02 (ou 1.01), confere CNPJ/CPF, códigos da lista oficial, datas (regras E0008/E0015), valor e limite do MEI, e gera resumo em PDF no papel timbrado. O XML ainda não é assinado nem enviado à API; modelos ficam só no navegador |
| `visualizar-nfse/` | NFS-e em PDF (a partir do XML): lê o XML da nota gerada e monta a página no layout do DANFSe (com QR da chave) para salvar em PDF. Tudo no navegador; não substitui o DANFSe oficial. |
| `painel-notas/` | Painel de Notas Emitidas: acompanha ao vivo o lote do emissor (lê o `andamento.json` que o emissor grava) e confere as NFS-e dos XMLs de uma pasta (totais, filtros, CSV, PDF). Só lê arquivos, no navegador. |
| `abrir-cnpj-simples/` | CNPJ TÉCNICO (CPF) X CNPJ (PJ): compara autônomo com CNPJ técnico (carnê-leão), Simples com Fator R e Simples sem Fator R a partir de 2027, com relatório em PDF no papel timbrado. CBS 10,4% + IBS 0,1% (Res. Senado 61/2026); Anexo III de 2027 e tabela do IR de 2027 não confirmados |
| `reforma-3-regimes/` | Reforma Tributária nos 3 Regimes: compara PIS/COFINS de hoje com CBS+IBS de 2027 no Simples (integral × híbrido), Presumido e Real. CBS 10,4% + IBS 0,1% (Resolução do Senado nº 61/2026, de 11/12/2026) |
| `precificacao-cbs-por-fora/` | Precificação com CBS por fora: preço sem imposto e preço final em 2027 para manter a margem de hoje (Presumido, Real e Simples híbrido) |
| `simulacao-anual/` | Simulação do ano: lê PGDAS-D e compras do Domínio de 12 meses e compara Simples integral, híbrido e Lucro Presumido em 2027 (Real só na parte de consumo) |
| `credito-compras/` | Crédito das Compras (CBS/IBS): lê Entradas e Fornecedores do Domínio (PDF) e NF-e (XML) e calcula compras com direito a crédito e crédito efetivo médio |
| `recuperacao-simples/` | Recuperação de Créditos no Simples: lê PGDAS-D (PDF) e XML de venda (NF-e/NFC-e, ZIP) e calcula PIS, COFINS e ICMS pagos a mais por falta de segregação (monofásico e ICMS-ST), com prazos de 5 anos |
| `prescricao-decadencia/` | Prescrição e Decadência de Tributos: prazos do CTN (arts. 150, 168, 173 e 174) por débito, com parcelamento, execução fiscal e restituição |
| `custo-nota-compra/` | Custo da Nota de Compra: lê o XML da NF-e de compra e mostra IPI, ST, diferença de alíquota de SC (RICMS-SC art. 60 §37, Simples Nacional) e o custo final e o preço sugerido de cada produto, com a alíquota do último PGDAS. |
| `carta-reforma-tributaria/` | Carta de Adequação à Reforma Tributária |
| `calculadora-honorarios/` | Calculadora de Honorários (MEI, Simples, Presumido) |
| `levantamento-honorarios/` | Levantamento da Empresa para honorários: ficha do cliente, índice de complexidade (pesos de exemplo) e envio dos dados para a Calculadora |
| `proposta-revisao-2027/` | Proposta de Revisão para 2027 (Simples e Lucro Presumido), no papel timbrado |
| `minha-hora-financas/` | Minha Hora e Finanças: custo da hora, despesas do escritório (PJ) e pessoais (PF) e controle de entradas e saídas com anexos (a partir de 01/2027) |
| `contrato-proposta/` | Contrato e Proposta de Prestação de Serviços (inclui contrato de parceria com outro contador, serviço fiscal estadual SC) |
| `declaracoes-dp/` | Gerador de Declarações DP (inclui Termo de escala de trabalho 5x2, que recebe os dados da aba Escala semanal de Jornadas; cancelamento de término de experiência, orientação de demissão sem justa causa, termo de ciência e responsabilidade de não retirada de pró-labore) |
| `checklist-fechamento-mensal/` | Checklist de Fechamento Mensal |
| `checklist-obrigacoes-acessorias/` | Checklist de Obrigações Acessórias |
| `radar-obrigacoes/` | Radar de Obrigações: cadastro das empresas (fica só no navegador, com backup em arquivo fora do repositório), painel do mês (empresa × obrigação, pagamentos e entregas separados), ano por empresa, lista detalhada e importação das consultas de pagamentos do e-CAC (PDF). Regras e prazos conferidos em 27/11/2026, cada um marcado como fonte oficial, fonte secundária ou não confirmado |
| `conferencia-pgdas/` | Conferência de PGDAS: lê o Extrato do PGDAS-D em PDF, refaz a conta pelos Anexos I a V (LC 123/2006, redação LC 155/2016, tabelas de 2026) e compara com o declarado. Leitor de PDF pdf.js (Mozilla, Apache 2.0) embutido no arquivo; não confere 2027 em diante |
| `checklist-documentos-societarios/` | Checklist de Documentos Societários |
| `reforma-sem-surto/` | Reforma Sem Surto — para entender: resumo em linguagem simples do material de Reforma Tributária, com datas e fontes conferidas |
| `dominio/` | JF Domínio: guia dos 210 mapas do Sistema Domínio por departamento (as imagens ficam só no computador da Jaqueline; não entram no repositório) |

`index.html` na raiz é o menu: um seletor "O que você quer usar" que abre a ferramenta escolhida.

## Novo simulador
1. Criar a pasta `nome-do-simulador/` com um `index.html`.
2. Acrescentar uma `<option>` no seletor de `index.html` (raiz).

Apoio à conferência. Não substitui a análise da contadora nem a legislação vigente.

**Buscar CNPJ (opcional):** Fator R, Contrato e Proposta, Declarações DP, Proposta de Revisão 2027, Jornadas e os dois checklists (Fechamento e Obrigações) têm o botão "Buscar CNPJ". Só envia o CNPJ ao BrasilAPI (terceiros, espelho da base da Receita) depois de confirmação na tela. Não grava nada. Dados podem estar defasados: conferir no Comprovante da Receita.

O botão também lista o CNAE principal e os secundários e, na Calculadora de Fator R, marca a elegibilidade quando algum CNAE consta na lista curta da LC 123, art. 18 (principal: "Sujeita ao Fator R"; só secundário: "Atividade mista"). A lista de CNAEs está no código de cada ferramenta (objeto `DB`) e deve ser ampliada e conferida na Resolução CGSN 140/2018.

**Contratos, cláusula de sistemas de terceiros (24/11/2026):** os contratos (empresa, MEI, Cam e baixa) e o termo aditivo incluem cláusula informando que o escritório usa sistemas e serviços de terceiros (contábil/fiscal, e-mail, nuvem, mensagens, portais públicos, IA), com prazo para avisar o cliente de incidente (padrão 2 dias úteis, editável) e responsabilidade do cliente pelos dados que envia. Texto-rascunho: pedir revisão jurídica antes de usar.

**Cláusula "Dos sistemas do contratante" (opcional):** no contrato de empresa e no termo aditivo, caixa marcável. Diz que ERP, emissor de notas e plataformas do cliente são de responsabilidade dele (parametrização e dados), que a integração é só facilitadora e que, em falha do sistema do cliente, ele envia os documentos por outro meio no prazo. Não isenta multas por completo (mantém "sem prejuízo do que a lei prevê"). Texto-rascunho: pedir revisão jurídica.

**Rescisão, Opção C (25/11/2026):** encerramento por acordo, com data em que foi combinado e sem cobrança do restante do aviso prévio (efetiva padrão 30/11/2026). Opções A e B continuam iguais.

**Salvamento automático (F5 zera):** Fator R, Contrato e Proposta, Declarações DP, Proposta de Revisão 2027, Jornadas, os dois checklists (Fechamento e Obrigações), Carta de Adequação e Simples × Híbrido guardam o que é digitado neste navegador (nada é enviado). O botão "Limpar" apaga, com confirmação em dois cliques. Atenção: o dado fica neste computador; limpe antes de usar em máquina de outra pessoa.

**CNPJs já consultados:** depois de cada Buscar CNPJ, a ferramenta guarda no navegador o CNPJ, o nome e o resultado. Ao digitar o CNPJ (ou escolher na lista que aparece), os campos e o resultado voltam sem nova consulta. O botão "Apagar CNPJs salvos" limpa a lista, com confirmação em dois cliques. O F5 não apaga essa lista.

## Importação de documentos (PDF)
Fator R, Simples × Híbrido, Reforma nos 3 Regimes, Precificação com CBS por Fora, Calculadora de Honorários, Levantamento de Honorários e Proposta de Revisão 2027 têm um quadro "Anexar" no topo: leem o Extrato do PGDAS-D e/ou o Cartão CNPJ (PDF com texto) e preenchem os campos. Contrato e Proposta, Declarações DP e os dois checklists leem o Cartão CNPJ. Tudo é lido no navegador; PDF digitalizado (foto) não é lido.
