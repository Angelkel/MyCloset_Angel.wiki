
# 📋 Plano e Estratégia de Testes - My Closet Angel

Baseado na **ISO-29119-3**.  

---

## Casos de Teste

> ⚠️ **Legenda Prioridade**
> - 🔴 Alta  
> - 🟠 Média  
> - 🟢 Baixa  

---

### CT01 - Listar mensagens com perfil, nome, data, hora e canal 🔴
- **Rastreabilidade:** Listar mensagens com perfil, nome, data, hora e canal  
- **Pré-Condições:** Usuário logado e com mensagens cadastradas no sistema.  

**Passos:**
| Passo | Ação | Resultado Esperado |
|-------|------|------------------|
| 1 | Acessar o painel esquerdo do sistema | Lista de mensagens exibida com ícone, nome, data, hora e canal |

**Pós-Condições:** Lista de mensagens permanece carregada no painel esquerdo.

---

### CT02 - Filtro por Canal - WhatsApp 🔴
- **Rastreabilidade:** US02 - Filtro por Canal  
- **Pré-Condições:** Usuário logado com mensagens disponíveis em múltiplos canais.  

**Passos:**
| Passo | Ação | Resultado Esperado |
|-------|------|------------------|
| 1 | Selecionar WhatsApp no combo de canais | Apenas mensagens do WhatsApp são exibidas |

**Pós-Condições:** Mensagens filtradas corretamente para o canal WhatsApp.

---

### CT03 - Filtro por Canal - E-mail 🔴
- **Rastreabilidade:** US02 - Filtro por Canal  
- **Pré-Condições:** Usuário logado com mensagens disponíveis em múltiplos canais.  

**Passos:**
| Passo | Ação | Resultado Esperado |
|-------|------|------------------|
| 1 | Selecionar E-mail no combo de canais | Apenas mensagens do E-mail são exibidas |

**Pós-Condições:** Mensagens filtradas corretamente para o canal E-mail.

---

### CT04 - Filtro por Canal - Instagram 🔴
- **Rastreabilidade:** US02 - Filtro por Canal  
- **Pré-Condições:** Usuário logado com mensagens disponíveis em múltiplos canais.  

**Passos:**
| Passo | Ação | Resultado Esperado |
|-------|------|------------------|
| 1 | Selecionar Instagram no combo de canais | Apenas mensagens do Instagram são exibidas |

**Pós-Condições:** Mensagens filtradas corretamente para o canal Instagram.

---

### CT05 - Filtro por Canal - Telegram 🔴
- **Rastreabilidade:** US02 - Filtro por Canal  
- **Pré-Condições:** Usuário logado com mensagens disponíveis em múltiplos canais.  

**Passos:**
| Passo | Ação | Resultado Esperado |
|-------|------|------------------|
| 1 | Selecionar Telegram no combo de canais | Apenas mensagens do Telegram são exibidas |

**Pós-Condições:** Mensagens filtradas corretamente para o canal Telegram.

---

### CT06 - Filtro por Status - Concluídas 🟠
- **Rastreabilidade:** US03 - Filtro por Status  
- **Pré-Condições:** Mensagens cadastradas com diferentes status.  

**Passos:**
| Passo | Ação | Resultado Esperado |
|-------|------|------------------|
| 1 | Selecionar Concluídas no combo de status | Apenas mensagens com status 'Concluídas' são exibidas |

**Pós-Condições:** Lista exibe somente mensagens concluídas.

---

### CT07 - Filtro por Status - Em Andamento 🟠
- **Rastreabilidade:** US03 - Filtro por Status  
- **Pré-Condições:** Mensagens cadastradas com diferentes status.  

**Passos:**
| Passo | Ação | Resultado Esperado |
|-------|------|------------------|
| 1 | Selecionar Em Andamento no combo de status | Apenas mensagens com status 'Em andamento' são exibidas |

**Pós-Condições:** Lista exibe somente mensagens em andamento.

---

### CT08 - Selecionar mensagem na lista 🔴
- **Rastreabilidade:** US04 - Seleção de Mensagem  
- **Pré-Condições:** Mensagens disponíveis no painel esquerdo.  

