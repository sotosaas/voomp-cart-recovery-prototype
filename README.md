# Protótipo - Painel de Recuperação de Carrinho Abandonado

## Visão Geral

Este protótipo HTML representa o painel de gerenciamento do **Serviço de Recuperação de Carrinho Abandonado** para o Voomp Creators Admin, construído fielmente ao **Facelift Design System**.

## Como Visualizar

Abra o arquivo `index.html` em qualquer navegador moderno. O protótipo é interativo e permite navegar entre todas as telas usando a barra de navegação fixa na parte inferior.

## Telas Incluídas

| # | Tela | Descrição |
|---|------|-----------|
| 1 | **Estado Vazio** | Onboarding inicial quando não há automações criadas |
| 2 | **Criar - Passo 1** | Seleção do produto para recuperação |
| 3 | **Criar - Passo 2** | Configuração dos canais (WhatsApp + E-mail) |
| 4 | **Criar - Passo 3** | Configuração da cadência (até 3 follow-ups) |
| 5 | **Criar - Passo 4** | Revisão e confirmação |
| 6 | **Lista de Automações** | Visão geral com métricas e tabela |
| 7 | **Detalhes da Automação** | Métricas detalhadas, configuração e histórico |
| 8 | **Editar Automação** | Formulário de edição |
| 9 | **Modal de Exclusão** | Confirmação de exclusão |

## Design System Implementado

### Componentes Utilizados

| Componente | Localização no DS | Implementação |
|------------|-------------------|---------------|
| **Button** | `src/components/atoms/Button` | Variants: primary (orange-500), outline, ghost, link, destructive |
| **Input** | `src/components/atoms/Input` | Height 40px, bg-white, focus ring orange |
| **Select** | `src/components/atoms/Select` | Dropdown com chevron icon |
| **Switch** | `src/components/atoms/Switch` | Radix-style, checked=orange-500 |
| **Badge** | `src/components/atoms/Badge` | Rounded-full, variants: success, warning, error, info, default, orange |
| **Typography** | `src/components/atoms/Typography` | heading1-4, paragraph, small, muted |
| **BigNumberCard** | `src/components/molecules/BigNumberCard` | Card de métricas com title, value, subtitle |
| **EmptyCard** | `src/components/molecules/EmptyCard` | Border dashed, estado vazio |
| **DataTable** | `src/components/organisms/DataTable` | Header gray-50, hover states |
| **Tabs** | `src/components/ui/tabs` | Muted background, active=white+orange text |
| **Dialog** | `src/components/ui/dialog` | Modal com overlay, close button |

### Tokens de Cor (globals.css)

```css
/* Primary Orange */
--color-orange-500: oklch(74.128% 0.18082 56.25);  /* Principal */
--color-orange-50: oklch(97% 0.05 56.25);          /* Background leve */

/* Semantic */
--success: #10b981;
--warning: #f59e0b;
--error: #ef4444;
--info: #3b82f6;

/* Grays */
--gray-50 to --gray-900 (Tailwind scale)

/* Radius */
--radius-md: calc(0.5rem - 2px);
--radius-lg: 0.75rem;
```

## Regras de Negócio Implementadas

O protótipo incorpora visualmente as 59 regras de negócio extraídas da documentação do Confluence:

### Elegibilidade (RN-EL)
- ✅ RN-EL-01: Apenas produtos ativos com checkout habilitado
- ✅ RN-EL-02: Carrinhos com dados de contato válidos
- ✅ RN-EL-03: Cliente não pode ter optado por opt-out

### Cadência (RN-CA)
- ✅ RN-CA-01: Máximo de 3 follow-ups por abandono
- ✅ RN-CA-02: Interrupção automática se cliente converter
- ✅ RN-CA-03: Intervalos configuráveis entre mensagens

### Canais (RN-WA, RN-EM)
- ✅ RN-WA-01: WhatsApp: horário 09h às 23h30 (Brasília)
- ✅ RN-EM-01: E-mail: horário 09h às 18h (Brasília)
- ✅ Ambos canais podem ser usados simultaneamente

### Atribuição (RN-AT)
- ✅ RN-AT-01: Janela de atribuição de 168 horas (7 dias)
- ✅ RN-AT-02: Atribuição direta (clique no link)
- ✅ RN-AT-03: Atribuição assistida (recebeu mensagem mas converteu por outro caminho)

### Tracking (RN-TR)
- ✅ Preservação de UTM parameters
- ✅ Contagem de TPV (Total Payment Volume)
- ✅ Métricas por canal

## Métricas Exibidas

### Dashboard Principal
- **Valor Recuperado**: TPV total atribuído ao serviço
- **Vendas Recuperadas**: Quantidade (diretas + assistidas)
- **Mensagens Enviadas**: Total WhatsApp + E-mail
- **Taxa de Conversão**: % de recuperações sobre abandonos

### Detalhes da Automação
- Desempenho por período (7, 30, 90 dias)
- Breakdown por canal (enviadas, abertas, cliques)
- Histórico de envios com status individual

## Referências

- **Jornada Hotmart**: Screenshots e documentação em `../README.md`
- **Design System**: Repositório `cogna-voomp/voomp-creators-adm`
- **Regras de Negócio**: Confluence VP2 folder 3604349003

## Próximos Passos

1. **Validação com Product**: Revisar fluxos e regras de negócio
2. **Validação com Design**: Garantir fidelidade ao DS Facelift
3. **Implementação**: Converter para React com componentes reais do DS
4. **Integração**: Conectar com APIs do serviço de recuperação

---

*Protótipo criado em Dezembro/2024 como referência para implementação do Painel de Recuperação de Carrinho Abandonado no Voomp Creators Admin.*
