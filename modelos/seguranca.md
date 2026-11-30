# Documento de Segurança · [Nome do projeto]

**Versão:** 1 · **Data:** [DD/MM/AAAA] · **Status:** em revisão

> O Documento de Segurança responde **o que protegemos, contra quem e como provamos**. Cada controle
> aponta o `arquivo:linha` que o implementa ou a tarefa do Plano que falta. Arquitetura no
> [TRD](trd.md), dados no [Schema](schema.md). Os 23 controles são os da revisão de 27/11/2026 (ADR
> 0009 da `march-v2`). Controle que não se aplica diz "não se aplica" e o porquê, numa linha.

## 1. Ativos e ameaças

| Ativo | Quem ataca ou erra | Como | Impacto |
| --- | --- | --- | --- |
| [Dado de cliente, credencial, conta de anúncio, tela] | [Visitante, cliente de outro espaço, agente com texto plantado, ex-funcionário] | [Caminho] | [O que se perde] |

## 2. Os 23 controles

Estado: **Feito** (com `arquivo:linha` e o teste), **Parcial** (o que falta), **Falta** (a tarefa do
Plano) ou **Não se aplica** (o porquê).

| # | Controle | Estado | Onde | Teste |
| --- | --- | --- | --- | --- |
| 1 | Autenticação | | | |
| 2 | Autorização | | | |
| 3 | OAuth/SSO | | | |
| 4 | MFA | | | |
| 5 | Hash | | | |
| 6 | Cripto em repouso | | | |
| 7 | Cripto em trânsito | | | |
| 8 | Mascaramento | | | |
| 9 | Validação | | | |
| 10 | SQL injection | | | |
| 11 | XSS | | | |
| 12 | Upload | | | |
| 13 | Rate limiting | | | |
| 14 | CORS | | | |
| 15 | Versionamento | | | |
| 16 | Erros internos | | | |
| 17 | Segredos | | | |
| 18 | Dependências | | | |
| 19 | DDoS | | | |
| 20 | Firewall | | | |
| 21 | Logging | | | |
| 22 | Alerta suspeito | | | |
| 23 | Trilha de auditoria | | | |

E os controles próprios do projeto (agente de IA, espaço vendido, contêiner), na mesma forma.

## 3. Segredos

| Segredo | Onde mora | Quem lê | Rotação | Como trocar |
| --- | --- | --- | --- | --- |
| [Nome, nunca o valor] | [`.env` 600, sops/age, cofre] | [Serviço] | [6 a 12 meses] | [Passo, digitado pela pessoa no terminal] |

Regras: nunca no Git, no chat, em issue ou no log; o agente não faz login nem lê o terminal depois de
um `setup-token`; o comando com segredo vai em texto para a pessoa rodar.

## 4. LGPD

| Dado | Titular | Base legal | Papel da March | Retenção | Saída do titular |
| --- | --- | --- | --- | --- | --- |
| [Dado] | [Quem] | [Contrato, legítimo interesse, consentimento] | [Controladora ou operadora] | [Prazo] | [Como pede e em quanto tempo] |

RIPD quando houver dado de terceiro em volume ou perfil; o aval é do Emerson (sem advogado, ADR 0047
do `dados`).

## 5. Resposta a incidente

1. **Detectar:** qual alerta dispara (controle 22) e onde chega.
2. **Conter:** o que desligar primeiro (token, rota, contêiner), e quem pode.
3. **Avaliar:** dado exposto, titulares, espaços.
4. **Avisar:** cliente em 24 h; ANPD em 3 dias úteis quando houver risco ao titular.
5. **Registrar:** a linha no registro de incidentes (5 anos) e a tarefa que fecha a causa.

## 6. Como testar

| Conjunto | Comando | Quando |
| --- | --- | --- |
| Segredo | gitleaks no gancho e no CI, em todo o histórico | Todo commit e todo push |
| Dependências | `pip-audit`, `npm audit`, Trivy na imagem | `npm test` e toda semana |
| Controles | O conjunto "Segurança" do projeto (um teste por controle Feito) | Antes de cada troca e no CI |
| Conferência | Ler cada `arquivo:linha` desta tabela contra o código | A cada versão deste documento |
