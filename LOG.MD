# QA LOG - SEFAZ-GO BOT

Date: 2025-12-29 12:53 (local)
Scope: validate new content files and record QA readiness for the SEFAZ-GO bot.

New files validation (text extraction check):
- CTN.pdf: OK (extracted header "Codigo Tributario Nacional")
- Sistema_Tributario_Brasileiro.pdf: OK (article/overview; not normative)
- manual-de-defesa-fiscal.pdf: OK (manual de defesa fiscal/PAT)
- Decreto Numerado 10.152.pdf: OK (altera o RCTE)
- CTE.pdf: OK (CTE atualizado)
- Lei Ordinaria 23.130.pdf: OK (alteracoes no processo administrativo tributario)
- Lei Ordinaria 23.130 (1).pdf: DUPLICATE (mesmo conteudo; manter uma versao)
- IPVA — Leis especificas.pdf: NEEDS OCR (texto nao extraivel)
- Instrucao Normativa - ITCD.pdf: NEEDS OCR (texto nao extraivel)

Gaps check (efetividade):
- CTN/CTE/RCTE/PAT: cobertos
- IPVA/ITCD: presentes, mas sem validacao por OCR
- Materias nao tributarias do edital (Contabilidade, Auditoria, TI): ainda ausentes

QA themes (3 relacionados):
1) CTN: obrigacao tributaria e credito tributario
2) CTE/RCTE (ICMS GO): creditos e obrigacoes acessorias
3) PAT (Lei 16.469 + Lei 23.130 + manual): impugnacao, recursos, prazos

QA execution status:
- PENDING (aguardando OCR para IPVA/ITCD e execucao do prompt de QA com PASS/FAIL)

Next actions:
- Rodar OCR nos PDFs com texto nao extraivel (IPVA e ITCD).
- Executar o QA (3 perguntas) e registrar PASS/FAIL.
