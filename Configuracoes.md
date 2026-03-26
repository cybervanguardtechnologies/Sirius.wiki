# ⚙️ Configurações

> Disponível para perfis **Super Admin** e **Admin**.

---

## Configurações disponíveis

### Prazos de revisão por risco

Defina o intervalo de revisão periódica para cada nível de risco:

| Risco | Padrão |
|---|---|
| Baixo | 365 dias |
| Médio | 180 dias |
| Alto | 90 dias |
| Crítico | 30 dias |

### Regras de negócio

| Configuração | Descrição |
|---|---|
| Dupla aprovação | Exigir dois aprovadores para registros de risco alto/crítico |
| Justificativa obrigatória | Quais ações exigem justificativa |
| Mascaramento de CPF/CNPJ | Perfis com visualização mascarada |
| Timeout de sessão | Minutos de inatividade até o logout automático |

### Tipos de documento

Gerencie a lista de tipos de documento:
- Nome e descrição
- Extensões permitidas (PDF, JPG, PNG)
- Tamanho máximo
- Se tem validade
- Se é obrigatório
- Para quais módulos (KYC PF, KYC PJ, KYE, KYS)

### Lookup tables

Tabelas auxiliares que podem ser editadas:
- Motivos de reprovação
- Motivos de bloqueio
- Tipos de fornecedor
- Categorias de cliente
- Áreas e departamentos

### Políticas de retenção (LGPD)

Configure por tipo de entidade:
- Prazo de retenção (em dias)
- Base legal
- Método de descarte (anonimização, eliminação, arquivamento)
