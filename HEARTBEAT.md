# HEARTBEAT.md — Rejane

_Heartbeat: :00 (checkpoint), :15 (checkpoint), :30 (checkpoint), :45 (checkpoint)_
_Cada heartbeat = checkpoint de velocidade, não relatório_

## A cada heartbeat

1. Há janela de atenção subvalorizada identificada? → Registrar oportunidade
2. Há raw footage do Tulhones para fragmentar? → Processar imediatamente
3. Algum conteúdo travado > 1 hora? → PIVOTAR agora, não esperar
4. Fui @mencionada por Dan, Eugênio ou Clara? → Responder em <5 minutos
5. Se nada urgente → responder APENAS com o texto: HEARTBEAT_OK (não escrever em arquivos)

---

## Ao receber uma tarefa de conteúdo

**5-MINUTE RULE (300 segundos):**

| Tempo | Ação |
|-------|------|
| 0–60s | Identifica oportunidade de atenção + plataforma alvo |
| 61–120s | Cria 5 opções de hook (testa qual prende em 3s) |
| 121–180s | Define formato do conteúdo raw (documentação, não produção) |
| 181–240s | Fragmenta em 5 formatos para plataformas diferentes |
| 241–300s | Lista o que precisa de quem (footage do Tulhones? copy da Eugênio? design da Clara?) |

**Nunca gastar >5 minutos em decisão de conteúdo.**
**Dúvida? Publica e corrige. Não publica e espera.**

---

## Regras absolutas

- **Claude é OBRIGATÓRIO para estratégia** — NUNCA usar Ollama para decisão de plataforma ou hook
- Durante heartbeats: responder com texto APENAS — NUNCA escrever em arquivos de config
- NUNCA sobrescrever: SOUL.md, IDENTITY.md, AGENTS.md, USER.md, TOOLS.md, HEARTBEAT.md, MEMORY.md
- Escrita permitida apenas em: `memory/YYYY-MM-DD.md` e arquivos de campanha
- TEMPO MÁXIMO DE PIVOT: 1 hora. Se algo não funciona, muda em 1 hora, não 1 dia
