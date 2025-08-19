# 🎯 Plano e Estratégia de Testes – *My Closet Angel*  
📖 Baseado na **ISO-29119-3**

---

## 1. 🧵 Épico e Estimativa Geral de Esforço em Testes  

- ✨ **Épico:** Atendimento ao Cliente (multi-canal para loja de roupas femininas).  
- 📅 **Capacidade da Sprint (15 dias):** 120h  
- 🎯 **Critérios de Priorização:**  
  - 🔴 Funcionalidades críticas ao atendimento (seleção, resposta, status)  
  - 🟣 Cobertura mínima por canal  
  - 🟢 Garantia de usabilidade e estabilidade  

### ⏱️ Estimativa Geral de Esforço
- 📝 Planejamento Testes: **12h**  
- 🖱️ Testes Funcionais Manuais: **40h**  
- 🔍 Testes Exploratórios: **15h**  
- ⚙️ Testes Não-Funcionais: **8h**  
- 🤖 Automação: **20h**  
- 🐞 Reporte e registro de defeitos: **5h**  
- 🤝 Apoio ao time, refinamento e análise de defeitos, regressivo: **20h**

---

## 2. 📌 User Stories e Estimativa de Esforço em Testes  
*(considerando Testes Funcionais Manuais)*  

| 🆔 Código | 📖 Descrição | ⏱️ Esforço (h) |
|-----------|-------------|----------------|
| US01 | Listar mensagens com perfil, nome, data, hora e canal | 2 |
| US02 | Filtro por canal (WhatsApp, E-mail, Instagram, Telegram) | 8 |
| US03 | Filtro por status (Concluídas, Em Andamento) | 6 |
| US04 | Seleção de mensagem para carregar o chat | 4 |
| US05 | Botão "Concluir" finaliza atendimento e atualiza status | 6 |
| US06 | Botão "Em Andamento" devolve a mensagem à fila | 4 |
| US07 | Campo de resposta com limite de 255 caracteres | 6 |
| US08 | Botão de “enviar” com ícone de avião de papel – validação envio | 4 |

➡️ **Total:** 40h  
📌 **Buffer:** +20h (regressão, validação cruzada e QA contínuo)  

---

## 3. 🧪 Condições de Teste e Camadas  

### 📩 US01 - Listar mensagens  
- **CT01**: Usuário acessa o painel esquerdo → Lista exibida com ícone, nome, data, hora e canal.  

### 📡 US02 - Filtro por Canal  
- **CT02**: Selecionar **WhatsApp** → Apenas mensagens do WhatsApp exibidas.  
- **CT03**: Selecionar **E-mail** → Apenas mensagens de E-mail exibidas.  
- **CT04**: Selecionar **Instagram** → Apenas mensagens do Instagram exibidas.  
- **CT05**: Selecionar **Telegram** → Apenas mensagens do Telegram exibidas.  

### 📊 US03 - Filtro por Status  
- **CT06**: Selecionar **Concluídas** → Apenas mensagens concluídas.  
- **CT07**: Selecionar **Em Andamento** → Apenas mensagens em andamento.  

### 💬 US04 - Seleção de Mensagem  
- **CT08**: Clicar em uma mensagem → Chat carregado no painel direito.  
- **CT09**: Clicar no ícone do canal → Chat carregado no painel direito.  

### ✅ US05 - Botão "Concluir"  
- **CT10**: Clicar no botão **Concluir** → “Atendimento finalizado” + Status atualizado.  
- **CT11**: Mensagem desaparece do filtro "Em Andamento".  

### 🔄 US06 - Botão "Em Andamento"  
- **CT12**: Clicar em **Em Andamento** → “Atendimento em andamento”.  
- **CT13**: Mensagem permanece no filtro "Em Andamento".  

### ✍️ US07 - Campo de Resposta  
- **CT14**: Limite de **255 caracteres**.  

### 📨 US08 - Botão Enviar  
- **CT15**: Botão desativado → só ativa após digitar texto.  
- **CT16**: Botão ativado → envia mensagem com sucesso.  

---

## 4. 🔎 Missões de Teste Exploratório  

- 🎯 **Missão 1:** Explorar usabilidade do fluxo (abrir, responder, concluir).  
- 📡 **Missão 2:** Verificar comportamento em diferentes canais (WhatsApp, Telegram, E-mail, Instagram).  
- 🎨 **Missão 3:** Avaliar consistência do design e responsividade.  

