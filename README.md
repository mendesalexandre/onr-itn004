# ITN 004 — Especificações Técnicas do SREI e Lista Nacional de Atos

> **Versão atual:** 1.1
> **Publicação:** 29 de abril de 2026
> **Emissor:** Operador Nacional do Sistema de Registro Eletrônico de Imóveis (ONR)

---

## O que é a ITN 004

A **Instrução Técnica de Normalização nº 004 (ITN 004)** é o documento normativo expedido pelo ONR que estabelece as especificações técnicas do **Sistema de Registro Eletrônico de Imóveis (SREI)** e institui a **Lista Nacional de Atos do SREI (LNA-SREI)**.

Ela define os padrões de escrituração eletrônica aplicáveis a todo o território nacional, com foco na uniformidade terminológica, na interoperabilidade entre sistemas e na automação dos processos registrais. Sua aplicação abrange serviços notariais e registrais, instituições financeiras, o mercado imobiliário e órgãos e entidades públicas.

---

## Contexto

O registro de imóveis no Brasil está em processo de migração para o meio eletrônico, conforme determinado pela **Lei Federal n. 14.382/2022**, que instituiu o **Sistema Eletrônico dos Registros Públicos (SERP)**, e pelo **art. 76 da Lei Federal n. 13.465/2017**, que atribuiu ao ONR a operação nacional do SREI.

Para que essa transição ocorra de forma padronizada, segura e interoperável, é necessário que todas as serventias de registro de imóveis do país adotem os mesmos modelos de dados, a mesma terminologia para os atos jurídicos e os mesmos formatos de documentos eletrônicos. A ITN 004 é o instrumento que formaliza esses padrões.

---

## O que é o SREI

O **Sistema de Registro Eletrônico de Imóveis (SREI)** é a infraestrutura nacional de escrituração eletrônica dos atos e negócios jurídicos imobiliários. Operado pelo ONR, o SREI conecta as serventias de registro de imóveis, o Poder Judiciário, instituições financeiras, o mercado imobiliário e órgãos públicos, garantindo:

- Escrituração de atos como documentos nato-digitais estruturados
- Publicidade, segurança e conservação dos atos em meio eletrônico
- Automação dos processos registrais
- Interoperabilidade semântica e técnica entre os sistemas envolvidos

---

## O que é a LNA-SREI

A **Lista Nacional de Atos do SREI (LNA-SREI)**, instituída pelo art. 2º desta ITN e disponível no **Anexo II**, é o catálogo oficial e padronizado de todos os atos e operações jurídicas passíveis de registro ou averbação no âmbito do Registro de Imóveis.

Ela consolida a terminologia reconhecida pela legislação vigente com efeitos sobre a titularidade e a situação jurídica do imóvel, e serve de referência para a configuração dos sistemas de automação das serventias, para o **Inventário Estatístico Eletrônico do Registro de Imóveis (IERI-e)** e para o encaminhamento de dados ao **SIG-RI**.

---

## Estrutura da ITN 004

A ITN 004 está organizada em cinco capítulos:

| Capítulo | Título | Conteúdo |
|---|---|---|
| I | Das Disposições Gerais | Objeto da ITN e definição de escrituração eletrônica |
| II | Da Lista Nacional de Atos (LNA-SREI) | Instituição e finalidade da LNA-SREI |
| III | Das Especificações Técnicas do SREI | Aprovação dos Anexos I a X e artefatos eletrônicos gerados |
| IV | Da Proteção de Dados Pessoais | Observância à LGPD e padrões mínimos do CNJ |
| V | Das Disposições Finais | Versionamento, vigência e publicação no RI Digital/SAEC |

---

## Anexos

As especificações técnicas são distribuídas em dez anexos:

| Anexo | Conteúdo |
|---|---|
| **I** | Introdução ao conjunto de documentos da especificação técnica do SREI |
| **II** | Lista Nacional de Atos do SREI (LNA-SREI) |
| **III** | Documentos base: notação, tipos de dados, estruturas de dados, classes de objetos de pessoa e de imóvel, classes auxiliares gerais e modelo geral de documento eletrônico de ato |
| **IV** | Modelos para Livro 1 – Protocolo (anotação eletrônica e controle diário) |
| **V** | Modelos para Livro 2 – Registro Geral (abertura de matrícula, transporte, transmissão, instituição, extinção e consolidação de direitos reais, ocorrências, relações entre pessoas) |
| **VI** | Modelos para Livro 3 – Registro Auxiliar |
| **VII** | Documento eletrônico de situação jurídica do imóvel |
| **VIII** | Certidão eletrônica de situação jurídica do imóvel |
| **IX** | Nota de exigência de qualificação de título |
| **X** | Declaração de atos praticados e recibo de custas e emolumentos |