**Passos:**
| Passo | Ação | Resultado Esperado |
|-------|------|------------------|
| 1 | Clicar em uma mensagem da lista | Chat correspondente é carregado no painel direito |

**Pós-Condições:** Chat permanece aberto no painel direito.

---

### CT09 - Selecionar mensagem pelo ícone do canal 🔴
- **Rastreabilidade:** US04 - Seleção de Mensagem  
- **Pré-Condições:** Mensagens disponíveis no painel esquerdo.  

**Passos:**
| Passo | Ação | Resultado Esperado |
|-------|------|------------------|
| 1 | Clicar no ícone do canal de uma mensagem | Chat correspondente é carregado no painel direito |

**Pós-Condições:** Chat permanece aberto no painel direito.

---

### CT10 - Finalizar atendimento com botão Concluir 🔴
- **Rastreabilidade:** US05 - Botão Concluir  
- **Pré-Condições:** Mensagem em andamento selecionada.  

**Passos:**
| Passo | Ação | Resultado Esperado |
|-------|------|------------------|
| 1 | Clicar no botão 'Concluir' | Exibe 'Atendimento finalizado' e altera status |

**Pós-Condições:** Mensagem passa a constar apenas como concluída.

---

### CT11 - Mensagem desaparece do filtro Em Andamento após concluir 🔴
- **Rastreabilidade:** US05 - Botão Concluir  
- **Pré-Condições:** Mensagem em andamento selecionada.  

**Passos:**
| Passo | Ação | Resultado Esperado |
|-------|------|------------------|
| 1 | Após concluir, selecionar filtro 'Em Andamento' | Mensagem não aparece mais nesse filtro |

**Pós-Condições:** Mensagem visível apenas em 'Concluídas'.

---

### CT12 - Devolver mensagem à fila com botão Em Andamento 🟠
- **Rastreabilidade:** US06 - Botão Em Andamento  
- **Pré-Condições:** Mensagem em andamento selecionada.  

**Passos:**
| Passo | Ação | Resultado Esperado |
|-------|------|------------------|
| 1 | Clicar no botão 'Em Andamento' | Exibe 'Atendimento em andamento' e mensagem retorna à listagem ativa |

**Pós-Condições:** Mensagem reaberta permanece listada como em andamento.

---

### CT13 - Mensagem permanece no filtro Em Andamento 🟠
- **Rastreabilidade:** US06 - Botão Em Andamento  
- **Pré-Condições:** Mensagem marcada como em andamento.  

**Passos:**
| Passo | Ação | Resultado Esperado |
|-------|------|------------------|
| 1 | Selecionar filtro 'Em Andamento' | Mensagem reaberta continua listada |

**Pós-Condições:** Mensagem visível em 'Em Andamento', após realizar consulta pelo filtro.

---

### CT14 - Limite de caracteres no campo de resposta 🔴
- **Rastreabilidade:** US07 - Campo de Resposta  
- **Pré-Condições:** Chat aberto no painel direito.  

**Passos:**
| Passo | Ação | Resultado Esperado |
|-------|------|------------------|
| 1 | Inserir texto acima de 255 caracteres no campo de resposta | Sistema impede a inserção de mais de 255 caracteres |

**Pós-Condições:** Mensagem respeita limite de caracteres.

---

### CT15 - Botão enviar desativado quando campo está vazio 🔴
- **Rastreabilidade:** US08 - Botão Enviar  
- **Pré-Condições:** Chat aberto e campo de resposta vazio.  

**Passos:**
| Passo | Ação | Resultado Esperado |
|-------|------|------------------|
| 1 | Observar botão de enviar com campo vazio | Botão permanece desativado |

**Pós-Condições:** Botão só se ativa após preenchimento do campo.

---

### CT16 - Ativar botão e enviar mensagem 🔴
- **Rastreabilidade:** US08 - Botão Enviar  
- **Pré-Condições:** Chat aberto e campo de resposta preenchido.  

**Passos:**
| Passo | Ação | Resultado Esperado |
|-------|------|------------------|
| 1 | Digitar texto no campo de resposta | Botão de enviar é ativado |
| 2 | Clicar no botão de enviar | Mensagem é enviada e aparece no chat |

**Pós-Condições:** Mensagem registrada no chat com horário.