---

## 5. ⚡ Testes Não-Funcionais  

| Tipo | Teste | ✅ Resultado Esperado |
|------|-------|------------------------|
| 🎨 Usabilidade | Clareza da interface e botões | Navegação intuitiva e agradável |
| 🌍 Compatibilidade | Navegadores (Chrome, Firefox, Edge, Safari) | Aparência e funcionalidade consistentes |

---

## 6. 🤖 Automação de Testes  

- **AT01**: Seleção de mensagem → Chat correto exibido.  
- **AT02**: Filtro por canal → Resultados corretos.  
- **AT03**: Filtro por status → Resultados corretos.  
- **AT04**: Campo de resposta respeita limite → Bloqueia após 255 caracteres.  
- **AT05**: Envio de mensagem → Mensagem aparece no chat.  

---

## 7. 🗂️ Mapeamento dos Dados de Teste  

| 📌 Dado | 🔖 Tipo | 👩 Responsável | 📊 Status |
|---------|---------|----------------|-----------|
| Usuária fictícia "Ana" | Cliente real | QA Team | Ativo |
| Canais integrados (WA/IG/TG) | Simulados | Dev Team | Ativo |
| Mensagens longas | Validação | QA Team | Ativo |
| Atendimento com emojis | Validação | QA Team | Ativo |

---

## 8. 🐞 Defeitos Conhecidos  

| 🆔 ID | ⚠️ Defeito | 🔧 Camada |
|-------|-----------|-----------|
| N/A   | -         | -         |
 Plano e Estratégia de Testes – *My Closet Angel*  
📖 Baseado na **ISO-29119-3**

---

## 1. 🧵 Épico e Estimativa Geral de Esforço em Testes  

- ✨ **Épico:** Atendimento ao Cliente (multi-canal para loja de roupas femininas).  
- 📅 **Capacidade da Sprint (15 dias):** 120h  
- 🎯 **Critérios de Priorização:**  
  - 🔴 Funcionalidades críticas ao atendimento (seleção, resposta, status)  
  - 🟣 Cobertura mínima por canal  
  - 🟢 Garantia de usabilidade e estabilidade  

### ⏱️ Estimativa Geral de Esforço
- 📝 Planejamento Testes: **12h**  
- 🖱️ Testes Funcionais Manuais: **40h**  
- 🔍 Testes Exploratórios: **15h**  
- ⚙️ Testes Não-Funcionais: **8h**  
- 🤖 Automação: **20h**  
- 🐞 Reporte e registro de defeitos: **5h**  
- 🤝 Apoio ao time, refinamento e análise de defeitos, regressivo: **20h**

---

## 2. 📌 User Stories e Estimativa de Esforço em Testes  
*(considerando Testes Funcionais Manuais)*  

| 🆔 Código | 📖 Descrição | ⏱️ Esforço (h) |
|-----------|-------------|----------------|
| US01 | Listar mensagens com perfil, nome, data, hora e canal | 2 |
| US02 | Filtro por canal (WhatsApp, E-mail, Instagram, Telegram) | 8 |
| US03 | Filtro por status (Concluídas, Em Andamento) | 6 |
| US04 | Seleção de mensagem para carregar o chat | 4 |
| US05 | Botão "Concluir" finaliza atendimento e atualiza status | 6 |
| US06 | Botão "Em Andamento" devolve a mensagem à fila | 4 |
| US07 | Campo de resposta com limite de 255 caracteres | 6 |
| US08 | Botão de “enviar” com ícone de avião de papel – validação envio | 4 |

➡️ **Total:** 40h  
📌 **Buffer:** +20h (regressão, validação cruzada e QA contínuo)  

---

## 3. 🧪 Condições de Teste e Camadas  

### 📩 US01 - Listar mensagens  
- **CT01**: Usuário acessa o painel esquerdo → Lista exibida com ícone, nome, data, hora e canal.  

### 📡 US02 - Filtro por Canal  
- **CT02**: Selecionar **WhatsApp** → Apenas mensagens do WhatsApp exibidas.  
- **CT03**: Selecionar **E-mail** → Apenas mensagens de E-mail exibidas.  
- **CT04**: Selecionar **Instagram** → Apenas mensagens do Instagram exibidas.  
- **CT05**: Selecionar **Telegram** → Apenas mensagens do Telegram exibidas.  

