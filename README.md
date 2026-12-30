# 📊 DATASUS - Tabela Unificada SIGTAP

[![Sync Status](https://github.com/RenatoKR/SIGTAP/actions/workflows/sync-datasus.yml/badge.svg)](https://github.com/RenatoKR/SIGTAP/actions/workflows/sync-datasus.yml)
[![Última Atualização](https://img.shields.io/badge/última%20atualização-2026--12--30-blue)](https://github.com/RenatoKR/SIGTAP/commits/main)

Repositório automatizado com mirror dos arquivos da **Tabela Unificada do Sistema de Gerenciamento da Tabela de Procedimentos (SIGTAP)** do DATASUS.

## 📦 Tabelas Unificadas (Últimos 6 Meses)

> **Total:** 6 arquivos | **Tamanho:** 13M

| Arquivo | Período | Tamanho | Download |
|---------|---------|---------|----------|
| `TabelaUnificada_202612_v2612301205.zip` | Dezembro/2026 | 2.1M | [⬇️ Download](https://github.com/RenatoKR/SIGTAP/raw/main/tabelas/TabelaUnificada_202612_v2612301205.zip) |
| `TabelaUnificada_202611_v2612231724.zip` | Novembro/2026 | 2.1M | [⬇️ Download](https://github.com/RenatoKR/SIGTAP/raw/main/tabelas/TabelaUnificada_202611_v2612231724.zip) |
| `TabelaUnificada_202610_v2612231715.zip` | Outubro/2026 | 2.1M | [⬇️ Download](https://github.com/RenatoKR/SIGTAP/raw/main/tabelas/TabelaUnificada_202610_v2612231715.zip) |
| `TabelaUnificada_202609_v2612231544.zip` | Setembro/2026 | 2.1M | [⬇️ Download](https://github.com/RenatoKR/SIGTAP/raw/main/tabelas/TabelaUnificada_202609_v2612231544.zip) |
| `TabelaUnificada_202608_v2612231540.zip` | Agosto/2026 | 2.1M | [⬇️ Download](https://github.com/RenatoKR/SIGTAP/raw/main/tabelas/TabelaUnificada_202608_v2612231540.zip) |
| `TabelaUnificada_202607_v2612221837.zip` | Julho/2026 | 2.1M | [⬇️ Download](https://github.com/RenatoKR/SIGTAP/raw/main/tabelas/TabelaUnificada_202607_v2612221837.zip) |

## 📄 Notas Técnicas

> **Total:** 228 documentos

Todas as notas técnicas disponíveis estão na pasta [`notastecnicas/`](./notastecnicas/)

### Últimas Notas

- [`nota_tecnica_cgsi_sigtap_2026_12.pdf`](https://github.com/RenatoKR/SIGTAP/blob/main/notastecnicas/nota_tecnica_cgsi_sigtap_2026_12.pdf)
- [`nota_tecnica_cgsi_sigtap_2026_11.pdf`](https://github.com/RenatoKR/SIGTAP/blob/main/notastecnicas/nota_tecnica_cgsi_sigtap_2026_11.pdf)
- [`nota_tecnica_cgsi_sigtap_2026_10.pdf`](https://github.com/RenatoKR/SIGTAP/blob/main/notastecnicas/nota_tecnica_cgsi_sigtap_2026_10.pdf)
- [`nota_tecnica_cgsi_sigtap_2026_09.pdf`](https://github.com/RenatoKR/SIGTAP/blob/main/notastecnicas/nota_tecnica_cgsi_sigtap_2026_09.pdf)
- [`nota_tecnica_cgsi_sigtap_2026_08.pdf`](https://github.com/RenatoKR/SIGTAP/blob/main/notastecnicas/nota_tecnica_cgsi_sigtap_2026_08.pdf)

## 📖 Sobre o SIGTAP

A Tabela Unificada do SIGTAP contém:
- Procedimentos médicos e odontológicos
- Medicamentos e OPM (Órteses, Próteses e Materiais Especiais)
- Valores de reembolso do SUS
- CID-10 e compatibilidades
- Habilitações e classificações

## 🔄 Atualização Automática

Este repositório é atualizado **diariamente às 5h (horário de Brasília)** via GitHub Actions.

**Fonte oficial:** [FTP DATASUS](ftp://ftp2.datasus.gov.br/pub/sistemas/tup/downloads/)

## 💻 Como Usar

### Download via wget/curl
```bash
# Última tabela disponível
wget https://github.com/RenatoKR/SIGTAP/raw/main/tabelas/TabelaUnificada_202601_v2601221740.zip
```

### Clone do repositório
```bash
git clone https://github.com/RenatoKR/SIGTAP.git
cd SIGTAP/tabelas
```

### GitHub API (programático)
```bash
curl -s https://api.github.com/repos/RenatoKR/SIGTAP/contents/tabelas | jq -r '.[].download_url'
```

## 📊 Estrutura dos Arquivos

```
SIGTAP/
├── tabelas/                    # Tabelas unificadas (6 mais recentes)
│   └── TabelaUnificada_*.zip
└── notastecnicas/              # Documentação técnica oficial
    └── *.pdf
```

## ⚖️ Licença e Dados Públicos

Os dados são de **domínio público** e mantidos pelo Ministério da Saúde do Brasil.
Este repositório apenas facilita o acesso aos arquivos oficiais.

---

<div align="center">

**🤖 Atualizado automaticamente** | Última execução: 2026-12-30 12:57:23 BRT

</div>
