---
status: historical
owner: tuliust
last_verified: 2026-11-30
---

# Acervo histórico — EVENTOHC

Preservadas 111 versões Markdown únicas por objeto Git, em arquivos .original, evitando que o auditor interprete links históricos como contratos ativos. [Manifesto de objetos Git](MANIFESTO_GIT_BLOBS.tsv) contém hash, tamanho, ref e caminho originais. As cópias são exatas por blob; não editar a codificação. Links relativos internos dos originais se interpretam na ref/caminho de origem. Contratos generated, runbooks especializados e ADRs mantêm seus caminhos ativos; referências de compatibilidade permanecem onde exigidas por metadados e automação. Os originais privados do Drive permanecem na origem; não publicar dados privados ou segredos. [Manifesto SHA-256](MANIFESTO_SHA256.txt) cobre 111/111 arquivos. Os bytes foram recuperados da referência original, com tamanho e SHA-1 Git recalculados e comparados com a árvore; cada cópia no acervo usa o mesmo blob. Para verificação local futura, executar sha256sum -c MANIFESTO_SHA256.txt a partir de docs/historico, ou Get-FileHash no PowerShell.