### 📊 US03 - Filtro por Status  
- **CT06**: Selecionar **Concluídas** → Apenas mensagens concluídas.  
- **CT07**: Selecionar **Em Andamento** → Apenas mensagens em andamento.  

### 💬 US04 - Seleção de Mensagem  
- **CT08**: Clicar em uma mensagem → Chat carregado no painel direito.  
- **CT09**: Clicar no ícone do canal → Chat carregado no painel direito.  

### ✅ US05 - Botão "Concluir"  
- **CT10**: Clicar no botão **Concluir** → “Atendimento finalizado” + Status atualizado.  
- **CT11**: Mensagem desaparece do filtro "Em Andamento".  

### 🔄 US06 - Botão "Em Andamento"  
- **CT12**: Clicar em **Em Andamento** → “Atendimento em andamento”.  
- **CT13**: Mensagem permanece no filtro "Em Andamento".  

### ✍️ US07 - Campo de Resposta  
- **CT14**: Limite de **255 caracteres**.  

### 📨 US08 - Botão Enviar  
- **CT15**: Botão desativado → só ativa após digitar texto.  
- **CT16**: Botão ativado → envia mensagem com sucesso.  

---

## 4. 🔎 Missões de Teste Exploratório  

- 🎯 **Missão 1:** Explorar usabilidade do fluxo (abrir, responder, concluir).  
- 📡 **Missão 2:** Verificar comportamento em diferentes canais (WhatsApp, Telegram, E-mail, Instagram).  
- 🎨 **Missão 3:** Avaliar consistência do design e responsividade.  

---

## 5. ⚡ Testes Não-Funcionais  

| Tipo | Teste | ✅ Resultado Esperado |
|------|-------|------------------------|
| 🎨 Usabilidade | Clareza da interface e botões | Navegação intuitiva e agradável |
| 🌍 Compatibilidade | Navegadores (Chrome, Firefox, Edge, Safari) | Aparência e funcionalidade consistentes |

---

## 6. 🤖 Automação de Testes  

- **AT01**: Seleção de mensagem → Chat correto exibido.  
- **AT02**: Filtro por canal → Resultados corretos.  
- **AT03**: Filtro por status → Resultados corretos.  
- **AT04**: Campo de resposta respeita limite → Bloqueia após 255 caracteres.  
- **AT05**: Envio de mensagem → Mensagem aparece no chat.  

---

## 7. 🗂️ Mapeamento dos Dados de Teste  

| 📌 Dado | 🔖 Tipo | 👩 Responsável | 📊 Status |
|---------|---------|----------------|-----------|
| Usuária fictícia "Ana" | Cliente real | QA Team | Ativo |
| Canais integrados (WA/IG/TG) | Simulados | Dev Team | Ativo |
| Mensagens longas | Validação | QA Team | Ativo |
| Atendimento com emojis | Validação | QA Team | Ativo |

---

## 8. 🐞 Defeitos Conhecidos  

| 🆔 ID | ⚠️ Defeito | 🔧 Camada |
|-------|-----------|-----------|
| N/A   | -         | -         |
 Plano e Estratégia de Testes – *My Closet Angel*  
📖 Baseado na **ISO-29119-3**

---

## 1. 🧵 Épico e Estimativa Geral de Esforço em Testes  

- ✨ **Épico:** Atendimento ao Cliente (multi-canal para loja de roupas femininas).  
- 📅 **Capacidade da Sprint (15 dias):** 120h  
- 🎯 **Critérios de Priorização:**  
  - 🔴 Funcionalidades críticas ao atendimento (seleção, resposta, status)  
  - 🟣 Cobertura mínima por canal  
  - 🟢 Garantia de usabilidade e estabilidade  

### ⏱️ Estimativa Geral de Esforço
- 📝 Planejamento Testes: **12h**  
- 🖱️ Testes Funcionais Manuais: **40h**  
- 🔍 Testes Exploratórios: **15h**  
- ⚙️ Testes Não-Funcionais: **8h**  
- 🤖 Automação: **20h**  
- 🐞 Reporte e registro de defeitos: **5h**  
- 🤝 Apoio ao time, refinamento e análise de defeitos, regressivo: **20h**

---

## 2. 📌 User Stories e Estimativa de Esforço em Testes  
*(considerando Testes Funcionais Manuais)*  

