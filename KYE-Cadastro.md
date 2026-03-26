# 👤 KYE — Cadastro de Colaboradores

## O que é o módulo KYE

O KYE (Know Your Employee) é usado para cadastrar, validar e monitorar os **colaboradores** da organização — funcionários CLT, terceiros, estagiários e temporários.

---

## Como cadastrar um colaborador

1. No menu lateral, clique em **KYE — Colaboradores**
2. Clique em **+ Novo Colaborador**
3. Preencha os campos:

### Dados do colaborador

| Campo | Obrigatório? | Exemplo |
|---|---|---|
| Nome completo | ✅ Sim | Ana Paula Rodrigues |
| CPF | ✅ Sim | 444.555.666-77 |
| Matrícula | ✅ Sim | EMP-001 (identificação interna) |
| Cargo | ✅ Sim | Analista de Compliance |
| Área / Departamento | Não | Jurídico |
| Data de admissão | ✅ Sim | 01/03/2022 |
| Tipo de vínculo | ✅ Sim | CLT, PJ, Estágio, Terceiro ou Temporário |
| E-mail | Não | ana@empresa.com |
| Telefone | Não | (11) 91111-2222 |

### Conflito de interesses

| Campo | Obrigatório? |
|---|---|
| Possui conflito de interesses? | ✅ Sim (marque Sim ou Não) |
| Descrição do conflito | Se Sim, descreva |

### PEP

| Campo | Obrigatório? |
|---|---|
| É PEP? | ✅ Sim |
| Descrição | Se Sim, descreva a relação |

> Um colaborador pode ser PEP se ele ou seu cônjuge ocupa cargo público relevante.

4. Preencha o **endereço** (opcional)
5. Clique em **Salvar**

---

## Validação

O sistema verifica automaticamente:
- CPF válido
- Matrícula não duplicada no mesmo tenant

---

## Aprovação de colaborador

O fluxo é similar ao KYC:

1. Analista cria o cadastro (status: Rascunho)
2. Preenche dados e envia documentos
3. Encaminha para aprovação
4. Aprovador valida e aprova

---

## Informações adicionais

O KYE também registra:

- **Background check** — Verificações de antecedentes
- **Treinamentos obrigatórios** — Nome, data de conclusão, validade
- **Aceite de políticas** — Política aceita, data, versão
- **Data de desligamento** — Quando o colaborador sai da organização