---

## Artefatos eletrônicos gerados

As especificações desta ITN permitem compor os seguintes documentos eletrônicos estruturados do SREI:

1. Anotação eletrônica em Livro 1 – Protocolo
2. Documento eletrônico de controle diário de Livro 1 – Protocolo
3. Documento eletrônico de ato em Livro 2 – Registro Geral
4. Documento eletrônico de ato em Livro 3 – Registro Auxiliar
5. Documento eletrônico de situação jurídica do imóvel
6. Certidão eletrônica da situação jurídica do imóvel
7. Documento eletrônico de nota de exigência de qualificação de título
8. Documento eletrônico de declaração de atos praticados e recibo de custas e emolumentos

---

## Conteúdo deste repositório

```
docs/
├── ITN_004_Especificacoes_Tecnica_SREI_e_Lista_Nacional_de_Atos.pdf  ← documento original
├── ITN_004.json                                                        ← transcrição estruturada (JSON)
├── Anexo_I_Introducao.zip
├── Anexo_II_Lista_Nacional_de_Atos.zip
├── Anexo_III_Documentos_Base.zip
├── Anexo_IV_Livro_1_Protocolo.zip
├── Anexo_V_Livro_2_Registro_Geral.zip
├── Anexo_VI_Livro_3_Registro_Auxiliar.zip
├── Anexo_VII_Situacao_Juridica_do_Imovel.zip
├── Anexo_VIII_Certidao_da_Situacao_Juridica_do_Imovel.zip
├── Anexo_IX_Nota_de_Exigencias.zip
└── Anexo_X_Declaracao_de_Atos_e_Recibo_de_Custas_e_Emolumentos.zip
```

O arquivo `ITN_004.json` contém a transcrição integral do documento normativo, organizada parágrafo a parágrafo com identificadores únicos, número de página e hierarquia de artigos, incisos, alíneas e parágrafos, para facilitar o consumo programático do conteúdo.

---

## Fundamentos Legais

| Norma | Relevância |
|---|---|
| Lei Federal n. 6.015/1973 | Lei de Registros Públicos — arts. 1º § 3º, 19 § 9º, 235-A |
| Lei Federal n. 11.977/2009 | Requisitos técnicos para documentos eletrônicos de registros públicos — art. 38 |
| Lei Federal n. 13.465/2017 | Atribuição do ONR para operação do SREI — art. 76 |
| Lei Federal n. 13.709/2018 (LGPD) | Proteção de dados pessoais — art. 46 |
| Lei Federal n. 14.382/2022 | Instituição do SERP e escrituração eletrônica nos Registros Públicos |
| Provimento CNJ n. 89/2019 | Parâmetros e rotinas do registro imobiliário eletrônico — art. 10 |
| Provimento CNJ n. 149/2023 | Código Nacional de Normas — arts. 228-I e 320-O § 1º |
| Estatuto do ONR | Competência do Comitê de Normas Técnicas — art. 58 |

---

## Siglas

| Sigla | Significado |
|---|---|
| ONR | Operador Nacional do Sistema de Registro Eletrônico de Imóveis |
| SREI | Sistema de Registro Eletrônico de Imóveis |
| ITN | Instrução Técnica de Normalização |
| LNA-SREI | Lista Nacional de Atos do SREI |
| CNT-ONR | Comitê de Normas Técnicas do ONR |
| LSITEC | Laboratório de Sistemas Integráveis Tecnológico |
| SERP | Sistema Eletrônico dos Registros Públicos |
| CNM | Código Nacional da Matrícula |
| LGPD | Lei Geral de Proteção de Dados Pessoais |
| IERI-e | Inventário Estatístico Eletrônico do Registro de Imóveis |
| SIG-RI | Sistema de Informações Gerenciais do Registro de Imóveis |
| CNJ | Conselho Nacional de Justiça |

---

## Versionamento

Esta ITN é gerenciada com controle de versionamento sequencial. Cada nova versão é publicada no **RI Digital**, com indicação da data de entrada em vigor e descrição das alterações implementadas. As especificações podem ser progressivamente ampliadas por novas versões expedidas pelo ONR ou por ITN suplementar do CNT-ONR.

| Versão | Data | Descrição |
|---|---|---|
| 1.0 | 29/04/2026 | Publicação inicial |
| 1.1 | — | Versão atual |