| 🆔 Código | 📖 Descrição | ⏱️ Esforço (h) |
|-----------|-------------|----------------|
| US01 | Listar mensagens com perfil, nome, data, hora e canal | 2 |
| US02 | Filtro por canal (WhatsApp, E-mail, Instagram, Telegram) | 8 |
| US03 | Filtro por status (Concluídas, Em Andamento) | 6 |
| US04 | Seleção de mensagem para carregar o chat | 4 |
| US05 | Botão "Concluir" finaliza atendimento e atualiza status | 6 |
| US06 | Botão "Em Andamento" devolve a mensagem à fila | 4 |
| US07 | Campo de resposta com limite de 255 caracteres | 6 |
| US08 | Botão de “enviar” com ícone de avião de papel – validação envio | 4 |

➡️ **Total:** 40h  
📌 **Buffer:** +20h (regressão, validação cruzada e QA contínuo)  

---

## 3. 🧪 Condições de Teste e Camadas  

### 📩 US01 - Listar mensagens  
- **CT01**: Usuário acessa o painel esquerdo → Lista exibida com ícone, nome, data, hora e canal.  

### 📡 US02 - Filtro por Canal  
- **CT02**: Selecionar **WhatsApp** → Apenas mensagens do WhatsApp exibidas.  
- **CT03**: Selecionar **E-mail** → Apenas mensagens de E-mail exibidas.  
- **CT04**: Selecionar **Instagram** → Apenas mensagens do Instagram exibidas.  
- **CT05**: Selecionar **Telegram** → Apenas mensagens do Telegram exibidas.  

### 📊 US03 - Filtro por Status  
- **CT06**: Selecionar **Concluídas** → Apenas mensagens concluídas.  
- **CT07**: Selecionar **Em Andamento** → Apenas mensagens em andamento.  

### 💬 US04 - Seleção de Mensagem  
- **CT08**: Clicar em uma mensagem → Chat carregado no painel direito.  
- **CT09**: Clicar no ícone do canal → Chat carregado no painel direito.  

### ✅ US05 - Botão "Concluir"  
- **CT10**: Clicar no botão **Concluir** → “Atendimento finalizado” + Status atualizado.  
- **CT11**: Mensagem desaparece do filtro "Em Andamento".  

### 🔄 US06 - Botão "Em Andamento"  
- **CT12**: Clicar em **Em Andamento** → “Atendimento em andamento”.  
- **CT13**: Mensagem permanece no filtro "Em Andamento".  

### ✍️ US07 - Campo de Resposta  
- **CT14**: Limite de **255 caracteres**.  

### 📨 US08 - Botão Enviar  
- **CT15**: Botão desativado → só ativa após digitar texto.  
- **CT16**: Botão ativado → envia mensagem com sucesso.  

---

## 4. 🔎 Missões de Teste Exploratório  

- 🎯 **Missão 1:** Explorar usabilidade do fluxo (abrir, responder, concluir).  
- 📡 **Missão 2:** Verificar comportamento em diferentes canais (WhatsApp, Telegram, E-mail, Instagram).  
- 🎨 **Missão 3:** Avaliar consistência do design e responsividade.  

---

## 5. ⚡ Testes Não-Funcionais  

| Tipo | Teste | ✅ Resultado Esperado |
|------|-------|------------------------|
| 🎨 Usabilidade | Clareza da interface e botões | Navegação intuitiva e agradável |
| 🌍 Compatibilidade | Navegadores (Chrome, Firefox, Edge, Safari) | Aparência e funcionalidade consistentes |

---

## 6. 🤖 Automação de Testes  

- **AT01**: Seleção de mensagem → Chat correto exibido.  
- **AT02**: Filtro por canal → Resultados corretos.  
- **AT03**: Filtro por status → Resultados corretos.  
- **AT04**: Campo de resposta respeita limite → Bloqueia após 255 caracteres.  
- **AT05**: Envio de mensagem → Mensagem aparece no chat.  

---

## 7. 🗂️ Mapeamento dos Dados de Teste  

| 📌 Dado | 🔖 Tipo | 👩 Responsável | 📊 Status |
|---------|---------|----------------|-----------|
| Usuária fictícia "Ana" | Cliente real | QA Team | Ativo |
| Canais integrados (WA/IG/TG) | Simulados | Dev Team | Ativo |
| Mensagens longas | Validação | QA Team | Ativo |
| Atendimento com emojis | Validação | QA Team | Ativo |

---

## 8. 🐞 Defeitos Conhecidos  

| 🆔 ID | ⚠️ Defeito | 🔧 Camada |
|-------|-----------|-----------|
| N/A   | -         | -         |
